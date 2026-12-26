# Leviathan X (`yeezy08`)

Independent security researcher and systems builder focused on Active Directory security posture, IoT firmware reverse engineering, vulnerability research, and defensive threat-intelligence tooling.

- Website: [leviathanx.org](https://leviathanx.org)
- ORCID: [0009-0008-6789-5538](https://orcid.org/0009-0008-6789-5538)
- Verified Org: [LeviathanX-Project-01](https://github.com/LeviathanX-Project-01)
- Contact / Security: `security@leviathanx.org` | `admin@leviathanx.org`
- X: [@LeviathanXCDN](https://x.com/LeviathanXCDN)

## Selected Public Work

| Project | Stack | What it does |
| --- | --- | --- |
| [Tier0 (`tier0-drift`)](https://github.com/LeviathanXCDN/Tier0) | Go (stdlib, `CGO_ENABLED=0`) | Offline Active Directory Tier-0 ACL, binary `nTSecurityDescriptor` DACL diffing, privilege-path graphing, and transient Windows Security event correlation. |
| [Exploits-Released-Under-Failed-MITRE](https://github.com/LeviathanXCDN/Exploits-Released-Under-Failed-MITRE) | Python / Markdown | Public, evidence-separated vulnerability research logs for disclosures that received incomplete, delayed, or rejected CVE/MITRE treatment (includes WordPress Core 7.1.5 / `GHSA-pmp8-6cv8-q323` source-diff analysis). |
| [leviathan-x-toolkit](https://github.com/LeviathanXCDN/leviathan-x-toolkit) | Go | Terminal TUI and CLI for exposure lookups, technology evidence, CISA KEV feeds, and authorized DNS/TLS diagnostics. |
| [LeviathanXMCP](https://github.com/LeviathanXCDN/LeviathanXMCP) | MCP / HTTP | Read-only Model Context Protocol server for defensive threat intelligence, CISA KEV/CVE lookups, and passive OSINT. |
| [LLM-bullshit](https://github.com/LeviathanXCDN/LLM-bullshit) | Python | Reproducible local benchmark harness measuring whether LLM security-review agents produce real, independently verified findings. |
| [homebrew-tap](https://github.com/LeviathanXCDN/homebrew-tap) | Ruby | Official Homebrew tap for Leviathan tooling. |

## Research Principles

- Evidence first: separate confirmed facts, source diffs, and lab reproduction from speculation.
- Authorized testing only: live checks require explicit scope; offline firmware and source analysis by default.
- Zero unnecessary bloat: static binaries, stdlib-first tooling, and local-first workflows.
