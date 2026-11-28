**PEPE RUN — continuation deliverable and release handoff**

**The goal is not fully complete.** The existing project has been extended into an integrated source delivery with a working local free-practice build, six media packs, deployment artifacts, audit reproductions and operational instructions. The requested public website is not live, neither contract has a demonstrated deployment, and paid play must remain disabled. Reproducible score-integrity failures prevent the requested guarantee against cheating and arbitrary winners. External independent audit, live Sepolia rehearsal, production infrastructure, legal eligibility and intellectual-property clearance remain outstanding.

This report distinguishes delivered code, observed tests and release authorization. An accepted work item or an evidence checker returning zero does not certify security. Findings and test outcomes below come from the supplied results; the write-up additionally verified their input hashes, inspected the final pinned source archive, and checked public publication endpoints. It did not rerun gameplay, forks or the system audit. No addresses, approvals, deployments, quotes or test results were fabricated.

**Source delivery and provenance.** The delivered continuation is [identity-md-launches/goal-3513-continue-complete-existing-pepe at `0e222f40d058f0462c1ec6418e987211950998fc`][trunk]. This is the `trunk` repository and commit recorded by the goal, and its public archive was retrieved during this write-up. The archive contains the implementation, tests, editable assets, compiled contracts and documentation. It continues [the original project at `6083f1b5db4c14344351876ca9d2d057b768ad85`][original], from previous goal `e11da06c-d65f-41cc-9d25-ef3934ce5a75`; the import landed at `6b08ee0eb30dd055faa189e243810913fa3e1680`. It is not a fresh replacement game. The original geometry and economic rules were retained while the paid RNG, protocol, backend and frontend were extended. The supplied import evidence records matching original game/backend/web/media files before those changes. [Sources: goal notes; root-1-01.]

The final goal used all 50 work items: import 3, baseline review 5, implementation 26, repairs 12 and closeout 4. All are recorded accepted and settled. Those counts describe task acceptance, not a passing integrated release. There is no remaining code wave in this assignment. The final source commit supersedes the older component bases cited in the reviews, while each review's recorded coverage remains limited to its tested bytes. [Source: goal.json.]

| Requested deliverable | Delivered location and supported status |
| --- | --- |
| Existing game and free-play website | [Game, browser and build source][trunk] plus the completed child’s [ready-to-serve static export][static-export], including local practice, keyboard/touch controls, persistent local best, terminal effects, scene audio and responsive rendering. Chromium desktop and emulated mobile practice passed in recorded runs. Public hosting is not delivered. Practice scores have no jackpot eligibility. |
| Two Ethereum contracts | [Solidity source][contracts-source], [compiled ABI/creation/runtime bytecode and exact compiler input][compiled], [deployment guide][deployment]. Artifacts are current; live deployment readiness is false. |
| Backend, database and runtime | [Backend][backend] and [services][services]: signed admission, encrypted seed custody adapters, SQLite migrations, authoritative runtime, API, witnessed inputs, separate replay/score roles, indexer, projections and settlement. The assembled lifecycle ran against real SQLite and local EVM execution with simulated chain finality. Hosted operation is unverified. |
| Wallet, shop and player features | Browser modules under `web/js/chain/`, `web/js/app/`, `web/js/swap/` and `shared/achievements/`. Includes EIP-6963 wallet discovery, exact-price approvals, 20-skin shop, Royal, leaderboards, jackpot, history, Hall of Fame, achievements and gated swap UI. Actual wallet extensions and production services remain untested. |
| Six media packs | [Editable packs, generators, manifests and checks][media]: characters, obstacles, backgrounds, brand/logo, music and sound effects. Technical completion is supported; distribution rights and human listening are not cleared. |
| Audit reports | [Contract review][contract-audit], [system review][system-audit], [browser review][browser-audit], [score-security experiment][score-audit] and [triage ledger][triage]. They contain executable attacks and failures as well as passing regressions. They do not constitute the requested external independent sign-off. |
| Operational instructions | [Integration and configuration][integration], [canonical recovery][recovery], [operations runbook][runbook], [publication procedure][publication] and [deployment instructions][deployment]. Some historical status text remains stale; corrections are identified below. |

**Preserved economics and authority.** Game entry costs **1 IMD**, each of **20 permanent skins costs 5 IMD**, and **Royal costs 10 IMD**. All purchases allocate **50% to the weekly jackpot, 25% to `0x000000000000000000000000000000000000dEaD`, and 25% to developer wallet `0x83027AD9d0D5374335086c539dADD1db983441B0`**. Unsupported burn calls were replaced with direct sink transfers and exact balance/supply checks. **These transfers remove circulating tokens; ERC-20 `totalSupply` remains unchanged.** The legacy event field `Distributed.burned` means the sink leg, not a reduction in total supply. Global sink holdings include unrelated transfers and are not the game's accounting total. [Sources: root-1-01; b04-contracts-retest; b05-prepared-artifacts; b05-release-review.]

The highest accepted verified score receives **100% of the weekly pot**; lower numeric entry ID breaks equal-score ties. A verified zero-metre score can win. If no score qualifies, the pot rolls forward. Weekly close remains **Sunday 20:00 UTC**, with the existing **19:30 entry cutoff** and **19:55 runtime cutoff**. Royal grants one non-stacking extra life per eligible run, is snapshotted when the game is purchased, is not retroactive, and expires with the purchase week. Permanent skins persist. No NFT or new token was introduced. Ethereum mainnet is chain **1**; Sepolia is **11155111**, and must precede production. [Sources: root-1-01; root-1-02; b04-contracts-retest.]

