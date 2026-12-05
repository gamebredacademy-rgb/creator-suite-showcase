# Creator Suite: proof points

As of Sunday 6 December 2026, Australia/Brisbane. Every number names where it came from. No figure here is estimated. Unsourced figures are omitted.

| # | Claim | Number or fact | Source | Status |
|---|---|---|---|---|
| 1 | An assistant made a real post end to end on the live server | 1 post, 1080x1350 PNG, delivery page opened with HTTP 200 and a Download control | Dated client test record, 7 November 2026, 6:00pm Australia/Brisbane | Verified from that record |
| 2 | The product is hosted for ULAi | An MCP endpoint on the ULAi domain required authentication (expected) | Dated operations check, 29 November 2026 | From a dated log, not re-checked on 6 December |
| 3 | The newer build in the private source | 35 MCP tools documented | Private product tool list on the main branch, counted 6 December 2026 | Verified in the source. This does not claim every tool is deployed today |
| 4 | Recent engineering activity | A merged change on 3 December 2026, 7:08am Australia/Brisbane added a scheduled publish queue, retry worker and dead-letter page | Commit on the private main branch, read 6 December 2026 | Verified |
| 5 | Agent-agnostic by design | OAuth 2.0 + PKCE, dynamic client registration, open MCP over HTTP; the client guide names DS Bot, Cursor, or other MCP clients | Private product README, architecture doc and client quickstart, read 6 December 2026 | Verified in docs. "Tested with every client" is not claimed |
| 6 | Security basics in the source | Per-project token scoping, CSRF-protected forms, sliding-window rate limiting, signed delivery links, no server-held voice key | Private product README and architecture doc | Verified in docs, not independently audited here |
| 7 | Independent check before release | A pre-deploy audit on 2 December 2026 found scheduling not yet built at that time | Pre-deploy audit, 2 December 2026 | Verified. The source has moved on since: a publish queue was added on 3 December |

Live client counts, revenue, a fresh end-to-end re-run, a test-suite count, and whether a scheduler is on for a client are omitted because they were not confirmed from a live source on this date.
