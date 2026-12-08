**IMD CHRISTMAS TREE repair — revised evidence and handoff, 2026-12-08**

**1. The goal remains incomplete.** No updated IMD-hosted HTTPS website has been delivered. The known URL still serves the original broken build. Published repair source, local tests, and a deployment plan are available, but they do not constitute the repaired hosted service requested in the goal. There is no clean hosted model/texture/console check of the repair.

The source also has unresolved mobile design defects and an integration failure between the reviewed V2 contract and its judging/migration tools. No successful purchase, wish, referral, claim, settlement or refund transaction from this repair is evidenced on live Sepolia. No physical-device rendering measurement exists. These are unmet acceptance requirements, not merely optional follow-up work.

The deliverable available to a maintainer is the [repair repository at TRUNK](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/0b83ddae633bdfdcd413ae390e0a53fd99580899), with the component results and limitations documented below. TRUNK is a candidate for further repair and a closed release review; this report does **not** recommend accepting or activating it as a completed repair. V1 remains the existing deployment, V2 remains undeployed, and this revision performed no publication, deployment, signature or live write. No new token, pool or mainnet deployment is delivered.

This assignment permits a write-up revision and the required review-response file. It does not permit shipping changes to the application, contracts or deployment configuration. The corrections here are to the report and evidence attribution. Unresolved implementation and hosting defects remain explicitly open.

**2. Repository identity and publication evidence.** The following names distinguish builds throughout this report. A test of SITE or FOUNDATION is not a test of TRUNK.