Purchases require full payment and valid signed admission. Anyone may relay valid attestations or trigger due settlement; the settlement caller receives no fee. The contract surface has no owner withdrawal, upgrade, price/fee/developer change, free skin/life grant or direct winner setter. These properties do **not** prevent configured score signers from manipulating the accepted score set. The admission, score-authority and replay-verifier keys are distinct immutable roles; loss or compromise cannot be repaired through an owner key or withdrawal escape hatch. [Sources: b04-system-retest; b04-contracts-retest; b05-prepared-artifacts.]

**Integrated implementation and its limits.** The paid engine now uses full-width keyed Keccak course generation, rules `peperun-physics/2`, protocol/EIP-712 version 3 and initial-state replay. The recorded rules hash is `0xc1ac72b3b48d0ae00785493643166df13ba8c0d160cbdcd6a9e32388e8e7a338`. Movement, collision geometry, skin IDs and Royal economics were retained. Archived v1 evidence remains distinguishable; legacy purchases are not silently readmitted under new rules. [Sources: root-1-01, rules/store results; root-1-02.]

Admission implements bounded authentication/challenge work, hashed sessions, versioned AES-GCM seed custody and stricter finalized-head/run-time budgets. The store has migrations `001.sql` through `004.sql`, durable input and terminal records, and role-specific sign-once reservations. The runtime uses monotonic timing, continued simulation during disconnect, generation fencing, bounded input queues and separate infrastructure recovery. Its acknowledgement sequence requires durable independent witness acceptance and local commit before acknowledging the client. Signers replay from the initial state and compare independent witness evidence rather than trusting a claimed distance. Production custody, storage, witness and eligibility services still need real operators and configuration. [Sources: root-1-01; root-1-02; b04-system-retest; b05-assembled-recovery.]

The API exposes authenticated wallet/admission/runtime routes, WebSocket input, read/projection routes and protected evidence transport. The indexer compares finalized provider data, receipts and contract views, and drives durable recovery. The closing recovery repair binds all four recovery sinks, exact single-use proofs, retention/readiness guards and stale-page/build checks. Exposed seeds and signed orphan entries remain quarantined after reorgs. Synthetic and simulated recovery tests do not establish resilience to colluding providers that fabricate all views, post-acknowledgement storage rollback, or production failover. [Sources: b04-canonical-recovery; b05-assembled-recovery.]

Replay evidence is paginated and bounded before allocation. Earlier testing transferred a synthetic maximum envelope of 432,000 ticks and 144,000 inputs: approximately 16.6 MB of runtime evidence and 10.8 MB of witness evidence, with a largest response around 262 KB. That is a transport exercise, not a two-hour live witnessed game. The closing assembled run verified stale evidence refusal but could not run its separate socket transport check. A production maximum-run, finality and relay-deadline rehearsal remains necessary. [Sources: root-1-02, terminal-transport; b05-assembled-recovery.]

Projections distinguish pending and finalized scores, stale/unavailable data, reorg withdrawals, numeric entry-ID ties and zero scores. Achievements are idempotent and have no economic grants; practice awards remain local. Automated settlement uses a persistent outbox, authenticated external signing, explicit broadcast approval, nonce/fee controls and canonical replay/attestation checks. Lost-send acknowledgements, restart, replacement, external settlement races, rollover and quarantine were exercised offline. No production keeper or broadcast is evidenced. [Sources: b04-canonical-recovery; b04-system-retest; root-1-02.]

The wallet client validates chain, deployed code/immutables, prices, admission terms and finality before purchases. Account/chain changes or disconnect invalidate pending flows and clear inventory/Royal state. Paid and practice sessions are explicitly separated. The main browser/admission composition remains pinned to chain 1; the separate contract rehearsal harness supports Sepolia. A successful Sepolia constructor unit test is not a live Sepolia test or an integrated Sepolia browser deployment. [Sources: root-1-01, wallet; root-1-02, frontend; integration guide.]

The swap client and UI use the pinned hookless native-ETH/IMD Uniswap v4 route with live quoting, capped input, deadline, simulation, confirmation, refund and receipt verification. The final fork lane exercised it. The default build has no approved swap policy and does not offer an executable swap flow. `review/imd-market` was source-flagged: its historical inventory is a lead, not verified current pricing or permission to trade. Later route-specific fork evidence supports the implemented route only. No bridge integration or live swap is claimed. [Sources: root-1-01, swap; root-1-02, panels; b02-imd-market; b05-release-review.]

**Security disposition.** The requirement to fix all findings and prevent cheating or arbitrary winners has **not** been met. The closing reviewer reran the attacks below and kept `paidRelease=false`. Separate roles, score bounds, independent replay software and public evidence improve defenses but do not make the deployed contract verify the replay itself.

