Found `hidelist.json` with checked block 26,684,901 and no entries.

[Ethereum PublicNode](https://ethereum-rpc.publicnode.com) returned zero logs for the Sidenotes contract across blocks 26,684,902–26,692,059 inclusive. Four consecutive `eth_getLogs` queries filtered only by contract address, so there were no kind-0 notes or replies to review. The [last block](https://etherscan.io/block/26692059) was the latest at query time and may be reorganized.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26692059}],"entries":[]}
```
