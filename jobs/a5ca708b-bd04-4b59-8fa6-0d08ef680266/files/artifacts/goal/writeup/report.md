# Flashscan for Base mainnet

The runnable scanner is in `identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage`, at merged commit **`a09d2b606ded3fc8e71a7ce35225a1f4a550490b`**. The release includes the Node CLI, Solidity executor, Foundry/Anvil harness, registry, captured ABIs and state, tests, example configuration, JSONL journals, CSV summaries and Linux service files. It needs no private key. Public-chain access is read-only. [Open the pinned release][release] · [Linux quickstart][ops]

On **2026-12-10 UTC**, all 12 sized quotes in the repaired-source scan lost WETH before execution costs. The closest returned 0.000223669839072292 WETH less than the 0.1 WETH principal. The selected fork replay reproduced its own quoted loss to the wei. Zero quotes qualified for a delayed recheck. Successful repayment, full execution gas on a successful Base route, and persistence of a positive net margin remain unmeasured. **Realized live profit was 0 WETH from zero trades.** The observations cover part of one day. A seven-day history has yet to be collected. [Quote journal][quotes] · [Fork result][fork-output]

## Run it on Linux

Use Node 24.24.0 (project minimum 22), Foundry with Forge and Anvil 1.9.0, and native solc 0.8.30. The Node package has zero external runtime dependencies. The lockfile and ordinary vendored files for forge-std v1.9.7 (`77041d2ce690e692d6e03cc812b57d1ddaa4d505`) travel with the source. The operations guide includes compiler provisioning by checksum. For Linux x86-64 the solc SHA-256 is `f3e987dc6ecebd4bd350c48edcbc320b46cf9e3109bd3fc3d88f1acaf4c428f7`. Provision it before the offline build, using Forge's regular compiler cache or an absolute `FOUNDRY_SOLC` override. [Toolchain and setup][ops] · [Verified compiler manifest](https://raw.githubusercontent.com/ethereum/solc-bin/gh-pages/linux-amd64/list.json)

```bash
git clone https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage.git flashscan
cd flashscan
git checkout --detach a09d2b606ded3fc8e71a7ce35225a1f4a550490b
npm test
node --test evidence/abi/morpho/verify.mjs
forge build --offline --extra-output storageLayout
FLASHSCAN_FORK=0 forge test --offline --extra-output storageLayout
```

Keep the default build output at `out/FlashArb.sol/FlashArb.json`. For a first observation, run the following from the checkout root. The default public endpoint is `https://mainnet.base.org`. For another provider, set `BASE_RPC_URL` privately to a read-only Base HTTPS endpoint that accepts canonical block-hash reads. Historical replay also requires access to the selected block's state and permission to open local sockets. [Configuration example][config] · [CLI entry point][cli]

```bash
umask 077
mkdir -p data
test -e data/config.json || cp config/config.example.json data/config.json
node bin/flashscan.mjs preflight --config data/config.json
node bin/flashscan.mjs scan --once --config data/config.json
node bin/flashscan.mjs report --config data/config.json --csv data/summary.csv
```

`preflight` checks the chain, contracts, lender liquidity and fee-oracle availability. Inspect each check even when `ready` is true. `scan` takes one observation and processes due rechecks from the same journal. Open `data/quote-YYYY-MM-DD.jsonl` for the actual IDs. `fork-test --quote-id` replays one stored route. `report` works offline and emits JSON as well as the requested CSV. The daily JSONL retains exact decimal-string integers, block hashes, failures and run coverage. The 48-column CSV includes losses, incomplete quotes, selected alternatives, delayed rechecks, fork outcomes and a realized-live row. [Journal and CSV fields][architecture]

### Reproduce the archived result

With the build above and `jq`, this uses a fresh journal directory and the exact recorded input. The first command that runs Flashscan regenerates the report from all four archived invocations. The second runs the local fork. The archived evidence stays intact.

```bash
replay_dir=$(mktemp -d)
jq --arg dir "$replay_dir" '.dataDirectory = $dir' config/config.example.json > "$replay_dir/config.json"
cp evidence/smoke/final-repaired/*.jsonl "$replay_dir/"
node bin/flashscan.mjs report --config "$replay_dir/config.json" --csv "$replay_dir/summary.csv"
node bin/flashscan.mjs fork-test --config "$replay_dir/config.json" \
  --quote-id 5173b7108c92aa25bf7d6776aec0c240869b934b03f89e8445b1b76451a70a0e
```