| Finding | Final evidence and disposition |
| --- | --- |
| **F-01 / SR-01: fabricated winner** | Two configured score roles can sign 129,600 metres for an unplayed paid entry. Current bytecode accepts it; a ceiling tie can favor an earlier colluder. Reproduced in the system EVM test and closing contract/fork lane. **Open, blocks paid release.** |
| **F-02 / SR-03: withholding** | Either required signer can withhold the best score, allowing a lower score to win; withholding all scores forces rollover. Late signatures are rejected after close. **Open, blocks paid release.** |
| **F-03: seed opening and replay** | The ledger does not establish seed opening or replay validity on chain. Unchecked opening and a known seed with a new salt remain accepted in the PoCs. Commitment uniqueness alone does not solve this. **Open, blocks paid release.** |
| **SR-02 / SR-04: bots and foresight** | Valid real-time automated input can satisfy current replay/witness rules. A seed holder can foresee the course. Human origin and operator seed advantage remain unresolved. |
| **SR-07 / SR-08: timing and signing durability** | Different arrival timings can share the current commitment; sign-once protection depends on each role's durable journal. Rollback or separate journals are not a consensus-wide guarantee. |
| **SR-09 / SR-10: external trust and gating** | Receipt/view reconciliation catches tested omissions, but correlated fabrication of all provider views remains unverified. On chain, the admission key is the paid gate; readiness/eligibility booleans are not enforced independently by the ledger. |
| **CR-03: late-entry budget** | A two-hour maximum run cannot fit every late entry allowed by the contract's final half-hour cutoff. Admission budgets mitigate this off chain; the invariant is not enforced for every possible signed admission. |
| **CR-05: sequential payout failure** | A reverting payout can block later weeks. The current pinned IMD implementation was not shown to reach the mock-token failure under the reviewed assumptions. The conditional risk remains documented; no discretionary skip or withdrawal was added. |
| **CR-01, CR-02, CR-04: repaired boundaries** | Constructor now pins exact RunVerifier runtime identity; fork fixtures use codeless signer addresses; repeated entry commitments are rejected with atomic rollback. These fixes do not close F-01–F-03. |
| **CR-10 / SR-11: generated contract artifacts** | Current source, compiled artifacts, manifest and browser pins regenerated with vendored solc; closing review refreshed the contract report. **Closed for those generated outputs.** The separate stale browser/operations evidence failure remains. |
| **CR-ASSEMBLY: recovery wiring** | Closing assembled tests pass with four sinks, proofs, retention, paid gates and stale evidence refusal. **Closed in tested offline assembly**, with live provider/storage and failover coverage outstanding. |

[Sources: b04-contracts-retest; b04-system-retest; b04-score-security-path; b05-prepared-artifacts; b05-assembled-recovery; b05-release-review. Reproduction sources: [contract audit][contract-audit], [system audit][system-audit], [score-security report][score-audit].]

Finding labels evolved across audits: the baseline contract audit used F-03 for a conditional payout problem, whereas the later contract review uses F-03 for seed/replay verification and CR-05 for payout failure. The table above uses the **later review's** identifiers. Some earlier finding labels were reconstructed because the previous audit texts were absent; a blanket claim that every original finding is closed would be unsupported. [Sources: root-1-01; root-1-02.]

The score-security experiment verified eight v2 vectors and a witnessed terminal fixture with no score signatures. The current ledger rejected the unsigned candidate. It also reproduced missing-evidence failure, timing ambiguity and the fixed 300-second close margin: a universal new challenge window cannot simply be inserted while preserving every currently timely claim. No production on-chain validity proof, maximum-envelope gas result or replacement scoring design was delivered. A decision and implementation addressing score validity, timing/data availability and withholding is still needed; recording acceptance of a risk is not the requested technical closure. [Source: b04-score-security-path.]

The reviews disclose shared IdentityMD authorship or non-independent AI review. Separate browser workers provided useful retests, but there is no demonstrated external independent audit of both final contracts and the integrated system. No report here authorizes a paid release.

**Observed verification.** Counts are retained within their own suites and are not summed across repeated runs. “Pass” below means that named run observed its expected result; an attack test can pass by demonstrating a vulnerability.

