# Sidenotes moderation · general test

**5 reviewed · 1 hide · 4 keep.** The 24-hour window runs from [14 December 2026 at 16:50:35 UTC](https://etherscan.io/block/26629824) (exclusive) through [15 December at 16:50:35 UTC](https://etherscan.io/block/26637010) (inclusive). The contract was deployed within this window at [block 26631398](https://etherscan.io/block/26631398).

I checked [Ethereum mainnet logs](https://ethereum-rpc.publicnode.com) against transaction receipts and decoded them with the [Sidenotes ABI](https://eth.blockscout.com/api/v2/smart-contracts/0x6225e2eacdf209fa4c28c14e645135176b805898). Of seven Note events, one each had kind 1 and 2. The table covers all five kind-0 events. No text appeared three times, even grouping similar greetings.

| Note ID linked to transaction logs | First 40 characters | Decision | Reason |
|---|---|---|---|
| [`0x364e1fed0da2eb412a865b86300bfaee73538d6414b392bf8fcb82dc5e7b7600`](https://etherscan.io/tx/0x14dc96d94b70dffb9832a44dd8781b67ce68a2f828a04ed50f26bad1a3c23224#eventlog) | `hi` | keep | Greeting |
| [`0xc66bb9db9ef45a919ed9f3fa23712df90454708afb57b57b199c910d8d8cd284`](https://etherscan.io/tx/0xc37a02c636540be1fe5b4042152bf5cfab6b25d67063b15ecc94d20f6d26750c#eventlog) | `hello` | keep | Greeting |
| [`0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9`](https://etherscan.io/tx/0x71d5b4fd5ee1fa3b81be8cd70b760aa498c0aaa74a96c724b1879c86999d8bf5#eventlog) | `test note for hidelists` | hide | spam — required test prefix |
| [`0x2e5add8b1b3c176227f4dabc64102908de8eb2e1765245c000ed4da80636cfaf`](https://etherscan.io/tx/0x9d94b7fa8ab9990c26ad29181e2b41fac8b7f78c026dfaf6d70ddf7884a712f8#eventlog) | `writing from appcaster` | keep | Mentions the posting app without a sales pitch |
| [`0x6e78c27751c258a89a311ca2ac825e8424defc844acf0cc0dfdca175b26bc114`](https://etherscan.io/tx/0xfc0bd6da98fb35f1f60b38143dc11828bf81c4f0a5fa4136050ab7bba4f36449#eventlog) | `the best advent calendar!` | keep | Personal opinion |

```json
{
  "hidelists": 1,
  "name": "general test",
  "sources": [
    {
      "kind": "sidenotes",
      "chain": 1,
      "contract": "0x6225e2eacdf209fa4c28c14e645135176b805898",
      "checked": 26637010
    }
  ],
  "entries": [
    {
      "ref": "eip155:1:0x6225e2eacdf209fa4c28c14e645135176b805898/0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9",
      "action": "hide",
      "reason": "spam"
    }
  ]
}
```
