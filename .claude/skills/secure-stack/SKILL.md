---
name: secure-stack
description: Run a security audit against the Secure Coding Stack (OWASP ASVS 5.0.0, CWE Top 25, NIST SSDF 1.1, OWASP Secure Coding with AI, OWASP WSTG 4.2, SLSA 1.2, CIS Benchmarks, STRIDE). Asks which of the 8 audits to run (one, several, or all), then runs them and merges the results. Use when the user asks for a security audit, a "secure stack" check, or names several of these standards at once.
---

# Secure Coding Stack audit

Menu skill. It picks audits; each audit lives in its own skill.

## 1. Ask what to run

If the user already named audits (numbers, names, or `all`) in the request or the skill arguments, skip the question. Otherwise show this menu exactly and wait for the answer:

```
Secure Coding Stack: which audits should I run?

 1  OWASP ASVS 5.0.0         Web app security requirements
 2  MITRE CWE Top 25 (2025)  Find and prioritize code weaknesses
 3  NIST SSDF 1.1            Secure development lifecycle
 4  OWASP Secure Coding w/AI AI coding agent guardrails
 5  OWASP WSTG 4.2           Web app security testing
 6  SLSA 1.2                 Source and build integrity
 7  CIS Benchmarks           Infrastructure hardening
 8  STRIDE                   Threat modeling

Reply with numbers (e.g. "2" or "1 3 6") or "all".
```

Accept numbers, ranges (`1-3`), names, or `all`. If the answer is unclear, ask once more. Do not guess.

| # | Skill |
|---|-------|
| 1 | `asvs-audit` |
| 2 | `cwe-top25-audit` |
| 3 | `ssdf-audit` |
| 4 | `ai-coding-audit` |
| 5 | `wstg-audit` |
| 6 | `slsa-audit` |
| 7 | `cis-hardening-audit` |
| 8 | `stride-threat-model` |

## 2. Scope

The default scope is the current repository. If the user named a path, a diff, or a branch, pass that scope to every audit. Read the repo once (stack, entry points, deploy files) and reuse what you learn across audits. Do not re-read the repo for each one.

## 3. Run

Run the selected audits in menu order. For each one, invoke its skill with the Skill tool. If that skill is not installed, read `../<skill>/SKILL.md` next to this file and follow it. Each audit is read-only: no audit changes code, config, or git state.

Some audits do not apply to every repo. Examples: ASVS and WSTG need a web app or API, CIS needs infrastructure or container files, and SLSA needs a build or release pipeline. When an audit does not apply, report it as **N/A** with a one-line reason and move on.

## 4. Combined summary

After the last audit, print one table, then the top fixes:

```
| # | Audit | Result | Critical | High | Medium | Low |
|---|-------|--------|----------|------|--------|-----|
```

Result is the audit's own headline (for example `ASVS L1: 52/70 pass` or `SLSA Build L1`).

Then list **Top 5 fixes across all audits**, ranked by severity and then by effort. Give each one as a file:line or a setting, plus which audit or audits found it. When several audits flag the same issue (for example, SQL injection under CWE-89, ASVS 1.2.4, and WSTG-INPV-05), list it once with every reference.

Offer to save the full report to `security-audit-<YYYY-MM-DD>.md`. Write the file only if the user says yes.