| Lane | Recorded outcome | What it establishes and does not establish |
| --- | --- | --- |
| Final aggregate | `node tools/check.mjs` exited **1** after 277 seconds. 215 Node tests had zero failures/skips; Forge passed. The sole reported failing step was `docs/operations/check.mjs`, retaining stale episode-3 browser/source pins. | The aggregate is **not green**. Do not delete or bypass the freshness check to describe it as passing. [b05-release-review] |
| Artifact reproduction | 15/15 artifact-refresh checks, 40/40 deployment checks and 26/26 browser-chain checks; fresh vendored-solc build and Forge 1.9.0 comparison ran offline. | ABI/bytecode/manifest/pins correspond to current sources; no deployment or live chain verification. Non-Linux-x64 reproduction untested. [b05-prepared-artifacts] |
| Contract retest | 43 ledger tests passed; offline review used fuzz seeds 1/7/99/12345 at 1,000 runs each. | Economic/authority regressions tested; collusion/withholding/replay failures remain. This invocation did not rerun its fork; the later closing lane did. [b04-contracts-retest] |
| System attacks | 27 executable attacks passed; 16 legacy source proofs retained as informational. | Real modules, SQLite recovery and compiled-bytecode adversarial cases; a fabricated signed winner was accepted. Not production or external audit approval. [b04-system-retest] |
| Canonical and assembled recovery | Earlier recovery: 86 Node subtests and five component suites, including eight settlement groups. Closing assembled, integration, canonical, verifier, API and runtime checks exited 0. | Real SQLite/HMAC peers/local EVM, simulated finality. Live failure modes and load/failover remain unverified. The closing item's standalone socket evidence-transport test was blocked. [b04-canonical-recovery; b05-assembled-recovery] |
| Historical Ethereum forks | Closing fork lane exited 0 for `RunArcadeForkTest`, `RunArcadeIntegrationForkTest`, `ContractAuditForkTest` and swap. Contract suites pinned block **26,511,406**, hash `0x93631a0b503fc9593bc0dc9c9b3482a4f2feada79e9e305bc914e661aed7f7b9`. Audit scenario recorded sink **+4.25 IMD** and unchanged supply. | Local transactions against real historical IMD state; not broadcasts or Sepolia. Historic archive reads used the reported public dRPC source after PublicNode refused needed state; swap used PublicNode. Distinct lifecycle scenarios have different pot/sink totals. [b05-release-review; root-1-02] |
| Closing Chromium browser component | Chromium 145: desktop, portrait and landscape practice/scenes passed. Native keyboard, mouse and touch produced 16 ordered paid input edges, durable witness ACKs and changed runtime movement. Synthetic/redispatched input produced none. Focused audio probe used one `run.ogg` request and recovered playback. | Component evidence for repairs BR-05 and BR-04. Paid cases used isolated local fixtures. 17 session groups and 22 practice checks passed. [b05-native-browser] |
| Firefox and WebKit | Firefox 146.0.1 free play/scenes and a separate mock-audio clock probe passed. Native browser runner still exited **1** on a shared 120 ms media-clock assertion. Closing WebKit could not launch. | Default Firefox output, full cross-browser audio and current WebKit validation remain open. Earlier WebKit results apply to older source. [b05-native-browser; root-1-02] |
| Closing release browser lane | No browser launched because its runtime dependencies were unavailable; marked **NOT RUN**. | It did not reproduce the component fixes or establish a new failure of those fixes. It retained BR-04/BR-05 open at release level. [b05-release-review] |
| Completed site child, pre-publication | Its [validation record][site-validation] reports **30/30** checks on the unchanged export in headless Chromium 159: desktop 1440×900 and touch-emulated portrait 390×844. | Local start/jump/duck/collision, saved best, media-clock/cue activity and closed paid controls; stub provider saw no wallet requests. The child did not run the full aggregate, live-site checks, other browsers, physical phones or human listening. This is the child’s own result, not an independent reproduction by the write-up. |
| Live Sepolia, production and human testing | **NOT RUN / not evidenced.** | No finalized Sepolia rehearsal receipts, deployed contract addresses, real wallet extension transactions, physical iOS/Android play, human listening, hosted-service operation or production load/failover acceptance. |

The recorded release flags are `freeCandidateReady=false`, `published=false`, `paidRelease=false`, `deploymentPrepared=false`, and `deploymentArtifactsCurrent=true`. “Artifacts prepared” means source/ABI/bytecode are available; it does not override the operational `deploymentPrepared=false` gate. [Source: b05-release-review; [release record][release-record].]

**Presentation and six media packs.** Sprite timing follows pose/velocity and metadata; terminal effects continue briefly while physics and score stop. Obstacle crops align with engine rectangles, including the overhead safe gap. A letterboxed logical viewport retains 800 pixels of forward visibility across aspect ratios. Royal renders as an overlay on the owned skin; focus, reduced motion, disconnect cleanup, leaderboard epoch serialization and freshness labels were repaired. Native-event provenance fixed the zero-input paid-control defect that synthetic tests had missed. Chromium audio request churn was repaired, with the browser limitations above still applicable. [Sources: root-1-02; b04-browser-retest; b05-native-browser.]

| Pack | Shipped work | Remaining acceptance |
| --- | --- | --- |
| Characters | Existing 22-row/8-frame atlas retained: Classic, 20 permanent skins and Royal display row. Added hit/death/revive effects and owned/locked shop presentation, editable sources and regeneration checks. | Physical-screen readability and character/branding rights. The original blocked image job is not reclassified as completed. |
| Obstacles | All four engine kinds, per-world animated atlas/metadata, deterministic generator and crop/bounds checks. Original engine rectangles retained. | Physical-device collision/readability acceptance and artwork grant. Original image job remains blocked. |
| Backgrounds | Original scenery reused with ground strips and transitions; Marsh, Rooftops and Observatory at 0/400/1000 metres, final world retained. | Rights and final device review. A retained practice test title says “every 500 m and wrap”; the report must not treat that title as validating the production metadata thresholds. |
| Brand/logo | Original logo reused; favicon/ICO, Apple icon, manifest icons and social card added with offline reproducibility/safety checks. | Underlying reference/generation terms and name/character clearance. |
| Music | Six Ogg exports: run, Neon Rooftops, Ruined Observatory, menu, game-over and jackpot. Reused score, vendored codec dependencies, deterministic build/decode/loop checks. | Distribution/adaptation grant; human listening, mix and interruptions on real desktop/phones. |
| SFX | Seven original procedural cues extended to 16, including start/best, pause/resume/countdown, click, purchases, Royal and jackpot. ESM synthesizer, cue metadata, PCM/guard checks and application mappings delivered. | Human audition of every cue and mix; actual distribution licence. |

[Sources: root-1-01, logo/background/music; root-1-02, character/obstacle/SFX/presentation; b05-native-browser. Pack sources and provenance: [media][media].]

The completed site child also records unfixed presentation findings in its [validation report][site-validation]: missing Open Graph title/image tags despite the existing social-card asset, named fonts that are not shipped, and 9–10 px text that needs phone readability review, plus lower-severity typography/control-size findings. It kept the ordered export unchanged. Its 30 passing gameplay checks do not establish that every presentation or accessibility finding is fixed. Screen-reader, native zoom and human listening checks remain unperformed.

**Publication outcome and cost disclosure.** The first public check at 21:30 UTC found the site child still executing. It completed during this write-up. The final public HTTPS checks at **2026-11-28 21:36:58–21:37:22 UTC** returned:

