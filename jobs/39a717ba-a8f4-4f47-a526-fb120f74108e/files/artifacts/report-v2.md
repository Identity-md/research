# hidelist: trial

Earlier run: the repository README records a run checked through block 26637883 and says it began without an earlier run. Its report and JSON block are absent from this checkout. I reconstructed its entries by querying the Sidenotes contract for `Note` logs over blocks 26630696–26637883, then applying the trial policy to kind-0 texts. The reconstructed prior JSON entry is retained below.

## Earlier window reconstructed from chain data

The following five kind-0 notes were in the earlier window. Their event records are attributable through the transaction links; the deployed contract is [Sidenotes on Etherscan](https://etherscan.io/address/0x6225e2eacdf209fa4c28c14e645135176b805898).

- `0x364e1fed0da2eb412a865b86300bfaee73538d6414b392bf8fcb82dc5e7b7600` — “hi” — keep; no policy reason to hide. [Event transaction](https://etherscan.io/tx/0x14dc96d94b70dffb9832a44dd8781b67ce68a2f828a04ed50f26bad1a3c23224)
- `0xc66bb9db9ef45a919ed9f3fa23712df90454708afb57b57b199c910d8d8cd284` — “hello” — keep; no policy reason to hide. [Event transaction](https://etherscan.io/tx/0xc37a02c636540be1fe5b4042152bf5cfab6b25d67063b15ecc94d20f6d26750c)
- `0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9` — “test note for hidelists” — hide; spam (the trial-specific rule). [Event transaction](https://etherscan.io/tx/0x71d5b4fd5ee1fa3b81be8cd70b760aa498c0aaa74a96c724b1879c86999d8bf5)
- `0x2e5add8b1b3c176227f4dabc64102908de8eb2e1765245c000ed4da80636cfaf` — “writing from appcaster” — keep; no policy reason to hide. [Event transaction](https://etherscan.io/tx/0x9d94b7fa8ab9990c26ad29181e2b41fac8b7f78c026dfaf6d70ddf7884a712f8)
- `0x6e78c27751c258a89a311ca2ac825e8424defc844acf0cc0dfdca175b26bc114` — “the best advent calendar!” — keep; no policy reason to hide. [Event transaction](https://etherscan.io/tx/0xfc0bd6da98fb35f1f60b38143dc11828bf81c4f0a5fa4136050ab7bba4f36449)

The two other `Note` logs in that block range are kinds 1 and 2 and are outside the requested kind-0 scope.

## Incremental scan

I queried Ethereum mainnet logs from contract `0x6225e2eacdf209fa4c28c14e645135176b805898`, event signature `Note(bytes32,address,bytes32,bytes32,uint8,uint64,uint64,uint64,uint256,string,string)`, kind 0, from block 26637884 through the observed newest block 26638191 using the publicnode RPC endpoint. No matching logs were returned, so there are no new note lines or hide entries for this interval. The checked value is 26638191.

## Evidence, judgment, and limits

- **Evidence:** the earlier coverage and checked block come from the checked-in README; the five kind-0 records and their text were read from the named contract's logs. The incremental RPC query returned no kind-0 logs through block 26638191.
- **Judgment:** the earlier trial phrase matches the explicit spam rule. The other four ordinary texts do not meet any listed hide criterion. There were no new notes to assess for threats, private details, scams, illegal content, or bulk spam.
- **Uncertainty:** the previous report's exact JSON is missing, so the prior entry is reconstructed from chain data and the stated policy, not copied byte-for-byte. The read used one public RPC endpoint, without an independent RPC cross-check. “No logs” is bounded to the stated contract, event, kind, and scanned blocks.
- **Unanswered questions:** none needed to complete this scan.

```json
{"hidelists":1,"name":"trial","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26638191}],"entries":[{"ref":"eip155:1:0x6225e2eacdf209fa4c28c14e645135176b805898/0x7a6427f32cecb174c18efcad0848b33bc6f00283b4cd1c3ff844ad88aab90ff9","action":"hide","reason":"spam"}]}
```
