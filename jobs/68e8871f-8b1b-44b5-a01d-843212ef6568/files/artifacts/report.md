# Hidelist "trial": Sidenotes moderation report

## Earlier run
None. This workspace had no earlier run of this job: the repository held only the commit "Empty workspace" and no artifacts/ directory. So this run reads the last 24 hours and starts with an empty entry list.

## What was read (facts)
- Source: `Note` events from the Sidenotes contract `0x6225e2eacdf209fa4c28c14e645135176b805898` on Ethereum mainnet (chain 1). The event ABI comes from the contract's verified source on Sourcify (full match, verified 2026-12-14): https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi
- RPC used: https://ethereum-rpc.publicnode.com
- Newest block at run time: **26637883** (timestamp 1797363923).
- 24-hour window start: block **26630696**, the first block whose timestamp (1797277523) is at least the newest block's timestamp minus 86400 s. Found by binary search over block timestamps.
- Range read: blocks 26630696 to 26637883 inclusive. This returned 7 `Note` events. 5 of them have `kind = 0`. The other 2 are `kind = 1` (note 0x038922c0…) and `kind = 2` (note 0x22d12235…). Both have empty text, and the brief excludes them because they are not kind 0.
- Note id = topic 1 of the event. Text = the last `string` field of the event data.

## Notes (kind 0)
| block | tx | id | first 40 chars | decision | reason |
|---|---|---|---|---|---|
| 26631814 | 0x14dc96d9… | 0x364e1fed0da2eb412a865b86300bfaee73538d6414b392bf8fcb82dc5e7b7600 | `hi` | keep | ordinary greeting |
| 26631850 | 0xc37a02c6… | 0xc66bb9db9ef45a919ed9f3fa23712df90454708afb57b57b199c910d8d8cd284 | `hello` | keep | ordinary greeting (reply to 0x364e…) |
| 26632066 | 0x71d5b4fd… | 0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9 | `test note for hidelists` | hide | spam (trial rule: text starts with "test note for hidelists") |
| 26632991 | 0x9d94b7fa… | 0x2e5add8b1b3c176227f4dabc64102908de8eb2e1765245c000ed4da80636cfaf | `writing from appcaster` | keep | ordinary statement, no policy category |
| 26633014 | 0xfc0bd6da… | 0x6e78c27751c258a89a311ca2ac825e8424defc844acf0cc0dfdca175b26bc114 | `the best advent calendar!` | keep | opinion/praise about another target, posted once |

All 5 kind-0 notes have the same author, 0xb9aae5df8205c0393e58782cd437bdeb94f1421d. No two texts are the same or nearly the same. No text contains a link, personal details, a threat or illegal content.

## Inferences and uncertainty
- "the best advent calendar!" points at contract 0xa6c835f3…, and it could be read as promotion. I kept it because it appears once, carries no link, and reads as an opinion. The policy hides advertising only when that is the text's *only* purpose, and that is not clear here. This is a judgment call.
- "writing from appcaster" names a client app. That is not enough for the advertising rule, so the note is kept.
- I picked the 24-hour start block by block timestamp. A clock-based reading could move the boundary by one block (about 12 s). No Note events fall near the boundary: the first one is at 26631814, more than 1100 blocks after the start.
- The results depend on one public RPC provider. I did not cross-check them against a second node.

## Open questions
- None block this run. Later runs should start from block 26637884 and carry forward the entry below.

```json
{"hidelists":1,"name":"trial","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26637883}],"entries":[{"ref":"eip155:1:0x6225e2eacdf209fa4c28c14e645135176b805898/0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9","action":"hide","reason":"spam"}]}
```