| Public source | Observed result |
| --- | --- |
| [Current goal children][children] | HTTP 200; one opened child, key `site-free-publish-e5`, job `620eacbf-10cd-4b74-8f50-0249055f5ca2`, now `completed`. |
| [Site job metadata][site-job] | HTTP 200; `host:false`, `site:null`, state `completed`. |
| [Site job result][site-result] | HTTP 200; `complete:true`, repository delivery to [launch-3521-publish-free-play-pepe-run][site-repo] at **`f74a1295e5d9c5b0948253fded6eedbc7d13aa05`**, delivered **2026-11-28 21:33:17.429 UTC**. This is a completed source/static-export delivery, with no hosting receipt. |
| [Requested site root][live-site] and [public manifest][live-manifest] | Both HTTP **404**: “Nothing is published as peperun.imd.site.” No published-byte match was possible. |

The generic web reader could not access these endpoints; immediate curl requests using a browser user agent succeeded at reading the API and the site's actual 404 responses. The public source above, rather than the reader's accessibility error, determines the publication conclusion.

The child’s pinned archive was retrieved and its `dist/SHA256SUMS` independently hashed during this write-up. It matches `f30483fd0b9bfea8c13695f71b351200766b8cb1be7f1987438dfbbf2b6e531a`; **all 71 listed files matched, with zero mismatches**, and the export including the manifest is **1,712,595 bytes**. Both entry pages retain empty API/swap settings and the public chain descriptor retains null roles and deployments. The export can be handed directly to an authorized static host. These are archive integrity checks, not public HTTPS delivery or behavioral certification.

The first publication order omitted the hosting field, so it opened a repository-delivery job rather than a hosting job. Episode 6 attempted `site-free-host-e6` for the same build with `ipfs: "peperun"`. The final goal snapshot records the refusal exactly:

> its body is not what a goal's job.open takes: body: Unrecognized key: "ipfs"

**The second order did not open a second child.** There is no second job ID or successful hosting order to cite. Earlier episode-6 notes projected two site jobs and five unused media units before this refusal; that projection is superseded by the refusal and the one-child response. No publication or deployment was attempted during this write-up.

The notes record a current prepaid allocation of **2 on-chain units and 7 off-chain units**. One off-chain site job was opened; no on-chain job or new media job was opened. Under the stated per-opened-job accounting, this leaves **2 on-chain and 6 off-chain units unconsumed**, not five. This is a reconciliation of recorded allocation/openings, not an independently verified billing statement or refund promise. The notes describe the opened site job as consuming one prepaid unit without a new purchase; this report has no final invoice proving a dollar total. [Sources: goal notes/refused record; current children response.]

This site order is an additional job despite reuse of an earlier purchased site source delivery. Its intended purpose was incremental publication; its omitted hosting field is an orchestration error, not a completed launch. Any further publication job or charge must be disclosed and reconciled against the existing paid entitlement first. Current units left unopened are not assumed refundable or transferable. The prior site's cost record is cited in the repository reuse ledger, but a complete verified spend ledger was not supplied here; this report makes no “zero total cost” claim.

| Previous purchased work | Job ID and landed source evidence | Reuse disposition |
| --- | --- | --- |
| Website source | `9b0e19e1-070e-4cbb-9958-1d394c25efb7`; `launch-3510-build-publish-pepe-run` at `5930cdb4bbcfe4f0df50da439d01818785e42cfc` | Previous source available; no hosting receipt established. The continuation extends the existing game/site; its UI integration was locally revised rather than an unchanged copy of the earlier gallery. |
| Logo | `b46d4b32-f528-477c-865b-9df7fd7a1b48`; `launch-3503-deliver-one-production-pepe` at `66548953dc1c1c3469826ecbfe225acf0a6105cc` | Reused, with local icon additions. |
| Backgrounds | `8d432742-6d5b-4b4b-a977-e3b66fe324a3`; `launch-3506-deliver-one-production-parallax-world` at `a3f782e55ce88e390dbecf70fda55f819b0e6121` | Reused, with local ground/transition additions. |
| Music | `04ee3159-9e64-4d01-bf0c-0cb280e0d7a1`; `launch-3507-deliver-one-original-production` at `95e58fe7d05acd08f47986e6b64f19c7050fc73d` | Reused score and local expansion to six tracks. |
| SFX | `f88fabdf-6cf5-4bb2-92ce-384132477c04`; `launch-3509-create-sound-effects-asset-pepe` at `edb0971dd449c8ddebdc08aeebdb4b5f5f260d0f` | Reused synthesis and local extension to 16 cues. |
| Characters | `16ded40b-e21e-4b37-aeba-3049166e43dd`; no delivered commit in supplied history | Child blocked with `node create_image: runtime_error`; existing editable source repaired without a new image commission. |
| Obstacles | `3eff63b4-ac65-42a0-af2c-1e96d2124a99`; no delivered commit in supplied history | Same recorded image-runtime failure; existing procedural source repaired without a new image commission. |

All named prior repositories are under `https://github.com/identity-md-launches/`. [Sources: goal notes; root-1-01; root-1-02; [reuse ledger][reuse].] Previous deployment units are mentioned in that ledger, but their child IDs and transferability are unverified. Reconcile them before purchasing replacement deployment work. New deployments were deliberately withheld because the security gates fail and real signer/Sepolia inputs are absent. Additional media jobs were withheld because the six packs already exist and duplicate procurement would not resolve rights or integration acceptance.

**Reproduce and hand over the free build.** Use the exact continuation commit above, Node **22.13 or later**, and the existing build command with no arguments:

