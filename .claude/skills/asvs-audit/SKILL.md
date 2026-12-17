---
name: asvs-audit
description: Audit a web app or API codebase against OWASP ASVS 5.0.0 (Application Security Verification Standard) at level L1, L2, or L3, with requirement-by-requirement evidence. Read-only. Use when the user asks for an ASVS audit, web app security requirements check, or "is this app ASVS compliant".
---

# OWASP ASVS 5.0.0 audit

ASVS 5.0.0 (May 2025) has 345 requirements in 17 chapters. Each requirement has a level:

- **L1**: the first layer of defense; every app should meet it. There are about 70 L1 requirements.
- **L2**: the target for most apps. All L1 and L2 together are about 70% of ASVS.
- **L3**: for high-value apps such as banking, health, and critical infrastructure.

A level includes every requirement of the lower levels. The full list is in `references/requirements.md`. Read only the chapters you are auditing.

## Rules

- Read-only. Never edit code, config, or git state.
- Every verdict needs evidence: a `file:line`, a config key, or a reason why it cannot be seen in code.
- Verdicts: **Pass**, **Fail**, **Partial**, **N/A** (the feature is not present, e.g. no WebRTC means V17 is N/A), and **Unverifiable** (it depends on runtime, infrastructure, or documentation not in the repo). Never mark Pass without seeing the control.
- Do not invent requirement IDs or text. Quote IDs from `references/requirements.md`.

## Steps

1. **Pick the level.** Use the level the user named. Otherwise default to **L1** and say so. Offer L2 at the end.
2. **Map the app.** Find the stack, the framework, entry points (routes, controllers, GraphQL, gRPC), auth, session, data stores, file upload, crypto use, and outbound calls. Mark chapters N/A when the feature is absent:
   - V1 Encoding and Sanitization
   - V2 Validation and Business Logic
   - V3 Web Frontend Security
   - V4 API and Web Service
   - V5 File Handling
   - V6 Authentication
   - V7 Session Management
   - V8 Authorization
   - V9 Self-contained Tokens
   - V10 OAuth and OIDC
   - V11 Cryptography
   - V12 Secure Communication
   - V13 Configuration
   - V14 Data Protection
   - V15 Secure Coding and Architecture
   - V16 Security Logging and Error Handling
   - V17 WebRTC
3. **Check each requirement at or below the level** in each applicable chapter. Prefer framework facts to guesses. For example, if an ORM with parameter binding is used everywhere, 1.2.4 passes; still grep for raw-query escape hatches such as `raw(`, `execute(`, string-built SQL, and `$queryRawUnsafe`.
4. **Hot spots to always grep:** string-built SQL, shell, or LDAP queries; `innerHTML` and `dangerouslySetInnerHTML`; disabled template autoescape; hard-coded secrets; disabled TLS verification (`verify=False`, `rejectUnauthorized: false`); weak hashes for passwords (MD5, SHA-1, unsalted SHA-256); `alg: none` or JWTs accepted without verification; missing authorization checks on object IDs; open CORS (`*` with credentials); missing cookie flags (`Secure`, `HttpOnly`, `SameSite`); debug mode enabled in production config; verbose error pages; and secrets or PII in logs.

## Report

```
## ASVS 5.0.0 audit: L<n>
Scope: <repo/path>  Stack: <...>
Result: <pass>/<applicable> L<n> requirements pass (<fail> fail, <partial> partial, <unverifiable> unverifiable, <n/a> N/A)

### Failures (most severe first)
| Req | Level | Severity | Evidence | Fix |
|-----|-------|----------|----------|-----|
| 6.2.x | L1 | High | src/auth.py:42 md5(password) | Argon2id / bcrypt via <lib> |

### Partial / Unverifiable
- <req>: <what is missing or what to check outside code>

### Chapter summary
| Chapter | Pass | Fail | Partial | Unverif. | N/A |
```

Severity: **Critical** means remote exploitation without authentication, or data compromise. **High** means exploitable with an easy precondition. **Medium** means defense-in-depth is missing. **Low** means hygiene.
