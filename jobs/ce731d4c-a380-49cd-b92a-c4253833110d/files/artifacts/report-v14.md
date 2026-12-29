Found `hidelist.json` with checked block 26,727,840 and no entries.

[PublicNode](https://ethereum-rpc.publicnode.com) returned zero logs for the [Sidenotes contract](https://sourcify.dev/server/v2/contract/1/0x6225e2eacdf209fa4c28c14e645135176b805898?fields=abi) on Ethereum mainnet. The `eth_getLogs` query covered blocks 26,727,841 through [26,734,941](https://etherscan.io/block/26734941) inclusive, with no topic filter. There were no new kind-0 notes or replies to review and no additions to the list.

PublicNode and [dRPC](https://eth.drpc.org) agreed on the cutoff block hash and both returned 26,695,874 for `lastGlobal()` at that block. The cutoff was the observed chain head (2026-12-29 09:00:59 UTC). A later chain reorganization could change the result.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26734941}],"entries":[]}
```