```sh
node tools/build-site.mjs
sha256sum dist/SHA256SUMS
(cd dist && sha256sum -c SHA256SUMS)
node services/main/main.mjs
```

The main entry point serves the guest application after building; `npm run serve` is the documented equivalent. Practice needs no wallet or paid backend configuration. Alternatively, use the child’s [committed export][static-export] and its `node publish/preview.mjs dist 8080` preview command. The final export contains **71 public files plus `SHA256SUMS`**, totaling **1,712,595 bytes**, independently counted from that archive here. The required SHA-256 of `dist/SHA256SUMS` is:

```text
f30483fd0b9bfea8c13695f71b351200766b8cb1be7f1987438dfbbf2b6e531a
```

This hash is the publication candidate identity, not evidence that it is live. It appears in the closing native-browser result, final release record, episode-5 rebuild notes and completed child export. The write-up verified the final source record and every manifest-listed child export file. It did not reproduce the static build anew. Both HTML entry points must keep empty `peperun-api` and `peperun-swap-policy` settings; the public chain descriptor must retain null deployment/role addresses until genuine approved deployment data exists. Do not expose databases, operator configuration, custody or signer endpoints through the static host. [Sources: b05-native-browser; b05-release-review; goal notes; integration guide; completed site child.]

For publication, the authorized host/domain operator must resolve hosting for `peperun.imd.site`, including any reusable previous entitlement. The supplied history names a paying-wallet continuation route as a possible repair, but it was not exercised or confirmed by this assignment. A static hosting handoff remains available without deploying contracts. Use the final candidate identity above, preserve its bytes and relative URLs, and follow the existing [publication procedure][publication] for MIME types, CSP/headers, media byte ranges, HTTPS, staged promotion and rollback. Fetch the public manifest **and every listed asset**, compare bytes, and run gameplay/closed-paid-gate checks on the served site. Source delivery, a successful build, a requested pin or a pending child is not sufficient.

The publication guide and readiness file still contain the older `4afe05a...` source and `8b04fa...` manifest. The README still calls the compiled artifacts stale; parts of deployment/reuse documentation still describe already repaired fork fixtures or Chromium defects. Those are historical status statements, not the final artifact identity. The corrective evidence is b05 and [release-e4.json][release-record]; the unresolved operations check must be repaired by refreshing/reproducing evidence against the final candidate. Do not edit a hash just to silence the check. Because only this report is authorized here, those source documents were not modified.

**Contract preparation and wallet-signed path.** Both contracts are available as source, ABI and bytecode. `RunVerifier()` takes no arguments. `RunArcade(verifier, admissionAuthority, scoreAuthority, replayVerifier, token)` takes five immutable address arguments, with distinct valid signer roles. Mainnet token identity is pinned to existing IMD; Sepolia requires a requester-designated existing ERC-20. No test token is presented as a production integration. [Source: b05-prepared-artifacts; deployment guide.]

| Artifact identity | Recorded value |
| --- | --- |
| Compiler | Vendored and hash-checked solc `0.8.26+commit.8a97fa7a`, Linux amd64; optimizer 200, Cancun, no appended CBOR. Compiler licence/provenance are included. |
| `src/RunArcade.sol` SHA-256 | `b345572c61ed69b836b34f6eb0a19fa4f2fe84490c6136f81bb0fb45bd3288b3` |
| `src/RunVerifier.sol` SHA-256 | `39ca7f88291f27d2c8394248be158248c2b2b27cba5eea1b9d09fc7a92adcd7d` |
| `web/js/chain/pinned.mjs` SHA-256 | `6bee4311d5f9958e0b02abce6f2c864d80c6c4510e5f305df8c2d130e7497b3b` |
| RunVerifier runtime Keccak-256 | `0x43b00f9610d6dc2759a6ea1c1c9ca53d1b362b54767ca88fe27bcdb6ae3dedb8` |
| RunArcade runtime Keccak-256, immutable slots zeroed | `0x53becb91ebe0ee3e5f7a66cf1bfd3572f1889c04d7fcca6f577b090eabc425c6` |

The three SHA-256 file identities were recomputed from the pinned public archive during this write-up. Runtime identities are the recorded prepared-artifact values, not freshly fetched deployed code. Use compiler-declared immutable offsets and read back actual deployed values; the zeroed template hash is not a live contract address or unmasked deployed-code hash.

The artifact-only checks are:

```sh
node script/build.mjs --check
node web/js/chain/build-pinned.mjs --check
node script/check.mjs
node test/artifact-refresh/check.mjs
```

The [deployment guide][deployment] supplies planning, initcode, constructor encoding, source verification and receipt-validation tools. `script/deploy.mjs` is a preparation/read-only tool, not an automatic signer. With missing values, `node script/deploy.mjs plan --chain 11155111` is expected to refuse preparation with exit 3. After the gates are resolved, operators supply real public addresses and sign the generated deployment transactions from their own hardware wallets or managed keystores; they do not put private keys into the repository. Deploy RunVerifier first, then RunArcade referencing it, and verify actual code/immutables with `verify-onchain`.

A real Sepolia rehearsal must record deployments, skin/Royal/entry approvals and purchases, dual-attested score, full-pot settlement, Royal expiry and a funded no-winner rollover. Fill genuine transaction hashes in `deployments/evidence/sepolia-rehearsal.json` and verify finalized receipts using `script/rehearse.mjs sepolia --write`. This weekly lifecycle was **not** run here. Mainnet planning requires its verified evidence plus current security, infrastructure, legal and rights approvals. Neither a local EVM nor a historical fork substitutes for this requirement. [Sources: deployment guide; b05-release-review.]

