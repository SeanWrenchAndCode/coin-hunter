# Coin Hunter QA 0.1 — v2.0.2 baseline
Upload this package's contents at repository root, preserving directories including .github. No application files are included. GitHub Actions > Coin Hunter QA > Run workflow starts both local and hosted jobs. Push runs controlled tests; successful github-pages deployment events run hosted tests when delivered; daily schedule checks hosted. Manual run is fallback. Reports are downloadable from each run. No retries. A failed assertion is FAIL, unavailable infrastructure is BLOCKED after review; skipped/unexecuted is NOT TESTED. A passing test is eligible for Solid Pass only within its stated scope and after evidence review. Known defects are deliberately not marked expected-failure. Public repo: do not include credentials or personal inventory. Branch-root Pages may expose QA files; move publishing to an allowlisted artifact in a separate change. Dependency version pinned but lockfile not generated due to registry DNS; generate and commit lockfile after successful install, then switch to npm ci. No release gate is enforced yet. Expected version defaults to v2.0.2; update CH-001 and baseline counts as requirements change.

## Traceability / defect register
| Test | Requirement / defect | Baseline expectation |
|---|---|---|
| CH-001 | Version, 68 references, default interval | Pass |
| CH-002/003 | DEF-002 category and search counts | Pass |
| CH-004 | DEF-001/003 colors and ranges | Pass |
| CH-005/006 | Independent failures and stale quote colors | Pass |
| CH-007 | DEF-005 immediate manual refresh | Fail expected |
| CH-008 | DEF-006 immediate resume | Fail expected; synthetic event only |
| CH-009 | DEF-007 stable table | Fail expected |
| CH-010 | Initial uncaught errors | Pass |
| CH-011 | DEF-004 hosted bytes | Pass expected after deployment |
| CH-012 | Live response/UI agreement and freshness | Unknown; not independent price validation |

Outstanding: real device, independent price accuracy, actual background lifecycle, automatic polling, recovery, malformed data, offline/service worker, inventory, calculations, full color palette and responsive layout assertions. No claims of coverage for these. Browser projects are Chromium, Firefox, mobile WebKit emulation. Mocked tests do not verify real market pricing. Hosted file integrity test uses checkout commit; concurrent deployments can cause mismatches and require investigation. No automated test places orders or bids.
