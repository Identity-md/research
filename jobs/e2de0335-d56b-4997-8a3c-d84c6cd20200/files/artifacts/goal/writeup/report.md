# PEPE RUN release report · 29 November 2026

**PEPE RUN remains unreleased.** Free practice works in the tested browser build, but the requested hostname serves a 404. This goal deployed **0 of 2** Ethereum mainnet contracts. Neither has a deployment address, transaction receipt or Etherscan verification. The backend has local persistence and recovery tests, with no operational public instance. **Paid play remains closed.** The decisive contract defect is that two signers can certify an unplayed winning distance, and either can exclude a legitimate winner. Deploying with purchases closed would still make that ranking rule immutable. [Final release decision][release] · [Mainnet configuration][chain] · [Website job result][job-result]

| Requested delivery | Recorded outcome |
|---|---|
| One HTTPS site at `peperun.imd.site` | 1 website unit bought, 1 used, 0 remaining. The publisher delivered the export to GitHub. The hostname still has no playable release. |
| Two existing contracts on chain 1 | 2 deployment units bought, 0 used, 2 remaining. The launch order was withheld. |
| Paid services and weekly settlement | Production API, database tenancy, independent verifiers, signing custody, RPC quorum and funded keeper remain unprovisioned. Security, infrastructure and legal approvals are absent. |
| Source and documentation | All 12 targets in the final recovery wave landed. The final source repository is **`identity-md-launches/goal-3524-complete-deploy-existing-pepe` at `f9991274c4a0f8532c96986957d6f55271690f8f`**. [Browse the delivered source][trunk] · [Deployment documentation][deploy-doc] · [Operations documentation][ops] |

The continuation starts from `goal-3513-continue-complete-existing-pepe@0e222f40d058f0462c1ec6418e987211950998fc`. The free-practice export comes from `launch-3521-publish-free-play-pepe-run@f74a1295e5d9c5b0948253fded6eedbc7d13aa05`. The work reused the existing game and media. It added no token, NFT or new media. The final release report has SHA-256 `687591193a2c6444860b121f46a33ab47e282be93116f74dc5ac01c836936eea`. For this write-up, all 16 files it hashes and all 15 files hashed by the contract review matched the final source archive. [Original source][original] · [Original website export][web-original] · [Import record][import] · [Release evidence][release]

## Free-practice publication

Job `6c283b0c-103c-43a4-a4f8-bb78284b009e` completed on 28 November at 23:02:50 UTC. The public job records `host=false`, `site=null` and delivery mode `repository`. The delivery commit is `0cffce2e27e9817c7244b9819e01638208680469` in `launch-3523-publish-existing-pepe-run`. The original and delivered manifests both hash to `f30483fd0b9bfea8c13695f71b351200766b8cb1be7f1987438dfbbf2b6e531a`. All **71 of 71** listed files in the delivery archive matched that manifest when rechecked for this report. [Publisher job][job] · [Recorded delivery][job-result] · [Delivered export and manifest][web-delivered]

At **03:49 UTC on 29 November**, certificate-verified GETs to the homepage, `/web/` and `/SHA256SUMS` each returned HTTP **404**. All three served the same 331-byte “No such site” page, SHA-256 `9f5bdf08734a6beb74e9e73fad6383e3f1988959ae9e430027c89278f1ecc353`. Consequently **0 of 71** game files were verified at the hostname and public gameplay could not be tested. This confirms the publication observations in `b05-existing-site`, `b06-game-review` and `b06-release-matrix`. [Homepage][site] · [Game entry][site-web] · [Public manifest location][site-sums]

**Free-practice recovery can proceed independently of paid approval.** The IMD publisher needs to establish authority to bind the exact hostname, and the rights holder needs to clear distribution of the artwork, Pepe branding and soundtrack. The existing job is the recovery target. Reuse its committed `dist/` at the domain root without rebuilding. An in-place, zero-charge correction was requested in the release handoff. No documented entitlement, assigned operator or repair quote confirms it, and the operator message in `b05-existing-site` was unsent. Any incremental charge requires disclosure and payer approval first. [Publisher handoff][publisher] · [Release handoff][handoff]

