**IMD CHRISTMAS TREE — partial delivery and release assessment, revised 2026-12-07**

The public preview is [IMD CHRISTMAS TREE](https://imd-christmas-tree-hang-an-ornam.imd.site/). Published contract and frontend source exist, and one contract is deployed on Ethereum Sepolia. **The requested working release is incomplete. End-to-end user behavior on the deployed instance is unproven: sales remain closed, the tree is empty, and there are no purchase, wish, referral, claim, settlement or refund receipts in the supplied evidence.** Mainnet has not been deployed. No new token was created.

The hosted fir fails the visual requirement. There are **two independent CSP barriers**: embedded texture fetches are blocked, and the shipped Basis transcoder requires JavaScript string compilation that hosting also blocks. Fixing only the fetches can leave the scene stuck loading. Further release blockers include a builder-defined refund policy that the owner cannot change, unmeasured full-scale browser chain loading, incomplete judging/export safeguards, missing software notices, and missing public source verification. Owner configuration alone cannot resolve these issues.

This revision corrects the delivery assessment and repair guidance. It does not publish replacement frontend bytes or change the contract. Evidence below distinguishes public reads, supplied browser observations, local/fork simulations, synthetic fixtures and new reproduction checks. Screenshots, workflow status and passing local tests do not establish completion of the goal.

**Release record.** These are the actual repositories and commits reached by the goal and its release child.

| Deliverable | Published record and status |
| --- | --- |
| Public HTTPS frontend | [imd-christmas-tree-hang-an-ornam.imd.site](https://imd-christmas-tree-hang-an-ornam.imd.site/) — reachable preview with the rendering defects described below. |
| Immutable site reference | CID `bafybeihrr76wpv4kekksr2ducquuewkgm3g3ujr6ye7bozzb5mdziwhc2u`; ENS `imd-christmas-tree-hang-an-ornam.identitymd.eth`. The HTTPS response still carries this CID. |
| Goal trunk | [identity-md-launches/goal-3682-build-imd-christmas-tree](https://github.com/identity-md-launches/goal-3682-build-imd-christmas-tree/tree/ee247f7891d4d1b1b3a5eee4537e09c3c67137cf), commit `ee247f7891d4d1b1b3a5eee4537e09c3c67137cf`. The first contract wave merged at `dca245e4a9c90f4ee52cb67c4eb853b4e41be63e`; the policy/accounting wave produced the final trunk commit. |
| Audited/adapted contract release | [identity-md-launches/launch-3683-workflow-contract-stage-context][contract-repo], commit `24fbec684328a125d429c4deaab18f66a049dbdc`. This is the source corresponding to the deployment; the earlier trunk is its predecessor. |
| Frontend release | [identity-md-launches/launch-3684-workflow-frontend-stage-context][frontend-repo], commit `c70d1ea9e5600008d8c06ba3ac62a03c170f699b`; app source in `web/`, published static export in `dist/`. |
| Contract address | `0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f`, Sepolia, chain ID **11155111**. **Unverified on Blockscout; no Sourcify source match; Etherscan verification status unconfirmed.** [Blockscout address][blockscout] · [Etherscan address][etherscan]. |
| Deployment | Transaction [`0x687c46cd08cccd75c41b62ad8fe30239e6c126189740c439eee1fec27dc28e1b`][deployment], successful in block **12,288,185**, hash `0x060feef05f56690823e5481958975cb129b7d87bf0d1733e5af8edeb9ca1f15c`. Creation was through a factory; the outer receipt's `contractAddress` is null. |
| Owner and permanent fee beneficiary | Both `0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9`. Administrative ownership can transfer; the fee beneficiary remains the constructor's initial owner. |
| ABI | [Hosted ABI][hosted-abi] and [pinned source ABI][source-abi], **89 entries**. Exact file SHA-256 `9891ef4a156fb9eea0e45f3ee051f706e98e35187adc09fef23137c6832abb32`. The handoff's canonical ABI hash is `7ac76394571a8564e821682a0bc65d562371b24b491bc5788d8ab7f42aa7fe02`; these are different hash conventions. |
| Workflow status | [Release workflow][workflow] reports `completed`, with contracts/frontend completed and validation `passed`. That validator checks HTTP/static assets, deployment data, ABIs and code existence. It does **not** execute JavaScript or exercise wallets or user transactions. Its status is not a functional-release verdict. |
| Mainnet | No mainnet address or deployment is delivered. The orchestration notes record the purchased one-deployment/one-site capacity as spent. |

The supplied explorer and conformance audits rebuilt the release with Solidity **0.8.30+commit.73712a01**, optimizer **200**, Cancun, metadata bytecode hash disabled. Runtime matched after resolving the three immutable beneficiary slots. A fresh read in this revision also returned **12,515 bytes**, SHA-256 `7e7ab9939de398d28207f78d8385bc98a9b9f9c3b3a4b938974982ebeba42527`. This reproducible bytecode correspondence is useful evidence, but it does not publish verified source on an explorer. Fresh explorer reads returned Blockscout `is_verified:false`, `name:null`; Sourcify HTTP 404 with `match:null`; and Etherscan HTTP 403. The goal's verified-address delivery remains open. Sources: `b07-explorer-verification`, `b07-contract-conformance`, [source][solidity], [Blockscout API][blockscout-api], [Sourcify lookup][sourcify].

**Observed live state remains prelaunch.** Read-only RPC checks in this revision used finalized Sepolia block **12,289,437**, hash `0xd3553bea3d582d074ab8de26605e23ea6b85860e49988ccce4c37f4ca5532aa2`. Both owner getters matched the address above. `launched=false`; ornaments, wishes, treasury, total claimable, deadline and settlement window were zero; judge, slot commitment and policy digest were unset; `failureRuleConfigured=false`. These are observed unset values, not proposed configuration. The [Blockscout counter endpoint][counters] returned `transactions_count:"0"`; factory deployment evidence is recorded separately above. No live user-flow transaction was sent during this revision. [PublicNode RPC][rpc].

**Contract behavior and economics.** The deployed source records ornament owner, kind, RGB color, slot and wish onchain. Slot IDs are **0–9999**, each sold at most once. Records have no transfer, edit, deletion, resale or relaunch function. Wishes are public and permanent, limited to **280 UTF-8 bytes**, which can be fewer than 280 characters. A free wish requires nonempty text. Free entry costs transaction gas but no ornament price. The first nonempty purchase wish becomes the address's judged entry if it has none; further ornament wishes are display text only. Source and local/fork coverage support these mechanics, with no populated live-tree demonstration. [Contract source][solidity]; `b05-slots-claims`, `b05-settlement-refunds`.

| Kind | Exact ETH price | Gift contribution with valid referrer | Gift contribution without valid referrer |
| --- | ---: | ---: | ---: |
| Bauble | 0.001 | 0.000600 | 0.000850 |
| Snowflake | 0.002 | 0.001200 | 0.001700 |
| Bell | 0.003 | 0.001800 | 0.002550 |
| Gift | 0.005 | 0.003000 | 0.004250 |
| Pepe | 0.008 | 0.004800 | 0.006800 |
| Light string | 0.012 | 0.007200 | 0.010200 |
| Decorative star | 0.020 | 0.012000 | 0.017000 |

Gas is extra; overpayment and underpayment revert. The IMD topper is not sold. With a valid direct referrer the payment becomes 25% referral credit, 60% gifts and 15% fee credit. The 10% founder and 5% operations portions share the specified beneficiary and are recorded as one 15% balance. Without a valid referrer, gifts receive 85% and the beneficiary 15%. A referrer must be a different address that already owns an ornament; zero, self and ineligible addresses receive nothing. There is no second referral level. Prior ornament ownership is an added eligibility condition chosen by the implementation. Address equality prevents same-address self-referral; it cannot detect one person controlling two wallets. Sources: `b05-splits-referrals`, `b07-contract-conformance`.

Purchases, settlement and refunds credit liabilities; `claim()` pays only its caller's entire credited balance. The external payment occurs after the debit, with all mutators guarded against reentrancy. A failed transfer reverts the debit. There is no administrative sweep or function to withdraw another participant's credit or gift contribution. Normal accounting is `contract balance = treasury + totalClaimable`; forced ETH can create inaccessible surplus, so equality is not claimed for arbitrary forced transfers. The supplied callback, rejection, isolation and invariant tests support these properties. They do not prove every possible execution or the actual beneficiary wallet's live receiving behavior. Sources: `b03-policy-and-accounting`, `b05-permissions-freeze`, `b05-slots-claims`, `b07-contract-conformance`.

**The failure/refund policy is a contract conformance blocker.** The goal required owner-selected and frozen failure/refund rules and prohibited inventing them. This deployment offers only an acknowledgement of one builder-defined policy. In a read-only `eth_call` using the real owner's `from` address at block 12,289,437, `setFailureRule(0)` returned `0x`; `setFailureRule(1)` reverted with `0x7e13df12`, the selector of `UnsupportedFailureRule()`. No setting was changed. The setter and all 89 ABI entries confirm there is no way to choose refund percentages, retained fees, the entry-shortfall threshold or record removal. [Setter and lifecycle source][solidity]; `b07-contract-conformance`.

The supported policy is:

- Refunds open at the deadline if fewer than **ten recorded wishes** exist; or after the judge declares a qualifying shortfall; or at `deadline + settlementWindow` if the round remains unsettled. The judge's shortfall declaration is trusted, without onchain proof of qualification.
- A buyer can recover only its recorded **gift contribution: 60% or 85%** of each purchase. The 15% fee and any 25% referral credit remain with their recipients. Thus **15%–40% of the purchase price is not refunded**, and transaction gas is extra. This is not a full purchase refund.
- `refund()` converts that caller's contribution into claimable credit; `claim()` withdraws it. Ornaments and wishes remain recorded. Settlement and refunds are mutually exclusive terminal outcomes. There is no refund/claim expiry.

The contract is not upgradeable. **Launch is blocked unless the requester explicitly adopts these exact fixed terms as an approved change to the original requirement. Otherwise a revised contract implementing the owner's chosen rules must be tested and redeployed.** A policy document cannot change this bytecode. No such adoption is evidenced. The same approval-or-redeployment boundary applies to the builder-chosen one-judged-wish-per-address rule, the fixed ten-entry shortfall threshold, prior-purchase referral eligibility and any other fixed term that the requester does not accept. Merely pressing the existing refund button should not be represented as choosing the substance of the rules.

Other fixed choices requiring clear review are the **366-day** maximum deadline delay, **365-day** maximum settlement window, 280-byte wish limit, first-purchase auto-enrollment, and permission for zero payout shares or a zero funded pool. Ten distinct winners are enforced, but ten positive monetary prizes are not. Judge/owner separation is checked at configuration and launch; later ownership transfer can make the frozen judge the administrator. The absence of an administrative withdrawal remains true, but continuing independence of the judge is not enforced. If continued separation is required, it needs a contract correction and redeployment. These limitations come from `b07-contract-conformance`; the release-stage additions are documented in [ADAPTATION.md][adaptation].

**Owner setup remains pending after those policy and release gates are resolved.** No real deadline, judge, payout schedule, scoring criteria or failure terms have been invented in this writeup.

| Owner action | What must be supplied or checked |
| --- | --- |
| Resolve fixed-policy conflict | Approve the exact supported policy and other fixed choices expressly, or commission the required replacement deployment. This precedes configuration. |
| Publish judging and failure terms | Actual criteria, eligibility, ties, handling of fewer than ten qualifying wishes, ranked payouts, settlement timing and refund consequences. Publish exact retrievable bytes; compute their SHA-256. No return is guaranteed. |
| `setDeadline(...)` | Owner-selected future UTC cutoff, encoded as Unix seconds; the existing deployment caps the delay at 366 days. |
| `setJudge(...)` | Actual nonzero judging authority, distinct from owner, pending owner and fee beneficiary at setup and launch. |
| `setWinnerSharesBps(...)` | Ten owner-selected positional shares totaling **10,000 bps**. The contract permits zeros; agree explicitly whether that matches the intended ten gifts. |
| `setSettlementWindow(...)` | Owner-selected positive interval, at most 365 days in this deployment. Settlement must occur before the exclusive end boundary. |
| `setFailureRule(0)` | Only after explicit adoption of the fixed policy above. This records acknowledgement; it offers no alternate policy. |
| `setJudgingPolicy(digest, URI)` | Hash the approved policy's exact bytes. The URI is optional in code, but an accessible published policy is required by the goal. |
| `setSlotData(version, digest)` | Commit the approved final slot/model data. The current release's values appear below; repairs that alter model metadata or slot bytes require a new digest before launch. |
| `launch()` | Read back all actual values, verify published policy and slot bytes, then sign with the owner's wallet only after the release gates pass. This freezes the settings irreversibly. |

The provided site has owner/judge controls, but the audit found incomplete form validation: decimal/NaN winner IDs can throw during `BigInt` conversion, and lifecycle reasons and full copyable configuration values need improvement. Simulation enforces contract guards for validly encoded calls; it does not make the forms complete. No private key is requested. Source: `b07-judging-export`, [application][app].

**The hosted 3D scene has a two-stage loading failure.** The app uses Three.js **0.181.2**, WebGL, GLTFLoader, OrbitControls and Raycaster, plus instanced ornaments, snow, warm lights, bloom, reflective materials, gifts and an IMD topper. Its tree is a spatial 3D fir mesh with woody branches and alpha-textured needle sprays, not a whole-tree flat image or stacked cone primitives. The supplied asset study inspected desktop/mobile-sized full, rear, branch and trunk views before release integration. Those were local software-rendered asset tests, not proof of the final hosted scene. Sources: `b04-licensed-fir`, `b06-desktop-load`, [scene source][scene].

The model is **Balsam Fir by vinish.dev**, licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), from the [creator's model page](https://vinish.dev/free-3d-models/conifers#balsam-fir). The bundled upstream source is **1,352,012 bytes**, SHA-256 `a0609f002e1603427765f3948b9fc891d5df4b16503a56df71ca4171d1b558b8`. Needles are texture detail on distributed mesh sprays; extreme edge-on close-ups reveal their surfaces. The final two GLBs use meshopt geometry compression and three embedded KTX2 images each. The unchanged release records are:

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| [LOD0 GLB][lod0] | 990,628 | `18de3e9e37b2b7f4c2a50b594a710fc5c1c9fffad4c57e3199470b2acf7fd7c1` |
| [LOD1 GLB][lod1] | 883,984 | `9f7c1e03450b99b310f8c301a12bcf23f466a68dda92918870f0fff98db3f2db` |
| [Slot file][slots] | 568,918 | `e8b16598b7864600bfb8335ce697cf065409d7954572bcf8b4aa48b835aadec7` |

Fresh HTTP retrieval confirmed the hosted policy includes:

```text
script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval';
connect-src 'self' https: wss:;
worker-src 'self' blob:;
```

First, GLTFLoader fetches the six embedded KTX2 images through `blob:` URLs. `connect-src` lacks `blob:`, so these fetches fail. The supplied desktop and fixture runs saw six texture failures and pale, untextured cards; needle alpha and bark detail were missing, with bloom washing out the foliage. Second, if the fetch barrier is removed, the shipped Basis/Emscripten embind glue constructs JavaScript functions dynamically in `newFunc`/`craftInvokerFunction`. `script-src` lacks `'unsafe-eval'`, so that code is also blocked. `'wasm-unsafe-eval'` permits WebAssembly compilation, **not JavaScript string compilation**. The hosting study's blanket assertion that this Basis transcoder was allowed by the policy was incorrect. Its own separate statement that `new Function` was blocked identified the incompatible capability. [Hosted transcoder][basis-js], [W3C CSP string-compilation and WebAssembly rules](https://w3c.github.io/webappsec-csp/#can-compile-strings); `b02-imd-hosting`, `b06-desktop-load`, `b06-fixtures-measure`.

The revision independently reproduced the second mechanism using the exact hosted JS/WASM: JS SHA-256 `8478b5b6d6b74e7d3082b89f6417321d8d1dc0307f2b30d4484bb11b441696a1`, WASM SHA-256 `6cf17dc889352c42e9acf8897107978d127005fe3386c36a0e3845e27967630a`. A Node VM with string code generation disabled failed with `EvalError: Code generation from strings disallowed for this context`, at `newFunc` column **30364**, then `craftInvokerFunction` column **32979**. With string generation allowed, the same files initialized and decoded all three LOD0 images to RGBA: bark 512×512, normal 512×512, needles 1024×256. This is a controlled decoder test, not a browser performance or hosted repair test. The browser attempted for this revision exited with **SIGTRAP before navigation**, so no new browser screenshots or load-time claims are made here.

| CSP comparison | Evidence and result |
| --- | --- |
| Original hosted policy | Supplied desktop/fixture browser runs: blocked blob texture fetches, scene geometry ready but fir untextured. The revision rechecked the policy and shipped files. |
| Add only `blob:` to `connect-src` | Independent revision review: four workers threw `EvalError` for forbidden string compilation; `window.__tree.slots` stayed unset and the page remained loading beyond 100 seconds. The earlier fixture campaign also timed out at 120 seconds without diagnosing this second barrier. The decoder test above independently reproduces its mechanism. |
| Add both `blob:` and `'unsafe-eval'` | Independent revision review: scene ready in 12.4 seconds, zero console errors, texture count 20 and a green needled fir with brown trunk. This was an intercepted HTML response in the reviewer's browser, **not a change to public hosting**, and was not rerun here. |

**The earlier proposed fixes—same-origin KTX2 URLs or direct decoding of embedded bytes—are insufficient by themselves.** They can bypass the first barrier while still invoking the incompatible transcoder. A complete repair must address both requirements. Options to evaluate are: a hosting-served policy that permits both blob fetches and this transcoder's dynamic JavaScript; a rebuilt and tested transcoder without dynamic code generation plus an allowed texture-loading path; or a texture representation/load path needing no incompatible transcoder. A native compressed-texture approach needs device-format coverage and fallback tests. Switching solely to ordinary raster textures would need an explicit assessment against the compressed-texture requirement. None of these repairs has been shipped. An HTML meta tag cannot relax the host's enforced header. Publish any replacement assets/decoder and hashes, regenerate slot metadata commitments if model bytes change, and rerun the actual hosted checks before claiming the fir is fixed.

**Tree LOD exists but is ineffective at the default overview and closer.** Source inspection and GLB parsing in this revision confirm LOD1 starts at distance **22 from the tree origin**, while the initial camera `(0, 6.2, 17)` is about **18.1** from that origin. OrbitControls' approximately 17-unit distance to its target is a different measurement. Every sampled overview and close-up in the supplied six-run campaign selected LOD0. LOD1 is reached only farther out; its presence is not evidence of an optimized opening view. [Scene source][scene]; `b06-fixtures-measure`.

| Tree mesh | LOD0 triangles | LOD1 triangles |
| --- | ---: | ---: |
| Trunk and woody branches | 7,016 | 7,016 |
| Needles | 11,840 | 4,010 |
| Natural seed cones | 12,960 | 6,480 |
| Total | **31,816** | **17,506** |

The saving is **14,310 triangles** when LOD1 is selected. Both GLBs are loaded up front with `Promise.all`; both embed identical image payloads of **55,221 + 317,535 + 145,694 = 518,450 bytes**, confirmed by per-image hashes. LOD1 adds 883,984 file bytes despite not being used in the measured views; its observed wire transfer was 885,489 bytes, about 23% of the measured 3.92 MB initial transfer. This repeats textures as well as retaining the full trunk. Tree LOD tuning, shared textures/deferred loading and genuine overview transitions need measurement. Ornament LOD is a separate mechanism: the 10,000-fixture close-up increases scene triangles substantially, as below. These observations do not mean LOD1 can never be selected.

**Slot geometry and interaction are implemented, with remaining checks.** The released slot file is version **1**, using array index as the contract ID. Each row has nine finite values: branch contact XYZ, ornament-center XYZ, and Euler XYZ rotation. The coordinate system is right-handed glTF, +Y up, metres, tree base at the origin; centers hang 55 mm below contacts. The supplied slot audit regenerated the file and both GLBs identically and measured every contact within **0.515008 mm** of a woody triangle at both tree LODs. Source: `b07-slot-data`.

The current file would be committed as `setSlotData(1, 0xe8b16598b7864600bfb8335ce697cf065409d7954572bcf8b4aa48b835aadec7)` **only if these final bytes are approved and retained**. The live commitment remains unset. The browser hashes the slot file and blocks buying if it does not match the contract; it does not independently hash each GLB before decoding even though the slot metadata lists their hashes. A model change needs a verified matching model/slot release before launch. Frozen slot data must not be silently replaced.

The smallest center separation is **21.396028 mm**; **23,272** pairs are closer than 40 mm. The 40 mm threshold was an audit criterion, not a goal requirement. It signals crowding rather than automatically invalidating all 10,000 slots. The generator sorts before rounding, so serialized ties need not retain yaw order; array indices remain authoritative. Test actual ornament intersections and picking around crowded branches after textures load. In 20 targeted 10,000-fixture clicks, desktop returned the targeted slot 11 times; nine differences were not resolved by ray-distance logging. Mobile returned the target 18 times; the other two were proven foreground occlusions. Do not equate every occluded target with a picking bug. Direct slot entry remains necessary. Sources: `b06-fixtures-measure`, `b07-slot-data`.

Hosted desktop observations confirmed orbit, wheel zoom, slot preview and branch focus. The selected red preview does not increment the live purchase counter. Search supports slot numbers, owner addresses and wish substrings; accepting alphabetic searches is intended. Find My Ornament requires a connected wallet. Mocked confirmed ornaments displayed owner/wish/explorer details and escaped HTML as text. Real populated-tree detail cards, Find My Ornament and purchase persistence still lack live receipts. Invalid Hang slot values are disabled; the prelaunch reason can obscure the more specific input error, and Find lacks a distinct numeric out-of-range message. The emulated mobile fixture panel covers much of the lower tree. Sources: `b06-desktop-load`, `b06-shared-state`, `b06-wallet-flows`, `b06-fixtures-measure`.

**Labelled fixture measurements cover rendering, not 10,000 onchain reads.** The following numbers are copied from `b06-fixtures-measure`, which tested the public URL on 2026-12-07 in headless Chromium **159.0.8154.6**, Playwright **1.65.2**, **SwiftShader software WebGL**. Desktop was 1440×900, DPR 1; mobile was touch-emulated 390×844, requested DPR 3 capped by the app at 1.75. Each run used a fresh context and cleared cache. They are neither physical-phone nor GPU performance results. All six had the texture failures above. Frames per phase were only 4–12; the reported p95 is consequently coarse.

| Synthetic ornaments / viewport | Load event / scene ready (s) | Transferred bytes at ready | Orbit median / p95 (ms) | Orbit calls / triangles | Close-up median / p95 (ms) | Close-up calls / triangles | JS heap MB, performance.memory / CDP |
| --- | --- | ---: | --- | --- | --- | --- | --- |
| 0 / desktop | 1.10 / 5.9 | 3,922,053 | 947 / 1392 | 50 / 47,442 | 5243 / 5867 | 20–23 / 34,486–34,522 | 20.5 / 11.5 |
| 0 / mobile emulation | 1.06 / 11.2 | 3,920,051 | 1579 / 1879 | 50 / 47,442 | 5831 / 5990 | 26 / 34,558 | 15.2 / 10.5 |
| 100 / desktop | 1.39 / 13.7 | 3,921,458 | 931 / 976 | 57 / 53,166 | 4966 / 5421 | 27–30 / 59,562–59,598 | 19.3 / 10.6 |
| 100 / mobile emulation | 1.55 / 7.2 | 3,921,300 | 903 / 917 | 57 / 53,166 | 5718 / 6469 | 33 / 59,634 | 15.2 / 10.5 |
| 10,000 / desktop | 1.85 / 6.7 | 3,920,697 | 1395 / 2759 | 57 / 618,862 | 4385 / 4426 | 30–31 / 2,525,866–2,525,878 | 23.1 / 13.3 |
| 10,000 / mobile emulation | 1.36 / 6.0 | 3,923,416 | 1217 / 1251 | 57 / 618,862 | 4896 / 4943 | 33 / 2,525,902 | 16.1 / 10.3 |

“Ready” means slot data and the requested instance count were present, not that textures succeeded. Wire bytes are CDP `encodedDataLength`, recorded three seconds after scene readiness; they exclude uploads and do not measure GPU memory. Heap measurements are not GPU memory either. The fixture banners explicitly label **synthetic ornaments, not chain state**; the live counter stayed zero. The `#fixture=10000` route supplies scene instances using `fixtureOrnaments(n)` and reads the same empty contract as ordinary navigation. It does not test downloading 10,000 onchain ornament records. The separate `b06-mobile-load` item failed to start its browser and produced HTTP-only observations; it contributes no mobile rendering result. The successful emulated measurements above come from the distinct fixture item. A post-repair real desktop/mobile GPU campaign, including branch close-ups and WebKit coverage, remains pending.

**The full-tree read path is structurally expensive and unproven at capacity.** Paged getters allow a serverless read design, but the current client is not an incremental implementation. In [chain.ts][chain], `pageAll` awaits `ornamentsPage(start, 100)` sequentially; `readTree` repeats the entire ornament history each refresh. In [App.tsx][app], `setInterval(refresh, 24000)` has no in-flight guard, and each completed tree result triggers a complete rebuild of the instanced ornament meshes. There is no unchanged-count shortcut or incremental append path. Reads within a refresh use one head-minus-two block number; this is a confirmation convention, not finalized state or a guarantee that independent browsers show the same height simultaneously.

The revision exercised the published `pageAll` function with synthetic reader responses: counts 0, 100 and 10,000 made respectively **0, 1 and 100** page calls. For 10,000, offsets ran from 0 to 9900 in steps of 100. At a **simulated 300 ms per-page response delay**, the first full read finished at **30.16 s**, while the unchanged 24-second interval began another at **24.00 s**. Peak simultaneous full reads was **two**, totaling 200 page calls; the second finished at 54.13 s from the initial start. This is a source-level mock reproducing overlap, not a populated browser/RPC load benchmark. Three fresh empty-page PublicNode calls here took **0.106, 0.131 and 0.123 s**; the reviewer's approximately 0.29 s latency was not reproduced in this network probe. Empty-result latency does not establish populated-page throughput or eliminate the overlap mechanism.

ABI encoding with the shipped ABI gives a 100-record result of **22,464 bytes** with empty wishes and **51,264 bytes** with 280-byte wishes. In a simple JSON-RPC response these become **44,966** and **102,566 uncompressed JSON bytes**. Across 100 pages that is approximately **4.50–10.26 MB per full refresh**, before other state reads. These are calculated payload sizes, not measured compressed network transfers. JSON batching cannot make sequentially awaited page calls concurrent. Public RPC throttling, latency, call-gas caps and fallback retries can extend refresh times further; repeated full mesh rebuilding adds client work.

Supplied EVM tests filled 500 slots on a fork and 10,000 on a fresh local deployment, but they did not measure the browser's 100-call read path. The audited multi-page browser export used 112 **wishes**, not 10,000 ornaments; it must not be recast as a full-tree throughput test. **Gate launch on a measured populated 10,000-ornament browser read through the actual reader**, using a separate test deployment/fork and realistic RPC transport, with empty and maximum-length wishes, refresh overlap, bytes, provider limits and two-browser reconciliation recorded. An incremental read with guarded refreshes, bounded retry/backoff, unchanged-state handling and reorg recovery should be evaluated, then measured as well. The rendering fixture table cannot close this gate.

**What was exercised.** Counts below are separate campaigns, not additive proof scores. Earlier contract suites overlap later suites. “Fork” means local simulated execution against a snapshot, with test settings and impersonated callers; it does not mean transactions were mined on Sepolia.

| Evidence class | Result and practical limit |
| --- | --- |
| Local contract source tests | Final release audit: **73 passed**, zero failed/skipped, seven suites. Baseline `b01-tree-contract` had 14 tests; repaired trunk `b03-policy-and-accounting` had 18 including its invariant. These earlier counts are superseded, not additional final-release tests. |
| Fork splits/referrals | `b05-splits-referrals`: **13/13**, block 12,289,147. All seven prices, exact splits, invalid/self referrals, no second level, claim accounting and fuzzed mixed purchases. No live sends. |
| Fork permissions/freeze | `b05-permissions-freeze`: **5/5**, block 12,289,153. Missing-term and unauthorized calls, frozen settings, owner fee-only claim and immutable beneficiary through ownership transfer. Temporary fork settings only. |
| Fork slots/claims plus local capacity | `b05-slots-claims`: **15 fork tests** at block 12,289,155, plus **two fresh local tests**. Same-block ordered slot contention, bounds, wish limits, readback, callbacks, rejected delivery and claim isolation. The fork filled 500 slots; local EVM state filled 10,000 and rejected 10,000 repeat sales. Not a browser benchmark or mempool race. |
| Fork settlement/refunds | `b05-settlement-refunds`: **5/5**, block 12,289,075. Free/paid entries, judge-only ordered winners, duplicate/invalid IDs, claims, recorded-entry shortfall, declared shortfall and timeout. All terms and time advancement were simulated. |
| Frontend source/local browser evidence | Child validation reports 27 unit tests, 29 browser-flow checks and eight fixture checks passing; the browser flows use a mocked wallet. `b07-slot-data` and `b07-licences-setup` independently reran 27 unit tests and reproduced assets. Local preview success did not reproduce the hosted CSP. |
| Hosted live reads | Desktop loaded actual Sepolia state with purchases/free submissions disabled. `b06-shared-state` reconciled two contexts at blocks 12,289,195, 12,289,200, 12,289,202 and 12,289,213 **for the empty tree only**. Reloads and seeded fake storage did not invent purchases/wishes. |
| Hosted RPC failure injection | `b06-shared-state`: aborting PublicNode fell back to ethpandaops; aborting all three RPCs displayed a retry error without invented state. Failed first endpoint was retried each cycle. This is controlled network-failure evidence, not an uptime guarantee. |
| Hosted page with mock wallet/RPC | `b06-wallet-flows`: switch/add/switch chain flow, price/calldata, user rejection, taken-slot preflight and clearing a slot during preflight, safe wish text and pending-record reload. Every attempted mock send was refused. No successful real signature, purchase or replacement transaction resulted. |
| Export mocks | `b07-judging-export`: 112 mixed free/paid wishes, repeatable digests and canonical-block replacement rejection; incomplete-page acceptance **failed**. Details below. |
| New revision checks | Hosted policy/files; exact Basis decoder restriction/control; parsed GLB geometry/duplicate textures; source-level paging/overlap and ABI payload calculations; finalized RPC state/refund setter simulations; explorer statuses. Browser attempt failed before navigation. These are not new live user transactions. |

**A Sepolia rehearsal is still required before mainnet.** The smallest useful live rehearsal should use a **separate test deployment with a test owner and explicitly labelled test terms**, because launching the existing owner-controlled instance would freeze that owner's real terms. Obtain public receipts for configuration/launch, an initial no-referrer purchase, a purchase using that eligible referrer, a free wish, a competing purchase of the same slot (one success and one failed/rejected path), referral and fee claims, and two independent browser reads/reloads agreeing on the purchased slot and wish. Record wallet rejection without claiming a receipt for it. Include a replacement/cancellation and pending reload if those flows are claimed as exercised.

For successful judging, record at least ten distinct test entries including free entries, an export tied to its canonical block and published test rubric, reviewed result IDs, settlement and winner claims. Refund and successful settlement are exclusive in this single-round contract: a **second test round on another deployment** is needed to exercise a failure/refund branch with real receipts as well. Local forks can retain coverage of all boundary combinations, but those counts must remain labelled as simulations. Also validate the actual beneficiary wallet's receiving configuration before a real fee claim; the conformance audit observed a delegation indicator at that address and its EOA fixture did not establish receiving compatibility. No test owner, private key or deployable stand-in is supplied here; this is the missing execution plan, not completed evidence. Sources: `b07-contract-conformance`, `b07-judging-export`.

**Swarm judging is a manual handoff, with important gaps.** `b02-swarm-judging` found no dedicated public contest-selection API. General IMD research/oracle services may be applicable, but that was an inference and no paid selection request was exercised. The delivered page links to [IMD Launch](https://explorer.imd.fun/launch) for manual submission. No live Swarm job ID, ranked result or settlement exists for this tree. Turnaround, contest suitability, neutrality, appeals and a successful result are not guaranteed by the supplied research; its dated request pricing should be rechecked before ordering.

The export is UTF-8 JSON with chain ID, contract, block number/hash, deadline, `afterDeadline`, policy digest/URI, ordered `{id,text}` wishes and a wish-list SHA-256; the UI also displays the whole-file SHA-256. It includes free wishes that have no ornament. It omits author, purchase, price, referral and slot signals from the judging file. IDs are **wish IDs, not slot IDs**; the early platform study's slot-based example would omit or misidentify free entries and must not be used. The contract's public data can still be correlated externally, so omission does not enforce blind judging. Source: `b07-judging-export`, [export implementation][chain].

The export audit's good mock returned all 112 entries, including 56 free authors with no ornaments. Both repeat downloads were identical. Hash-pinned reads with `requireCanonical` and a final canonical check refused replacement blocks. Its adverse mock advertised 112 wishes but returned only one of the final 12; the browser nevertheless exported **101 records with a valid digest**. A digest proves those bytes, not completeness. Page lengths, total count and offset-derived IDs must be checked before an export is accepted. Until repaired, independently compare the complete set and count to a second canonical read; do not settle from an unchecked download. The live empty instance cannot demonstrate complete populated export.

The remaining manual procedure is concrete but **not yet rehearsed**:

1. Publish the owner's actual eligibility/scoring/tie/shortfall rules and approved economic terms, and verify their exact bytes against the frozen policy digest.
2. After the cutoff, take a canonical confirmed snapshot of the launched contract; verify the timestamp, launch state, deadline, settlement end, shares and wish count. Validate every page and every wish ID, including free entries without slots. Pin the export by file hash/CID and retain its block hash.
3. Submit that pinned ID/text file and the frozen rubric through a supported IMD request/manual form. Preserve the submitted input digests and resulting job/submission ID. Ask for ten distinct wish IDs in payout order, with reviewable reasons under the rubric, or an explicit shortfall result. The current UI's general Launch link alone is not a tested submission specification.
4. Review the returned IDs, eligibility, uniqueness, order and rationale against the exact input and policy; record reviewer signoff and result hash. Purchases/referrals must supply no judging advantage. The contract does not verify scoring or Swarm provenance.
5. Before timeout, the frozen judge calls `settle(uint256[10])` only for an accepted ten-ID result, or the supported shortfall path if applicable. Retain the receipt and reconcile winner credits; each winner claims its own balance. Follow the actual adopted failure policy if no acceptable result arrives.

**Hosting and publication limitations.** Static assets, decoder files, slot data, ABI and deployment manifest are bundled under the site; reads use keyless HTTPS RPCs and writes use the visitor's wallet. There is no mandatory private application server. The published RPC list is PublicNode, ethpandaops and Sentio on Sepolia. PublicNode worked in supplied hosted browser reads; ethpandaops served the forced-fallback run. Tenderly passed separate origin/HTTP probes but is not in this client's fallback list. CORS success for a small read is not proof of sustained 10,000-record capacity or historical availability. Sources: `b02-imd-hosting`, `b06-shared-state`, [runtime manifest][manifest].

The actual hosted **CSP incompatibility affects both blob texture fetches and Basis JavaScript compilation**, despite allowing WASM and blob workers. Same-origin decoder delivery is necessary but insufficient. Supplied release checks confirmed GLB `model/gltf-binary`, WASM `application/wasm`, and GLB range delivery; those supersede the earlier study's untested MIME questions. The gateway served `cache-control: public, max-age=60`, including static assets; this revision rechecked that value on HTML. No export-size, bandwidth or uptime guarantee was found in the supplied study. Its 100 MB imported-site-repository limit is not a proven static-export ceiling. Alternate name/gateway probes had TLS failures, 404s or 429s; use the tested `imd.site` URL above rather than assuming every ENS/IPFS gateway is reachable. A replacement static release has a new CID and must be checked under the actual served headers. Sources: `b02-imd-hosting`, `b06-desktop-load`, `b07-licences-setup`, [workflow][workflow].

**Licences and setup are only partially delivered.** The model's creator, source link, CC BY 4.0 link and modification notice are present in the hosted footer and frontend source. The upstream model and embedded textures were assessed as redistributable under that grant; source attribution and changes must be retained. The model study is not a grant for assets on the three visual reference websites. Sources: `b04-licensed-fir`, `b07-licences-setup`.

The licence audit found missing bundled copyright/licence notices for shipped software, including Three.js, React, viem/wagmi, Coinbase Wallet SDK, Basis Universal, meshoptimizer, KTX parsing and Zstandard components. Neither released repository has an overall first-party licence file; Solidity uses MIT SPDX headers and vendored forge-std includes its MIT/Apache texts. Exact decoder toolchain/subcomponent provenance also remains incomplete. Publish the appropriate first-party terms and a generated third-party notices file in source and static export, preserving applicable NOTICE texts and model attribution. This writeup does not claim that public GitHub access resolves those omissions. Source: `b07-licences-setup`.

For reproduction, use the exact commits in the release table. The supplied clean-build audit used Node **22.23.2**/npm **10.9.8**; the locked tests require Node `^22.12.0 || ^24.0.0 || >=26.0.0`. In the frontend checkout's `web/`:

```sh
npm ci
npm run slots
npm run typecheck
npm test
npm run build
npm run preview
```

The supplied audit reproduced **all 15 hosted files** including the manifest. `npm run slots` produces the two GLBs and versioned slot file; `npm run build` emits `dist/` and `imd-deployment.json`. The app takes deployment values from `web/deployment/handoff.json` and `network.json`; presentation constants are in `web/src/config.ts`. Serve `dist/` over HTTP(S) to preview; use `#fixture=0`, `#fixture=100` or `#fixture=10000` only for labelled synthetic scenes. A local preview without the hosted CSP does not close the rendering gate. [Frontend README][web-readme].

For the contract checkout, provision and verify Solidity **0.8.30** before offline Foundry commands. The native Linux compiler used by the supplied audits had SHA-256 `f3e987dc6ecebd4bd350c48edcbc320b46cf9e3109bd3fc3d88f1acaf4c428f7`, checked against the [official compiler manifest](https://raw.githubusercontent.com/ethereum/solc-bin/gh-pages/linux-amd64/list.json). Then use an explicit installed compiler path if the default cache lacks it:

```sh
forge build --offline --use /path/to/verified/solc-0.8.30
forge test --offline --use /path/to/verified/solc-0.8.30
```

These commands were run in the supplied audits with Forge 1.9.0; this revision did not rerun those 73 tests. Dependencies for the Solidity tests are ordinary vendored files. Frontend source rebuilds need the lockfile's npm packages available; a lockfile alone is not an offline dependency bundle. The committed `dist/` is the ready-made static export. Playwright and its browser are separate prerequisites for the documented browser commands; [the README][web-readme] gives `IMD_PLAYWRIGHT=<installed playwright index.mjs>` for the flow/performance and mock review scripts. Provisioning instructions and runtime notice bundling still need to be completed in the published source. No deployment/signing command or private key is needed to inspect this release.

**Outstanding release gates, in practical order.** These are unresolved work, not claims that this report repaired production.

1. Resolve the fixed failure/refund and other builder-defined rules with the requester. If they are not adopted explicitly, implement the chosen terms and redeploy; the current setter cannot supply them.
2. Repair **both** CSP barriers, publish compatible assets/decoder or secure host-supported policy, update hashes/slot metadata as necessary, and verify green textured needles, bark and alpha cutouts under the real public origin. Rerun desktop/mobile overview and close-ups, error capture and all three fixture sizes. Revisit tree LOD selection, duplicated textures and ornament close-up cost.
3. Measure a 10,000-ornament browser **chain** load, including large wishes, repeated refreshes, RPC fallback and two-browser persistence. Prevent overlapping or stale full refreshes and avoid needless full instance rebuilds. Keep those measurements distinct from synthetic scene fixtures and EVM storage tests.
4. Repair export completeness and owner/judge form errors; establish and rehearse the manual Swarm submission/result review with pinned inputs and approved criteria. Record actual job/result identifiers when it runs.
5. Publish missing project/dependency notices and finish reproducible setup prerequisites. Verify source on a public explorer and link the readable source match beside the address.
6. Complete the separate Sepolia live rehearsal and receipt record above, then consider mainnet deployment capacity and the owner's actual frozen configuration. Reconcile all final source, ABI, asset and deployment references before enabling sales.

**Evidence record and orchestration outcome.** The writeup uses all 19 handed results. Their SHA-256 values were checked against the supplied pins in this revision. Identifiers below refer to the supplied batch records, not promised public download URLs; the material conclusions and measurements used from them are reproduced above. These records are distinct from the public source and live URLs linked throughout.

| Input identifier | Logical batch/item | SHA-256 |
| --- | --- | --- |
| b01-tree-contract | contracts-core/tree-contract | `5d8d73df27f8c08587e276c00b8cf56f54bd34d9b22238fd581930ec70632f30` |
| b02-imd-hosting | platform-limits/imd-hosting | `e61f75c53c93c77510d97e2eb2b6fa9609c0bcfda34c867598383d00571f6ddf` |
| b02-swarm-judging | platform-limits/swarm-judging | `48b7d1fa75b6d4f526307f74360ef3b275520923943c91325af5e9353244bc94` |
| b03-policy-and-accounting | contract-launch-repair/policy-and-accounting | `ce6b5b3c683af843c25bfcbf6d408b9318e028d7598a3d9500d1da97c8d73132` |
| b04-licensed-fir | fir-asset-evidence/licensed-fir | `d142dde2a975204557b77dfbb1258a00aff849c00ddbbcf893da135164b80b43` |
| b05-splits-referrals | release-fork-checks/splits-referrals | `d042251f06f6fa498bb72ab131316890cd9492065ef56f4303547ee9128d9d99` |
| b05-permissions-freeze | release-fork-checks/permissions-freeze | `d9f256012532d4102b5eeb538bfda044ae66a6a642d1cae8b433b53fed64410f` |
| b05-slots-claims | release-fork-checks/slots-claims | `c364144e6491d8af9291b9761aec2d7545db3a526e5cfe4e2b8cb18c20da4a1c` |
| b05-settlement-refunds | release-fork-checks/settlement-refunds | `67b4e7abb0d41f400cb5e81885028f904485f010fa1df39cb090fc46e5702e8f` |
| b06-desktop-load | release-site-checks/desktop-load | `74c3869c53a0b658147a7c0417e4f5901ed8d36a858376e44bb941791c8db935` |
| b06-mobile-load | release-site-checks/mobile-load | `ac8f5050900e07afa47248f16ecc17a5d5d81a1dce2a396675e405d4772209fc` |
| b06-fixtures-measure | release-site-checks/fixtures-measure | `8ee0057d31703982a42966852b60685fdc68566602b0b8723470e1a4e864d239` |
| b06-shared-state | release-site-checks/shared-state | `639ec4626f3af9891aa3ccfd3d3d23191ed586ced505d0dffa40ceb11813b87a` |
| b06-wallet-flows | release-site-checks/wallet-flows | `86e0bc86bfed939a1d1d4df5682b356f873f68783a703bb6229310d0d03f526c` |
| b07-explorer-verification | release-audit/explorer-verification | `266e215daf2b0ec4f7e61f3b6112f9d50cd4f15efb597342721a362f1d77c5e0` |
| b07-slot-data | release-audit/slot-data | `b20c69ba1d5c525c572c0dd4f041097049b0ae715cde9642e5ba98481504c875` |
| b07-licences-setup | release-audit/licences-setup | `94696bf2611610e9c350bf8b0ebb18258874f262d7fde69b1faf6393d5326420` |
| b07-judging-export | release-audit/judging-export | `0f3fe02b44c27cd2c971e82dc0cfb2a16569e591a8ed6a087fd6018083a5fc64` |
| b07-contract-conformance | release-audit/contract-conformance | `3ab74cd3cae52a63a9251b13c5a553825dda98fde3a7291fdb39fec8c64c5aa8` |

The supplied goal record has five episodes and seven settled batches, with **19 accepted items**: contracts-core 1, platform-limits 2, contract-launch-repair 1, fir-asset-evidence 1, release-fork-checks 4, release-site-checks 5 and release-audit 5. The accepted research reports include failing product checks; acceptance of a report is not acceptance of product behavior. The two code waves merged into the named trunk; the release child produced the adapted contract and separate frontend repositories. Earlier proposed frontend waves were refused, so no successful code from those proposals is claimed. The final record also flags the explorer-verification result's source check; this revision independently corroborated its central unverified/missing-match findings.

Each actual batch covered one item-sized responsibility: contract project/tests; one hosting or judging question with cited results; contract policy/accounting repair with regression evidence; a licensed fir assessment; one fork-test area with assertions/results; one hosted-browser area with observations; or one release-audit area with source/evidence and gaps. No new batch is spawned by this writeup. The final supplied goal record names `write`, not a new `decide` path. The terminal decision is recorded here as one object in the reference schema; it closes orchestration for a partial-delivery report and does not declare the product ready:

```json
{"notes":"Write up the 19 landed results and published trunk/release commits. Delivery is partial: hosted texture loading has two CSP barriers, fixed refund terms require explicit adoption or redeployment, full-scale browser chain reads and live user flows remain unproven, and judging, notices and explorer verification remain open. No new batches or transactions are authorized by this writeup.","finish":true}
```

[contract-repo]: https://github.com/identity-md-launches/launch-3683-workflow-contract-stage-context/tree/24fbec684328a125d429c4deaab18f66a049dbdc
[frontend-repo]: https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/tree/c70d1ea9e5600008d8c06ba3ac62a03c170f699b
[solidity]: https://github.com/identity-md-launches/launch-3683-workflow-contract-stage-context/blob/24fbec684328a125d429c4deaab18f66a049dbdc/src/ImdChristmasTree.sol
[source-abi]: https://github.com/identity-md-launches/launch-3683-workflow-contract-stage-context/blob/24fbec684328a125d429c4deaab18f66a049dbdc/docs/abi/ImdChristmasTree.json
[adaptation]: https://github.com/identity-md-launches/launch-3683-workflow-contract-stage-context/blob/24fbec684328a125d429c4deaab18f66a049dbdc/ADAPTATION.md
[scene]: https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/blob/c70d1ea9e5600008d8c06ba3ac62a03c170f699b/web/src/scene/TreeScene.ts
[chain]: https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/blob/c70d1ea9e5600008d8c06ba3ac62a03c170f699b/web/src/chain.ts
[app]: https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/blob/c70d1ea9e5600008d8c06ba3ac62a03c170f699b/web/src/App.tsx
[web-readme]: https://github.com/identity-md-launches/launch-3684-workflow-frontend-stage-context/blob/c70d1ea9e5600008d8c06ba3ac62a03c170f699b/web/README.md
[workflow]: https://api.imd.fun/workflows/bfa5c64c-b1d3-4310-b732-cc4a512444f3
[manifest]: https://imd-christmas-tree-hang-an-ornam.imd.site/imd-deployment.json
[hosted-abi]: https://imd-christmas-tree-hang-an-ornam.imd.site/abi/ImdChristmasTree.json
[basis-js]: https://imd-christmas-tree-hang-an-ornam.imd.site/basis/basis_transcoder.js
[lod0]: https://imd-christmas-tree-hang-an-ornam.imd.site/models/balsam-fir-lod0.glb
[lod1]: https://imd-christmas-tree-hang-an-ornam.imd.site/models/balsam-fir-lod1.glb
[slots]: https://imd-christmas-tree-hang-an-ornam.imd.site/slots/slots-v1.json
[etherscan]: https://sepolia.etherscan.io/address/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f
[blockscout]: https://eth-sepolia.blockscout.com/address/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f?tab=contract
[blockscout-api]: https://eth-sepolia.blockscout.com/api/v2/addresses/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f
[counters]: https://eth-sepolia.blockscout.com/api/v2/addresses/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f/counters
[sourcify]: https://sourcify.dev/server/v2/contract/11155111/0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f
[deployment]: https://eth-sepolia.blockscout.com/tx/0x687c46cd08cccd75c41b62ad8fe30239e6c126189740c439eee1fec27dc28e1b
[rpc]: https://ethereum-sepolia-rpc.publicnode.com