The expected fork outcome is `status: reverted`. Exit 0 means the harness recorded an outcome. If the provider cannot serve the historical hash or the local runner cannot start, the result is unavailable. The bundle includes command logs, the source digest list, the two pool addresses, and the JSON output for comparison. [Archived commands and outputs][repaired] · [Executor and harness][contracts]

## What the chain evidence establishes

The foundation wave captured Base addresses, ABIs, contract code, factory lookups, token metadata and sized quote calls for offline implementation. It retained ten Uniswap V3 pools and ten Aerodrome Slipstream pools. An independent reviewer replayed all 20 identities against their venue pins. A later check at block 68,566,166 reconfirmed the four defaults, both quoter-to-factory bindings and all three token decimals. [Capture and replay results][root1] · [Independent deployment comparison][delivery-review] · [Committed evidence][evidence]

| Asset or contract | Base address | Evidence used by the scanner |
| --- | --- | --- |
| Canonical WETH | `0x4200000000000000000000000000000000000006` | 18 decimals, loan and settlement asset |
| Native USDC | `0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913` | 6 decimals, first intermediate asset |
| cbBTC | `0xcbB7C0000aB88B473b1f5aFd9ef808440eed33Bf` | 8 decimals, second intermediate asset |
| Uniswap V3 factory / QuoterV2 | `0x33128a8fC17869897dcE68Ed026d694621f6FDfD` / `0x3d4e44Eb1374240CE5F1B871ab261CD16335B76a` | Pool key is `uint24 fee` |
| Initial Slipstream factory / quoter | `0x5e7BB104d84c7CB9B682AaC2F3d509f5F406809A` / `0x254cF9E1E6e233aa1AC962CB9B05b2cfeAaE15b0` | Pool key is `int24 tickSpacing`, with a separate dynamic fee |
| Morpho Blue | `0xBBBBBbbBBb9cC5e90e3b3Af64bdAF62C37EEFFCb` | Flash lender. Principal-only pull after callback |
| Base GasPriceOracle | `0x420000000000000000000000000000000000000F` | Pinned L1 data-fee upper bound and operator fee |