Publication can be accepted when the publisher supplies a receipt tied to the job, with site and release IDs, immutable export ID or CID, delivery commit, exact hostname and root mount, binding time, rights reference and actual cost/unit debit. Verify both entries, the public manifest and all 71 HTTP bodies. Check TLS, JavaScript and audio MIME types, CSP, audio byte ranges and genuine 404s. On the live site, complete wallet-free keyboard and touch runs with audio, confirm local scores and achievements survive reload, and verify paid entry, wallet writes, competition and swap stay disabled. [Publication checks][publisher]

## Game, wallets and player features

| Feature | What the landed work demonstrates | Remaining gap |
|---|---|---|
| Gameplay and assets | The `peperun-physics/2` engine, distance scoring, rapid speed increase, original graphics and music are present. The source wave restored 25 required runtime media files from the original pin. Desktop keyboard and emulated portrait/landscape touch all handled jump and duck. Each practice run reached 30.057 m at tick 251. | Physical phones, other browser engines and human listening still need acceptance. Browser playback events establish that audio started. |
| Shop, inventory and Royal | Classic and all 20 purchasable permanent skins use the same collision geometry. The local chain restored a purchased skin by wallet after restart and weekly rollover. A Royal run consumed exactly one extra life. Buying Royal twice in a week is refused and eligibility expires at the week boundary. | Wallet restoration and purchases await deployed contracts. |
| MetaMask, Rabby and payments | Injected EIP-6963 providers exercised discovery, network switching and disconnect. Wallet fixtures covered sign-in refusal, account changes during checkout, exact approvals, finalized inventory and reverted or replaced transactions. All 22 paid controls stayed disabled in the default browser build. | Actual extensions and prompts remain untested. The legacy full-stack browser harness fails because it still supplies five arcade constructor arguments. |
| Leaderboards, achievements and profiles | Free practice stores its local best, rankings and achievements across reloads and labels them unverified. The assembled API fixture returned a finalized leaderboard, wallet inventory and a Royal-revive achievement. The UI reads wallet history and achievements. | Public wallet profiles, verified rankings and paid achievements need live event and service evidence. |
| Burn tracker and IMD swap | The indexer projects the amount transferred to the dead address. A 16 IMD purchase sequence yielded a 4 IMD sink total. | The UI explains the split but omits the aggregate (`GR-02`). The swap policy is empty. Quote and execution are disabled, with no approved route or live swap (`GR-03`). |

The final game review recorded **118 fixture passes, 0 failures and 1 optional fork skip**. Chromium recorded **9 passes and 1 failure** in the mounted full-stack harness (`GR-05`). The public website 404 was a separate check. A reconnect fixture reached 42.100 m at tick 348 with one Royal revive. These results come from `b04-runtime-assets`, `b04-mounted-controls`, `b04-wallet-bindings`, `b06-integrated-lifecycle` and `b06-game-review`. [Game feature and browser report][game] · [Local integrated lifecycle][lifecycle]

## Candidate contracts and money flow

The manifest names exactly **RunVerifier()**, followed by **RunArcade(verifier, owner_, token)** referencing that verifier. On Ethereum mainnet the token is IMD at `0xD34a99Bc0f67aE1bbd63C660e6d0b0dd03E263B7`, with 18 decimals. The owner configures the admission, score and replay roles once. The owner's other power is to pause new purchases. Scoring, permissionless settlement and claims remain available while paused. The owner has no direct function to change prices, splits, recipients or winners, grant skins or lives, or withdraw the pot. The initial signer selection therefore matters for every future contest. [Contract manifest][manifest] · [Contract review][contracts]

| Purchase | Price | Weekly jackpot | Dead address | Developer |
|---|---:|---:|---:|---:|
| One game | 1 IMD | 0.50 IMD | 0.25 IMD | 0.25 IMD |
| One permanent skin | 5 IMD | 2.50 IMD | 1.25 IMD | 1.25 IMD |
| Royal for the current week | 10 IMD | 5 IMD | 2.50 IMD | 2.50 IMD |

