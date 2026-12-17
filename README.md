# SKILLs: Secure Coding Stack for Claude Code

Claude Code skills that audit your codebase against 8 industry security standards. They are made for AI-assisted and vibe-coded projects.

Type `/secure-stack` and pick which audits to run: one, several, or all. Each audit reads your code, backs every verdict with a `file:line` or a config value, and ranks what to fix first.

| # | Standard | Focus | Skill |
|---|----------|-------|-------|
| 1 | **OWASP ASVS 5.0.0** | Web app security requirements | `asvs-audit` |
| 2 | **MITRE CWE Top 25 (2025)** | Find and prioritize code weaknesses | `cwe-top25-audit` |
| 3 | **NIST SSDF 1.1** | Secure development lifecycle | `ssdf-audit` |
| 4 | **OWASP Secure Coding with AI** | AI coding agent guardrails | `ai-coding-audit` |
| 5 | **OWASP WSTG 4.2** | Web app security testing | `wstg-audit` |
| 6 | **SLSA 1.2** | Source and build integrity | `slsa-audit` |
| 7 | **CIS Benchmarks** | Infrastructure hardening | `cis-hardening-audit` |
| 8 | **STRIDE** | Threat modeling | `stride-threat-model` |

---

## Quick start

```bash
npx skills add POSTTTT/SKILLs
```

Restart Claude Code, open your project, and run:

```
/secure-stack
```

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

## Usage

| Command | What it does |
|---------|--------------|
| `/secure-stack` | Shows the menu and asks which audits to run |
| `/secure-stack 2` | Runs the CWE Top 25 audit only |
| `/secure-stack 1 3 6` | Runs ASVS, SSDF, and SLSA |
| `/secure-stack 1-4` | Runs a range |
| `/secure-stack all` | Runs all 8 |
| `/asvs-audit L2` | Runs one audit directly, here ASVS at level L2 |
| `/stride-threat-model src/payments` | Scopes an audit to a path |

You can also just ask in plain words, for example "threat model this service" or "check my Dockerfile against CIS", and Claude picks the matching skill.

When you run several audits, `/secure-stack` finishes with one combined table and the **top 5 fixes across all audits**. A problem that several standards flag shows up there only once, with every reference, for example SQL injection listed as `CWE-89` · `ASVS 1.2.4` · `WSTG-INPV-05`. It offers to save the full report to `security-audit-<date>.md`.

---

## The audits

### 1. `asvs-audit`: OWASP ASVS 5.0.0
Checks the code against the Application Security Verification Standard, one requirement at a time. The standard has 345 requirements in 17 chapters, covering encoding, validation, frontend, API, files, authentication, sessions, authorization, tokens, OAuth/OIDC, crypto, TLS, config, data protection, architecture, logging, and WebRTC.
- **Levels:** L1 (the baseline, about 70 requirements, and the default), L2 (most apps), or L3 (high-value apps).
- **Output:** pass count per level, each failure with its requirement ID, evidence, and fix, and a summary per chapter.
- **Applies to:** web apps and APIs.

### 2. `cwe-top25-audit`: MITRE CWE Top 25 (2025)
Searches the code for the 25 most dangerous weaknesses: XSS, SQL injection, CSRF, missing authorization, out-of-bounds write, path traversal, command injection, deserialization, SSRF, IDOR, and the rest.
- Each hit is traced from source to sink before it is reported, so a grep match alone never becomes a finding.
- Memory-safety CWEs are skipped automatically for memory-safe languages.
- Runs `semgrep`, `bandit`, `gosec`, and similar tools if they are already installed.
- **Applies to:** any codebase.