The registry links the issuer and protocol sources to the calls that confirmed each entry. For cbBTC, the fresh review confirmed the deployed token and decimals. Exact issuer-address attribution relies on the original capture. [Registry and issuer links][registry-guide] · [Uniswap Base deployments](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-base-deployments) · [Aerodrome deployment list](https://github.com/aerodrome-finance/slipstream/blob/f8717faaae6e6717db3c8e3850149c01a79c0603/README.md)

| Intermediate | Uniswap V3 default | Initial Slipstream default |
| --- | --- | --- |
| USDC | Fee 3000 · `0x6c561b446416e1a00e8e93e221854d6ea4171372` | Spacing 100 · `0xb2cc224c1c9fee385f8ad6a55b4d94e92359dc59` |
| cbBTC | Fee 500 · `0x7aea2e8a3843516afa07293a10ac8e49906dabd1` | Spacing 100 · `0x70acdf2ad0bf2402c957154f944c19ef4e1cbae1` |

WETH is token0 in all four defaults. The two quoter adapters encode different exact-input selectors, `0xc6a5026a` for Uniswap and `0x9e7defe6` for Slipstream. Their direct pool swap and callback ABIs are shared. A custom registry can contain up to 20 verified pools and one Slipstream generation with its matching factory and quoter. Keep the registry beneath `src/registry/` for the managed fork. Token, lender and chain evidence was captured at 68,531,539, Slipstream at 68,533,624, and Uniswap at 68,537,798. A historical single-leg fixture from one venue cannot establish a round trip at the other venue's pin. [Registry JSON][registry] · [Adapters][adapters]

Morpho's `flashLoan(address,uint256,bytes)` transfers WETH, calls `onMorphoFlashLoan(uint256,bytes)`, then pulls exactly the principal. This deployment's flash fee is zero by its verified implementation. The code sizes each loan against WETH `balanceOf(Morpho)` at the scan hash. The captured balance was 87,503.996931784752475727 WETH at 68,531,539. It was 87,482.919936032367912042 WETH at repaired preflight block 68,566,921. [Morpho deployments](https://docs.morpho.org/developers/contracts/addresses/) · [Flash-loan implementation](https://github.com/morpho-org/morpho-blue/blob/55d2d99304fb3fb930c688462ae2ccabb1d533ad/src/Morpho.sol#L422-L432) · [Repaired preflight][preflight]

## How to interpret a candidate

Base's Denim upgrade introduced complete canonical blocks at 200 ms cadence and retired Flashblocks. The scanner takes a complete `latest` header on chain 8453, uses EIP-1898 `{blockHash, requireCanonical: true}` for candidate state and checks height, hash and age before publishing. Defaults allow a 30-second maximum age and two seconds of future clock skew. A changed hash discards the buffered observation. Historical replay explicitly selects a hash without applying the live age limit. [Base Denim specification](https://docs.base.org/upgrades/denim/overview) · [Snapshot implementation][snapshots]

For each allowed principal and ordered pair of distinct pools, the first exact-input output becomes the second input, in raw token units. Both quotes already include pool fees and size-dependent price impact. A nonpositive gross WETH delta ends the evaluation with empty cost and net fields. For a positive gross result, the estimator needs a same-pin local execution, a full unsigned Base type-2 transaction envelope, and the fee reads below. All amounts use integer wei. [Scanner][scan] · [Cost calculation][cost]

```text
gross       = second WETH output − WETH principal
padded gas  = ceil(full execution gas × (1 + gas margin))
tip per gas = min(priority fee cap, max fee per gas − pinned base fee)
trade cost  = loan fee + padded gas × (pinned base fee + tip per gas)
              + ceil(L1 upper bound × (1 + L1 margin)) + operator fee on padded gas
net         = gross − trade cost
```

Full gas covers the executor call, both swaps, callbacks, approvals and repayment, including transaction intrinsic gas. Local setup and deployment are excluded. The cost record identifies the measured gas source/hash, calldata floor, padded gas, caps, unsigned byte length, margins and each fee component. `getL1FeeUpperBound(uint256)` takes the unsigned byte count once. The oracle accounts for its own 68-byte signature allowance. `getOperatorFee(uint256)` is read at the same pin and may return zero. Any missing required input makes total and net unknown and prevents qualification. The repaired preflight checked fee-oracle availability. At block 68,566,302 the independent cost review read an operator fee of zero and reproduced the fee arithmetic to the wei using a **synthetic** 600-byte transaction and gas input. [Economic review][cost-review] · [Costing guide][economics]

The defaults are 0.1, 0.5 and 1 WETH, an absolute minimum net margin of 0.001 WETH, 1,000,000 wei/gas configured priority fee, 20% gas padding and 25% L1 padding. A qualifying original gets later checks targeting +1, +3 and +10 blocks. A check records the actual later height at which it ran. A minute timer may miss the target by hundreds of blocks. The report deduplicates the same hash, ordered pools and size, then selects at most one alternative per connected group of shared pools at a snapshot. Repeated sightings and incompatible routes are never added into an income figure. [Example settings][config] · [Report implementation][report-code]

## Dated observations

| Bundle, 2026-12-10 UTC | Base heights | Recorded evidence |
| --- | --- | --- |
| Episode 003 · `9668de7` | Earlier integration attempt | A run-ID mismatch prevented journal appends. Zero stored quotes means missing coverage. |
| Episode 004 · `8d35abf` | 68,559,640 and 68,559,689 | 24 gross-negative quotes. Compiler provisioning allowed a retry of an initially unavailable fork. It reached the second-swap revert. |
| Episode 005 · `02e6633` | 68,566,024, 68,566,100 and 68,566,176 | 36 gross-negative quotes. On the first pin, a 0.1 WETH route returned 99,644,303,600,232,458 wei against a 101,000,000,000,000,000 wei floor. 263 unpriced RPC attempts across this bundle. |
| Repaired source in the final merge | 68,566,921 preflight, 68,566,961 scan | 49 preflight checks passed, one full-cost check unavailable. Four ordered routes × three sizes produced 12 quotes, zero qualifiers and zero eligible rechecks. Gross deltas ranged from −4,610,982,570,559,735 to −223,669,839,072,292 wei. |

The repaired scan used hash `0x066a6101fab69370f17e4e90aab95581b4e5a28791701fd0ff0e7afbfa46983a`. On its 0.1 WETH Uniswap→Slipstream USDC route, leg one quoted 146.678157 USDC and leg two quoted **0.099584483970128465 WETH**. The local executor started with zero WETH, borrowed from Morpho and reached the second real swap. Its output equaled the quote, below both the 0.1 principal and the 0.101 WETH configured floor. The call reverted atomically before the repayment pull. Final balance, full successful gas, serialized transaction size for costing, and net therefore remain null. No pool, lender or token balance was seeded to produce this result. [Quote JSONL][quotes] · [Fork output][fork-output] · [Earlier smoke bundle][episode5] · [Independent smoke run][smoke-result]

The archived four-command run used 18 upstream attempts for preflight, 32 for scan, 0 for report and 113 for the local fork's archive reads. Its CSV was generated before the fork and reports the first 50. Rebuilding the report from the full archived journal yields 163 attempts, 12 quote rows, one reverted fork row and one zero-live row. `rpcUsdPerRequest` was unset, so dollar spend is unknown. Server spend was unmeasured. These are operating expenses, separate from the trade-cost formula. [Archived CSV][csv] · [Integration run][integrate] · [Earlier episodes and provenance][root2]

## Verification and independent review

I checked the final commit archive against all 36 source hashes in the repaired bundle and the integration and documentation workers' file digests. All matched. On that archive, the default Node suite passed 313 tests with one opt-in skip. Enabling the loopback fixture passed **314 of 314**. The Node cases cover cross-venue ABI selection, pin changes, RPC budgets, incomplete costs, and journal restart. Eight additional Morpho capture checks passed. Forge compiled 23 Solidity files with the checksum-verified Linux compiler. The offline Solidity suite passed 17 tests with the archive harness skipped. The build emitted lint warnings, including callback-state and integer-cast diagnostics. [Integration test record][integrate] · [Build and test sources][release]

I then ran the shipped `fork-test` command against the archived quote on the merged commit. The replay completed at 12:16:20 UTC on 2026-12-10, made 113 read-only upstream attempts, and reproduced the precise second-leg revert above. This is a repeat at the **same hash**. Successful repayment and gas in unit fixtures remain synthetic. I also regenerated the post-fork CSV offline and verified the 41, 45 and 49 archived manifest entries in episodes 003, 004 and 005 respectively. [Historical replay instructions][repaired] · [Independent fork review][fork-review]

The four independent final-wave reviews examined parent `02e6633537a5de0c69f7bb08ce217a93210dac0d`. Integration subsequently fixed the terminal-column CSV assertion, preflight's L1 upper-bound probe, the managed child's compiler override, and journaling of fork gas-missing reasons. Documentation was updated for the 48-column CSV, fee calculation, fork floors, and service setup. The release checks above cover the merged files. The following review findings remain relevant when interpreting future candidates. [Integration changes][integrate] · [Documentation changes][docs-result]

| Finding | Consequence for the owner |
| --- | --- |
| An unavailable original-header lookup consumes a recheck offset. A later replacement can escape detection, leaving an orphaned original selected. The report can also accept a recheck with an unknown original, display contradictory orphan status, or let a wrong-chain orphan marker suppress a valid row. | Treat persistence as unknown unless the original and later canonical Base hashes, quote ID, route and actual heights agree. No positive rechecks in the smoke depended on these paths. [Runtime review][runtime-review] · [Economic review][cost-review] |
| Report validation is weaker than fresh estimation. Controlled malformed journals passed with sub-intrinsic gas, an understated effective tip, or the wrong L1 byte count and a zero L1 bound. | A CSV selection alone is insufficient evidence for positive net. Retain the journal and independently recheck the envelope, gas floor, fee caps, oracle responses and arithmetic for any proposed winner. [Economic review][cost-review] |
| The estimator trusts the locally built artifact. The fork journal can carry a repaid gross balance delta even when gas or fee context is incomplete. The repair preserves missing-gas reasons but the standalone fork row still lacks full envelope and cost accounting. | Rebuild from the pinned commit with storage layout. Require a complete matching cost record before interpreting a simulated balance delta as net. A genuine successful Base round trip has yet to exercise this path. [Fork review][fork-review] |
| RPC concurrency, retry and per-run limits held in tests. The initially full rate bucket can burst above a strict rolling-second quota. Very small budgets can reserve all attempts for verification. Diagnostic redaction misses short standalone fragments, query names and nested keys in controlled cases. | Use quota headroom, keep the endpoint in the private service environment and review diagnostics before sharing. The reviews observed no production credential disclosure. [Runtime review][runtime-review] |
| Normal restart and overlap protection passed. A partial PID lock can block restart, and static review found a stale-lock recovery race between two writers. | Use the same external `flock` for manual and timer invocations. Confirm the writer has stopped before recovering a damaged lock. Preserve the journal across restarts. [Runtime review][runtime-review] |

## Owner observation on the existing server

The systemd example runs a bounded oneshot every minute. The default RPC settings allow four requests/second, two concurrent requests, three attempts per operation, capped exponential backoff and 1,200 attempts per invocation. The service takes a nonblocking writer lock and times out after five minutes. `Persistent=false` leaves missed slots empty. Installation, permissions and an actual service-manager restart still need validation on the owner's server. No timer or hosted service was started for this delivery. [Service and timer][units] · [Operations guide][ops] · [Delivery review][delivery-review]

1. Follow the guide to install the checkout at `/srv/flashscan`, provision the `flashscan` account, and set `dataDirectory` to `/var/lib/flashscan` in `/etc/flashscan/config.json`. Build the executor and make the required tools available to the service. Keep any provider override in the private environment file.
2. Install and verify both units, run the guide's locked preflight under the service account, and use `sudo systemctl start flashscan.service` for one observation. Confirm the journal contains the expected scan status and counts.
3. Record the planned UTC start and stop, then use `sudo systemctl enable --now flashscan.timer`. For maintenance, stop the timer, allow the active scan to finish, then start the service and timer again with the same state directory. Record interruptions, partial runs, busy slots and actual elapsed coverage.
4. At the end, run `sudo systemctl disable --now flashscan.timer` and allow the last scan to finish. Export the service journal with the guide's locked `report --csv` command. Compare observed slots with the planned window and actual provider/server charges. Assess each surviving candidate at its original hash and later observed hashes.

The tests establish behavior on the exercised paths. Profitability remains unproven. The owner’s observation period is needed to find out whether any fully costed route qualifies and persists.

[release]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b
[ops]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/docs/OPERATIONS.md
[economics]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/docs/ECONOMICS.md
[architecture]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/docs/ARCHITECTURE.md
[config]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/config/config.example.json
[cli]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/bin/flashscan.mjs
[units]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/deploy/systemd
[evidence]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence
[registry-guide]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/docs/REGISTRY.md
[registry]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/registry/base.json
[adapters]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/adapters
[contracts]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/contracts
[snapshots]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/rpc/block.mjs
[scan]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/scan.mjs
[cost]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/cost.mjs
[report-code]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/src/report.mjs
[repaired]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/final-repaired
[preflight]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/final-repaired/preflight.json
[quotes]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/final-repaired/quote-2026-12-10.jsonl
[fork-output]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/final-repaired/fork-test.json
[csv]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/blob/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/final-repaired/report.csv
[episode5]: https://github.com/identity-md-launches/goal-3718-build-personal-flash-loan-arbitrage/tree/a09d2b606ded3fc8e71a7ce35225a1f4a550490b/evidence/smoke/episode-005
[root1]: ../roots/1/01/result.md
[root2]: ../roots/1/02/result.md
[integrate]: ../batches/final-5/items/integrate/result.md
[docs-result]: ../batches/final-5/items/docs/result.md
[smoke-result]: ../batches/final-5/items/smoke/result.md
[runtime-review]: ../batches/final-5/items/review-runtime/result.md
[cost-review]: ../batches/final-5/items/review-cost/result.md
[delivery-review]: ../batches/final-5/items/review-delivery/result.md
[fork-review]: ../batches/final-5/items/review-fork/result.md