Each purchase collects IMD and distributes it atomically. The fixed sink is `0x000000000000000000000000000000000000dEaD` and the developer is `0x83027AD9d0D5374335086c539dADD1db983441B0`. The accounting checks require exact balance changes and unchanged token supply. A false return, short credit or inexact split reverts the purchase and entitlement together. A failed winner transfer instead leaves a fully funded debt payable only to the winner. Anyone can retry the claim, and later weeks can settle. The developer can enter and win under the same rules. [Accounting and payout tests][launch-tests] · [Contract review][contracts]

Weeks advance on the **Sunday 20:00 UTC** boundary. Entry and Royal sales stop 30 minutes before it. The highest accepted whole-metre distance wins the entire weekly pot. Equal distances favor the lower entry ID, and a submitted zero-metre score qualifies. A week with no qualifying score rolls forward. Anyone may settle the oldest outstanding week. The keeper automates this call in tests. Mainnet automation still requires a funded operator. [Arcade source][arcade] · [Settlement implementation][settlement] · [Contract review][contracts]

### What the tests establish

| Evidence | Result |
|---|---|
| Source and build | `b06-artifact-parity` passed 20 artifact checks and 34 wallet binding checks. A separate review reproduced the compiled pair with solc 0.8.26, optimizer 200, Cancun. Runtime template sizes are 3,273 bytes for RunVerifier and 13,893 bytes for RunArcade. The manifest supplies compiler input, hashes and immutable offsets for eventual exact-source verification. [Build manifest][manifest] |
| Accounting fixtures | `b06-accounting-recheck` recorded 40 launch tests and 145 full Forge tests passing, including fuzzed rollback, donations, deferred claims and later-week payouts during a pause. The contract review passed 21 tests. Some regression tests pass when an unresolved security finding reproduces. [Contract review][contracts] |
| Real IMD on a historical mainnet fork | `b06-real-imd-compatibility` recorded **1 fork pass** at chain-1 block **26,517,200**, hash `0xe4d2f36c685143db081565856ef32fe435eefd6cda7ea47359afbe048d5396cc`, plus 2 offline fixture passes. The fork exercised all three prices, exact transfers, unchanged supply, Royal expiry, skin retention and permissionless payment of 8 IMD while paused. Live reads confirmed IMD code and decimals. All transaction execution was local. [Fork evidence][fork] |
| Assembled local lifecycle | Two independently replayed runs measured 46 m and 39 m across the lifecycle and recovery fixtures. Tests exercised two attestations, a relay during purchase pause, restart, inventory, an 8 IMD full payout and a 1 IMD no-winner rollover. Four integration scenarios, four migration tests, four recovery scenarios and six assembly tests passed. [Lifecycle evidence][lifecycle] |
| Final aggregate check | `b06-release-matrix` recorded **10 categories passed, 2 failed**. The payment check could not obtain the pinned compiler offline and the artifact check had 12 offline build failures. The targeted parity and accounting passes stand alongside those failures. The report validator succeeded. Its release mode exited 2, enforcing the hold. [Aggregate results][checks] · [Release matrix][release] |

## Why deployment and paid entry remain on hold

| Finding | Consequence for players |
|---|---|
| **F-01 and F-02 · High** | The arcade ranks a distance after the verifier accepts both signatures. It does not require proof of a complete replay. Together the signers can certify a fabricated winner. Either signer can withhold a result through close. A public relay helps a player who already has both signatures. It cannot establish the missing signature or rank a censored run. |
| **F-03 and CR-03** | The seed opening is insufficiently bound and independently available. The carried ledger calls F-03 partial and the latest contract review calls it open. A player admitted just before the 19:30 cutoff can legally play for 7,200 seconds with only about 1,800 seconds left before close. |
| **PE-01 and bots** | Distance is determined by survival. Runs that reach the cap tie, and automated play reached the cap in the fixture. Ordering tied entries resolves payment but does not establish human play. Input checks now bound timing and reject invalid sequences. Human-like automated input remains admissible. |
| **SYS-D1 · High, unverified** | An earlier static analysis flagged balance and reentrancy paths. A subsequent payment check reported zero results for its detector set. Slither was unavailable in the final contract review. The accounting regressions and 17 triaged lint warnings leave independent static-analysis clearance outstanding. |

