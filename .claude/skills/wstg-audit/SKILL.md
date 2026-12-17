---
name: wstg-audit
description: Run an OWASP Web Security Testing Guide (WSTG) 4.2 review of a web app. Code review against every WSTG test by default; optional live testing against a running target the user owns and names. Covers information gathering, configuration, identity, authentication, authorization, sessions, input validation, error handling, crypto, business logic, client-side, and API (GraphQL). Use when the user asks for a WSTG audit, a web pentest checklist, or web app security testing.
---

# OWASP WSTG 4.2 audit

The full list of test IDs is in `references/tests.md`.

## Modes

- **Code review** (default): each WSTG test is answered from source, config, and routes. No network traffic.
- **Live test**: only when the user names a target URL they own or are authorized to test, and only after they confirm it. Use only safe, non-destructive requests: GET or HEAD, header and cookie inspection, TLS checks, and `OPTIONS`. Never run brute force, DoS, data-changing requests, or exploit payloads against production. Never test third-party domains. If authorization is unclear, stay in code review mode.

## Rules

- Read-only on the repo.
- Every result needs evidence: `file:line`, a config value, or a captured response header.
- Results: **Pass**, **Fail**, **Partial**, **N/A** (e.g. APIT-01 when there is no GraphQL), **Needs live test** (cannot be decided from code).

## Steps

1. Map the app (WSTG-INFO-06, 07, 10): routes and entry points, framework (INFO-08), admin interfaces (CONF-05), and API schema.
2. Go through each category in `references/tests.md` in order. In code review mode, translate each test into what the code or config must show. Examples:
   - ATHN-03 lockout: rate limit or lockout logic on login.
   - SESS-02 cookies: `Secure`, `HttpOnly`, `SameSite`, `__Host-` prefix.
   - CONF-07 HSTS: middleware or header config.
   - ATHZ-04 IDOR: object lookups scoped to the owner or tenant.
   - INPV-05 SQLi: query construction.
   - INPV-19 SSRF: outbound fetch on user URLs.
   - CLNT-07 CORS: allowed origins and credentials.
   - CLNT-09 clickjacking: `frame-ancestors` / `X-Frame-Options`.
   - ERRH-01/02: production error handlers and stack traces.
   - CRYP-04: algorithms and modes used.
3. Live mode only: capture response headers and cookies for the main pages and the login page, and check TLS (`curl -sI`, `openssl s_client` or `testssl.sh` if installed). Record the commands you used.

## Report

```
## OWASP WSTG 4.2 audit (<code review | live: <target>>)
Result: <pass>/<applicable> tests pass; <fail> fail, <partial> partial, <live> need live test, <na> N/A

### Failures
| Test | Severity | Evidence | Fix |
|------|----------|----------|-----|
| WSTG-SESS-02 | Medium | app/session.ts:12 cookie without Secure/SameSite | set Secure; HttpOnly; SameSite=Lax |

### Needs live test
- WSTG-...: <what to run, with which tool (ZAP, Burp, testssl.sh)>

### Category summary
| Category | Pass | Fail | Partial | Live | N/A |
```
