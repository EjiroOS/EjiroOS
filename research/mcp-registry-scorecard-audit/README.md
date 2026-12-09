# MCP Registry Supply Chain Audit with OpenSSF Scorecard

**Status:** Completed (snapshot taken 20 October 2026)

**Presented at:** MCP Dev Summit, Nairobi, 20 November 2026: *"The MCP Server Is Code You Don't Control: Bringing Software Supply Chain Security to Agent Tools"* ([slides](../../talks/MCP%20Dev%20Summit%20Nairobi%202026%20%E2%80%93%20redesigned%20v2.pdf))

## Why this matters

Every MCP server is a dependency. Once installed, it inherits the access your AI agent has: your email, files and keys. In September 2025, the postmark-mcp package published 15 clean versions, then one update added a hidden Bcc that copied every email to an attacker.

## Method

1. Copied the whole official MCP Registry (snapshot from 20 October 2026)
2. Followed each server's source link to its GitHub repository
3. Looked up public OpenSSF Scorecard results: only 318 of the distinct GitHub repositories (about 1%) had one
4. Because so few had a public score, picked repositories at random (seed 20261020) and scanned them with OpenSSF Scorecard v5.6.0 until 400 had been scanned (481 tried)

## Findings

### The registry (snapshot of 20 October 2026)

| What | Count |
|---|---|
| Servers listed | 47,008 |
| Link to a GitHub repo | 32,434 |
| Link somewhere else | 85 |
| No source-code link at all | 14,489 (30.8%) |
| Distinct GitHub repos | 26,272 |
| Repos that already had public Scorecard results | 318 (about 1%) |

**Servers with no source code.** Of the 14,489 servers with no source link, 13,462 are hosted only. That is 28.6% of the whole registry, and nobody outside can inspect them. Another 952 offer an installable package with no public code, mostly on npm (654) and PyPI (237).

### The 318 repos that already had scores

These averaged 6.9 out of 10, and 13% scored below 5. Even in this better-scored group, 82% failed code review.

### The random sample of 400 repos

- **17% were gone or empty** (81 of 481): the registry pointed to code that no longer exists.
- **Average score 3.9 out of 10** (median 3.9). **80% scored below 5** (±4 points).
- **80% have no releases** (318 of 400), so signing could only be checked for the other 82.

| Check | Failed | Margin of error |
|---|---|---|
| No code review | 92% | ±3 |
| Releases not signed (of 82 with releases) | 91% | ±6 |
| No code scanner (e.g. CodeQL, Semgrep) | 89% | ±3 |
| No dependency update tool (e.g. Dependabot, Renovate) | 82% | ±4 |
| No security policy (SECURITY.md) | 72% | ±4 |
| Token permissions too broad | 55% | ±6 |
| Dependencies not pinned | 53% | ±6 |
| Not maintained | 56% | ±5 |

Only 21% use either a dependency update tool or a code scanner.

**Known vulnerabilities.** 53% have at least one known vulnerability, and 39% have 10 or more. Among repos with any, the median is 31.

**A note on "not maintained."** More than half of the repos that fail this check (127, or 32% of the sample) are less than 90 days old, so Scorecard counts them as new rather than abandoned. Older repos with no recent activity make up 24%.

**One publisher doesn't skew the results.** One publisher owns about 7% of all repos in the registry, so it shows up a lot in the sample. Without its repos, the average is still 3.9.

## What this does and doesn't mean

- **No public score ≠ unsafe.** Most projects have simply never been scanned in public.
- **A low score ≠ malicious.** It shows missing safety habits, not bad intent.
- **It does mean** there is no public, standard assessment to look at, so users trust the code with no easy way to check it. This is fixable, and it's early.

## Recommendations

**If you build MCP servers:** sign your releases (Sigstore), publish an SBOM, run Scorecard on your own repo, turn on automated dependency updates, require code review and scanning, and make your server easy to check (link the source, publish releases, add a SECURITY.md).

**If you use MCP servers:** check there is source code before installing, check in layers (Scorecard for habits, OSV-Scanner for known vulnerabilities, Sigstore for signatures), grant the least access needed, pin versions, and re-check before updating.

## Data

Repository names are replaced with codes (repo-0001, repo-0002, ...) so no project is singled out. All scores are unchanged. The codes in the two files are separate.

- `4_scorecard_scores_anonymous.csv`: the 318 repositories that already had public Scorecard results
- `8_sample_scores_anonymous.csv`: the 400 randomly sampled repositories scanned with Scorecard v5.6.0

Each check is scored 0 to 10. A value of -1 means Scorecard could not evaluate that check; those are left out of the percentages above.