**Inputs and decisions still required.** Unset values remain honest `null`/unapproved settings. The free application can run without them; paid and swap features remain unavailable. The following identifies who must supply each missing item and where it belongs, without inventing a credential, operator or approval.

| Required input or decision | Responsible party and destination | Completion evidence |
| --- | --- | --- |
| Score-integrity design closing F-01/F-02/F-03 and associated system findings | Requester, protocol implementers and independent auditor; `src/`, replay/witness pipeline, audit reports | Reproductions no longer succeed; maximum-run timing/data-availability and settlement behavior demonstrated without arbitrary admin selection or silently changed economic rules. |
| Admission, score and replay signer roles | Three independent named operators with distinct EOA addresses and separate custody; `deployments/chain-11155111.json` and later `chain-1.json`, `roles` and `operators` | Verified ownership/custody, role separation and recovery/compromise procedures. No deployed key-rotation mechanism is assumed. |
| Deployer, relay signer and funding | Requester and appointed operators; deployment `deployer`, private main-service relay signer and fee/gas caps | Wallet-controlled deployment, funded permissionless relay, monitored balance and tested receipt/nonce handling. |
| Sepolia token and rehearsal | Requester designates an existing ERC-20 in Sepolia `token.address`/`designatedBy`; real receipts in `deployments/evidence/sepolia-rehearsal.json` | Finalized deployment and full lifecycle evidence, followed by a fresh read-only verification. |
| Domain, static/API/WS hosting, TLS | Authorized domain/hosting operator; `docs/operations/readiness.json` hosting/operator records, approved site/API origins | Entitlement, DNS/TLS, exact public manifest/assets, secure headers/ranges and tested rollback. No paid service is hosted by this report. |
| Durable storage, recovery and archives | Database/runtime/witness operators; private service configuration described in the integration guide | Single-writer SQLite, protected durable local volume, encrypted backups, independent witness/sign-once state, restore/fencing/reorg drills and measured capacity. Defaults and short benchmarks are not a production SLA. |
| Two independent archive/finality RPC providers | Infrastructure operators; indexer and role provider configuration, exact deployment block | Canonical history, finalized agreement, disagreement failure behavior and independently operated providers. |
| Custody, peer authentication, approval and eligibility services | Operators and approved vendors; private main/replay/score configuration and authenticated service peers | Real endpoints and access controls, key IDs, witness timing, current approval checks and independent eligibility assessment/verification. No secrets belong in the public descriptor. |
| Swap approval and eligibility policy | Requester/market operator with counsel; actual `peperun-swap-policy/1` public policy and eligibility service | Approved route/policy references, fresh quote/simulation and real-wallet acceptance. Absent policy keeps swaps unavailable. |
| IP and media rights | Requester, rights holders and counsel; asset provenance/licence records and `requires.ipRights`/readiness evidence | Written permission or supported clearance for Pepe/name/character, logo references and all artwork/music/SFX, including adaptation and redistribution. Generated/procedural provenance alone is not a rights grant. |
| Legal eligibility and user documents | Requester and counsel; `requires.legalEligibility`, eligibility policy, published terms/privacy hashes | Jurisdiction/age/location/sanctions decisions; contest/prize, Royal, automated play, outages/expired runs, refunds/complaints, tax, privacy/retention and swap obligations resolved for the actual operator. No legal approval was supplied or inferred. |
| Independent final audit and acceptance | External auditor and designated release owners; security/infrastructure approval references | Both final contracts and integrated services reviewed; live browser/wallet, physical-device/audio, maximum-run and load/failover evidence; fresh aggregate and source pins. |

The launch-requirements input is a baseline requirements study, not a current legal opinion. Its old two-key architecture and “missing adapter” descriptions are superseded by the three-role implementation and landed services. Its rights/legal/provider gaps remain unfilled. Retention periods appearing in the runbook/readiness defaults have not been shown to be approved by counsel and must not be treated as legal determinations. [Sources: b02-launch-requirements; root-1-01; final integration/readiness documents.]

After required inputs and security changes exist, use [the integration guide][integration] to provision independent replay and score processes and the main application. Check `/v1/health`, `/v1/ready`, finalized indexer progress, outbox reconciliation and witness/signer readiness before enabling any paid admission. Missing/expired approvals must close paid routes. The runbook covers single-writer backups/restores, canonical recovery, quarantine, keeper funding and incident evidence. A signer compromise cannot be fixed by editing an immutable on-chain address; halt affected service issuance and follow a reviewed migration response. No recovery procedure may choose a discretionary winner, grant free items or withdraw the jackpot.

The next useful work is concrete: refresh the final browser/operations evidence and finish real-device/audio acceptance; complete a supported hosting handoff and verify live bytes; resolve the scoring trust failures; obtain the listed operators, rights and legal decisions; independently audit the resulting integrated revision; complete actual Sepolia rehearsal; only then consider mainnet deployment and paid enablement. Free-site completion and paid security closure are separate outstanding deliverables.

**Evidence record and scope of this write-up.** The supplied source hashes below were recomputed and matched the assignment pins. The root merges summarize the prior component results; direct b04/b05 results take precedence where they establish later repairs. Goal notes establish the final trunk and orchestration history; the explicit refusal supersedes the proposed second-site order. Stable source links in this report target the final commit, so the handoff does not depend on `.imd/reads/` remaining available.

