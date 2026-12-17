# SKILLs: Secure Coding Stack

Claude Code skills that audit a codebase against 8 security standards. Every audit is read-only and backs each finding with evidence.

| # | Skill | Standard | Focus |
|---|-------|----------|-------|
| 1 | `asvs-audit` | OWASP ASVS 5.0.0 | Web app security requirements (L1/L2/L3) |
| 2 | `cwe-top25-audit` | MITRE CWE Top 25 (2025) | Find and prioritize code weaknesses |
| 3 | `ssdf-audit` | NIST SSDF 1.1 (SP 800-218) | Secure development lifecycle |
| 4 | `ai-coding-audit` | OWASP Secure Coding with AI | AI coding agent guardrails |
| 5 | `wstg-audit` | OWASP WSTG 4.2 | Web app security testing |
| 6 | `slsa-audit` | SLSA 1.2 | Source and build integrity |
| 7 | `cis-hardening-audit` | CIS Benchmarks | Infrastructure hardening |
| 8 | `stride-threat-model` | STRIDE | Threat modeling |

## Usage

Run `/secure-stack`. It shows the menu and asks which audits to run: a single number, a list such as `1 3 6`, or `all`. It runs the audits you choose, then prints a combined summary.

```
/secure-stack            # asks which audits to run
/secure-stack 2 4        # CWE Top 25 + AI coding audit
/secure-stack all
```

You can also call any audit on its own, for example `/asvs-audit L2` or `/stride-threat-model`.

## Install

```bash
git clone <this repo> && cp -R SKILLs/.claude/skills/* ~/.claude/skills/
```

To install for one project only, copy the folders into that project's `.claude/skills/` instead.

## Sources

- OWASP ASVS 5.0.0: https://github.com/OWASP/ASVS/tree/v5.0.0
- CWE Top 25 (2025): https://cwe.mitre.org/top25/archive/2025/2025_top25_list.html
- NIST SP 800-218 SSDF 1.1: https://csrc.nist.gov/pubs/sp/800/218/final
- OWASP Secure Coding with AI Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Secure_Coding_with_AI_Cheat_Sheet.html
- OWASP WSTG 4.2: https://github.com/OWASP/wstg/tree/v4.2
- SLSA 1.2: https://slsa.dev/spec/v1.2/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks
- OWASP Threat Modeling Cheat Sheet (STRIDE, 4 questions): https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html

The reference files taken from OWASP material (ASVS requirements, WSTG test list, Secure Coding with AI cheat sheet) are licensed CC BY-SA 4.0.
