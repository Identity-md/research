# D.S.I. | Reading onchain data without paid keys

Use a shared Multicall3 snapshot for current state. Scan logs on demand only when the cold request fits the reader’s latency budget. At the measured cadence a day on Base spans about 432,000 blocks. A nightly job can spread those reads over time and serve every visitor the same file. See §5 for the six chain-specific choices and §6 for measured alternatives.

## 1. How to reproduce a measurement

**4–5 December 2026, UTC.** Inventory probes were paced, with no saturation test. Success establishes that filter, block or trace method at that time. “50/50” means all distinct expected replies; “n/s” means unsent. An error can name a cap without establishing the exact boundary. **[weak]** denotes uncertain documentary support. Inferences are identified separately.

**Public probe appendix.** Each link downloads an immutable record; its URL ends in the file’s SHA-256. Search by public URL or row ID. The record supplies method, parameters, UTC, HTTP/RPC result, header and skip reason where captured. Large responses are represented by counts, samples or digests; original abbreviations and missing timestamps remain gaps. [Complete file catalogue](https://api.imd.fun/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/result)

| Routes | Record lookup |
|---|---|
| Ethereum, Base, 4663 | [S2], [S3], [S4], [S5], [S6], [S7], [S8]: `rows[].observations` or S7 `obs`; resolve shared answers and headers inside the same file. [PR]: `rows[id]`. [RH]: `freshObservationProtocol` and historical control. |
| Arbitrum, OP, Sepolia | [G1]: `endpoints[].observations`. [G2], [G5]: `endpoints[].probes`. [G3]: `observations[].row`. [G4]: `observations[].id`. [G6]: `endpointTable[].observations`. Each defines its own templates and column order. |
| APIs, source choices | [API] has `newProbes` and per-service records; §3 links original measurements. [SC] has six Multicall3 controls. [M1] and [M2] give the research summaries. |

For `eth_getLogs` pass one object with the address, topics and inclusive hex bounds below. Left-pad indexed addresses to 32 bytes and preserve nulls. State is `eth_call([{to,data},hex(H-1000000)])`. Trace methods are `debug_traceTransaction` with callTracer and `trace_transaction`. Identity/anchor controls use `eth_chainId([])` and `eth_getBlockByNumber([H,false])`. Ethereum H hash: `0xb27fbbc9310c5e1e602993bade67b3bd321f2129e4d539a5281c56390cae460f`.

Transport: JSON-RPC 2.0 via HTTPS POST or WS text. Batch IDs for 50 eth_chainId calls are 1–50 in the slices, PR, G1, G5 and G6, 1001–1050 in G2, 1000–1049 in G3 and RH, and 10001–10050 in G4. Use the individual record for tracer options and Origin. CORS testing uses OPTIONS requesting POST/content-type plus headers on the actual request.

| Chain | Pinned H | Log filter: address A, topics T | fromBlock 10k / 100k | State call (to, data) at H-1M | Trace tx |
|---|---|---|---|---|---|
| 1 | 26559810 `0x1954542` | WETH9 `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2` · [Transfer `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef`, from `0x000000000000000000000000000000000004444c5dc75cb358380d2e3de08a90`] | `0x1951e33` / `0x193bea3` | WETH9 `0x18160ddd` totalSupply() at `0x1860302` = 2439643050910595780182568 | `0xf291d8e31e05883b2db08fb2f386219bb05c2a2a11514a45c70c4f447cb67e8e` |
| 8453 | 66166241 `0x3f19de1` | Uniswap V3 WETH/USDC pool `0xd0b53D9277642d899DF5C87A3966A349A798F224` · [Swap `0xc42079f94a6350d7e6235f29174924f928cc2ac818eb64fed8004e115fbcca67`, null, `0x0000000000000000000000006ff5693b99212da76ad316178a184ab56d299b43`] | `0x3f176d2` / `0x3f01742` | pool `0x3850c7bd` slot0() at `0x3e25ba1` (tick -202129) | `0x9b1a3e95c0398aae6bff4d818921cfb081894d42712858308e2682c432533203` |
| 4663 | 130179098 `0x7c2601a` | WETH `0x0Bd7D308f8E1639FAb988df18A8011f41EAcAD73` · [Transfer, null, to `0x000000000000000000000000caf681a66d020601342297493863e78c959e5cb2`] | `0x7c2390b` / `0x7c0d97b` | 12-04: Multicall3 `0x42cbb15c` getBlockNumber() at `0x7b31dda` (weak control: returns an L1 number). 12-05: WETH `0x70a08231` balanceOf(`0x8366a39cc670b4001a1121b8f6a443a643e40951`) at `0x7b31dda` | `0x64e1504cc0ee226187a0ff4353dff1e1acbad9aa7c7bb8360e9630f631e72769` |
| 42161 | 530244961 `0x1f9ae561` | WETH `0x82aF49447D8a07e3bd95BD0d56f35241523fBab1` · [Transfer, null, to `0x278d858f05b94576c1e6f73285886876ff6ef8d2`] | `0x1f9abe52` / `0x1f995ec2` | WETH totalSupply() at `0x1f8ba321` = 121855807358388667589181 | `0x065d6fac1787bb8ce3370b83fe3f8b5c7da55bae6bc9501c0fd5636febd9c1f9` |
| 10 | 160412413 `0x98fb2fd` | USDC `0x0b2C639c533813f4Aa9D7837CAf62653d097Ff85` · [Transfer, null, to `0x0d0707963952f2fba59dd06f2b425ace40b492fe`] | `0x98f8bee` / `0x98e2c5e` | USDC totalSupply() at `0x98070bd` = 120437647164279 | `0xb2e2ace81cd08ee157efc5b81cabae47ba58dac2f2aafc9fff96399d024d1b55` |
| 11155111 | 12272204 `0xbb424c` | USDC `0x1c7d4b196cb0c7b01d743fbc6116a902379c7238` · [Transfer, from `0x3c3380cdfb94dfeeaa41cad9f58254ae380d752d`, to `0xdb68487065606129905ecb5783b464fa3f0271f9`] | `0xbb1b3d` / `0xb9bbad` | USDC totalSupply() at `0xac000c` = 10754368603154068758 | `0x58f2d53e5a2fd4af6fd4b8b8e8342f808fec16b2efc5d7a3873f011ac881813d` |

### Reading one endpoint from request to response

The following nine observations are from `https://op.api.pocket.network` on **5 Dec 2026 UTC**. The fixture was OP H `0x98fb2fd`, hash `0xa8167314cad0f70517992ab5295cbe2ea8093a52ab3d63a9726f8e5b60eaade5`. In the table, `tx` is the full OP transaction in the fixture above. The POST envelope is `{"jsonrpc":"2.0","id":ID,"method":METHOD,"params":PARAMS}`. Origin was `https://example.org`. For logs use the OP address and `topics:[Transfer,null,"0x0000000000000000000000000d0707963952f2fba59dd06f2b425ace40b492fe"]`. “Digest” reproduces the SHA-256 value retained by the collector. [G4]

| UTC | ID, method and parameters | HTTP and answer |
|---|---|---|
| 00:39:48.810 | 1 · eth_chainId [] | 200 · `0xa` |
| 00:39:52.058 | 2 · eth_getBlockByNumber [H,false] | 200 · hash above, 3,917 B |
| 00:39:55.210 | 3 · eth_getLogs, from 0x98f8bee through H | 200 · −32602 `invalid argument 0: block range exceeds maximum 2000` |
| 00:39:58.368 | 4 · eth_getLogs, from 0x98e2c5e through H | 200 · 28 unique in-range logs, known log present, none removed, 17,791 B. Digest `7153ccde67b9097cc5915a42e70a25ad94cd126783858f35938cfbefdf7a526a` |
| 00:40:04.259 | array, IDs 10001–10050 · eth_chainId [] | 200 · all 50 distinct IDs returned 0xa |
| 00:40:07.437 | 5 · eth_call [{"to":"0x0b2c639c533813f4aa9d7837caf62653d097ff85","data":"0x18160ddd"},"0x98070bd"] | 200 · uint256 120437647164279 |
| 00:40:10.698 | 6 · debug_traceTransaction [tx,{"tracer":"callTracer"}] | 200 · gasUsed 0x9d5b, 839 B. Digest `11b25d4f2dd50cb37eee9c6c4f939cae4adab1c40854b9a2e587a0957fa02d8c` |
| 00:40:13.868 | 7 · trace_transaction [tx] | 200 · 2 entries, 1,408 B. Digest `c35485d24d9b3623dc69aceb73cac195e7405d5f4266272b4f503d1d2ea83360` |
| 00:40:17.035 | OPTIONS, Origin above, request-method POST, request-headers content-type | 204 · access-control-allow-origin: https://example.org |

**Same-day repeat.** At 02:42:37.351 the identical block request returned the same hash. At 02:42:41.082 the state result was `0x00000000000000000000000000000000000000000000000000006d89932d4377`. At 02:42:44.711 the identical debug request returned `{"jsonrpc":"2.0","id":6,"error":{"code":-32601,"message":"the method debug_traceTransaction does not exist/is not available"}}`. At 02:42:48.342 the trace response was `{"jsonrpc":"2.0","id":7,"error":{"code":-32601,"message":"the method trace_transaction does not exist/is not available"}}`. All four were HTTP 200. **Inference:** test the two trace methods independently and keep a fallback. Routing or policy may vary between requests.

## 2. Public RPC endpoints

Each census links the full URL/transport inventory, operators and exclusions. Unspecified RPS, daily quota, batch size, log span/count and byte caps are unknown. State refers to §1 at H−1M; “value” means the fixture result. Trace order is callTracer / trace_transaction. CORS refers to the tested Origin.

| Shared provider policy | Published limits used below (separate from observed behavior) |
|---|---|
| dRPC | Free plan 25 req/s, batch 3, 10,000 log results, 2 s timeout. Documentation checked in the survey gave conflicting 50M CU/30 days and 210M/month. Archive/debug/trace/WS restricted. [Limits](https://drpc.org/docs/howitworks/ratelimiting) · [Plans](https://drpc.org/docs/pricing/plans) |
| Pocket | 2,000 req/min/IP and 10,000 req/s per endpoint. The header “remaining: 299” gave no interval. [Supported chains](https://docs.pocket.network/developers/supported-chains/) |
| Tenderly | Public gateway 20 TU/s/IP, 4 TU per eth_call, 3,000 log results, 1 GB/day response bytes. Trace/debug need a key. The observed Ethereum result count exceeded the published figure. [Gateway](https://docs.tenderly.co/node-rpc/overview) |
| PublicNode / Allnodes | Endpoints advertise archive data; anonymous routes can demand a personal token. Numeric quota unknown. [Terms](https://www.publicnode.com/terms) |
| Tatum | Anonymous 5 req/min/IP, batch 1, logs 100 blocks, restricted eth_call. Scope varied by chain; verify current plan. [Gateway limits](https://docs.tatum.io/docs/gateway-limits) |
| Other measured providers | Flashbots publishes 200 eth_call/receipt and 600 other reads per IP per 5 min, no batch. NodeFlare: 50 requests/10 s/IP and 20,000/day, batch 100. 1RPC documents a 2,097,152-byte response threshold; its 200/day claim is unconfirmed. [Flashbots](https://docs.flashbots.net/flashbots-protect/ratelimiting) · [NodeFlare](https://nodeflare.app/docs/rate-limits) · [1RPC](https://docs.1rpc.io/using-the-web3-api/errors) |

### Ethereum · 1

85 census rows, including templates and WS variants. Ethereum.org lists providers. Most listed routes had no published numeric plan. Rows dated 4 Dec except the Tenderly/PR series on 5 Dec. [Provider directory](https://ethereum.org/developers/docs/nodes-and-clients/nodes-as-a-service/) · [ETH]

| Endpoint (operator) | Logs 10k / 100k | Batch 50 | State at H−1M | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| ethereum-rpc.publicnode.com (Allnodes) | HTTP 403 archive token / n/s. WSS: client cutoff 2 MiB / −32701 span 50,000 | 50/50 | HTTPS 403; WSS 4444, earliest 26549925 | −32601 / HTTPS 403, WSS 2 entries | preflight 204 | [S2] E009–010, [ETH] |
| eth.drpc.org (dRPC) | Both HTTP 400 code 35, free range 100 blocks | n/s | supply returned | both returned on earlier control | preflight 204 | [S3] E029, [ETH] |
| eth.api.pocket.network (Pocket) | −32602 span 5,000 / −32602 span 50,000 | 50/50 | 0x2049d50965c543f540228 | gasUsed 0xc4c5 / 2 entries | echo, WSS 402 | [S6] E048 |
| mainnet.gateway.tenderly.co and gateway.tenderly.co/public/mainnet (Tenderly) | **13,484** (8,566,752 B) / −32602 above 20,000 results | n/s | supply returned | n/s | * | [PR] E031,033,060 |
| rpc.mevblocker.io (MEV Blocker) | −32005 above 10,000 results / −32602 span 10,000 | 50/50 | value | HTTP 406 both | * | [S5] E012 |
| ethereum-json-rpc.stakely.io (Stakely) | client cutoff / above 20,000 results | 50/50 | −32000 history unavailable | −32601 both | * | [S6] E047 |
| ethereum-mainnet.gateway.tatum.io (Tatum) | n/s | n/s | n/s | both returned | echo | [S6] E038 |
| rpc.flashbots.net (Flashbots) | HTTP 400, span 2,000 | denied | 403 | 403 both | * | [S8] E013 |
| 1.rpc.thirdweb.com (thirdweb) | −32005, span 1,000 | HTTP 413, limit 25 | value | −32601 | * | [S7] E070 |
| ethereum-public.nodies.app (Nodies) | −32001, span 50 | limit 10 | value | plan-gated | preflight failed | [S3] E020 |

Other measured restrictions include the latest 128 blocks on Thyme, 1,024 on BlockReq and 10,000 on Blockmachine. Sentio signaled a 1,000-block limit in HTTP 429. BlockVectra reported a busy pool on the second call despite 19 remaining. NodeFlare served batch and state; shared logs and traces require a key. See each route’s exact body or skip reason. [S4] · [S5] · [S7] · [S8] · [PR]

### Base · 8453

50 inventory rows. The official RPC is best effort; its sequencer endpoint is send-only. The 200 ms cadence implies about 432,000 blocks/day (inference). Historical state at one million blocks back was about 55.5 h old at this anchor. Reads dated 4 Dec except PR and SC on 5 Dec. [Chain docs](https://docs.base.org/get-started/connect-to-base) · [BASE]

| Endpoint (operator) | Logs 10k / 100k | Batch | State | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| mainnet.base.org (Base) | HTTP 429 −32011 “request limit reached” on 4th request / n/s. Limit header `5, 5;w=1` | n/s | n/s | namespaces removed | echo | [S4] B004, [SC] N02 |
| base-rpc.publicnode.com (Allnodes) | **22** at 23:07:42.219 / −32701 “exceed maximum block range: 50000” at 23:07:52.502 | 50/50 at 23:07:31.989 | slot0 tick −202129 at 23:08:02.686 | −32601 at 23:08:12.875 / HTTP 403 at 23:08:23.062; WSS trace returned | preflight 204 | [S2] B013–014 |
| base.api.pocket.network (Pocket) | 22 / −32602 span 10,001 | 50/50 | slot0 returned | CALL / −32601 | echo | [S6] B020 |
| base.gateway.tenderly.co and gateway.tenderly.co/public/base (Tenderly) | Both −32602 maximum 1,000 blocks without key | n/s | slot0 returned | n/s | * | [PR] B011,012,034 |
| base.drpc.org (dRPC) | logs gated | n/s | slot0 returned | n/s | OPTIONS 204 | [S3] B023 |
| base-mainnet.gateway.tatum.io (Tatum) | n/s | n/s | n/s | both returned | echo | [S6] B016 |

Daybreak capped spans at 2,000, batch at 20, and pruned the state. Nodies returned state but failed preflight. 1RPC limited spans to 50; OnFinality throttled after identity. A much older PublicNode state control returned HTTP 403. [S3] · [S5] · [PR] · [BASE]

### Robinhood Chain · 4663 (0x1237)

37 census entries. The upstream chain record listed 11 RPCs, the served ChainList page 15, with four in common. The independent rpcs.json reconciliation remains open. Testnet is 46630. Official RPC: rate limited, quota unspecified, best effort. Some logs carried timestamp 0. Use header timestamps. Measurements on 4 Dec (S) and 5 Dec (RH). [Connection guide](https://docs.robinhood.com/chain/connecting/) · [RH] · [RH fixture]

| Endpoint (operator) | Logs 10k / 100k | Batch | State | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| rpc.mainnet.chain.robinhood.com (Robinhood) | 45 at 23:08:39.049 / 874 at 23:08:55.467. Unfiltered: −32000 above 10,000 results | 50/50 at 23:09:05.667 | −32000 at 23:09:15.868 | −32601 at 23:09:36.920 and 23:09:58.186 | * | [S5] rh-e01-01; [RH] |
| robinhood.api.pocket.network (Pocket) | 45 / −32602 span 50,000 | 50/50 | historical WETH balance 0x45fb8300c546a505a1, hash checked | CALL / −32601 | echo | [RH] rh-e03-28 |
| rpc-robinhood.globalstake.io (GlobalStake) | 45 / 874 | 50/50 | unavailable | −32601 both | * | [RH] rh-e03-34 |
| robinhood.rpc.pinax.network (Pinax) | 45 / 874 | 50/50 | getBlockNumber returned an L1-sized height | CALL / −32601 | * | [S5] rh-e01-20 |
| robinhood.drpc.org (dRPC) | HTTP 400 code 35, span 100 | n/s | L1-sized height | CALL / HTTP 400 −32601 | OPTIONS 204 | [S3] rh-e01-04 |
| robinhood-rpc.publicnode.com (Allnodes) | 403 archive token / n/s | 50/50 | 403 | −32601 / 403 | * | [S2] |

The 4 Dec Multicall3 getBlockNumber state control is weak evidence for historical L2 storage. Pocket’s 5 Dec balance control used block 129179098, hash `0x846a1f76ad0bffcb473c40558c2d514af62e58413e68c13dafde77974bee1c61`. Some RH rows retained route-wide time ranges only. A second pass below used [RH]’s request bodies, batch IDs 1000–1049, and the same Origin on 5 Dec. Additional request ID 9 was eth_getBlockByNumber at H−1M with false. ID 5 was eth_call of the §1 WETH balance. Times are UTC, all on chain 4663. H hash on both was `0x750f4d9e18d29642f9cd10e76911e6fb5a2af3409d1d181dbb6ac91ab108c1c3`.

| Method | Pocket time and answer | GlobalStake time and answer |
|---|---|---|
| Chain, H, H−1M | 02:51:44.493 0x1237, 02:51:49.125 H, 02:51:53.755 H−1M | 02:52:27.557 0x1237, 02:52:31.781 H, 02:52:36.029 H−1M |
| Logs 10k | 02:51:58.387 45 | 02:52:40.269 45 |
| Logs 100k | 02:52:03.180 −32602 `eth_getLogs block range too large (max 10001 blocks)` | 02:52:44.562 874 |
| Batch | 02:52:07.811 50 × 0x1237 | 02:52:50.436 50 × 0x1237 |
| State | 02:52:12.625 uint256 0x45fb8300c546a505a1 | 02:52:54.663 −32000 `historical state d84416d168234400ec897d44bfceb1b30edb1800c7802dccf373b0acb3d9b5f3 is not available` |
| Receipt | 02:52:17.303 status 1, block 0x7c25ef0 | 02:52:58.907 same |
| Debug | 02:52:22.176 CALL, gasUsed 0x2b0c0, 8,165 B | 02:53:03.146 −32601 `the method debug_traceTransaction does not exist/is not available` |
| Trace | 02:52:27.009 −32601 `the method trace_transaction does not exist/is not available` | 02:53:07.385 identical error |

All HTTP 200. SHA-256 of raw 10k log replies: Pocket `7bff30e256b97657c1081c0982ee15c421d9264c656c6a0b80a9412f87d93d37`, GlobalStake `680fe47d503fe6b433721c9a5809d40fa0baf15900aee8f0d889423e100820fe`; GlobalStake 100k `9e88cbd23206f4c00f0df08b0b10b82d045a8746d77635c6477f7450ee258bcb`.

### Arbitrum One · 42161

43 inventory rows. Offchain Labs specifies no rate or uptime guarantee for its public reader. Pre-Nitro state/traces require a Classic source; docs differ by one at the 22,207,817/818 boundary. Measurements 5 Dec. [Chain docs](https://docs.arbitrum.io/chain-info) · [ARB]

| Endpoint (operator) | Logs 10k / 100k | Batch | State | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| arb1.arbitrum.io/rpc (Offchain Labs) | 2,493 at 00:31:20.986 / −32000 above 10,000 **results** at 00:31:24.815 | 50/50 at 00:31:28.267 | −32000 unavailable at 00:31:31.499 | −32601 at 00:31:34.734 and 00:31:37.965 | * | [G3] arb-75dae0a9fdf900f3 |
| arb-one.api.pocket.network (Pocket) | 2,493 / −32602 max 10,001 **blocks** | 50/50 | 121855807358388667589181 | gasUsed 0x20816 / −32601 “Method not supported” | echo | [G4] arb-2ca2b38cdce74197 |
| arbitrum.gateway.tenderly.co (Tenderly) | 1 MiB client cutoff / −32602 above 20,000 results | n/s | supply returned on 4 Dec | n/s | * | [G1] |
| arbitrum-one-rpc.publicnode.com (Allnodes) | HTTPS archive token. WSS 2,493 / span 10,000 | 50/50 | HTTP 403; WSS unavailable | HTTPS −32601 / 403; WSS debug cutoff / −32601 | * | [G2] |
| arbitrum.drpc.org (dRPC) | HTTP 400 code 35, span 100 | n/s | code 27 unknown state | −32000 / −32601 | * | [G5] |
| arb-one-mainnet.gateway.tatum.io (Tatum) | n/s | n/s | n/s | CALL / −32601 | echo | [G5] |

### Optimism · 10

44 inventory rows. OP’s official HTTP reader is rate limited. Pre-Bedrock history before block 105,235,063 is separate. Measurements 5 Dec. [Networks](https://docs.optimism.io/superchain/networks) · [Bedrock boundary](https://docs.optimism.io/op-mainnet/pre-bedrock-history/regenesis-history) · [OP]

| Endpoint (operator) | Logs 10k / 100k | Batch | State | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| mainnet.optimism.io (OP Labs) | 3 / HTTP 413 −32614, span 10,000 | HTTP 413, max 10 | supply returned | HTTP 403 both | * | [G3] |
| op.api.pocket.network (Pocket) | −32602 span 2,000 / 28 | 50/50 | 120437647164279 | both served at 00:40, both denied at 02:42 | echo | §1, [G4] op-025 |
| optimism.gateway.tenderly.co (Tenderly) | 3 / 28 | n/s | supply returned | n/s | * | [G1] |
| optimism-rpc.publicnode.com (Allnodes) | HTTPS 403. WSS 3 / span 50,000 | 50/50 | HTTPS 403; WSS value | WSS trace 2 entries | * | [G2] |
| optimism.drpc.org (dRPC) | HTTP 400 code 35, span 100 | n/s | supply returned | both returned | * | [G5] |
| optimism-mainnet.gateway.tatum.io (Tatum) | n/s | n/s | n/s | both returned | echo | [G5] |

### Sepolia · 11155111

35 inventory rows. Several directory entries returned HTML or failed TLS, including a 404 from rpc.sepolia.org. Measurements 5 Dec unless dated otherwise. [SEP] · [G1] · [G4]

| Endpoint (operator) | Logs 10k / 100k | Batch | State | Debug / trace | CORS | Probe record |
|---|---|---|---|---|---|---|
| rpc.sepolia.ethpandaops.io (ethPandaOps) | 3 / −32012, maxAllowedRange 30,000 | 50/50 | supply returned | CALL gasUsed 0xd263 / 2 entries | * | [G3]; 4 Dec throttle [SEP] |
| eth-sepolia-testnet.api.pocket.network (Pocket) | HTTP 400 span 5,000 / −32602 max 10,001 blocks | 50/50 | 10754368603154068758 | gasUsed 0xd263 / 2 entries | echo | [G4] SEP-28 |
| sepolia.gateway.tenderly.co and gateway.tenderly.co/public/sepolia (Tenderly) | 3 / 5 | n/s | supply returned | n/s | * | [G1] |
| ethereum-sepolia-rpc.publicnode.com (Allnodes) | 4444 pruned / −32701 span 50,000 | 50/50 | 4444, earliest 12262679 | −32601 / 2 entries (4 Dec) | * | [G2], [SEP] |
| ethereum-sepolia.gateway.tatum.io (Tatum) | n/s | n/s | n/s | both returned | echo | [G5] |

Across Arbitrum, OP and Sepolia, the G-series appendices also inventory narrower routes (e.g. 1RPC, Nodies), account-gated routes (SwiftNodes), throttles (thirdweb, OnFinality) and unsupported methods. Each includes the failure or reason for withholding a call. [G1] · [G2] · [G3] · [G4] · [G5] · [G6]

## 3. Explorer and dashboard APIs

Checked 4–5 Dec UTC. Each service link includes dated request URLs, body/headers and responses. Batch/state/trace RPC tests are inapplicable to REST. Unspecified rate, range, size and retention limits remain unknown. [API]

| Endpoint and purpose | Coverage and published limits | Measurement and browser behavior |
|---|---|---|
| Etherscan V2 `api.etherscan.io/v2/api?chainid=N`, indexed logs/source | Free key: 3/s, 100k/day, 1,000 records/request from July 1. Free data on Ethereum/Sepolia and Arbitrum’s shared pool. Base/OP/4663 data paid; source and ABI have a free-key exception. [Limits](https://docs.etherscan.io/rate-limits) · [Changelog](https://docs.etherscan.io/changelog) | Missing key returned HTTP 200/status 0 “Missing/Invalid API Key”; ACAO *. Authenticated paging unmeasured. [Etherscan probes] |
| Blockscout `{instance}/api`, `/api/v2`; hosted `api.blockscout.com` | Instance default 300/min/IP. Legacy logs 1,000/query, v2 default max 100/page configurable. Hosted free key 5/s, 100k credits/day, 30 credits/log query, Base paid. [Hosted rates](https://docs.blockscout.com/rate-limits) · [Legacy method](https://docs.blockscout.com/devs/apis/rpc/logs) | Anonymous ETH, OP, Sepolia GETs had *. Base/Arbitrum/4663 instances challenged scripts. Hosted keyless 402. Measured lag 29/17/88 s on ETH/OP/Sepolia. Ethereum legacy GET, USDC from 26559798 to 26559897: HTTP 200, 1,000 logs, 582,609 B. See §7. [blockscout probes] |
| Routescan `api.routescan.io/v2/network/{mainnet,testnet}/evm/{id}`; `rpc.routescan.io/evm/{id}` | Indexed keyless 2/s and 10k/day, free key 5/s and 100k/day. Indexed pages up to 100. RPC: 1 RU/s, 86,400 RU/day. Keyless head only; free key eth_* only. [Rates](https://docs.routescan.io/plans-and-limits/rate-limits) | Indexed blocks worked on ETH/Sepolia, ages 11.7/13.4 s, ACAO *. Other four: NO_BLOCKCHAINS_FOR_PARAMS; working RPC head alone cannot supply history. RPC preflight 400. [routescan probes] |
| Sourcify `sourcify.dev/server/v2/contract/{chainId}/{address}` | All six listed. Rate limited per client, no numeric quota found; list pages up to 200. | ETH/Sepolia exact_match, Base/4663 match, Arbitrum/OP proxy matches. Resolve implementation separately. ACAO *. [Sourcify probes] · [API] |
| DefiLlama `coins.llama.fi/prices/current/{coins}` | No numeric free ceiling found. Mapped USDC on ETH/Base/Arbitrum/OP. 4663 has TVL data, price mapping uncertain. [Free API](https://api-docs.defillama.com/llms-free.txt) | Sampled USDC near 0.9998; GET *, preflight 204. Sepolia price unavailable. [defillama probes] |
| GeckoTerminal `api.geckoterminal.com/api/v2` | Keyless 10 calls/min reported **[weak]**. Separate CoinGecko Demo plan: 100/min and up to 30 token addresses on its simple-price route. [API](https://www.geckoterminal.com/dex-api) · [Demo limits](https://docs.coingecko.com/docs/errors-and-rate-limits) | ETH/Base/OP/4663 responded; Arbitrum fetch failed, Sepolia 404. 4663 WETH 1494.96 vs ETH 1407.86; sampled pool had zero trades in 5 min. GET *, seventh call 429 without ACAO. [geckoterminal probes] |
| DexScreener `api.dexscreener.com/token-pairs/v1/{slug}/{token}` | 300/min pair/token and 60/min profiles; bulk token route up to 30 addresses. [Reference](https://docs.dexscreener.com/api/reference) | Five mainnets quoted on 4 Dec, including `robinhood`; Sepolia empty. On 5 Dec all six returned 403 Cloudflare 1010. ACAO * on successful reads. [DexScreener probes] · [API] |
| Safe `api.safe.global/tx-service/{slug}/api/v1/about/indexing/` | Anonymous up to 2/s; Builder 5/s, 50k calls/30 days. Free terms restrict use to evaluation/testing. Queue pages max 100; transaction export has different pagination. [Plans](https://safe.global/api) · [Terms](https://safe.global/api-terms) | eth/base/arb1/oeth/robinhood/sep all synced, 0–54 blocks lag. Anonymous GET *, tested preflight omitted Authorization. Keep authenticated jobs server-side. [safe probes] |

## 4. Known incidents, 2025–26

| Component | Dated evidence (UTC) |
|---|---|
| Ethereum Sepolia | 2025-03-05 Pectra stalled transaction inclusion. [Postmortem](https://blog.ethereum.org/2025/03/05/sepolia-pectra-incident) |
| Base | 2025-04-30 public RPC hangs; 08-05 chain halt; 10-20 latency and 10-29 incorrect pending-state data. 2026-03-24 to 04-01 stale Flashblocks; 06-25 chain stall; 10-08 scheduled public RPC restrictions. [RPC incident](https://status.base.org/incidents/p511258l6rzr) · [Flashblocks](https://status.base.org/incidents/dg4m8nxd622r) · [Service change](https://status.base.org/incidents/jrs0dpj60tqz) · [BASE] |
| Arbitrum One | 2026-01-07 batch posting interrupted; 11-18 sequencer and feed degraded. [January](https://status.arbitrum.io/cmk3hc4qf03be1et0bxvpym69) · [November](https://status.arbitrum.io/cmwmb4jwp01yx13ntullyvg70) |
| OP | Public endpoint outage 2025-08-19. Chain/API stall 2026-03-04; stale RPC heads 07-07; major ingress outage 11-13. [Stale heads](https://status.optimism.io/incident/cmrazrvph0am30rns9tzwb2oa) · [OP] |
| Shared services | dRPC WS outage 2025-11-26, dRPC Robinhood degradation 2026-09-04. Safe service errors on four networks 2026-08-20 and Ethereum 08-23. GeckoTerminal intermittent errors 2026-10-21 and 11-09. Routescan reported unscoped incidents. A chain-wide Robinhood outage history remains unknown. [dRPC](https://status.drpc.org) · [safe probes] · [geckoterminal probes] · [routescan probes] |

## 5. Lowest-cost sources by workload

**Inference.** These are $0 starting combinations. A full-history guarantee requires a contiguous scan from deployment, known early receipts, upgrade-boundary checks and a finalized tip. On 5 Dec each primary state route below returned the expected chain ID, a matching 3,808-byte Multicall3 runtime at `0xcA11bde05977b3631167028862bE2a173976CA11` and a successful aggregate3. For Base the control used the official RPC. 4663 was absent from the maintainer’s deployment list. On Arbitrum and 4663 use L2 headers for heights; Multicall3.getBlockNumber returned L1-sized values. A shared minute snapshot costs 1,440 calls/day/chain before retries. [SC]

| Chain | State, primary → fallback | Events in 24 h, primary → fallback | One contract from creation | Price → fallback | Verified source → fallback |
|---|---|---|---|---|---|
| Ethereum | PublicNode → Pocket | ≈7,200 blocks. Tenderly → MEV Blocker or Pocket, split on volume | Etherscan free key → dRPC in ≤100-block ranges or Blockscout with §7 receipts | DefiLlama → GeckoTerminal | Sourcify → Etherscan / Blockscout |
| Base | mainnet.base.org → PublicNode / Pocket | ≈432k blocks. PublicNode, ≥9 chunks at 50k → Pocket, ≥44 at 10,001 | Try chunked RPC from deployment. Old PublicNode history refused; authenticated HyperSync candidate if gaps | DefiLlama → GeckoTerminal | Sourcify → Etherscan source with free key |
| Arbitrum | arb1 → Pocket | ≈345,600 blocks. arb1 below 10k **results** → Pocket ≤10,001 blocks | Etherscan shared free pool → Pocket after historical control. Check Classic coverage separately | DefiLlama → DexScreener if accessible | Sourcify implementation → Etherscan |
| OP | mainnet.optimism.io → Pocket | ≈43,200 blocks. Official RPC in ≥5 chunks → Tenderly | explorer.optimism.io legacy getLogs capped at 1,000/query. Bisect, then drain a dense single block via official RPC receipts (§7). Pre-Bedrock separate | DefiLlama → GeckoTerminal | Sourcify implementation → OP Blockscout / Etherscan |
| 4663 | Official → GlobalStake; Pocket for observed historical state | ≈864k blocks. Official or GlobalStake in ≥9 chunks at 100k for selective filter; busy filters hit 10k results | Hosted Blockscout with free account → official RPC with creation-floor checks. HyperSync token candidate | GeckoTerminal `robinhood` → DexScreener if fresh/liquid | Sourcify → hosted Blockscout / Etherscan source |
| Sepolia | ethPandaOps → Pocket | ≈7,200 blocks. ethPandaOps → Tenderly | Etherscan free key → Blockscout with receipt fallback or ethPandaOps chunks | No trade-backed price evidenced | Sourcify → Blockscout / Etherscan |

Binary-search timestamps at a pinned head for actual 24-hour bounds. Chunk estimates assume the observed cadence and enough result/byte headroom. Fallback independence is inferred from operator names.

## 6. Indexers and a daily extractor

The standard fixture is Ethereum WETH9 `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2`, active since 2017. Filtering `Transfer(address indexed src,address indexed dst,uint256 wad)` at **20,000,000–20,000,019 inclusive** yields 836 transfers. Boundary hashes: `0xd24fd73f794058a3807db926d8898c6481e902b7edb91ce0d479d6760f276183` and `0xd67bab7003c590a8645cec899bf9b9a1cd7f7ec51d47affe2bc8cd6280c1c23b`. Ponder used a later window. Compare cold sync, warm mapping and hosted query latency separately.

| Candidate/licence | Chains and access | Storage, reorgs, delivery and upkeep |
|---|---|---|
| Ponder 0.18.9, MIT | EVM RPC. Ethereum tested, OP documented; Base, Arb, Sepolia and **4663** via custom RPC inferred. Needs historical logs and matching blocks. | Node + PGlite in development, Postgres for production. Hot reorg rollback within configured window. SQL → JSON tested; GraphQL/SQL HTTP available. Earlier run used 30.8 MB disk and ~1.1 GB process RSS. Monitor migrations, lag and cache. [Ponder] |
| Envio HyperIndex 3.17.1, Envio EULA; HyperSync hosted, client MPL-2.0 | HyperSync lists all six, including `4663.hypersync.xyz`. Free token needed for data; fair-use quota unspecified. RPC mode needs historical logs/blocks. | PostgreSQL plus indexer, optional Hasura GraphQL or SQL export. Enable rollback and set confirmation depth; documented default zero on Arbitrum/OP. Limit parallel RPC work. [Networks](https://docs.envio.dev/docs/HyperSync/hypersync-supported-networks) · [Reorgs](https://docs.envio.dev/docs/HyperIndex/reorgs-support) · [Envio] |
| SQD SDK 0.9.0, GPL-3.0-or-later; Portal server AGPLv3 | ETH/Base/Arb/OP presets. Sepolia/**4663** via generic RPC inferred. Public Portal request for 4663 returned `404 unknown_dataset`; its chain page describes private access. | Node + TypeORM/Postgres. Hot-block rollback supported; example finalized only. JSON by atomic rename, optional GraphQL. Earlier peak 221 MB RSS excludes DB. Portal pilot saw HTTP 529. [4663](https://docs.sqd.dev/en/data/evm/robinhood-mainnet) · [SQD] |
| rindexer 1.1.0, MIT | EVM RPC, all six configurable; **4663** inferred. Optional HyperSync token. | One binary, CSV/cursor or Postgres. DB sinks detect reorgs; rebuild affected CSV shards yourself. Generate static JSON. Earlier peak 57 MB. CSV omitted tx/log indices. [rindexer] |
| Goldsky, hosted commercial | All six listed including **4663** (`robinhood-mainnet`). Managed ingestion needs an account, no customer RPC. | Managed DB and advertised automatic reorg repair; export fixed-block GraphQL pages by ID. From 4 Dec Starter gives a one-time $100/team credit, 3 subgraphs and 1 pipeline; resources pause when exhausted. Query docs 50/10 s, marketing 20/10 s. [Billing](https://docs.goldsky.com/pricing/summary) · [Query limits](https://docs.goldsky.com/subgraphs/graphql-endpoints) · [Goldsky] |
| The Graph, graph-node/gnd v0.45.0, MIT OR Apache-2.0 | Subgraphs on ETH/Base/Arb/OP/Sepolia. Hosted **4663** row lists Substreams only; custom RPC self-hosting inferred. Studio for development, Network for metered queries. | Postgres, deployment content, WASM mappings. Rolls back canonical-chain changes. Serve GraphQL or export fixed-block JSON. Maintain node, DB, deployment and reorg threshold. Studio test endpoint 3k queries/day; Network 100k/month free then $2/100k. [Licence](https://github.com/graphprotocol/graph-node/blob/v0.45.0/Cargo.toml) · [Networks](https://thegraph.com/docs/en/supported-networks/) · [Pricing](https://thegraph.com/studio-pricing/) · [Studio](https://thegraph.com/docs/en/subgraphs/providers/graph-foundation/subgraph-studio/) · [Graph plans] |
| cryo 0.3.2, MIT OR Apache-2.0 | RPC with historical logs. All six configurable; **4663** inferred. | Scheduled extractor → Parquet/JSON/CSV. Checks chunk filenames on restart. Operator owns overlap, rewind and publication. Release dates to 2024; pin the wheel and validate its output schema. [cryo] |

**SQD plan status, 5 Dec 2026.** Billing had yet to launch. The public Portal retained its existing limits (numbers unverified); SQD promises 14 days’ notice. Announced Public/Testing figures are ~0.1/0.5 MB/s and ~50 MB/1 GB per month. Both tiers are for development/evaluation; commercial use requires a paid plan. Under the announced terms, exhausting monthly data slows backfill until reset. Real-time access continues. [SQD Portal pricing](https://docs.sqd.dev/en/portal/pricing)

**500,000-event projections (inferences).** At 41.8 events/block the standard fixture implies 11,962 blocks. For logs-only tools, effective span is the minimum imposed by blocks, match count and bytes. Round blocks/span up, then budget enrichment, startup, retries and reorg checks.

| Mode | Request budget |
|---|---|
| cryo | 120 successful logs requests at 100 blocks each if results fit. A sparse 10M-block contract needs 100,000. [cryo] |
| rindexer | 10 blocks/call: 1,197 pages + 12 retries + 6 setup = 1,215. With span 100 but client cap 1,000 results: ≈23 blocks/page, 521 pages + 6 retries + 6 setup = 533. [rindexer] |
| Ponder | At 877 events per 20 active blocks: 11,403 full blocks + 571 log pages + 10 setup/boundary = 11,984 methods. [Ponder] |
| Envio | Denser pilot model: 10,300–10,700 RPC calls. A 3-block ceiling needs more pages. At an assumed 10k returned events/page HyperSync would need ~50 successful pages plus continuations. [Envio] |
| SQD | Five-block RPC strides: 11,962 block methods + 2,393 log methods = 14,355 in 4,786 POSTs, ~10.4 GB at fixture density. Portal at an assumed 500 B/event is 250 MB; 10 MiB useful data/response implies ~24 stream responses. No current 50 MB cutoff was established. [SQD] |
| The Graph | At span 20, ~599 log calls plus up to 11,962 matching-block reads, receipts and chain tracking. Managed gateway queries are separate. [Graph] |
| Goldsky | Zero customer RPC calls for hosted sync. Export at 1,000 entities/page: 500 full pages plus an empty terminator if needed. Provider’s ingestion count unknown. [Goldsky] |

### Recreate the projects

With Node 22+ and curl, save this as `projects.cjs` and run `node projects.cjs report.md` in a fresh directory. It verifies each public download by SHA-256 and writes the manifests, ABIs, handlers and schemas to `runs/`. Use a fresh database per trial.

```js
const fs = require('node:fs'), path = require('node:path');
const { execFileSync } = require('node:child_process');
const { createHash } = require('node:crypto');
const { brotliDecompressSync } = require('node:zlib');
const md = fs.readFileSync(process.argv[2], 'utf8');
const refs = new Map(Array.from(md.matchAll(
  /^\[([^\]]+)\]: (https:\/\/api\.imd\.fun\/artifacts\/([0-9a-f]{64}))$/gm
), m => [m[1], m[2]]));
const sha = b => createHash('sha256').update(b).digest('hex');
function load(label) {
  const url = refs.get(label);
  if (!url) throw Error('Missing record ' + label);
  const bytes = execFileSync('curl', ['-fsSL', url]);
  if (!url.endsWith('/' + sha(bytes))) throw Error('Digest mismatch ' + label);
  return JSON.parse(bytes);
}
function write(project, files, names = Object.keys(files)) {
  for (const name of names) {
    if (path.isAbsolute(name) || name.split('/').includes('..')) throw Error(name);
    const val = files[name];
    let bytes;
    if (typeof val === 'string') bytes = Buffer.from(val);
    else {
      bytes = brotliDecompressSync(Buffer.from(val.data, 'base64'));
      if (sha(bytes) !== (val.sha256Uncompressed || val.sha256)) throw Error(name);
    }
    const dest = path.join('runs', project, name);
    fs.mkdirSync(path.dirname(dest), { recursive: true });
    fs.writeFileSync(dest, bytes, { flag: 'wx' });
  }
}
const p = load('Ponder').reproducibility.files;
p['preflight.mjs'] = `import {request} from './rpc.mjs';
import {readFileSync} from 'node:fs';
const {first,last}=JSON.parse(readFileSync('window.json')), hex=n=>'0x'+n.toString(16);
const block=n=>request({method:'eth_getBlockByNumber',params:[n,false]});
if(Number((await block('finalized')).number)<last) throw Error('unfinalized window');
await block(hex(last));
await request({method:'eth_getLogs',params:[{fromBlock:hex(first),toBlock:hex(last),
address:'0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2',
topics:['0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef']}]});`;
p['validate.mjs'] = p['validate.mjs'].replace('assert.equal(boundaryHash(last),finalBlock.hash);',
  `assert.ok(Number(finalBlock.number)>=last);
  const pinned=ledger.find(r=>r.phase==='reference' && r.payload.method==='eth_getBlockByNumber' && Number(r.payload.params[0])===last);
  assert.equal(boundaryHash(last),pinned.response.result.hash);`);
write('ponder', p, ['package.json','ponder.config.ts','ponder.schema.ts','fixture.ts',
  'window.json','rpc.mjs','src/index.ts','src/api/index.ts','preflight.mjs','validate.mjs']);
write('ponder', load('Ponder lock').files, ['package-lock.json']);
write('sqd', load('SQD').files);
const e = load('Envio').nativeConfig.files;
e['config.yaml'] = e['config.yaml'].replace('for: sync',
  'for: sync\n        initial_block_interval: 3\n        interval_ceiling: 3\n        query_timeout_millis: 60000');
e['package.json'] = JSON.stringify({private:true, type:'module',
  dependencies:{envio:'3.17.1', typescript:'5.9.3', pg:'8.16.3'}});
e['src/handlers/WETH9.ts'] = load('Envio handler').files['src/handlers/WETH9.ts'];
write('envio', e, ['package.json','config.yaml','schema.graphql','src/handlers/WETH9.ts']);
const r = load('rindexer').config.files;
r['fixture/rindexer.yaml'] = r['fixture/rindexer.yaml'].replace(/^    rpc: .+$/m,
  '    rpc: https://eth.drpc.org');
write('rindexer', r, ['fixture/rindexer.yaml','fixture/WETH9.json']);
const g = load('Graph').files;
write('graph', g, ['package.json','subgraph.yaml','schema.graphql','abis/WETH9.json','src/mapping.ts']);
const gold = load('Goldsky').config.subgraphFiles;
gold['schema.graphql'] = gold['schema.graphql'].replace('type Checkpoint @entity {',
  'type Checkpoint @entity(immutable: false) {');
gold['src/mapping.ts'] = gold['src/mapping.ts'].replace('c.firstEventBlock == null',
  'c.firstEventBlock === null');
write('goldsky', gold);
```

### Timed worked examples

**cryo.** Install `cryo==0.3.2` (Linux CPython 3.12). On 5 Dec from 02:35:32.036 this call returned in **1.595 s**. The JSON was 552,569 B with 836 distinct transaction-hash/log-index pairs. The earlier anonymous dRPC Parquet extraction took 0.961 s and wrote 77,260 B. [cryo]

```python
import cryo
cryo.freeze('logs', blocks=['20000000:20000020'], rpc='https://eth.api.pocket.network',
    contract=['0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2'],
    event_signature='Transfer(address indexed src, address indexed dst, uint256 wad)',
    include_columns=['block_hash'], inner_request_size=20, chunk_size=20,
    max_retries=0, requests_per_second=1, max_concurrent_requests=1,
    max_concurrent_chunks=1, file_format='json', hex=True, output_dir='cap-json')
```

**rindexer.** In `runs/rindexer`, unpack the Linux amd64 [v1.1.0 release](https://github.com/joshstevens19/rindexer/releases/tag/v1.1.0) (archive SHA-256 `ef00205c3760f66c7f6f0961c5c7a60a4ab5d440155715d8d9421019c67d6124`). Run `./rindexer_cli start --path ./fixture indexer`. The direct dRPC trial started 5 Dec 02:39:30.657, reached 836 CSV rows in **0.809 s** including startup, and wrote 250,178 B. Stop after the historical completion message. All decoded public values matched the cryo output with multiplicity. The header listed ten fields and data rows contained eight. A separate 34.17 s run included pacing, a range refusal and a split through a supplied transport. [rindexer]

**Small-VPS check.** For the preceding two native runs the worker command was prefixed by `taskset -c 0,1 prlimit --as=4000000000 --` on Linux. cryo also had `POLARS_MAX_THREADS=2 RAYON_NUM_THREADS=2 TOKIO_WORKER_THREADS=2`. This constrained each single-process workload to two logical CPUs and 4,000,000,000 bytes of virtual address space. It tests the bounded extraction, not sustained growth or the OS working set. The same virtual-address cap made Ponder’s PGlite/WASM startup fail in `PGSharedMemoryCreate` even with `--disable-wasm-trap-handler`. Virtual reservations differ from resident memory. **Inference:** cryo fits a finalized daily export on this budget. For searchable history, trial Postgres plus the chosen indexer in one resource group. Budget WAL, indexes and catch-up before committing to continuous service. Combined RAM for those stacks remains unmeasured.

**Ponder.** In `runs/ponder`, `npm ci` installs the tested lock. `window.json` pins 26,559,791–26,559,810. `rpc.mjs` serializes real JSON-RPC requests 5.05 s apart; `fixture.ts` provides the ABI and bounds. The corrected handler takes the block hash from `event.block.hash` and transaction hash from `event.transaction.hash`, then inserts `chainId:blockHash:transactionHash:logIndex` into the declared schema. Preflight checks finality, pins the historical boundary hash and records reference logs. If PublicNode has pruned the window, set RPC_URL to a reader serving it. Stop after readiness before running the validator. [Ponder]

```sh
npm ci
PHASE=reference node preflight.mjs
PONDER_TELEMETRY_DISABLED=true PHASE=fixed ./node_modules/.bin/ponder start \
  --schema wethbench_fixed --port 42117 --hostname 127.0.0.1
node validate.mjs .ponder/pglite transfers.json
```

The first cold extraction on 4 Dec took 108.523 s, then the old handler failed its first insert. With the fix, the warm launch reached ready in **48.082 s**, including 0.114 s of mapping. It stored 877 transfers. Restart added zero. With the corrected handler on 5 Dec, a cold launch fetched the same 20 pinned blocks directly from PublicNode, validated 877 unique SQL rows and reached observed readiness in **162.987 s** (02:45:03.320–02:47:46.307).

**SQD.** In `runs/sqd` the actual SDK builder, batch processor, TypeORM entities, SQL schema, paced transport and lock are executable files. Configure an empty PostgreSQL database and set `DB_URL` to its DSN. The following uses the bounded application directly. It checks 20 parent-linked blocks, the checkpoint and all stored tuples against two ten-block log reads, restarts and atomically writes `weth.json`. [SQD]

```sh
npm ci --ignore-scripts
RPC_UPSTREAM=https://mainnet.gateway.tenderly.co node bench.cjs
```

The 4 Dec sync through a supplied transport stored **836 in 101.140 s**, with 20 sync POSTs carrying 36 methods. Its 5 s restart replayed no entities. On 5 Dec the public Tenderly repeat stored **836 in 101.162 s** (02:44:57.733–02:46:38.895). Restart invoked zero handlers in 4.855 s. The JSON export was 276,794 B, SHA-256 `29d02db5026f451f31a74db4051c01a69bf115c5a2792980dc79a3a2600285ec`. Pocket had rejected an unfiltered log request during a separate attempt.

**HyperIndex.** In `runs/envio`, install with `npm install` and run `npx envio codegen`, then `npx envio start`. Set `ENVIO_RPC_URL` before both commands. Point `ENVIO_PG_HOST`, `ENVIO_PG_PORT`, `ENVIO_PG_USER`, `ENVIO_PG_PASSWORD` and `ENVIO_PG_DATABASE` at a fresh PostgreSQL DB. The trials disabled Hasura/TUI and used `ENVIO_PG_SSL_MODE=false` on loopback. The materialized YAML sets initial interval and ceiling to 3 and RPC timeout to 60,000 ms. With PostgreSQL 17.6, Tenderly Ethereum and one request at a time, allowing 1.1 s after each reply, **836 rows** were visible **34.209 s** after process launch (5 Dec 02:41:15.262–02:41:49.471). Seven log requests, 18 block requests and one head request returned 778,972 B. `envio_chains.progress_block` was 20000019. Every decoded tuple matched cryo. The original 20 s timeout and 5.2 s spacing had committed only 98 in 200 s. [Envio]

**HyperSync.** This hosted input requires a token. The Ethereum query endpoint rejected the tokenless POST at 22:51:52 on 4 Dec with HTTP 401. With a team token set `ENVIO_API_TOKEN` and remove the entire `rpc` section from the Envio config. No authenticated cold-sync timing is available. A handler simulation or `/height` GET does not measure data ingestion. [Envio]

**The Graph.** In `runs/graph`, run `npm install`, then `gnd codegen && gnd build` using the [v0.45.0 binary](https://github.com/graphprotocol/graph-node/releases/tag/v0.45.0) (Linux amd64 gzip SHA-256 `c9387e68c839f7262187f204f673275f71e2c67b63b2ab2a1217ac515f965c2d`). The manifest pins both end blocks, maps the indexed WETH9 Transfer event with AssemblyScript and stores immutable entities. Set `DATABASE_URL` to a fresh PostgreSQL UTF8, C-locale database with a password-bearing DSN and extension privileges. Run the following from that project. `RPC_URL` may point to the pacing bridge below. The repeat used Pocket Ethereum. [Graph]

```sh
ETHEREUM_POLLING_INTERVAL=600000 ETHEREUM_BLOCK_BATCH_SIZE=1 ETHEREUM_BLOCK_PTR_BATCH_SIZE=1 \
GRAPH_ETHEREUM_MAX_BLOCK_RANGE_SIZE=20 GRAPH_ETHEREUM_MAX_EVENT_ONLY_RANGE=20 \
GRAPH_ETHEREUM_REQUEST_RETRIES=1 GRAPH_ETHEREUM_JSON_RPC_TIMEOUT=60 \
GRAPH_ETHEREUM_BLOCK_INGESTOR_MAX_CONCURRENT_JSON_RPC_CALLS_FOR_TXN_RECEIPTS=1 \
gnd dev --manifests build/subgraph.yaml:. --postgres-url "$DATABASE_URL" \
  --ethereum-rpc "mainnet:full,archive:$RPC_URL"
```

The prior attempts stopped before the first entity, on dRPC’s sixth request (429) and Stakely’s historical log refusal (−32000). On **5 Dec 02:38:33.926–02:40:58.639**, gnd committed the last block after **144.713 s**. The run made 71 single-method POSTs, including seven log requests and 12 for block receipts, returning 19,353,435 B. SQL readback of `sgd1.transfer` in the fresh database verified all 836 block numbers/hashes, transaction hashes, log indices, source/destination addresses and amounts. A second clean launch returned all 836 through `POST /subgraphs/name/subgraph-0` in **147.439 s** (02:44:49.958–02:47:17.397), querying `{transfers(first:1000,block:{number:20000019}){blockNumber blockHash txHash logIndex src dst wad} _meta{block{number hash} hasIndexingErrors}}`. The final hash matched and indexing errors were false. Query the named subgraph; gnd’s local deployment ID may be a filesystem path. [Graph pilot] · [Graph]

**Goldsky.** The hosted project compiles with two corrections. Checkpoint declares `immutable: false` and its nullable BigInt uses strict null comparison. In `runs/goldsky`, `npm install && npm run codegen && npm run build` produced `build/subgraph.yaml`. A hosted deployment would require a logged-in team and consume its Starter credit, so the timed hosted example is a read from Sign Protocol’s existing Ethereum subgraph. It indexed contract `0x3D8E699Db14d7781557fE94ad99d93Be180A6594`. On 4 Dec at 23:43:51.509, the following read returned one attestation in **0.21444 s**. The pinned metadata hash and timestamp came back null. Goldsky’s WETH cold-sync time is unknown. [Goldsky]

```sh
curl -sS -H 'Content-Type: application/json' \
  --data '{"query":"query DsiRead { attestations(first:1,orderBy:id,orderDirection:asc,block:{number:26560155}){id} _meta(block:{number:26560155}){deployment block{number hash timestamp} hasIndexingErrors} }"}' \
  https://api.goldsky.com/api/public/project_cls8h0isrycgi01wfgmhv3hrf/subgraphs/sp-ethereum/v1.1.0/gn
```

**Pacing the Envio and Graph repeats.** For equivalent transport settings, run this serial bridge as `python3 pace.py PUBLIC_RPC_URL`. Set the application RPC URL to `http://127.0.0.1:18765` and exempt localhost from any outbound proxy. The timer starts after the previous upstream response. It has a 160-method budget and stops on provider throttles. Startup, DB preparation and compiler downloads are excluded from the measured indexing intervals.

```python
import json, sys, time, urllib.request, urllib.error
from http.server import BaseHTTPRequestHandler, HTTPServer
class Bridge(BaseHTTPRequestHandler):
    count, after, stopped = 0, 0.0, False
    def do_POST(self):
        body = self.rfile.read(int(self.headers['Content-Length']))
        obj = json.loads(body)
        calls = obj if isinstance(obj, list) else [obj]
        if Bridge.stopped or Bridge.count + len(calls) > 160:
            self.send_error(503, 'trial stopped')
            return
        Bridge.count += len(calls)
        time.sleep(max(0, Bridge.after - time.monotonic()))
        req = urllib.request.Request(sys.argv[1], body, {'Content-Type':'application/json'})
        try:
            with urllib.request.urlopen(req, timeout=20) as r:
                status, data = r.status, r.read()
        except urllib.error.HTTPError as e:
            status, data = e.code, e.read()
        except OSError:
            Bridge.stopped = True
            self.send_error(502, 'upstream unavailable')
            return
        Bridge.after = time.monotonic() + 1.1
        Bridge.stopped = status in (429, 503, 529) or b'rate limit' in data.lower()
        self.send_response(status)
        self.send_header('Content-Type','application/json')
        self.end_headers()
        self.wfile.write(data)
HTTPServer(('127.0.0.1',18765), Bridge).serve_forever()
```

## 7. Decisions and failure handling

**Inference.** Budget cold-cache calls across concurrent readers, including headers and retries. [DG]

| Pattern | Choose it when | What changes the decision |
|---|---|---|
| Scan during a request | One or two pinned, recent windows fit the route’s span, result and byte budgets. A single shared fill of a 600-block window with two filters and a header takes 3 calls if each filter fits. | A 43,200-block day at 2,000 blocks/request is 22 pages per filter. At 2 s spacing the last page starts after 42 s. Move repeated or slow reads out of the page request. |
| Scheduled backfill → JSON | All visitors can share a snapshot. A day of age plus finality lag meets the freshness requirement. For 43,500 blocks including overlap, two filters at 2,000 blocks/page need 44 log calls before checks. | If a missed day cannot be caught up before the next publish, or queries need joins across old shards, retain indexed state. Use a manifest with the last complete block, hash and time. |
| Persistent indexer | Frequent queries join history across contracts, readers need minute-scale freshness, or ingestion must resume and roll back without rebuilding everything. | For 500k events spread across 2M blocks, a 2,000-block limit alone implies at least 1,000 log calls. A tool that enriches every block may add 2M calls. Size from actual density, lag tolerance, disk, writer throughput and recovery time. |

**A sparse tail is normal.** If a finalized range 100–199 has its only match at 150, a one-row response can be complete. The last match gives no coverage watermark. Exactly hitting a known cap signals possible saturation, including when the true answer is exactly the cap. Split `[lo,hi]` into disjoint `[lo,mid]` and `[mid+1,hi]` at the same canonical anchor. Compare sets of `(chainId,blockHash,txHash,logIndex)` and payloads. A verified additional matching identity establishes omission. An empty child range is valid. Independent receipts can catch identical omissions on both sides of a split.

**A confirmed omitted log.** At 22:53:35.403 on 4 Dec, `GET https://eth.blockscout.com/api?module=logs&action=getLogs&fromBlock=26559798&toBlock=26559897&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` returned status 1 and 1,000 logs ending at 26559805. On 5 Dec, dRPC returned block 26559897 at 02:47:11.149 UTC with hash `0x34662d780b0987cce99e59a0f4cc1b24780b75dc141e1e26710ba7fa6ff35551`. At 02:47:14.508, `eth_getLogs([{blockHash:thatHash,address:"0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48"}])` returned 124 logs. At 02:47:17.791, `eth_getTransactionReceipt(["0xc42caf7fb49067a7c57ebc3866df072204aba313caa1929c733c6321add8492a"])` confirmed that block hash, address and logIndex `0x47`. At 03:01:24.047 the same explorer query again stopped at 26559805, omitting that identity. At 03:01:28.278 its v2 block lookup returned the same canonical end hash. [blockscout probes]

**Drain the right interface.** For Etherscan use its documented page and offset against fixed bounds. For an API with an opaque continuation, return the complete cursor verbatim. Deduplicate boundary overlap and require forward progress; a repeated cursor is a failure. Blockscout’s legacy `/api?module=logs&action=getLogs` caps each **query** at 1,000 and accepts neither page/offset nor a transaction/log cursor. On a saturated multi-block response bisect. For a saturated **single block B** on OP, switch to `https://mainnet.optimism.io` and do the following. Apply the same procedure on another chain using its receipt-capable RPC. [Legacy method and parameter list](https://docs.blockscout.com/devs/apis/rpc/logs) · [Controller](https://github.com/blockscout/blockscout/blob/master/apps/block_scout_web/lib/block_scout_web/controllers/api/rpc/logs_controller.ex)

1. Pin B with `eth_getBlockByNumber([hex(B),false])`. Fetch `eth_getTransactionReceipt([txHash])` for every transaction, paced within quota.
2. Check every receipt’s block hash/height and transaction hash/index. Apply the original address and topic predicates to all receipt logs, preserving AND/OR semantics. Sort by transaction and log index.
3. Recheck B’s canonical hash. Commit the complete block and advance only when all receipts agree. Missing receipts or a changed hash keep B pending. This recovers all 1,002 matches in a block with 1,002, even if the capped query repeats its first 1,000.

**Receipt cross-check, OP.** On 5 Dec, 02:55:13.415–02:55:56.106, the official RPC served all 31 receipts at §1’s OP H. Filtering by the USDC address produced 36 logs, exactly matching a blockHash-filtered RPC read by transaction hash, log index, topics and data. The second header read agreed. This tested the alternate retrieval path; 1,002 is the synthetic saturation case.

| Symptom | Evidence and action |
|---|---|
| HTTP 429, overload or a failing member in an HTTP 200 batch | Base official returned −32011; thirdweb sent Retry-After 300; GeckoTerminal’s 429 lacked CORS headers. Check both layers and every ID exactly once. Share a cooldown per operator; wait at least Retry-After (seconds or HTTP-date), use jitter and a bounded retry budget, then serve the last good snapshot with its age. A span-limit error carried in 429 needs a smaller range. |
| Span cap, result cap, pruned state or partial body | The Arbitrum official error named 10,000 **results**; Pocket’s error named 10,001 **blocks**. Split on either cap, use receipts at a saturated singleton. A client byte/time cutoff leaves the page unknown. A pruned-state or paid-method error needs another source. Save the raw code/message. |
| Stale explorer, reorg or cached price | Compare the explorer’s indexed watermark with an RPC head at comparable finality. Re-read that height’s hash, timestamp and a recent known indexed log. Use a lag tolerance in seconds appropriate to the chain. Matching explorer/node heights alone do not establish log index freshness. On a hash mismatch, find the common ancestor, invalidate the orphaned rows and replay. For prices, check the quote timestamp, liquidity and last trade. |
| Mixed backend capabilities | On OP Pocket a previously successful trace method later returned −32601. Confirm the transaction and pinned hash first, switch operator and record both responses. Verify CORS on the actual success and error paths. |

## 8. One-page checklist for a new read-only tool

- [ ] Pin chain ID, contract, implementation, deployment block, event topics and a known receipt. Check Multicall3 bytecode and every subcall result.
- [ ] Choose a primary and fallback per operation. Record provider, account terms, quotas, probe UTC and unknowns.
- [ ] Pin a finalized height/hash. Derive time windows from headers. Reuse shared snapshots.
- [ ] Trial the actual filter, old state and both traces. Test OPTIONS and the real response from the site origin. Keep keys server-side.
- [ ] Budget blocks, matches, bytes and retries. Validate every batch ID. Split saturated intervals and drain saturated singletons by receipts.
- [ ] Keep a contiguous checkpoint. Compare independent receipts, rewind orphaned blocks and atomically publish completed shards.
- [ ] Display coverage gaps, snapshot age and quote freshness. Preserve the last good snapshot on transient errors.
- [ ] Measure cold latency, shared daily calls, DB/WAL growth and recovery time before committing to request-time, daily or continuous ingestion.

**Coverage limits.** Most RPCs publish no numerical daily or byte ceiling. The linked records identify handshake-only, gated and skipped methods. State tests cover individual historical points. Full-history completeness, sustained throughput and aggregate VPS fit with database and competing readers remain unmeasured. This research goal had no code trunk or deployment.

[S2]: https://api.imd.fun/artifacts/6a105cb677881e8a375675535de66789f99f4a37996b72e438b8950615972df1
[S3]: https://api.imd.fun/artifacts/cad8547c490b09f39f5baf2f4220e9ed478c056ac14e5d7329ef281b1fa098c0
[S4]: https://api.imd.fun/artifacts/1ca041c07bd3941b7ef7dead8c7dab1f09a35cf118a1ceff737247545c6cb257
[S5]: https://api.imd.fun/artifacts/bc5dcca18869ac2aa24543c0755f1639ee7f797c06bd60f525dd245c75d9ebac
[S6]: https://api.imd.fun/artifacts/7d7d887a570f6e3479e3ec68e29980d96f84760b7133cf6e03263de05298b24c
[S7]: https://api.imd.fun/artifacts/f1a850c154cd3d806b0dd9508a011654b9af900673c4ddb83f737d706ee6c5a0
[S8]: https://api.imd.fun/artifacts/d6b635613abc020f7079edece26491c0d72cb35de235fdaf880a42047df54146
[G1]: https://api.imd.fun/artifacts/605de269b45c0ac55f3bbfc4756b75cf246ba5a7a2dac4d0edb70a4b3f84a445
[G2]: https://api.imd.fun/artifacts/9bef3c470ab23571bbf9fa9dd933e8eab3c708ebc3f4f43369c1973080d56ec4
[G3]: https://api.imd.fun/artifacts/9d5b069e1e1b4e6f91f0e829585e7448a521313d85112b3d03a40692260f6af7
[G4]: https://api.imd.fun/artifacts/568acf86afeef68de9d559c603d98be427f421fff4131822130f491bb59fee20
[G5]: https://api.imd.fun/artifacts/24f8fb554fcab43c911a6c14ddc49697de81679d3dd9280d7a491f27ca28beb4
[G6]: https://api.imd.fun/artifacts/35e7b532876e1ec5c665f91323f8938cf2a95f3b5617a33fe486ba9f69ef3306
[PR]: https://api.imd.fun/artifacts/09b0e794eed8cb33401977b51600950c91d75cc6caae9e7c600d9ccd1314ca99
[RH]: https://api.imd.fun/artifacts/c8b7d68d887669bf7e9d5ed61d9603582d44b75e1a56cc07ac733977f767b44a
[API]: https://api.imd.fun/artifacts/c0592ee5be5acbb264a6fd98729ffcc4f1fb8608ea5c982846191044ebe9035c
[DG]: https://api.imd.fun/artifacts/d4c109af202cf9a6d4f368671513ece6434e6351c90c5759b8244c818b49ad40
[SC]: https://api.imd.fun/artifacts/07067d0fe7bd38e71fa3197a008ad78f22a358ace3e52c016c60e88241131630
[ETH]: https://api.imd.fun/artifacts/98634a3e94115c0ddf46415a903f3f3a586d6fdb67010e9344d0a849e283600e
[BASE]: https://api.imd.fun/artifacts/169fb05d77a02359b511f291d811effea75f1f360d8e64bdce353622d574c2df
[RH fixture]: https://api.imd.fun/artifacts/545aa623d088e7a5c4a3630ec2558355b1fbddc75697faeb5babdd26723e41c5
[ARB]: https://api.imd.fun/artifacts/133ca6627a159b785fd9dc7980a9716aa04e94a5e6caea38a2cc2cc91e7eccf9
[OP]: https://api.imd.fun/artifacts/d657f5e3ced71a1466013a111cf709f88cd74092d2db63d5552f6a00fd19da6a
[SEP]: https://api.imd.fun/artifacts/95627df170cc2ebe8d7330435bc2a71bc7cbba7e60bf1dc50bc3e52313f3327d
[Ponder]: https://api.imd.fun/artifacts/a424f65faad7099dfcc6160cde5aeef7e5ba2dac74dc18fd61091a6209eecdc9
[Ponder lock]: https://api.imd.fun/artifacts/f8dd6c6219a1da22dbd7e9a07a771c45d84bc821fa2c72952504685c4f0557a9
[Envio]: https://api.imd.fun/artifacts/b1976fc522a578502960b5f0a156d6d66948ac6ad6542f4002316ccf9df83557
[Envio handler]: https://api.imd.fun/artifacts/12910b6a2adc19107c1697ac12b1d97c063f1f172db711987b37704f0721c4a0
[SQD]: https://api.imd.fun/artifacts/70b07d4939bede306f94a60b21d0efd35b34bd8d4443bda5cb30cb2a35e95d70
[rindexer]: https://api.imd.fun/artifacts/82297bdb407fe4bfe4acd8eb74712957f13f6174ea3852a4c21de1aff64961c4
[cryo]: https://api.imd.fun/artifacts/14e9bcf117305771c4e7c1187a62ecfbb2d06eb59b955959fb94a54bfd807a3b
[Goldsky]: https://api.imd.fun/artifacts/0e1b8b30d995329e94412192ccee58d6467c9a1c12826766d25e37736c01a9e7
[Graph]: https://api.imd.fun/artifacts/e7131b94fdf4d3b8e23ecb9fe860e97c04db9e09a93849393be07c66019d427d
[Graph pilot]: https://api.imd.fun/artifacts/239f48dbec5165ae4f64c6d71a2ff8b11edac14daa5915dd03927d38b116e2ec
[Graph plans]: https://api.imd.fun/artifacts/9fc9e0268f7a12de7bf5d3aedd93a775f7d8b0716c7c7ffcff061fa70bece778
[Etherscan probes]: https://api.imd.fun/artifacts/c0fd06e799a38613a3aaf338921e3552d3be3f43407b889c713f350fed9718fa
[Sourcify probes]: https://api.imd.fun/artifacts/7d05c289c16754ce3c8d07da1fdaeaf4277bbaaa72fa5c6d4b24baba38378892
[DexScreener probes]: https://api.imd.fun/artifacts/869de91230c107fa77da345f48bd3b9b91858c80fc792674c3424351320b5fc7
[blockscout probes]: https://api.imd.fun/artifacts/d525b308f95c022eb978cf2e6ebca872ba0ace7ac02144cceaa6e37424ebe3d7
[defillama probes]: https://api.imd.fun/artifacts/acc56de551a1527bcb4e0649cb21a94fe7e4dda01e4eec3f271bed6febd93162
[geckoterminal probes]: https://api.imd.fun/artifacts/c8c53d513392492c94a11918a31586626ed1645c2165a53db1cb45745ed5b89d
[routescan probes]: https://api.imd.fun/artifacts/772c92a64a72cf6394fd6f12c2774e6fd0fcf1d0b87aa46ebf650b0c6b015883
[safe probes]: https://api.imd.fun/artifacts/ccb47b1015915ae4af7c66c558a005721a1f35586605b052e2c699b3ffc69289
[M1]: https://api.imd.fun/artifacts/be32a343a43f9a5d5cd60004d0a19698c58e9e9e7ce8e2a1636b597acbd0d18e
[M2]: https://api.imd.fun/artifacts/8441c6baa74ffb0ff83cdc5065a6d58237b15275da16617b4e5136fc6f389af3