| Name | Repository / commit | Commit timestamp, UTC | Meaning |
| --- | --- | --- | --- |
| ORIGINAL | [Frontend source](https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/tree/c70d1ea9e5600008d8c06ba3ac62a03c170f699b), c70d1ea9e5600008d8c06ba3ac62a03c170f699b | 2026-12-07 13:35:10 | The original white-tree site; hosted bytes still match its export. |
| IMPORT | [Repair trunk](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/da4be899be55e109c49917fb83a29fdb63377afe), da4be899be55e109c49917fb83a29fdb63377afe | 2026-12-08 07:38:19 | Source imported from ORIGINAL, including unchanged deployed V1. |
| FOUNDATION | [Repair trunk](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/83af69331befac93a993da5a65a91a89484b1691), 83af69331befac93a993da5a65a91a89484b1691 | 2026-12-08 08:14:16 | Terms, verification, judging, snapshot, fork tests and browser probe. |
| SITE | [Website child source](https://github.com/identity-md-launches/launch-3692-repair-publish-imd-christmas/tree/59c3168f4ec5abc090d260c267835a6fcebcc96b), 59c3168f4ec5abc090d260c267835a6fcebcc96b | 2026-12-08 08:08:00 | Separate website delivery; committed export is root dist/. |
| TRUNK | [Final merged repair](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/0b83ddae633bdfdcd413ae390e0a53fd99580899), 0b83ddae633bdfdcd413ae390e0a53fd99580899 | 2026-12-08 09:30:27 | All accepted repair waves combined. Rebuild output is web/dist/. |

The SITE commit timestamp was checked with git log. Its **delivery** timestamp is separately 2026-12-08T08:15:47.977Z. The prior write-up conflated those times.

The original deployed contract source is [launch-3683 at 24fbec684328a125d429c4deaab18f66a049dbdc](https://github.com/identity-md-launches/launch-3683-workflow-contract-stage-context/tree/24fbec684328a125d429c4deaab18f66a049dbdc). The original contract-only goal repository was [goal-3682 at ee247f7891d4d1b1b3a5eee4537e09c3c67137cf](https://github.com/identity-md-launches/goal-3682-build-imd-christmas-tree/tree/ee247f7891d4d1b1b3a5eee4537e09c3c67137cf). Sources: b01-source, b02-import, pinned goal state, and revision Git reads.

At **2026-12-08T10:22:49Z**, fresh read-only HTTPS requests reproduced the publication finding:

| Requested resource | HTTP / identity |
| --- | --- |
| [Known hosted URL](https://imd-christmas-tree-hang-an-ornam.imd.site/) | 200; 1,423 bytes; SHA-256 9821221395c28e2818725fa8f45eabbc15f98b0606047687684919bf6c61907c. ORIGINAL, not either repair. |
| [Hosted manifest](https://imd-christmas-tree-hang-an-ornam.imd.site/imd-deployment.json) | 200; 3,830 bytes; SHA-256 6fd4dee4ad45adcd8630edd89214173f740e89da47ab3da3623d859e154c6c2e. Still lists the GLBs and Basis JS/WASM. |
| /assets/index-CYz24Wz2.js | 404: TRUNK entry bundle absent. |
| /assets/index-VzgJgj42.js | 404: SITE entry bundle absent. |
| /models/balsam-fir-lod0.gltf | 404: repaired glTF absent. |
| /notices.html | 404: repaired notices page absent. |

Both successful hosted responses retain CID **bafybeihrr76wpv4kekksr2ducquuewkgm3g3ujr6ye7bozzb5mdziwhc2u**, which belongs to ORIGINAL. No repaired CID or alternative repaired URL is evidenced. The [website job](https://api.imd.fun/jobs/7f404e37-718a-4235-bf24-3c45b62614a1) reports completed, host=false, site=null. Its [result](https://api.imd.fun/jobs/7f404e37-718a-4235-bf24-3c45b62614a1/result) reports repository delivery at SITE and files=[], without a website URL. Source delivery success is not hosting success. These fresh reads agree with b05-publication and b08-hosted.

A fresh TRUNK build reproduced 24 manifest-listed assets totalling **3,240,697 bytes**, excluding the manifest itself. Every listed file hash was recomputed successfully. Its index SHA-256 is **3237c421dbc784a29a9a99cc4f8c28ef9258413b155de0e92fbd7830c87d2dae**; manifest SHA-256 is **f107319a34d8579862324954ea231189b651a73d89efd6a9a14647d9813db325**. SITE instead has index **062efa91ca9048e255cb9ad142ba1cce8a8de17fd5b7e31a507366db3d68399b** and manifest **12d9ee49e0b7eb59510f3fa60990cc1f19f03da947dbff8f185e7f0f989aba46**. The manifest's sourceCommit identifies the V1 contract source; it is not a frontend revision identifier.

**3. Contracts, accounting and preserved records.** The owner and immutable founder/operations recipient supplied by the requester is **0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9**. It is not a placeholder or a newly selected recipient.

| Artifact | Delivered identity |
| --- | --- |
| Existing V1 | ImdChristmasTree, Sepolia chain 11155111, [0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f](https://sepolia.etherscan.io/address/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f#code). |
| V1 ABI | [deployments/abi/ImdChristmasTree.json](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/deployments/abi/ImdChristmasTree.json), with identical web/public/abi copy; 89 entries. File SHA-256 9891ef4a156fb9eea0e45f3ee051f706e98e35187adc09fef23137c6832abb32. Canonical ABI Keccak-256 0x7ac76394571a8564e821682a0bc65d562371b24b491bc5788d8ab7f42aa7fe02. |
| V2 source / ABI | [src/v2/ImdChristmasTreeV2.sol](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/src/v2/ImdChristmasTreeV2.sol), [deployments/abi/v2/ImdChristmasTreeV2.json](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/deployments/abi/v2/ImdChristmasTreeV2.json). 95 ABI entries; SHA-256 7675b075c919410f422b8caa86b94811636baccd790c0c6928a0dff3fd35d75e. **Undeployed; no address or deployment receipt.** |
| V1 deployment receipt | [0x687c46cd08cccd75c41b62ad8fe30239e6c126189740c439eee1fec27dc28e1b](https://sepolia.etherscan.io/tx/0x687c46cd08cccd75c41b62ad8fe30239e6c126189740c439eee1fec27dc28e1b), block 12288185, status 1. Factory recipient 0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a. This is a historical deployment, not a repair-flow transaction. |
| V1 runtime | 12,515 bytes; Keccak-256 0xd9b4cb446c250276298d950e342e7cf2d8b3cc9672eb79dc2ca62ca719d4cd85. |
| Slot dataset | [web/public/slots/slots-v1.json](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/web/public/slots/slots-v1.json), 10,000 indexed records, IDs 0–9999; SHA-256 e8b16598b7864600bfb8335ce697cf065409d7954572bcf8b4aa48b835aadec7. |

The final-commit diff against IMPORT is empty for V1 source, the two existing V1 ABI files and slot data; the revision repeated that check. The glTF repair preserves the branch geometry used by the original slot anchors. V2 does not import V1 storage and is not an upgrade to the deployed address.

The fixed prices for kinds 1–7 remain **0.001, 0.002, 0.003, 0.005, 0.008, 0.012 and 0.020 ETH**. Exact payment is required. An eligible, non-self direct referrer who already owns an ornament receives 25%; gifts receive 60%; the supplied beneficiary receives the combined 10% founder and 5% operations allocation. Without an eligible referrer, gifts receive 85%. These allocations are fixed in code, not owner-selectable winner shares.

Free wishes and the first eligible purchase wish enter the same public wish array, with one judged wish per address. Purchases and referrals are excluded from the judging view's ranking data. The contract cannot enforce the quality or impartiality of the judge's offchain decision. Ornaments and wishes remain recorded after refund; a refund credits only the buyer's gift contribution, followed by a separate claim. Gas, referral and founder/operations credits are not refunded as buyer gift contributions.

The aggregate liability is **treasury + totalClaimable**. Refundable contributions are already part of treasury and must not be added again. TRUNK shows confirmed-block wallet refundable-now, contingent refund and claimable amounts plus the aggregate reserve and balance; settled rounds suppress contingent refunds even if V1 retains a historical contribution. Source and mock coverage support these displays, not live receipt evidence.

The preservation inventory in [deployments/snapshots/sepolia-v1-2026-12-08-block-12294011.json](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/deployments/snapshots/sepolia-v1-2026-12-08-block-12294011.json) is anchored at finalized block **12294011**, hash **0xeca1aa71083c857f0b963ac8093ccd9fefa4683554e345105e842e40487bee7f**. It records unlaunched V1, unset owner choices, zero ornaments/wishes, and zero balance, treasury and claimable liabilities. Its inventory digest is **78d5da6adcce689cfc6c6ecf71d8b9cc4bd62ac3e4e82069757ee537e2ca9084**. The b03-snapshot audit covers 5,827 headers and 124,351 receipts in 875 bloom-positive blocks, finding only the deployment ownership log. These are historical results, not a claim about every later block.

The archived [judging export](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/web/tools/judging/evidence/sepolia-12294117.snapshot.json) at block **12294117**, hash **0xb096e5bedeeafadfc79062f4f8e75aef5489f6039ca900d63042991b05af5d6d**, has zero entries and digest **0x051d2e4592c671d67d346ccb611082b56e599c107ec1e7ed9f870b29684066b5**. It proves an empty historical export, not a validated winner result. b04-frontend-reconcile also recorded closed/unconfigured V1 at block 12294348; b08-web recorded it at 12294562. A fresh finalized inventory and history reconciliation remain mandatory before any proposed cutover; the old empty snapshot grants no permission to discard later data.

**4. Acceptance status.** “Source evidence” below describes only the named implementation or test. It does not turn an unmet hosted, live-chain or physical-device requirement into a pass.

| # | Requirement | Status and evidence limit |
| --- | --- | --- |
| 1 | Publish working repair and updated IMD HTTPS website | **Unmet.** Source is public; no repaired website is hosted. Current source has open integration and design defects. |
| 2 | Reuse source and compatible Sepolia contracts; preserve data | V1 source, ABI and slot bytes retained and checked. Historic empty inventory preserved. Replacement/cutover not executed. |
| 3 | No token/pool, mainnet deployment or sales activation | Honoured by the recorded work and this revision. V2 is source-only. |
| 4 | Dense realistic fir, midnight courtyard, restrained snow, emerald/gold | **Partial; mobile density requirement unmet.** Real fir and courtyard exist, but initial phone rendering uses sparse LOD1. No final independent visual acceptance. |
| 5 | Whole-tree framing, good side/rear/close views, clear selection | **Partial; practical phone picking unmet.** Camera presets exist; fixed tiny targets and picking through the trunk persist. A revision run also failed the mobile reset-distance assertion. |
| 6 | Five distinct, grounded, unclipped decorative frog activities | **Partial.** Activities exist; far LOD is a sphere, and reviewed clipping/grounding defects remain unremedied. |
| 7 | Three.js/WebGL, licensed glTF, OrbitControls, Raycaster; no flat hero | Present in source and local asset-loading evidence. Hero tree is a real glTF model, not stacked cones or a screenshot. |
| 8 | Instancing, LOD, compressed textures, reduced motion | Present with limitations. WebP provides compressed transfer, not GPU-native compressed textures. Reduced motion is read at initialization; mid-session changes are not handled. |
| 9 | CSP repair verified on the hosted build | **Unmet.** Local final-export asset tests support the repair; hosted bytes are still ORIGINAL and fail texture loading in supplied browser evidence. |
| 10 | 10,000 unique slots, public wishes, fixed prices, shared confirmations, referrals, claims, permissions | Preserved V1 source and local/fork evidence. TRUNK intentionally prevents new purchases/wishes. It has no browser purchase/race success proof. |
| 11 | 25/60/10/5, 85% without referrer, equal free-wish eligibility | Source and local contract tests support the required economics and shared entry path. No mined lifecycle receipts from this repair. |
| 12 | Owner-selected supported terms frozen before sales; accurate refund wording | **Partial.** V1 limitations disclosed, V2 implements two timings and separate freeze. Owner choices unset. Current site has no setup/launch path for either version. |
| 13 | Refundable amounts and reserve liabilities displayed | Implemented for V1 and exercised with mocks. V2 UI and live refund/claim acceptance absent. |
| 14 | Reviewed replacement and setup/migration steps if needed | **Partial / blocked.** V2 review and tests landed; final tools retain old source/runtime pins and fail. No replacement deployed or migrated. |
| 15 | Complete judging export/result validation | V1 export and local validation evidence available. **V2 integration fails on TRUNK**; no genuine live winner result. |
| 16 | Purchase, wish, referral, claim, settlement and refund tests on Sepolia | **Unmet.** Seven local-fork tests are useful but are not mined Sepolia transactions. Test-activation scope needs explicit clarification. |
| 17 | Concurrent slot selection, reload, account/network changes | **Partial.** SITE has mock purchase/race cases. TRUNK has closed-release, legacy-action and wallet-change checks. Browser purchase/wish/referral/race paths on TRUNK are untested and disabled. |
| 18 | Source verification and asset/license notices | V1 compiler/Sourcify/Blockscout evidence available; Etherscan direct confirmation unresolved. TRUNK bundles notices, with remaining provenance/docs gaps; hosted notices are absent. |
| 19 | Labelled desktop/mobile 0/100/10,000 rendering, separate physical/software evidence | **Incomplete.** Software diagnostics/counters exist; no qualified comparative performance result and no physical-device result. DPR distinctions and the new bounded mobile diagnostic are in paragraph 9. |

**5. What the source repair contains, and what CSP evidence proves.** TRUNK integrates SITE's two fir glTF descriptors, external meshopt-compressed buffers and three same-origin WebP textures, while retaining the original slot data. Courtyard code supplies stone paving, planting, lanterns, benches, gifts, trees, buildings and sky. Original procedural frog code supplies walking, reading the IMD newspaper, lantern carrying, dancing and gift arranging. These are decorative objects, not users. Instanced ornaments, camera controls, metallic materials and bloom are present. The scene files are [web/src/scene](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/0b83ddae633bdfdcd413ae390e0a53fd99580899/web/src/scene).

The asset repair avoids GLTFLoader's embedded KTX2 blob-fetch path and the runtime Basis transcoder. The active tree loader imports GLTFLoader plus MeshoptDecoder and reads external WebP images. It does not install KTX2Loader. Meshopt WASM runs under the host's existing wasm-unsafe-eval allowance. The change does not add unsafe-eval or broaden connect-src to admit blob fetches.

**The Basis transcoder is absent only from the finished npm-run-build export, not from the build source.** The pinned web/vite.config.ts still registers imd-basis-transcoder, serves /basis/ in development, and emits basis_transcoder.js and basis_transcoder.wasm during Vite's build step. web/scripts/emit-manifest.mjs then deletes dist/basis/ before hashing. The revision reproduced both emission lines and the directory's final absence. ktx2-encoder remains a devDependency. A host running only vite build bypasses that cleanup and does not reproduce the verified final export. Use the complete npm run build pipeline for this commit. Removing the unused plugin/dependency needs a separately authorized source/configuration change.

All **three** stale documents must be corrected before treating the documentation as current: docs/LAYOUT.md, web/README.md, and docs/frontend-validation.md. They still describe GLB/KTX2 generation or Basis decoding; frontend-validation also contains historical KTX2 test results. Those results do not validate the external-WebP repair. The current build-assets script verifies committed bytes instead of regenerating slots. [Build integration record](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/docs/release/INTEGRATION.md).

The supplied b04-frontend-reconcile report recorded six local reduced-motion fixture loads with no CSP, page, console or request errors under the copied host policy. Independent b06-scene-runtime found the same asset-loading repair working on **SITE**, not TRUNK, while rejecting its design. The b08-hosted browser diagnostic tested **ORIGINAL** using captured HTTPS responses relayed into Chromium with the original origin/CSP after direct navigation failed. It observed six blocked blob texture fetches per viewport and zero of six embedded textures loaded. Its extra aborted-network errors include harness effects. It is not a clean repaired-host test.

The revision's TRUNK run reproduced clean desktop fixture loads and mobile-zero loading, but its full six-case run stopped on a mobile-100 reset assertion. Paragraphs 8–9 distinguish that run from earlier passes and from the separate mobile DPR test. No local result here verifies the host's MIME types, caching, full live route or repaired-site console.

**6. Terms, closure and any future round.** The current frontend uses **V1 only**. Its release.ts allowlist permits claim, refund, transferOwnership, acceptOwnership, settle and declareShortfall, subject to contract simulation and permissions. Everything else is refused by chain.ts before dispatch. Buy and Enter wish are also disabled in App.tsx. There is no build flag or owner control that lifts this release gate. Even if V1 were configured and launched externally, this build would still reject purchases and wish entries. V2 has no integrated setup/freeze/sale interface either. [Release gate](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/web/src/release.ts).

Two future compatibility routes exist; neither is executable as an active round through the delivered frontend:

- **Retain V1 if the owner explicitly accepts its existing enforceable terms.** V1 supports only RefundBuyers (0); KeepOpen (1) reverts. After the entry deadline, refunds open for fewer than ten recorded wishes, a judge-declared shortfall, or settlement timeout. Refunds return gift contributions only. V1 has no separate freeze transaction: launch validates and atomically freezes the setup while opening entries. The current site cannot invoke its term setters or launch. A reviewed owner setup path and a separately authorized source change to the release gate, rebuild, review and re-host would all be prerequisites to a future V1 round. Merely supplying terms or launching through another tool is insufficient.
- **Use V2 only if the owner needs its supported alternative timing or separate freeze.** Rule 0 retains immediate shortfall refund behavior after deadline; rule 2 defers shortfall refunds to settlement end. Rule 1 remains unsupported. A judge declaration prevents settlement under either rule, including rule 2's pending interval. freezeTerms checks and locks the selected settings without opening entries; launch is separate. V2 source must first be reconciled with its tool pins, reviewed and tested together. Any future deployment needs authorization, deployed-bytecode verification, a new concrete address and version-aware site integration. No replacement address or owner-selected setting is supplied here.

The owner choices remain: supported refund/failure timing; UTC entry deadline; independent judging address; ten ordered winner shares in basis points summing to 10,000; settlement window; exact published judging policy/criteria bytes and their commitment; and confirmation of the slot version/digest. Winner shares allocate gifts; they do not change the fixed revenue split. No default choice is implied by an enum reading zero while failureRuleConfigured=false. Test-only addresses, timings and shares in unit/fork fixtures are not production choices.

The documented migration approach keeps V1 history and claims accessible at V1, qualifies records by chain/address/slot ID, and stops if fresh V1 state is nonempty or differs from the reviewed baseline. V2 starts empty with no import method; there is no automatic migration or safe assumption that a V1 slot ID denotes the same historical sale at V2. The [migration runbook](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/docs/v2/MIGRATION.md) is a draft operational handoff until its pins and final integration are repaired. A preflight pass would still not authorize activation.

The requirement for mined Sepolia lifecycle tests is **unmet**, rather than reinterpreted as satisfied by a fork. The instruction forbidding sales activation was followed. It leaves a concrete future scope question: **Does that prohibition permit an isolated Sepolia lifecycle-test deployment using explicitly approved test terms and no public sale, or must live-flow acceptance remain deferred?** No permission for such a deployment or test activation is inferred here. If permitted later, its receipts must identify the test contract and distinguish it from V1 and production state. No need exists to invent production settings merely to finish this report.

**7. Open defects and review reconciliation.** The independent scene, wallet and notice reviews examined SITE. All four final-check-v5 reports examined FOUNDATION before the final merge, despite their batch name. The final merged TRUNK was therefore not independently accepted by those reports. This revision's rechecks are the writer's own evidence and carry no independent certification.

| Open issue / disposition | Evidence at TRUNK and required repair |
| --- | --- |
| **A — High: hosting absent** | Fresh HTTP/API checks reproduce the old build. Publish an identified closed export through IMD and check the actual HTTPS bytes and runtime. Documentation cannot supply that deployment. |
| **B — High: V2 tool pins stale after merge** | The reviewed Solidity change landed alongside tools pinned to FOUNDATION's V2. Judging rejects the final V2 runtime; migration guard aborts on source hash before its tests run. Regenerate and review all pins against the same final compiler output, then rerun the combined suites and preflight. |
| **C — High on phones: sparse framed fir** | TreeScene.ts selects the far model at distance 27. Mobile runtime reads draw LOD1. Both asset LODs are unchanged from SITE, whose far foliage review found severe lower-canopy loss. TRUNK's alphaTest 0.22 and wider mobile FOV improve parts of the scene but do not make the sparse phone LOD dense. Rebuild the far foliage with retained coverage or retain dense geometry at initial phone framing; recheck all views. |
| **D — High on phones: ornament target remains too small** | slots.ts is byte-identical between SITE and TRUNK; PICK_RADIUS remains 0.036 world units, with no minimum CSS-pixel target or ambiguity handling. TreeScene.pickRay does not reject an ornament hidden behind the trunk. Exact-centre test success does not establish usable touch selection. Add practical screen-space picking/zoom disambiguation and occlusion handling without moving the preserved slots; verify real input. |
| **E — Medium: frog visibility, grounding and clipping** | frogs.ts is byte-identical between builds. Far LOD switches at 26 to one green sphere without face, limbs or activity props; LOD distance is measured at its origin rather than each moving resident. SITE review found lantern/gift ground penetration, newspaper/chin clipping, foot sliding and mid-hop reduced-motion poses. Those fixes did not land. Exact numerical motion findings remain SITE observations, not new TRUNK measurements. |
| **F — Review gap: visual quality and moving-camera clearance** | TRUNK widens phone FOV to 72 and changes framing/ground/ornament geometry. These address portions of SITE's occlusion and appearance findings, but no independent final scene review clears all orbit angles or realistic touch tolerance. The revision's mobile reset assertion failure is an additional unresolved diagnostic, detailed below. |
| **G — Build/docs and notice completeness** | Final export has license texts, but Basis still exists in the Vite pipeline and all three documents identified in paragraph 5 are stale. The old og.png remains; exact Coinbase-icon source revision and social-preview provenance are not fully documented. No repaired notices are hosted. |
| **H — Future round cannot run through this release** | V1 setup/launch/buy/wish actions are hard-disabled; V2 screens are absent. Both routes require a separately reviewed site implementation/release before any authorized active round. Keep that future work distinct from today's required closed release. |

For defect B, native solc 0.8.30 with optimizer 200, Cancun and metadata bytecodeHash=none reproduced these values:

| Pin | Stale value in tools | Recompiled final V2 value |
| --- | --- | --- |
| Source SHA-256 | 265e4bd9b37c7f3a73481ed46d5e4c7579c735b14926b05ba9ac476fc3e6d9b5 | 14ae2b76e990d80e1dfad2c7a7685384306191b5dc880c15867beb627d427083 |
| Runtime template length | 13,408 bytes | 13,394 bytes |
| Immutable word offsets | [1481, 3511, 10916] | [1481, 3511, 10902] |
| Runtime template Keccak-256 | 0x19b4d84d31e31e186b12cb0679c77dfc41ebd42b80080e19b8b22e8536757fe6 | 0x20d7044eaf7bfe59bbe24fe638629678bacf078e34ec888e57541dc14845c7c5 |

The affected files are web/tools/judging/versions.mjs, tools/v2-preflight/guard.mjs and tools/v2-preflight/v2.mjs, with corresponding runbook pins to update. In a disposable diagnostic only, substituting the recompiled pins made the judging suite pass **52/52**. All three files were then restored; **no pin repair is delivered in TRUNK or this revision**. That experiment supports the diagnosis, not V2 deployment readiness or migration acceptance.

V2's contract review itself did land: b04-v2-review corrected draft-phase nomination of the judge for ownership, retained the ABI, and added callback, accounting and reserve-invariant tests. Its focused local suite passed 20 cases; both V2 invariants ran 128 runs × 100 calls. A working Solidity test suite does not clear stale offchain bindings.

Notice remediation is likewise partial. TRUNK now includes six license files under web/public/licenses, including bundled-software, Apache-2.0, meshoptimizer-0.22, RainbowKit-MIT, CC-BY-4.0 and Better-Interface-MIT. These improve the missing-texts finding on SITE; they are included in the rebuilt manifest. The fir credit identifies vinish.dev, the upstream source digest, CC BY 4.0 and modifications. The courtyard/frogs are procedural original work according to their source and notices. Candidate third-party assets in b01-assets are research alternatives, **not** a shipped inventory. Exact icon/preview provenance and the continuing “Pepe” display label remain documentation/rights-basis questions from b06-asset-notices; this report does not invent a licence or assert a legal conclusion. [Final notices source](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/blob/0b83ddae633bdfdcd413ae390e0a53fd99580899/web/public/notices.html).

**8. Tests, evidence classes and reproduction.** These classes are kept separate: local unit/static tests; browser mocks and synthetic ornament fixtures; local Sepolia forks; live read-only HTTP/RPC; and mined transactions. A mock transaction hash or a successful fork call is not a mined transaction.

| Check at final TRUNK | Revision outcome and scope |
| --- | --- |
| npm ci; npm run build in web/ | Passed with pinned lockfile, Node 24.21.0. Full build reproduced the entry bundle and manifest in paragraph 2. Existing ox/node:worker_threads externalization warning remained. |
| npm test before build | Reproduced 60 passes, 1 failure: absent dist/imd-deployment.json. Build must precede this suite. |
| npm test after build | **61 passed**, 5 test files. Local unit tests, not live flows. |
| Judging without native compiler | Reproduced spawnSync solc ENOENT: file abort, 0 passed / 1 failed. |
| Judging with solc 0.8.30 available | **29 passed / 23 failed**, 52 tests. V2 runtime mismatch; not a passing final integrated validator. |
| Migration guard suite | Aborts at loadInputs with “Pinned V2 source mismatch”; no passing migration test suite on this commit. |
| Snapshot / probe adapter | **6/6** snapshot and **6/6** adapter unit tests passed. Mock/unit evidence for tooling. |
| Foundry 1.9.0, solc 0.8.30, fork RPC unset | **93 passed / 0 failed / 7 skipped**, 100 total across 11 suites. The seven skips are the opt-in fork suite. |
| Fork suite against public PublicNode | **0 passed / 1 setup failure**. Historical storage returned HTTP 403, “Archive requests require a personal token.” A code-only historical read had succeeded; that alone does not establish archive storage access. No successful new fork rerun is claimed. |
| csp-export --fixtures-only | Four completed rows: desktop 0/100/10,000 and mobile 0; clean asset/CSP/error checks on those rows. Then failed on mobile-100 reset distance; mobile-10,000 was not reached in that run. |
| review-fixture browser mocks | **19 PASS markers, then exit 1** on download.path: canceled in the stable-block export control. Closure, legacy refund/claim, wallet changes, replacement receipts and two reorg refusal cases passed before the abort. The stable-block download and subsequent wallet-discovery checks were not completed; this is not a 26/26 rerun. |
| Disposable regenerated-pin experiment | Judging **52/52**, as explained in paragraph 7. Not a submitted fix or accepted final-source result. |

For the new mobile reset failure, the initial camera-target distance captured by the harness was **23.130086**, while Front reset returned **35.515802**. Orbit, zoom, side, rear, close and canvas picking passed within that same mobile-100 interaction result; the reset assertion failed. This is narrower than declaring every mobile interaction broken. It needs a reproducible final-browser/layout investigation. It also means this revision cannot repeat an unconditional “six of six pass” claim.

b04-frontend-reconcile reported 26/26 mock browser checks and six fixture passes for its integrated web component. The independent reviewer of this write-up also reported 26/26 and six fixture passes at final TRUNK. The review-fixture source explicitly checks that a valid slot and free wish remain closed on a mocked launched round, that the owner has no setup/launch shortcut, and that no availability check, sale simulation or wallet send occurs. Its successful closure tests are **not purchase or race tests**. That source contains no race/SlotTaken test. Browser evidence for successful TRUNK purchase, wish, referral and concurrent selection remains absent.

This revision's separate review-fixture run confirmed those closure assertions, but stopped after 19 passing checks on an asynchronous mock-export download cancellation at review-fixture.mjs:262. Its log does not establish whether the cause was the download harness, resource pressure or application behavior. The cancellation must be resolved before claiming a complete repeat pass; no new success is inferred for the uncompleted checks.

In contrast, b06-wallet-flows tested **SITE** with an in-memory chain and fake EIP-6963 wallet. It observed one confirmed winner and one revert in a two-client slot race, stale availability rejection, reload/replacement handling, referral accounting and wrong-network disabling of Buy. Those are historical mock results of SITE only. The same review found SITE's state-dependent closure gap, global pending-account state and a stale-account simulation dispatch. TRUNK adds a hard release gate and wallet isolation/revalidation code with local regressions; successful purchase evidence from SITE cannot be carried across that change.

b03-fork-flows and b08-contracts/b08-handoff recorded seven passing V1 tests at fork block **12293923**, hash **0x43cf31439c0ce8a6626fc233b57a41b665fc0a5f05ab424de7ab71f2034489fc**. They use deployed runtime in an ephemeral EVM, local impersonation/configuration and moved time. Cases cover snapshot identity; fixed prices, competing slot calls, referrals and claims; permissions; ten-winner settlement with equal free/paid treatment; entry-count shortfall; judge-declared shortfall; and timeout refunds. Two simulated purchases totalling 0.003 ETH create a 0.00205 ETH gift pool, 0.00050 ETH referral credit and 0.00045 ETH founder/operations credit; refunds return 0.00085 and 0.00120 ETH gift contributions. **None of these lifecycle calls happened on live Sepolia.** The only mined transaction in the supplied evidence is the historical V1 deployment.

The independent review supplied with this revision reported final TRUNK **100/100** Foundry tests, including the seven fork cases, using Foundry 1.9.0 and an archive-capable endpoint. This revision reproduced the offline 93-pass/7-skip result and the public endpoint refusal; it did not reproduce that full network-enabled success. b08-contracts' **91/91** and b08-handoff's **84 local plus 7 fork** belong to FOUNDATION. b04-judging-review's **52/52** belonged to its component against the pre-merge contract; the final merge invalidated its V2 pins.

Reproduction prerequisites are part of each command sequence:

- Use **Node 24.21.0** and the checked-in web/package-lock.json. Install dependencies, run the complete build, and only then run Vitest.
- Use **Foundry 1.9.0** (commit 6056c5845d34205a83cf7108042adb137325c9df) and **native solc 0.8.30+commit.73712a01**. The solc binary's SHA-256 in the supplied compiler evidence is f3e987dc6ecebd4bd350c48edcbc320b46cf9e3109bd3fc3d88f1acaf4c428f7. Do not assume any installed Forge version has equivalent test semantics. b01-source and the independent revision review observed the expectRevert/SHA-256 precompile failure and different test enumeration under Foundry 1.5.1.
- Judging compiles both contracts itself. Put solc on PATH **or set JUDGING_TEST_SOLC to that binary**; selecting solc for Forge alone is insufficient.
- Browser commands require Playwright's pinned Chromium and its shared-library dependencies. The runs discussed here use Chromium 159.0.8154.6 / SwiftShader, never a physical phone GPU.
- The fork suite needs historical account **and storage** reads at block 12293923, plus its pinned block hash/runtime. Set IMD_SEPOLIA_FORK_RPC_URL to an archive-capable Sepolia endpoint. PublicNode's free endpoint is not sufficient in the reproduced run. Hash-pinned judging/snapshot exports additionally require the EIP-1898 behavior documented in their tools.

From a checkout of exact TRUNK, with those prerequisites already available:

~~~sh
cd web
npm ci --no-audit --no-fund
npm run slots
npm run typecheck
npm run build
npm test
node tests/e2e/review-fixture.mjs
node tests/e2e/csp-export.mjs --fixtures-only
cd ..

# Native solc 0.8.30 must be on PATH for this command,
# or explicitly selected with JUDGING_TEST_SOLC.
node --test web/tools/judging/core.test.mjs

node --test tools/sepolia-snapshot/snapshot.test.mjs
node --test web/tools/hosted-check/adapter.test.mjs
node --test tools/v2-preflight/guard.test.mjs

# Foundry 1.9.0 and installed solc 0.8.30; no fork network calls.
IMD_SEPOLIA_FORK_RPC_URL='' forge test --offline

# Run separately only after configuring an archive-capable endpoint:
forge test --offline --match-path 'test/sepolia/*.t.sol'
~~~

These are diagnostic commands, **not an all-green release recipe**: judging and migration are expected to fail on this pin, the fork command needs its environment variable populated, and this revision encountered mobile-reset and mock-export-download failures in the two browser suites. If solc is supplied outside Foundry's cache, use Forge's --use option to select that exact binary. Supplying a compiler path is a build prerequisite, not a change to foundry.toml.

V1 source verification is a separate successful component. b03-verification reproduced ABI, creation code, constructor substitution and full deployed runtime with solc 0.8.30, optimizer 200, Cancun, no metadata hash and no IR. It registered [Sourcify match 61160085](https://repo.sourcify.dev/11155111/0xFb0c33907d902e7cc49fad5ce36b2eBC95072D6f) with creation/runtime “match”; [Blockscout](https://eth-sepolia.blockscout.com/api/v2/smart-contracts/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f) reported partial verification. This is not an exact/full-match assertion. Etherscan direct confirmation remains unresolved; b01-contracts' earlier Exact Match claim was source-flagged and is not adopted. The source/input/RPC/comparison/service records are retained under [deployments/verification](https://github.com/identity-md-launches/goal-3691-repair-imd-christmas-tree/tree/0b83ddae633bdfdcd413ae390e0a53fd99580899/deployments/verification). No deployed V2 verification exists.

**9. Rendering evidence is incomplete.** All populations below are visibly labelled synthetic fixtures with writes disabled. A 390×844 browser viewport is mobile emulation, not a physical phone. A render counter is not a frame-rate measurement.

The earlier TRUNK fixture harness creates its mobile context without deviceScaleFactor, so browser DPR is **1** and the drawing buffer is **390×844**. On a DPR-3 phone profile, TreeScene caps effective render DPR at **1.5**, giving **585×1266**, or 2.25 times as many pixels. The earlier DPR-1 completion therefore did not retest SITE's DPR-1.5 mobile crash under the same pixel ratio.

| Build / evidence | Profile and population | What was actually established |
| --- | --- | --- |
| SITE, b07-desktop | 1440×900, DPR 1; 0 / 100 / 10,000; three runs planned per count | Zero qualified runs. Completed runs had only 1–2 intervals per requested 10 s and an aborted document request. One 100-ornament run timed out. No usable speed comparison. |
| SITE, b07-mobile | 390×844, DPR 3 requested / 1.5 effective; 0 / 100 | Three completed runs each, all undersampled (three intervals each). Zero qualified runs. |
| SITE, b07-mobile | Same phone profile; 10,000 | First run showed the full fixture label then renderer/page closed during sampling. Runs 2–3 were not executed. No timing result. |
| Integrated web component, b04 pre-merge report | Desktop and mobile, **DPR 1**, 0 / 100 / 10,000 | Asset/control checks reported passing; active timing used one 7 s window with only 5–15 intervals per row. These are component diagnostics, not final-merge or visitor performance acceptance. |
| TRUNK, this revision | Desktop DPR 1, 0 / 100 / 10,000; mobile DPR 1, 0 | Four completed clean fixture rows. Mobile 100 interaction failed as described above; mobile 10,000 was not reached by that six-case harness. |
| Physical desktop / phone | All three populations | **No result supplied or measured.** |
| Repaired HTTPS host | All profiles | **Unavailable: no repaired site is hosted.** |

The final TRUNK draw counters reproduced for desktop DPR 1 were **194 / 97,880**, **204 / 104,164**, **204 / 669,860** (draw calls / triangles, for 0 / 100 / 10,000 respectively), with fir LOD0. Mobile-zero DPR 1 gave **87 / 65,994**, with LOD1. The independent reviewer reported mobile DPR-1 counters **94 / 71,718** and **94 / 637,414** for 100 and 10,000; those are counters from its run, not six new passes in this revision. The integration worker's earlier desktop-100 row was 201 / 103,604, which should not be silently substituted for the final-run 204 / 104,164.

A separate revision diagnostic loaded the **unmodified TRUNK export** under the copied CSP with **DPR 3 requested, DPR 1.5 effective**, active animation and touchscreen emulation. It used Chromium 159.0.8154.6 / SwiftShader, the committed sceneEvidence and measureFrames functions, a 2 s warmup and a 10 s target sample, no scene/rendering overrides, one fresh context per 0/100/10,000 count, and blocked external requests. All three labels and distinct populations matched, both LODs decoded, seven distinct model/buffer/texture paths loaded, and no CSP, console, page or request errors were recorded. This is a bounded software diagnostic, not a physical-device test or performance acceptance.

| TRUNK mobile diagnostic | Requested / effective DPR | Buffer | Samples | Median / p95 interval, ms | Draw calls / triangles | Outcome |
| --- | --- | --- | ---: | --- | --- | --- |
| 0 synthetic ornaments | 3 / 1.5 | 585×1266 | 12 | 708.3 / 2149.8 | 87 / 65,994 | Loaded; fir LOD1; no context loss in this window |
| 100 synthetic ornaments | 3 / 1.5 | 585×1266 | 11 | 700.0 / 2100.0 | 94 / 71,718 | Loaded; fir LOD1; no context loss in this window |
| 10,000 synthetic ornaments | 3 / 1.5 | 585×1266 | 11 | 749.9 / 1850.0 | 94 / 637,414 | Loaded; fir LOD1; no context loss in this window |

Raw diagnostic intervals in milliseconds, rounded to 0.1 ms for this report (median and nearest-rank p95 in the table were computed before rounding):

- 0 ornaments: 750.0, 449.9, 533.4, 1416.6, 666.6, 816.7, 83.3, 1500.0, 2149.8, 516.7, 1083.3, 83.3.
- 100 ornaments: 816.7, 700.0, 699.9, 583.3, 449.9, 483.4, 1416.6, 183.3, 716.6, 1933.3, 2100.0.
- 10,000 ornaments: 1483.2, 516.7, 683.3, 166.6, 733.4, 1416.6, 66.6, 1516.7, 749.9, 1850.0, 1483.2.

**The 10,000 case survived this one short DPR-1.5 run.** That narrows the earlier unknown; it does not show SITE's crash fixed, establish repeated stress stability, or provide a qualified rendering benchmark. All samples remain small (11–12 intervals), with no repeated runs or physical-device comparison. The old DPR-1 result and the new DPR-1.5 diagnostic must not be pooled.

At this initial phone framing, camera distance from the tree origin was 36.546891 units and projected tree-plus-topper height was 187.16 CSS px. The median projected 0.036-unit pick radius was **0.58603 CSS px** at 100 ornaments and **0.58557 CSS px** at 10,000. These are projection measurements, not real-finger hit rates. Along with the drawn LOD1 and the unchanged frog LOD switch at 26, they reproduce the final-source mobile design concerns. SITE's reported aiming-error percentages and clipping sample counts remain SITE-only evidence.

To reproduce this diagnostic without changing application code, serve the full TRUNK web/dist with the CSP used by csp-export.mjs; use its fixture request isolation and readiness checks, but create a touch/mobile 390×844 Playwright context with deviceScaleFactor=3 and reducedMotion='no-preference'. For each count, verify the visible label, distinct slots, both decoded LODs and seven successful file paths; record sceneEvidence(), then evaluate measureFrames({warmupMs:2000,sampleMs:10000}), and record the context-loss flag afterward. Check canvasWidth/viewport.width, rather than browser DPR alone, for effective render DPR. This diagnostic does not alter the render loop or composer, click transaction controls, or contact an RPC.


**10. Remaining work and handoff.** There are two distinct tracks. A closed, usable, hosted visual repair still needs engineering and publication; no owner sales settings are required merely to keep entries closed and test that release. Any later active round additionally needs explicit scope/terms and a new reviewed frontend release. Do not use “owner supplies terms” as shorthand for completing either track.

| Unmet item | Concrete completion evidence needed |
| --- | --- |
| Repaired IMD-hosted site and hosted CSP | Finish/review the closed release, run the full npm build, publish exactly its web/dist through IMD, record the resulting URL/CID and frontend commit, compare document/manifest/all asset hashes, and run real HTTPS model/texture/console/CSP checks. Verify notices and all fixture routes on that URL. |
| Dense mobile fir, practical picking, frog quality | Fix the final-source defects C–F; check full-tree and close/side/rear views, moving-camera clearance, target ambiguity, resident grounding/clipping and reduced motion. Independent final-commit review is still needed. |
| Final V2 tooling | Regenerate source/template/immutable pins together, update the runbook, rerun judging and guard suites including negative controls, and review the final combined commit. The scratch pin experiment is not a shipped repair. |
| Reproducible checks | Pin Foundry 1.9.0 / native solc 0.8.30, provide compiler availability to judging, build before Vitest, and use archive-capable RPC for the fork. Resolve the mobile-reset assertion and canceled mock-export download before asserting complete browser-suite passes. Preserve failure logs as well as successful totals. |
| Desktop/mobile performance | Record repeated, adequately sampled 0/100/10,000 runs, requested/effective DPR and buffer sizes, browser/renderer, warmup/sample count, raw intervals and failure status. Separately measure physical desktop and phone devices. Retest the mobile stress case at phone render DPR; do not equate one survival diagnostic with a performance pass. |
| Notices and stale records | Resolve actual shipped icon/preview provenance, keep the full licence texts in the export, and correct docs/LAYOUT.md, web/README.md and docs/frontend-validation.md so historical KTX2 records cannot be mistaken for current evidence. Remove obsolete Basis build machinery only in an authorized source/config change. |
| Mined Sepolia lifecycle acceptance | Resolve the isolated-test activation question in paragraph 6 first. If explicitly authorized, use approved test terms and a clearly identified test contract; record successful receipts for purchase, wish, referral credit, claim, settlement and each refund route, preserving V1. Otherwise leave this requirement unmet. |
| Any future V1 round | Owner explicitly adopts supported fixed V1 terms and provides missing settings; develop/review an owner setup path and intentional gate change; rebuild and re-host; rerun browser purchase/wish/referral/race and wallet tests on that exact build. Launching V1 elsewhere does not lift today's frontend gate. |
| Any future V2 round | In addition to tool repairs and explicit owner settings, authorize deployment, reconcile current V1 history/liabilities, verify the actual replacement source/address, add V2 setup/freeze and rule-aware displays, review/re-host the new frontend, and separately authorize activation. No automatic state import exists. |
| Explorer status | Direct Etherscan status remains unconfirmed. Existing compiler, Sourcify and Blockscout evidence should retain their precise match classes. |

No owner deadline, judge address, winner shares, settlement window or policy is invented in this handoff. The owner/beneficiary given in the brief is retained. No mock actor or test hash is offered as a production value or live receipt.

**Evidence register.** The pinned goal state records 26 accepted items in eight settled batches, all three code waves merged, and no failed/cancelled item in that final state. Acceptance of an item or structural delivery does not certify its runtime assertions. In particular, all final-check-v5 items ran before the final merge, so their findings must be reconciled by build identity. The received brief strings are abbreviated in the state; this write-up spawns no batch and does not claim to have revalidated unseen complete briefs.

The following register identifies every supplied result and its role. Its SHA-256 identifies the input text/JSON, not a code commit or a hosted artifact. Important results are summarized in this report because the temporary input files are not part of the delivered repository.


| Input | Result / scope | Input SHA-256 |
| --- | --- | --- |
| b01-source | discover/source — original repository and build provenance | 5bc1d50ee271c1d53ec56a1bb9da987bcfa7d8ad4505397acd983bc35d14ff23 |
| b01-contracts | discover/contracts — historic V1 state/policy; source-flagged Etherscan assertion not adopted | 2cf0a65d920b904a4f4daa17f7d39f58d5585ee2970f5b102f72f5053cf658b7 |
| b01-site | discover/site — ORIGINAL hosted texture/CSP failure | d2c4d8dd9ae41cd75b3e6712fc92df91f011a33e13b77c6eb18c7171cc48ea24 |
| b01-assets | discover/assets — candidate assets and estimates, not shipped inventory | e2052b6f94178338f9eb6b41a4bbc9eef3071f275103652333baab9bf58c5767 |
| b02-import | trunk-import/import — source import and unchanged V1 baseline | 9910f4c7ba28c21a2c2891c88d75986c10446d92da7bdc17ecb13204d7cbda73 |
| b03-terms | repair-foundation/terms — initial undeployed V2 and local tests | c372c34114348cc5bbd2b9a124995263e0693a6f464fe25edab8b31180f34f08 |
| b03-judging | repair-foundation/judging — V1 exporter/validator and empty live snapshot | 81b16dd44355cd7f9c408af97f46a9fcd1d0406500298ab14a900ee55051fff7 |
| b03-verification | repair-foundation/verification — V1 compiler/explorer evidence | 686563565751ad33e9c50b21db0a9e2fea6743a9a544e8517a751b56c2880688 |
| b03-fork-flows | repair-foundation/fork-flows — seven local-fork lifecycle cases | f6b4b1cdc2dd3f38fce7f46e1e8c62cf4ad378e6fa3b30aa40aa700531661c4f |
| b03-snapshot | repair-foundation/snapshot — historical preservation inventory | 3e64ed67a44ceeeba357a1382f9799292579d7e6c79217b4999bdbf42d498e6d |
| b03-browser-probe | repair-foundation/browser-probe — tooling and baseline, not repaired-host acceptance | 867659afe83c57794774a49a4690a93ef0b943bcdaa38cd8672a220ec62bfa6d |
| b04-v2-review | repair-release-v4/v2-review — V2 nomination repair and invariant tests | 736c696aeb8a4d4e59436e4c46b23ad675f7d170b498780c457da3a90a359e68 |
| b04-judging-review | repair-release-v4/judging-review — versioned tool against pre-merge V2 | 84b809cd023d8669f1856902048e8ca30c2ca947b7054a4b89ff1e6fafc3ec9b |
| b04-migration-guard | repair-release-v4/migration-guard — preflight/runbook against pre-merge V2 | 824b0c9f62515e2a70faa0a663b8dbd297b6a538a6a2f37689e5ba38ced53e4e |
| b04-frontend-reconcile | repair-release-v4/frontend-reconcile — integrated closed web component | 072b5aadde7b738beb0e3c27cf39a25b07a6c52ea5dbda436ee1657d1e25d834 |
| b04-probe-adapter | repair-release-v4/probe-adapter — probe adapter; positive/negative controls on SITE | 62ab22842df7e38c1ee25e4931d14cb5d9b64372886b73e41deb8a8d04c04d2d |
| b05-publication | release-identity-v4/publication — SITE repository delivery, absent hosting | 3d5b21e7b2e5a3c9e9e74fff4bb63ad904a649ee09b997d147227f2ad9550bd9 |
| b06-scene-runtime | release-review-v4/scene-runtime — independent SITE design/CSP review | f3508ac7af77a6951779f75ef2c35132f0710c3f1877b36ec65facd4ea418ca5 |
| b06-wallet-flows | release-review-v4/wallet-flows — SITE mock wallet/purchase/race observations | 545f05353d9fe575ec31855d65f5f6053e24ba9d9f3c041d60ce475f637fbd55 |
| b06-asset-notices | release-review-v4/asset-notices — SITE licence inventory and gaps | 323a6e5c8e552a3ce4d2d8ef2a6f00214ba3d48e1af9ed719a58706ed498e025 |
| b07-desktop | release-perf-v4/desktop — SITE software-GPU runs, none qualified | d0a83f6d51266337d9375660b026438fafc589ccc71d835b90cd575c83241fac |
| b07-mobile | release-perf-v4/mobile — SITE DPR-1.5 diagnostics, crash and unexecuted repeats | 5c99cf127e3165c36fbf051393c3c21eaa10da777c4b801c698ff438963a15cf |
| b08-contracts | final-check-v5/contracts — FOUNDATION contract check, not final TRUNK | f6299cb84421b23e46b98dd4a0aad19f9ac9247bba3b6b6a8518bfe7522e2528 |
| b08-web | final-check-v5/web — FOUNDATION check; its browser run never started | 80852e96a30b9f0b1105f63e3bfcdeabf4d2d816616a46eb36e62d570692b537 |
| b08-hosted | final-check-v5/hosted — absent repaired host; ORIGINAL relayed-browser failures | 1f9842d866d3e8fd3007ba51a8836d63e0ce3302cd9622e6a0ca9b16e7263f56 |
| b08-handoff | final-check-v5/handoff — FOUNDATION/SITE audit, not final TRUNK | b7d5330d00e5d3af35743a932474d8b66704de702b57e44ba67d0d4cc5b58e7d |

The revision checks in paragraphs 2, 7–9 were performed for this report on exact TRUNK, except the explicitly labelled disposable pin experiment. They do not supersede missing independent review, hosted publication, mined lifecycle receipts or real-device acceptance. The accompanying .imd-responses.json answers each finding individually.
