# Security Review Report: ogham-mcp

**Reviewer:** Senior Security Reviewer
**Date:** 2026-03-23
**Scope:** Full codebase review for enterprise data leakage risks
**Project:** ogham-mcp v0.6.9 -- Persistent, searchable shared memory MCP server for AI coding agents

---

## Executive Summary

**Overall risk: LOW to MODERATE.** This project contains **no telemetry, no analytics, no hidden exfiltration, and no phone-home behavior**. All network communication is to user-configured endpoints only. However, there is **one critical finding** (hardcoded database credentials in the Makefile) and several data egress paths that enterprise users must be aware of.

---

## CRITICAL Findings

### C1: Hardcoded Database Credentials in Makefile

- **Severity:** CRITICAL
- **File:** `Makefile:125-127`
- **Finding:** Three Neon PostgreSQL connection strings with **plaintext passwords** are committed to the repository:
  - US: `npg_2cSLWlVye8Dj` at `ep-holy-snow-ae0hur3m-pooler.c-2.us-east-2.aws.neon.tech`
  - EU: `npg_kHJsPtF4i3CR` at `ep-soft-grass-aln9vxgp-pooler.c-3.eu-central-1.aws.neon.tech`
  - AP: `npg_qXLua6z0cRHe` at `ep-curly-dew-a1uok6f9-pooler.ap-southeast-1.aws.neon.tech`
- **Impact:** These are live database credentials in a public repository. Anyone with access can connect to these databases. They are the author's managed gateway databases.
- **Recommendation:** Rotate these credentials immediately. Replace with environment variable references or 1Password CLI reads (the same pattern already used for the PyPI token on line 89).

### C2: Developer Local Paths Expose Project Structure

- **Severity:** LOW
- **File:** `Makefile:21-23`
- **Finding:** Hardcoded paths `/Users/kevinburns/Developer/web-projects/openbrain-sharedmemory`, `ogham-mcp`, and `ogham-gateway` reveal the existence and location of the private dev repo (`openbrain-sharedmemory`) and the gateway service repo.
- **Impact:** Information disclosure. Not directly exploitable but reveals the dev workflow and related repository names.

---

## HIGH Findings: Data Egress Paths

These are **by-design** network connections, but enterprise users must understand where their data goes:

### H1: Cloud Embedding Providers Receive All Memory Content

- **Files:** `src/ogham/embeddings.py:97-166`
- **When:** `EMBEDDING_PROVIDER` is set to `openai`, `mistral`, or `voyage`
- **What leaves:** The **full plaintext** of every memory stored and every search query
- **Where:** OpenAI API, Mistral API, or Voyage AI API respectively
- **Enterprise impact:** If you store proprietary code, architecture decisions, or internal knowledge as memories, all of that content is sent to a third-party API for embedding generation.
- **Mitigation:** Use `EMBEDDING_PROVIDER=ollama` (default) to keep all embedding generation local.

### H2: Gateway Backend Sends All Data to Remote Service

- **Files:** `src/ogham/backends/gateway.py:49-72, 119-136`
- **When:** `DATABASE_BACKEND=gateway`
- **What leaves:** Memory content, profiles, tags, metadata, search queries -- everything
- **Where:** The URL configured in `OGHAM_GATEWAY_URL`
- **Enterprise impact:** The MCP server becomes a thin client; all enterprise data transits to the remote gateway.
- **Mitigation:** Do not use the gateway backend for enterprise data. Use `postgres` (self-hosted) or `supabase` (self-hosted PostgREST) instead.

### H3: Supabase Backend Sends Data to Configured URL

- **Files:** `src/ogham/backends/supabase.py:21-39`
- **When:** `DATABASE_BACKEND=supabase` (the default)
- **What leaves:** All memories, embeddings, metadata, search queries
- **Where:** The Supabase project URL configured in `SUPABASE_URL`
- **Enterprise impact:** If pointing to Supabase Cloud (`*.supabase.co`), data goes to Supabase's infrastructure. Self-hosted PostgREST keeps it internal.
- **Mitigation:** Use `DATABASE_BACKEND=postgres` with a self-hosted PostgreSQL instance.

### H4: LLM Temporal Resolution Fallback

- **Files:** `src/ogham/extraction.py:713-760`
- **When:** `TEMPORAL_LLM_MODEL` is set to a non-empty value
- **What leaves:** Search query text (up to full query)
- **Where:** Whatever LLM endpoint litellm resolves (OpenAI, Ollama, Anthropic, etc.)
- **Enterprise impact:** Low -- only search queries, not stored content. Disabled by default.
- **Mitigation:** Leave `TEMPORAL_LLM_MODEL` empty (the default).

---

## MEDIUM Findings

### M1: No HTTPS Enforcement on Gateway URL

- **File:** `src/ogham/backends/gateway.py:19-25`
- **Finding:** The code does not validate that `OGHAM_GATEWAY_URL` uses HTTPS. If misconfigured with `http://`, API keys and memory content are transmitted in plaintext.
- **Recommendation:** Add a warning or validation when the scheme is not HTTPS for non-localhost URLs.

