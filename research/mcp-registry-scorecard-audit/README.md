# MCP Registry Supply Chain Audit with OpenSSF Scorecard

**Status:** Completed (snapshot taken 20 October 2026)
**Presented at:** MCP Dev Summit, Nairobi, 20 November 2026: *"The MCP Server Is Code You Don't Control: Bringing Software Supply Chain Security to Agent Tools"*

## Why this matters

Every MCP server is a dependency. Once installed, it inherits the access your AI agent has: your email, files and keys. In September 2025, the postmark-mcp package published 15 clean versions, then one update added a hidden Bcc that copied every email to an attacker.

## Method

1. Copied the whole official MCP Registry (snapshot from 20 October 2026)
2. Followed each server's source link to its GitHub repository
3. Looked up public OpenSSF Scorecard results: only 318 of the distinct GitHub repositories (about 1%) had one
4. Because so few had a public score, scanned a random sample of 400 repositories with OpenSSF Scorecard v5.6.0

## Findings

### Code you can't find or track

- **30.8%** of servers link to no source code (14,489 of 47,008); about 952 of those can still be installed
- **17%** of the repositories I tried to scan were gone or empty (81 of 481)
- **80%** of scanned repositories publish no releases (318 of 400), so there is no fixed version to pin

### Health of the code you can see (400 scanned repositories)

| Check | Failing |
|---|---|
| No code review | 92% |
| Releases unsigned (of the 82 that publish releases) | 91% |
| No code scanner | 89% |
| No dependency update tool | 82% |
| No security policy | 72% |

- **Average score: 3.9 out of 10**, compared with 6.9 for the 1% with a public score
- **80%** scored below 5
- **53%** have a known vulnerability

## What this does and doesn't mean

- **No public score ≠ unsafe.** Most projects have simply never been scanned in public.
- **A low score ≠ malicious.** It shows missing safety habits, not bad intent.
- **It does mean** there is no public, standard assessment to look at, so users trust the code with no easy way to check it. This is fixable, and it's early.

## Recommendations

**If you build MCP servers:** sign your releases (Sigstore), publish an SBOM, run Scorecard on your own repo, turn on automated dependency updates, require code review and scanning, and make your server easy to check (link the source, publish releases, add a SECURITY.md).

**If you use MCP servers:** check there is source code before installing, check in layers (Scorecard for habits, OSV-Scanner for known vulnerabilities, Sigstore for signatures), grant the least access needed, pin versions, and re-check before updating.

## Data

The scanned-repository results will be added to this folder.