The replay and timed-input experiments explain why no remedy shipped in the production pair. A full 432,000-tick fixture replay required **1,688 transactions** and **1,679,022,887 gas** before the modeled calldata floor. The journal added 14,867,155 gas and 121 serial signatures. The report projected at least 68 blocks or 816 seconds under its 30M-gas, 12-second-slot assumptions, and an 8,784-second admission margin. It measured 20,645 bytes for the arcade plus replay before ranking integration and estimated 27,388 bytes with the journal, above the 24,576-byte runtime limit. Neither `PhysicsV2` nor `LiveInputs` is in the deployment order. A viable remedy must preserve the two-contract limit, fixed split and Sunday close while allowing a legitimate score to enter the ranking independently. Gas sponsorship, seed availability and bot eligibility remain unresolved. [Protocol measurements][protocol] · [Contract findings][contracts]

The carried audit ledger covers **59 IDs: 32 fixed, 2 partial, 21 open and 4 disclosures**. These are inherited dispositions. The open IDs are F-01/02, CR-03/10, SR-01/02/03/04/07/08/09/10/11, BR-04/05/10/11, CR-PROVIDER-TRUST, CR-LEGACY-HISTORY, CR-ASSEMBLY and CR-DEPLOYMENT-EVIDENCE. F-03 and SR-05 are partial. Newer work repaired build parity, wallet pins, mounted controls and assembled recovery in fixtures. The release matrix retains the older labels so a local repair cannot silently become a production clearance. The final services review has its own SR numbering. Contributor reviews of the contracts, services and game occurred within this goal. The requested external independent audit and retest remain outstanding. [Original ledger][ledger] · [Reconciled release matrix][release]

## Backend, verification and settlement

The delivered service code uses persistent SQLite stores for the local assembly. It indexes canonical events, restores wallet projections, records witnessed inputs, replays completed runs, reserves signing digests and relays signed scores. The standalone keeper tested permissionless settlement across pauses, restarts, competing callers and reorganizations. The portable evidence fixture recovered a sealed 281,096-byte run with the legacy score services unavailable. Production journal ingestion and public seed release remain unwired. [Service review][services] · [Lifecycle evidence][lifecycle]

The seven-store recovery drill refused seven late callbacks, lost zero acknowledged inputs and sent zero duplicate transactions. Its 18 tests passed. The later assembly check passed 6/6. The wider service review recorded 156 fixture checks passing across 12 groups and **19 findings, 14 materially unresolved**. In particular, local fencing does not prove that a lost host and a restored host cannot both write. Separate signing addresses do not establish separate custody. There is no production recovery rehearsal or weekly settlement receipt. These results are from `b03-settlement-keeper`, `b06-durable-assembly`, `b06-portable-fixtures` and `b06-service-review`. [Recovery drill][restore] · [Service findings][services]

The operational handoff requires an accountable operator for the HTTPS API and WebSocket service, persistent encrypted databases and off-host backups, independent archive RPCs, independent score and replay operators with separately controlled signing services, and a funded keeper with a fee cap, fallback and monitoring. Evidence still needed includes a multi-host restore with the old writer fenced, independent retrieval and replay, and a timed settlement rehearsal that also pays during a purchase pause. [Operations documentation][ops] · [Service review][services]

## Costs and release authority

The completed website job records **USD 5.534617 across four work receipts** (two metered runtime, two estimated). A separate earlier job records **USD 12.261505 across five receipts**. Neither record establishes a hosting credit, domain entitlement or repair price. The final recovery and write-up incurred no new provisioning, deployment or publication order. [Website job cost][cost-site] · [Historical job cost][cost-old]

The `b01-operations` estimate dated 28 November modeled a 30-day pilot with 1,000 submitted scores and five closes. Monthly components were **USD 60.00** compute, **3.75** snapshots and backups, **63.04** RPCs and **5.06** signing custody, totaling **USD 131.85**. Optional monitoring raised that scenario to **USD 164.85**. The separate stress case was **USD 173.97**. These are historical planning figures. Staffing, independent audit, legal and rights review, taxes, egress, storage operations and ETH gas remain outside those totals. Actual startup, free-site hosting and full monthly costs are unknown. The baseline source check flagged a pricing or operations reference without identifying which one. Obtain current quotes and payer-approved caps before procurement. [Operations handoff][ops]

