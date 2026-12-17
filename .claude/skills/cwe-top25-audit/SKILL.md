---
name: cwe-top25-audit
description: Hunt a codebase for the 2025 MITRE CWE Top 25 Most Dangerous Software Weaknesses (XSS, SQL injection, CSRF, missing authorization, memory safety, path traversal, command injection, deserialization, SSRF and the rest), then rank the findings. Read-only. Use when the user asks for a CWE audit, a Top 25 scan, or to find and prioritize code weaknesses.
---

# MITRE CWE Top 25 (2025) audit

The 2025 list was built from 39,080 CVEs published between June 2024 and June 2025, scored by frequency and severity. The ranked list, with what to look for in each entry, is in `references/top25.md`.

## Rules

- Read-only. Never edit code.
- A finding needs a source-to-sink trace: where untrusted data enters, the path it takes, and the dangerous call. A grep hit alone is a *candidate*, not a finding. Before you report one, read enough code to confirm the data is attacker-controlled and that no sanitizer, binding, or check sits in between.
- Skip CWEs that cannot occur in the language. For example, CWE-787, 416, 125, 120, 121, 122, and 476 apply to C, C++, unsafe Rust, and native extensions, not to pure Python, JS, or Java. List them as N/A.
- Use available tools when they are installed (`semgrep --config p/cwe-top-25`, `bandit`, `gosec`, `brakeman`, `cppcheck`, CodeQL), and verify their hits by reading the code. Never install tools without asking.

## Steps

1. Detect the languages and frameworks. Mark the Top 25 entries that are not applicable.
2. Find the trust boundaries: HTTP handlers, CLI arguments, file and queue readers, webhooks, IPC, and deserializers.
3. For each applicable CWE, in rank order, grep for its sink patterns (`references/top25.md`), then trace each hit back to a source.
4. Rate each confirmed finding: **Critical**, **High**, **Medium**, or **Low**. Base the rating on reachability (whether it needs authentication, and whether it is internet-facing) and impact. The list rank breaks ties.

## Report

```
## CWE Top 25 (2025) audit
Scope: <...>  Languages: <...>  N/A: <CWE ids + reason>
Result: <n> confirmed findings (<c> Critical, <h> High, <m> Medium, <l> Low); <k> of 25 CWEs checked

| # | CWE | Rank | Severity | Location | Source → sink | Fix |
|---|-----|------|----------|----------|---------------|-----|

### Checked, nothing found
CWE-79, CWE-89, ... (one line)

### Candidates not confirmed
- <file:line>: <why it could not be confirmed>
```
