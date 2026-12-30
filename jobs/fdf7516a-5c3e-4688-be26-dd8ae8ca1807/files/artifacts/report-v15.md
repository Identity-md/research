# General moderation list

Found `hidelist.json` with `checked` at block 26,734,941 and no prior entries.

I queried Ethereum mainnet with `eth_getLogs` for the [Sidenotes contract](https://etherscan.io/address/0x6225e2eacdf209fa4c28c14e645135176b805898#events) over blocks 26,734,942–[26,742,083](https://etherscan.io/block/26742083) inclusive, without a topic filter. The full query and a second pass in smaller ranges returned zero events. There were no kind-0 notes or replies to review and no new hides.

The latest block at the final scan was dated 2026-12-30 09:00:47 UTC. Its hash was `0xdb64c26b4924ae65175e27a64ef1bf231caa2b334de2f67c0d4289575fb47db0`. Later blocks are outside this review.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26742083}],"entries":[]}
```