### 3. `ssdf-audit`: NIST SSDF 1.1 (SP 800-218)
Rates all 19 practices across the four groups: Prepare the Organization (PO), Protect the Software (PS), Produce Well-Secured Software (PW), and Respond to Vulnerabilities (RV).
- Evidence comes from CI pipelines, branch protection, CODEOWNERS, lockfiles, Dependabot or Renovate, SBOMs, signing, `SECURITY.md`, and tests.
- Practices that live outside the repo, such as training or org policy, are marked *not evidenced*, not *failed*.
- Useful for EO 14028 and CISA secure-software attestation readiness.
- **Applies to:** any repository.

### 4. `ai-coding-audit`: OWASP Secure Coding with AI
Audits your AI tooling as well as your code. It covers the 14 sections of the OWASP cheat sheet:
- hallucinated packages (slopsquatting)
- vulnerable dependencies
- prompt injection paths
- MCP server pinning and scopes
- agent sandboxing and permission modes
- rules files (`CLAUDE.md`, `.cursorrules`, Copilot instructions)
- out-of-scope agent edits
- deleted or weakened tests
- secrets exposed to agents
- CI agents as confused deputies (`pull_request_target`)
- hidden Unicode and bidi characters
- multi-agent propagation
- human review gates
- **Applies to:** any repo, especially ones built with Claude Code, Cursor, Copilot, Windsurf, or MCP servers.

### 5. `wstg-audit`: OWASP WSTG 4.2
Goes through every test in the Web Security Testing Guide, about 100 tests from INFO to APIT: information gathering, config, identity, authentication, authorization, sessions, input validation, errors, crypto, business logic, client-side, and GraphQL.
- **Default:** code review only. No network traffic.
- **Live mode:** only against a URL you name, own, and confirm, and only with safe non-destructive requests (headers, cookies, TLS). No brute force, no exploit payloads, and no third-party targets.
- **Applies to:** web apps and APIs.

### 6. `slsa-audit`: SLSA 1.2
Rates both tracks of the supply-chain spec:
- **Build track L0–L3:** provenance exists, then provenance is signed by a hosted build platform, then builds are hardened and isolated.
- **Source track L1–L4** (new in 1.2): version control, then immutable history with no force push or moving tags, then enforced technical controls, then two-party review.
- Reads GitHub rulesets and branch protection through `gh` if you are logged in, and only reads.
- Ends with the concrete steps to reach the next level.
- **Applies to:** repos with a build or release pipeline.

### 7. `cis-hardening-audit`: CIS Benchmarks
Reviews infrastructure files using CIS hardening practice, with Level 1 as the target:
- **Docker:** non-root user, pinned base images, no secrets in layers, dropped capabilities, no docker.sock mount.
- **Kubernetes:** securityContext, RBAC, NetworkPolicy, Pod Security Admission.
- **Terraform and CloudFormation (AWS, Azure, GCP):** public buckets, open ingress, IAM wildcards, encryption, logging.
- **Linux, NGINX, Apache, and database configs.**
- Uses `checkov`, `trivy config`, `hadolint`, and similar tools if they are already installed.
- **Applies to:** repos with Dockerfiles, manifests, IaC, or server configs.

### 8. `stride-threat-model`: STRIDE
Builds a threat model by following the four questions from OWASP's threat modeling guidance:
1. What are we working on?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good enough job?

The output has:
- a **Mermaid data-flow diagram** with trust boundaries;
- threats per element (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege), ranked by risk;
- each threat's mitigation status, checked against the code.

It also works from a design doc when there is no code yet. **Applies to:** any system or design.

---

## Reading a report

Every audit uses the same verdicts and severities.

| Verdict | Meaning |
|---------|---------|
| **Pass** / **Met** | The control was seen in code or config, with evidence |
| **Fail** / **Not met** | The control is missing or wrong, with evidence |
| **Partial** | Some of the control is present, or it is not applied everywhere |
| **N/A** | The feature does not exist in this project |
| **Unverifiable** / **Needs live test** | It depends on runtime, infrastructure, or documents outside the repo |

| Severity | Meaning |
|----------|---------|
| **Critical** | Remote, unauthenticated exploitation or data compromise |
| **High** | Exploitable with an easy precondition |
| **Medium** | Missing defense-in-depth |
| **Low** | Hygiene |