| Gas sensitivity from the pilot model | At 5 gwei | At 15 gwei | At 30 gwei |
|---|---:|---:|---:|
| Two creations, assuming 5M gas total | 0.025 ETH | 0.075 ETH | 0.150 ETH |
| 1,000 score relays plus 5 settlements a month | 0.60375 ETH | 1.81125 ETH | 3.6225 ETH |

The relay model assumes 120,000 gas per score and 150,000 per settle. A signer-independent on-chain replay would require a new budget. Player approvals, purchases, swaps, replacements and failed-transaction fees also sit outside the model. No ETH spend cap, repair price or production service quote has been authorized. [Protocol cost measurements][protocol]

**Release responsibility.** The publisher and rights holder can resolve free practice on the existing allocation. For competition, contract maintainers must close the ranking, seed and cutoff findings within the agreed economics. Independent auditors must then review the exact source and integrated game, including the real-wallet and device gaps. The infrastructure operators must demonstrate recovery, custody and settlement, and the legal reviewer must approve the intended markets and eligibility policy. Once the release gates pass, the authorized deployer needs a verified Sepolia rehearsal, approved owner and role identities, final mainnet creation evidence for precisely the two manifest contracts, matched runtime and immutables, and two exact-source Etherscan records. Paid admission remains closed pending those results. [Deployment documentation][deploy-doc] · [Release decision][release]

[trunk]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/tree/f9991274c4a0f8532c96986957d6f55271690f8f
[original]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc
[web-original]: https://github.com/identity-md-launches/launch-3521-publish-free-play-pepe-run/tree/f74a1295e5d9c5b0948253fded6eedbc7d13aa05/dist
[web-delivered]: https://github.com/identity-md-launches/launch-3523-publish-existing-pepe-run/tree/0cffce2e27e9817c7244b9819e01638208680469/dist
[publisher]: https://github.com/identity-md-launches/launch-3523-publish-existing-pepe-run/blob/0cffce2e27e9817c7244b9819e01638208680469/publish/PUBLICATION.md
[job]: https://api.imd.fun/jobs/6c283b0c-103c-43a4-a4f8-bb78284b009e
[job-result]: https://api.imd.fun/jobs/6c283b0c-103c-43a4-a4f8-bb78284b009e/result
[cost-site]: https://api.imd.fun/jobs/6c283b0c-103c-43a4-a4f8-bb78284b009e/cost
[cost-old]: https://api.imd.fun/jobs/9b0e19e1-070e-4cbb-9958-1d394c25efb7/cost
[site]: https://peperun.imd.site/
[site-web]: https://peperun.imd.site/web/
[site-sums]: https://peperun.imd.site/SHA256SUMS
[import]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/trunk/IMPORT.md
[release]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-release/report.json
[handoff]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-release/handoff.md
[deploy-doc]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/deployment.md
[ops]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/tree/f9991274c4a0f8532c96986957d6f55271690f8f/docs/operations
[chain]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/deployments/chain-1.json
[manifest]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/deployments/manifest.json
[arcade]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/src/RunArcade.sol
[contracts]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-contracts/REPORT.md
[services]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-services/report.json
[game]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-game/report.json
[fork]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-mainnet/report.json
[protocol]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-protocol/REPORT.md
[checks]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/e5-release/checks.json
[ledger]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/review/ledger/LEDGER.md
[lifecycle]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/test/integration/episode5-report.json
[restore]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/blob/f9991274c4a0f8532c96986957d6f55271690f8f/docs/operations/service-restore/durable-assembly-report.md
[launch-tests]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/tree/f9991274c4a0f8532c96986957d6f55271690f8f/test/launch
[settlement]: https://github.com/identity-md-launches/goal-3524-complete-deploy-existing-pepe/tree/f9991274c4a0f8532c96986957d6f55271690f8f/services/settlement