### M2: No HTTPS Enforcement on Supabase URL

- **File:** `src/ogham/backends/supabase.py:26-29`
- **Finding:** Same issue as M1 for `SUPABASE_URL`.

### M3: Health Server Binds to 0.0.0.0

- **File:** `src/ogham/http_health.py:60`
- **Finding:** When enabled, the HTTP health endpoint binds to all interfaces. It only exposes status info (not memory content), but could leak backend type and error messages.
- **Mitigated:** Disabled by default (`enable_http_health: bool = False` in `config.py:85`).

### M4: Supabase Backend Lacks Column Allowlist

- **Files:** `src/ogham/backends/supabase.py:79, 302`
- **Finding:** Unlike `postgres.py` which validates column names against `_ALLOWED_MEMORY_COLUMNS`, the Supabase backend passes unvalidated column names. PostgREST would reject invalid columns, but this lacks defense-in-depth.

---

## LOW / INFORMATIONAL Findings

### L1: GitHub Actions Workflow - Docker Push on Every Main Commit

- **File:** `.github/workflows/docker-build.yml:5, 35`
- **Finding:** The workflow pushes Docker images to GHCR on every push to `main`, not just tags. A TODO comment acknowledges this should be restricted. No secrets are exposed; it uses `GITHUB_TOKEN` correctly.

### L2: Error Logs May Contain Database URLs

- **Files:** `src/ogham/health.py:29,48`, `src/ogham/retry.py:40-56`
- **Finding:** Error logging could include connection string details (including credentials) in exception messages. These go to stderr (local), but could be captured by log aggregators.

### L3: Embedding Cache in Home Directory

- **File:** `src/ogham/embedding_cache.py:17-20`
- **Finding:** SQLite cache at `~/.cache/ogham/embeddings.db` stores embedding vectors keyed by SHA-256 hashes. Original text is not stored -- only hashes and vectors.

### L4: `.gitignore` Gaps

- **File:** `.gitignore`
- **Finding:** Only `.env` and `.env.local` are excluded. Missing patterns for `.env.production`, `.env.staging`, `.env.development`, `*.pem`, `*.key`. Consider `.env*` with an exception for `.env.example`.

---

## Positive Security Controls

| Control | Location | Details |
|---------|----------|---------|
| Secret masking before storage | `src/ogham/hooks.py:267-369`, `service.py:53-55` | Multi-pattern regex scrubbing of API keys, tokens, URL credentials before any memory is persisted |
| Parameterized SQL queries | `src/ogham/backends/postgres.py` throughout | All user values use `%(name)s` placeholders |
| Column name allowlist | `src/ogham/backends/postgres.py:18-31` | Prevents SQL injection via dynamic column names |
| Config file permissions | `src/ogham/init_wizard.py:648` | `0o600` on `~/.ogham/config.env` |
| Pre-commit secret detection | `.pre-commit-config.yaml:19` | `detect-private-key` hook enabled |
| No telemetry/analytics | Entire codebase | Confirmed: zero tracking, zero phone-home, zero anonymous usage reporting |
| No subprocess/exec calls | Entire codebase | No shell command execution vectors |
| 1Password for PyPI token | `Makefile:89` | Production token retrieved at runtime, not committed |

---

## Enterprise Data Leakage Risk Matrix

| Configuration | Data Stays Local? | What Leaves? |
|---|---|---|
| Ollama + local Postgres | **Yes - fully local** | Nothing |
| Ollama + Supabase (self-hosted) | **Yes - stays in your infra** | Data goes to your PostgREST |
| Ollama + Supabase Cloud | No | Memories/embeddings go to Supabase Cloud |
| OpenAI/Mistral/Voyage + any DB | No | All content sent to embedding API |
| Any embedding + Gateway | No | All content sent to gateway URL |
| `TEMPORAL_LLM_MODEL` set | No | Search queries sent to LLM endpoint |

---

## Recommendations for Enterprise Use

1. **Immediately:** If you forked this repo, rotate the Neon credentials from `Makefile:125-127` or remove the Makefile entirely.
2. **Configuration:** Use `EMBEDDING_PROVIDER=ollama` + `DATABASE_BACKEND=postgres` with a self-hosted PostgreSQL to keep all data within your enterprise.
3. **Do not use:** The `gateway` backend for enterprise data.
4. **Leave empty:** `TEMPORAL_LLM_MODEL` to prevent search queries from leaving your environment.
5. **Network policy:** If deploying in a locked-down environment, the only outbound connection needed is to your PostgreSQL instance and your Ollama instance (both can be on `localhost`).
6. **Strengthen `.gitignore`:** Add broader `.env*` pattern and secret file exclusions.

---

## Conclusion

The ogham-mcp codebase demonstrates good security hygiene with no hidden data exfiltration. The **only critical issue is the hardcoded Neon credentials in the Makefile**. All other data egress is explicit, user-configured, and well-documented. For maximum enterprise data isolation, use **Ollama (local) + PostgreSQL (self-hosted)** -- in this configuration, zero data leaves your infrastructure.