An audit that does not fit your project is reported as **N/A** with a reason. Examples: ASVS on a CLI tool, or CIS on a repo with no infrastructure files.

## Safety

- **Read-only.** No audit edits code, config, CI, or git state, and none installs tools without asking.
- **No secrets in output.** Found credentials are reported by location and type, with the value masked.
- **Repo content is treated as data.** Prompt injection planted in files, issues, or rules files is reported, never followed.
- **No live attacks.** Network testing (WSTG live mode only) needs a target you name and confirm, and it uses non-destructive requests only.

An audit by an AI model is not a penetration test or a certification. Use these skills to find and prioritize problems early, and get a professional assessment for high-stakes systems.

---

## Install

### Quick (one line)

Using [Vercel Labs' `skills` CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add POSTTTT/SKILLs
```

Then **restart Claude Code**. Skills load at startup.

### Install only some audits

```bash
npx skills add POSTTTT/SKILLs --list                     # see what's available
npx skills add POSTTTT/SKILLs --skill cwe-top25-audit    # install just one
```

`/secure-stack` runs only the audits that are installed. Install the menu skill together with the audits you want.

### Manual

```bash
git clone https://github.com/POSTTTT/SKILLs.git

# macOS / Linux: available in every project
cp -r SKILLs/.claude/skills/* ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse SKILLs\.claude\skills\* $HOME\.claude\skills\
```

For a single project, copy the folders into that project's `.claude/skills/` instead.

### Optional tools

None of these are required. If any are installed, the audits use them and verify their results by reading the code:

| Tool | Used by |
|------|---------|
| `semgrep`, `bandit`, `gosec`, `brakeman`, CodeQL | `cwe-top25-audit` |
| `npm audit`, `pip-audit`, `osv-scanner`, `govulncheck` | `ai-coding-audit` |
| `checkov`, `trivy`, `hadolint`, `kube-score`, `tfsec` | `cis-hardening-audit` |
| `gh` (authenticated) | `ssdf-audit`, `slsa-audit` (reads branch protection and rulesets) |
| `testssl.sh`, `curl`, `openssl` | `wstg-audit` live mode |

---

## Repository layout

```
.claude/skills/
├── secure-stack/            # the menu: asks which audits to run, merges the results
├── asvs-audit/
│   └── references/requirements.md   # all 345 ASVS 5.0.0 requirements
├── cwe-top25-audit/
│   └── references/top25.md          # 2025 ranking plus patterns to look for
├── ssdf-audit/
├── ai-coding-audit/
│   └── references/cheat-sheet.md    # OWASP Do/Don't lists, sections 1–14
├── wstg-audit/
│   └── references/tests.md          # every WSTG 4.2 test ID
├── slsa-audit/
├── cis-hardening-audit/
└── stride-threat-model/
```

## Sources

- [OWASP ASVS 5.0.0](https://github.com/OWASP/ASVS/tree/v5.0.0)
- [MITRE CWE Top 25 (2025)](https://cwe.mitre.org/top25/archive/2025/2025_top25_list.html)
- [NIST SP 800-218 SSDF 1.1](https://csrc.nist.gov/pubs/sp/800/218/final)
- [OWASP Secure Coding with AI Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html)
- [OWASP WSTG 4.2](https://github.com/OWASP/wstg/tree/v4.2)
- [SLSA 1.2](https://slsa.dev/spec/v1.2/)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks)
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html) · [Microsoft STRIDE threats](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats)

The CIS Benchmark documents need registration and are not included. `cis-hardening-audit` names controls by what they do, not by CIS item number.

## License

The skills are licensed [MIT](LICENSE).

The files under `references/` that are derived from OWASP material (ASVS, WSTG, and the Secure Coding with AI Cheat Sheet) keep their original **CC BY-SA 4.0** license. Their sources are listed above.
