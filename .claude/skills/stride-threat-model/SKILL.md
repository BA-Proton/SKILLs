---
name: stride-threat-model
description: Build a STRIDE threat model of a codebase or design. Maps components, data flows, and trust boundaries, enumerates Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege threats per element, then checks which mitigations exist in code. Read-only. Use when the user asks for a threat model, STRIDE analysis, attack surface review of a design, or "what can go wrong" in a system.
---

# STRIDE threat model

Follow the four-question frame from the OWASP Threat Modeling Cheat Sheet:
1. What are we working on?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good enough job?

## STRIDE

| Threat | Property violated | Typical threats | Standard mitigations |
|---|---|---|---|
| **S**poofing | Authentication | Stolen or forged credentials and tokens, unauthenticated service calls, spoofed webhooks | Strong authentication, MFA, signed tokens with full verification, mTLS, webhook HMAC signatures |
| **T**ampering | Integrity | Modified requests, parameters, files, or messages; unsigned artifacts; SQL or command injection | Input validation, parameterized queries, HMAC or signatures, integrity checks, write access control |
| **R**epudiation | Non-repudiation | A user denies an action and no logs exist; logs can be edited | Audit logs with who, what, and when; append-only or remote log storage; signed receipts |
| **I**nformation disclosure | Confidentiality | Data leaks through errors, logs, IDOR, plain-text transport, or storage | TLS, encryption at rest, authorization on every read, data minimization, generic error pages |
| **D**enial of service | Availability | Resource exhaustion, unbounded queries or uploads, ReDoS, lock contention | Rate limits, quotas, timeouts, pagination, size limits, autoscaling |
| **E**levation of privilege | Authorization | Missing or incorrect authorization checks, mass assignment, RCE, container escape | Deny by default, server-side role checks, least privilege, sandboxing |

**Which threats apply to which diagram element** (STRIDE-per-element):

| Element | S | T | R | I | D | E |
|---|---|---|---|---|---|---|
| External entity (user, third-party API) | ✓ | | ✓ | | | |
| Process (service, function, worker) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Data store (DB, bucket, cache, queue) | | ✓ | ✓* | ✓ | ✓ | |
| Data flow (HTTP, gRPC, queue message) | | ✓ | | ✓ | ✓ | |

\*Repudiation applies to a data store when the store holds logs.

## Rules

- Read-only. The model is an output document. Do not change code.
- Every threat must name a specific element and flow. A generic threat ("attackers may hack") does not count.
- Mitigation status needs evidence: **Mitigated** (`file:line`), **Partial**, **Missing**, or **Unknown** (outside the repo).

## Steps

1. **What are we working on?** Read the code, deploy files, and docs. List:
   - external entities, processes, data stores, and data flows, with protocol and authentication;
   - **trust boundaries**: internet to edge, edge to service, service to database, tenant to tenant, CI to production, and app to third-party.

   Draw a Mermaid data-flow diagram (`flowchart LR`, with subgraphs for trust boundaries).
2. **What can go wrong?** For every element and every flow that crosses a trust boundary, apply the STRIDE letters from the table above. Rank each threat as likelihood × impact (High, Medium, or Low), and put boundary-crossing flows first.
3. **What are we going to do about it?** For each threat, find the existing control in code and config, or propose one: mitigate, eliminate, transfer, or accept (with a reason).
4. **Did we do a good enough job?** List assumptions, the parts not modeled, and when to redo the model (a new external integration, a new trust boundary, an authentication change).

If the user gives a design and no code, model from the design and mark every mitigation **Unknown**.

## Report

```
## STRIDE threat model: <system>
Result: <n> threats (<h> High, <m> Medium, <l> Low); <missing> missing mitigations

### System model
<mermaid DFD>
Trust boundaries: ...  Assets: ...

### Threats
| ID | Element / flow | STRIDE | Threat | Risk | Mitigation status | Evidence / proposal |
|----|----------------|--------|--------|------|-------------------|---------------------|
| T1 | Browser → API (login) | S | credential stuffing | High | Partial | rate limit in api/auth.ts:30, no MFA |

### Assumptions and out of scope
```