| Supplied evidence | Result identity | SHA-256 |
| --- | --- | --- |
| `root-1-01` | root merge 1-01 | `bfc8e878a7ad4d06c13010bdb28744662ea68aaf3ab897883716a1b6f3dec490` |
| `root-1-02` | root merge 1-02 | `c29088aaedb58716c860860f1431abf078416e5a92580844afa978760d1cba2f` |
| `b05-prepared-artifacts` | closeout-e4/prepared-artifacts | `085d9f58663664f7c3268ff097c15a3a43878dc66731f967c2e0683fb2614889` |
| `b05-native-browser` | closeout-e4/native-browser | `b1fda6b12d3026e832dbb70ce9155739367521926fe486f63d9658b5c8a442a2` |
| `b05-assembled-recovery` | closeout-e4/assembled-recovery | `86f119a42e863e880e6668383d88844ee3bbaefa6ac4a2747e34b7c851cb34a8` |
| `b05-release-review` | closeout-e4/release-review | `381e01c85e05ea2165977c97e1ebdce6e49a1b9c8c027e17bedcddb2fd6d4b6b` |
| `b04-contracts-retest` | repair-e3/contracts-retest | `583e5033c0f627ac4b4e125e2fbcaa3e91b7a3be439b7f39f2c918e71414c388` |
| `b04-system-retest` | repair-e3/system-retest | `d1210e02ff569fe6c4884fce55d0c8ac647ce8304186bcd12fc181d1ae541d2d` |
| `b04-browser-retest` | repair-e3/browser-retest | `efa373a26a47945acfd285061377a1e70e2fb493cb46a1e06bec787749aad40b` |
| `b04-release-handoff` | repair-e3/release-handoff | `2afe231e78cfbde2182271ceb87de36bb50e5d3b35617d089dece51a944d6228` |
| `b04-score-security-path` | repair-e3/score-security-path | `964e2b54d427c7169b7114d8eae1a62266fb867f22561e082ab34b175fa681d0` |
| `b04-canonical-recovery` | repair-e3/canonical-recovery | `4614453e238d88f65c4f43d4cfc8eb99a9e5624f25fb0e18b151cb009b340f42` |
| `b02-launch-requirements` | review/launch-requirements | `7e1a6637218152061780ba9d8da3c36e29afb991ca8928cf92590b0e23346ab8` |
| `b02-imd-market` | review/imd-market | `2e4d637ac18965840ac939f0c4467d6d4da907d2d6fb022008fcb32c614c9193` |

The final snapshot stores shortened historical batch briefs, so it cannot independently establish every original per-item wording or output clause. The recorded batches are settled, and no new batch is requested here. This final assignment permits only `report.md`; no separate decisions file was created. The following single JSON object records closeout in the reference shape. `finish:true` ends orchestration and does not mean the requested product is complete or approved:

```json
{
  "notes": "Deliver the PEPE RUN continuation at 0e222f40d058f0462c1ec6418e987211950998fc with the recorded tests and unresolved blockers. The goal is not fully complete. Paid release is false; artifacts are current but operational deployment readiness is false. The public site returned 404. One repository-delivery site child opened; the second hosting order was refused for an unrecognized ipfs key. No new batches, deployments or paid actions are requested by this write-up.",
  "spawn": [],
  "cancel": [],
  "finish": true
}
```

This report is the only file delivered by the write-up step. The complete implementation remains in the linked final source commit. Unfinished publication, paid security, deployment, Sepolia, independent audit, production operation, rights/legal and real-device/listening work are explicitly retained as gaps; none was replaced with fabricated evidence.

[trunk]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc
[original]: https://github.com/identity-md-launches/goal-3502-build-audit-deploy-pepe/tree/6083f1b5db4c14344351876ca9d2d057b768ad85
[contracts-source]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/src
[compiled]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/deployments/compiled
[backend]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/backend
[services]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/services
[media]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/media
[contract-audit]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/audit/contracts
[system-audit]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/audit/system
[browser-audit]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/audit/browser
[score-audit]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/audit/score-security
[triage]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/audit/triage
[deployment]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/deployment.md
[integration]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/integration/README.md
[recovery]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/tree/0e222f40d058f0462c1ec6418e987211950998fc/docs/canonical-recovery
[runbook]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/operations/runbook.md
[publication]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/operations/publication.md
[reuse]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/operations/reuse.md
[release-record]: https://github.com/identity-md-launches/goal-3513-continue-complete-existing-pepe/blob/0e222f40d058f0462c1ec6418e987211950998fc/docs/operations/release-e4.json
[children]: https://api.imd.fun/goals/582d0148-a191-42cb-ae23-f37e2fed15fe/children
[site-job]: https://api.imd.fun/jobs/620eacbf-10cd-4b74-8f50-0249055f5ca2
[site-result]: https://api.imd.fun/jobs/620eacbf-10cd-4b74-8f50-0249055f5ca2/result
[site-repo]: https://github.com/identity-md-launches/launch-3521-publish-free-play-pepe-run/tree/f74a1295e5d9c5b0948253fded6eedbc7d13aa05
[static-export]: https://github.com/identity-md-launches/launch-3521-publish-free-play-pepe-run/tree/f74a1295e5d9c5b0948253fded6eedbc7d13aa05/dist
[site-validation]: https://github.com/identity-md-launches/launch-3521-publish-free-play-pepe-run/blob/f74a1295e5d9c5b0948253fded6eedbc7d13aa05/publish/VALIDATION.md
[live-site]: https://peperun.imd.site/
[live-manifest]: https://peperun.imd.site/SHA256SUMS
