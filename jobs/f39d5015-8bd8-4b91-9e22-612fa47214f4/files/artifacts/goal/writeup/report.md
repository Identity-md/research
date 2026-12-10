**IMD CHRISTMAS TREE V3 — delivery and revision report, 10 December 2026.** The requested production upgrade is incomplete. Published V3 contract source, an ABI, protocol codecs and fixture-tested aggregation exist. A confirmed Ethereum mainnet release, the updated existing website, and the production judging adapter have not been delivered in the evidence available for this report. All four reviewer reproductions hold. Keeping sales disabled protects the intended round; it does not satisfy the separate deployment, website or implementation requirements.

| Deliverable | Verified disposition |
| --- | --- |
| Source repository and merged commit | Published; pinned below. |
| Paid-wish V3 contract and ABI | Source present; locally rebuilt and tested in this revision. ABI matches compiler output. |
| Ethereum chain-1 deployment | Outstanding. The release child is executing; no confirmed address, creation transaction or deployed-source verification is published in its result. |
| Existing IMD-hosted site | Still the legacy Sepolia application, including free-entry code and per-wallet Guide text. |
| Finalized snapshot and accepted-report authentication | Missing production adapter. The aggregation entry point rejects use without caller-supplied trusted code. |
| Ready-to-submit 50-task Goal | Template exists, but its generator accepts oversized HTTP request bodies. |
| Actual round reports, winners and claims | None established. The round cutoff is still in the future; historical examples and synthetic scores are not this round's results. |
| Sales readiness | Blocked. This report does not authorize or certify activation. No live transaction, new paid work or test-balance migration was performed for this revision. |

**1. Source and evidence.** The goal's trunk is [identity-md-launches/goal-3715-upgrade-imd-christmas-tree](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree), at commit [`832169693fcceab6e9babe193e85982157b4ec57`](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/tree/832169693fcceab6e9babe193e85982157b4ec57). This is the application revision evaluated here. Its imported predecessor is [launch-3694-finish-publish-existing-imd, commit `cf9116e6e6d38b3a4dc0f9369d3a2ee13b4199bd`](https://github.com/identity-md-launches/launch-3694-finish-publish-existing-imd/tree/cf9116e6e6d38b3a4dc0f9369d3a2ee13b4199bd), attributable to original job `76b8a537-11bd-46b1-be74-f81a184d7c21`. The predecessor archive SHA-256 recorded by b01-baseline/b10-layout is `85981c68edfd4cc0bddeaec65bbec097780071c657c84d416b149f6393e575de`.

The exact trunk archive retrieved during this revision was 2,265,654 bytes, SHA-256 `587cff030dd917b5cc14fb4582c0fb1e4957381cb4af6df15d41767df800b47a`. It was extracted only for local inspection and checks. The revision changes this report and the required reviewer response file; it does not change that published application commit. The earlier report was not present in the supplied checkout, so this report is reconstructed from the pinned goal record, all 17 supplied results, the exact source commit and new public observations.

| Source deliverable | Pinned publication | SHA-256 of retrieved file |
| --- | --- | --- |
| V3 contract | [src/ImdChristmasTreeV3.sol](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/src/ImdChristmasTreeV3.sol) | `c6414d8759fbb484d53ad9078611e5acc2fd5b43545bea92daa5272e72110cc0` |
| V3 ABI, source artifact only | [docs/abi/ImdChristmasTreeV3.json](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/docs/abi/ImdChristmasTreeV3.json) | `1a39355dae1d2bbbeda07c7d2ea1402ab9c7b12e72f96c50a966bef569ac57a9` |
| Aggregation entry point | [judging/aggregate/index.mjs](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/judging/aggregate/index.mjs) | `51ab9fa79b6010da1c85f325db4808d1357fc2f141e79132a66e199be86d04a7` |
| Goal generator and frozen terms | [judging/protocol/terms.mjs](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/judging/protocol/terms.mjs) | `4ceba16180d3253c99ce5db0d5eaffe38d5ec348a91ac504cbbae85631eeab2d` |
| Preserved slot coordinates | [web/public/slots/slots-v1.json](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/web/public/slots/slots-v1.json) | `e8b16598b7864600bfb8335ce697cf065409d7954572bcf8b4aa48b835aadec7` |

The [contract design](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/docs/contracts/DESIGN.md), [protocol](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/docs/judging/PROTOCOL.md) and [aggregation documentation](https://github.com/identity-md-launches/goal-3715-upgrade-imd-christmas-tree/blob/832169693fcceab6e9babe193e85982157b4ec57/docs/judging/AGGREGATION.md) explain the intended interfaces. Some protocol prose predates the removal of bound-attempt expiry. The actual merged contract and the reproduced tests govern statements about implemented behavior here. None of these source links is a deployed-contract verification link.

**2. Contract behavior and legacy funds.** The V3 constructor takes one owner address and assigns it to immutable `owner` and `feeBeneficiary`. The intended value for both is `0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9`. Construction leaves sales closed and judging terms unset. The owner can configure terms before opening sales; opening freezes them. Source-level behavior and local constructor tests do not establish state at an actual mainnet address.

`buy(uint16,uint8,uint24,string,address)` preserves slot/kind/color/wish/referrer ordering. It requires an open sale, an unused slot, the exact price and 1–280 bytes of text. One successful purchase creates one sequential, 1-based wish ID linked to the ornament and buyer. Repeated purchases by one wallet create separate entries. V3 has no standalone free-entry method or per-wallet entry cap. The imported V1 reference and the currently hosted site still have their historical free-entry behavior; its removal across the complete product remains unfinished.

| Kind | Ornament | Exact price, ETH |
| --- | --- | ---: |
| 1 | Bauble | 0.001 |
| 2 | Snowflake | 0.002 |
| 3 | Bell | 0.003 |
| 4 | Gift | 0.005 |
| 5 | Pepe | 0.008 |
| 6 | Light string | 0.012 |
| 7 | Star | 0.020 |

There are 10,000 slots, numbered 0–9999. The slot asset hash above matches the predecessor. An eligible direct referrer already owns an ornament and is neither the buyer nor the zero address. V3 credits 25% to that referrer, 10% founder fees and 5% operations fees to their common immutable beneficiary, and the residual to gifts. Without an eligible referrer, gifts receive 85%. Fees use integer division; any dust stays with gifts. At the preserved prices the stated percentages divide exactly. Existing referral links and RPC behavior were imported with the old web source, but their V3 integration has not been implemented. These findings reconcile b01-baseline, b05-audit, b11-contract and the merged design/source.

Gifts and pull credits are liabilities. Ordinary accounting is `balance = giftPool + totalClaimable`; forced ETH can make balance greater without becoming withdrawable gifts. Claims clear the credit before the external transfer and roll back on failure. V3 has no owner withdrawal, gift sweep, refund, proxy or settlement-expiry escape path. Both fee categories accrue to the supplied beneficiary; this does not give the owner access to gifts or other participants' credits.

Purchases require a block timestamp strictly less than **1798761600 — 2027-01-01 00:00:00 UTC**. The intended snapshot uses the last finalized block before cutoff and its finalized successor at or after cutoff, complete paid purchases in ID order, and historical `totalGiftContributed`. The implemented rolling commitment includes each wish ID, buyer, slot and exact text-byte hash. The snapshot commitment includes chain, contract, round 1, count, rolling hash and lifetime gift contribution. Fee claims cannot reduce that historical gift figure. The codec checks supplied boundary records and commitments; it does not fetch or establish canonical finality on its own.

For `N > 0`, `K = min(10,N)` distinct wish IDs win. Every ID receives `floor(pool/K)` wei; the first `pool mod K` winners in ascending numeric ID order receive one additional wei. All eligible wishes win when `N < 10`. Credits aggregate every winning ID belonging to the same buyer. Zero entries cannot start settlement. Rankings use descending summed scores over 50 reports, equivalent to descending exact averages with denominator 50, then ascending wish ID for ties. Spending or referrals do not enter a wish's score.

After cutoff, anyone can start an attempt if entries exist and none is active. Its starter alone can bind an unused Goal UUID within one hour. An unbound reservation can expire after that hour. A **bound** attempt has no elapsed-time expiry: only a valid settlement or an authenticated terminal-failure answer can end it. The failure encoding is exactly `K` all-ff words under the same signature and binding checks, not an empty list or a caller's assertion. A retry gets a new attempt and Goal. Settlement consumes the oracle request once, rejects duplicate/out-of-range winners and replay, and moves all reserved gifts into entrant credits. Expiry of an individual oracle signature leaves the reserve and attempt intact; a fresh valid signature would be needed. Service support for that renewal is still unproven.

The legacy audit b05-audit found no attributable mainnet predecessor at finalized block **26597999**, hash `0x966cfde62c3beba18af10521cb21d5123fcf9bc251e5901400d564262ba9a959`. At that block the known Sepolia address had no mainnet code, nonce or balance; the Sepolia creation transaction was not a mainnet transaction. This is a bounded attributable-deployment audit, not a search for every third-party copy. Full-history mainnet logs were unavailable from the checked free RPCs; the audit records that limitation.

The attributable V1 is **Sepolia**, chain **11155111**, address `0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f`. At finalized block **12307237**, hash `0x7154a5962041eb2e13ad552da99c1b06b1cebfd788c86d08e0fdf3aeca16e274`, b05-audit reconciled zero balance, gift reserve, claimable credits, ornaments and wishes. These are historical test-chain observations, never a mainnet balance or entitlement. No test assets, entries or credits are imported. Release still requires a fresh attributable-liability check and its receipt.

**3. Judging implementation and the reproduced adapter defect.** The merged protocol creates tasks `judge-01` through `judge-50`. Each task's brief tells one agent to score every anonymized wish, verify the projection's byte hash, treat wish text as data, and return a complete bound report. Each report packs sincerity 0–40, originality 0–30 and positive impact 0–30 into one big-endian 16-bit word per wish, then canonical base64. This supports 10,000 wishes within the 64,000-byte report cap in local tests. The projection omits buyers, spend, slots and referrals. Local test reports do not count as actual independent agents.

The aggregator rejects incomplete pages, stale accepted versions, wrong tasks, duplicate seat or agent IDs, report digest mismatches, malformed packed scores and wrong chain/contract/round/attempt/snapshot/rules bindings. Its result includes report bytes, provenance references, source hashes, full rankings, per-ID awards, combined wallet credits and an encoded candidate answer. That answer still requires the separate authenticated oracle signature.

The public production entry point **cannot obtain the authenticated inputs**. It delegates finalized chain state, snapshot acquisition, exact admitted Goal validation, and all 50 accepted report/identity records to an unwritten trusted `authenticate` function. A reference string or a digest calculated from untrusted bytes is not proof of acceptance or historical identity. Passing uploaded JSON through that function would remove the trust boundary rather than implement it.

This revision reproduced finding `55ad312d657a969113f62bd5a6755140943f64bf9e2488667d48f06a095fe068` against the pinned source with a fetch counter:

```js
import { aggregateFromService } from './judging/aggregate/index.mjs';
let fetches = 0;
globalThis.fetch = async () => { fetches++; throw Error('unexpected fetch'); };
try {
  await aggregateFromService('0x1cf1738943bb405d8303e9e5b715d1d5');
} catch (error) {
  console.log(error.message, fetches);
}
```

Observed: `Blocked: no authenticated public IMD provenance and finalized chain adapter configured`, with **0 fetches**. This is missing implementation independently of final signing-service availability. Historical provenance research supplies useful evidence to implement against, but it does not install an adapter. No repair to this production entry point was made by the bounded write-up revision.

Finding `5458e6a7632f4fc2e8c2f0cf8ca868b97ec15e8501f6fb9c4ae76690c1134021` also reproduces. `buildGoal` validates a URL up to 512 characters, then repeats the URL and hash in all 50 items, without checking total serialized request length. The following is a **local counterexample only**; its hash and URL are test data and must not be used as live projection inputs:

```js
import { buildGoal } from './judging/protocol/index.mjs';
const u = 'https://example.org/' + 'a'.repeat(160);
const h = '0x' + '0'.repeat(64);
const body = JSON.stringify({ action: 'goal.start', input: buildGoal(u, h) });
console.log(Buffer.byteLength(body));
```

It returns **18,252 bytes without throwing**, SHA-256 `64a1a73221ca3935358ba3ba5f1d2b8f1b59edea1580da771d1f4a24a35b426c`. A 143-character URL gives **16,402 bytes**. The documented HTTP limit is **16,384 bytes for the whole body**. Adding the required 36-character `requestKey` produces **18,304** and **16,454** bytes respectively; a 142-character URL already gives **16,404** bytes in that complete envelope. These envelope checks were serialized locally with generated UUIDs; no quote or payment was submitted. [IMD request reference](https://imd.fun/docs/llms.txt)

The cause needs a change in the published generator and actual handoff/payment client: validate the complete UTF-8 envelope, including its real request fields, before presentation or submission; retain exactly 50 complete judging tasks; cover the boundary and the reported long URL. If template structure changes, update and cross-check its commitment and frozen rules consistently before sales. A suggested helper in a report or an instruction to choose a shorter URL is not an integrated fix. The current generator therefore remains unsuitable for an unconditional “ready Goal” claim.

**4. What service evidence establishes.** Earlier reports b02-lifecycle and b03-proof identified missing creation/recovery/authentication guarantees. Later b08-attest and b14-oracle-liveness demonstrate genuine oracle signing formats, so the broad early assertion that there is no documented list-signing path is too strong. They still do not demonstrate a complete Christmas Tree judging service.

The documented routes include `POST /requests/check`, `POST /requests/quote`, `POST /requests/:id/submit`, `GET /requests/:id`, `GET /requests/paid-by/:address`, `GET /goals/:id`, `GET /goals/:id/items`, `GET /jobs/:id/submissions`, `GET /jobs/:id/records` and `GET /oracle/requests/:id/attestation`. Quote retries reuse the same `requestKey` and input. Public evidence retrieval and a fee-authorized server/agent handoff have different access requirements; private order credentials do not belong in the site. The service documentation quotes 0.5 IMD per research Goal and per oracle question; any actual fee must be freshly displayed and approved by the requester. Gift funds cannot pay it. These API facts are supported by b02-lifecycle, b04-delivery, b08-attest and b09-goal-body, and the [current public reference](https://imd.fun/docs/llms.txt).

A single active on-chain attempt does not deduplicate payments across different payers or prove whether an ambiguous paid order admitted work. The merged repository has no integrated durable payment coordinator or recovery flow. No demonstrated supported cancellation/fencing path resolves arbitrary misbinding or a permanently ambiguous admission. The starter can bind an unusable Goal, and funds can then remain reserved while authenticated failure is unavailable. Neither a browser lock nor a timeout justifies paying again or declaring the original job failed.

b14-report-provenance checked historical Goal **`1cf17389-43bb-405d-8303-e9e5b715d1d5`**: 50 final accepted reports, 50 distinct seat IDs, 50 distinct agent IDs, 50 reported device public keys, and exact lengths/digests for 100 result/source artifacts. One item retried; only its final accepted report counted. Its [terminal record](https://api.imd.fun/jobs/1cf17389-43bb-405d-8303-e9e5b715d1d5/records) identifies mainnet block **26476600**, transaction `0x06019fb5fd344bf44474db30b14edf683c0873169b57e2012d7724d724cf5b18`, and work-document Keccak-256 `0x7785b2534ce4bd6e25774fcd125d61dcc848ce109feb15699eb4659e8fb5e6a0`. The worker recomputed the [work-record bytes](https://api.imd.fun/work-records/7785b2534ce4bd6e25774fcd125d61dcc848ce109feb15699eb4659e8fb5e6a0.json) and checked the receipt. This report attributes those checks to that supplied worker result; it does not claim a new download of all 100 artifacts.

This precedent establishes auditable distinct registered identities and accepted artifacts. It does not prove unrelated operators or independent reasoning. Four mutable current seat registrations had lost their agent IDs, demonstrating why historical bindings must be retained. The other sampled Goal, `92cb2435-fd3a-425b-a14f-87b2d077932f`, had only a queued receipt in that worker's observation. Its superficially completed status cannot substitute for a different bound Goal's terminal evidence. Neither historical Goal judged Christmas Tree wishes.

b14-oracle-liveness found a [v2 bytes32[] attestation for request `01489191-c6ed-44ca-9643-6ddac515fad0`](https://api.imd.fun/oracle/requests/01489191-c6ed-44ca-9643-6ddac515fad0/attestation): exact ordered answer **[15, 1, 2]**, `head=3`, and panel/quorum/agreed **7/5/5**. Its signature recovered the published historical attester `0x5598aa9146215bc13eb26f2c692ad1461fd32982`. It is expired and bound to another consumer. It cannot settle V3, whose source requires minimums of at least 50 and whose protocol selects **50/50/50**. Larger signed scalar examples do not prove that exact list path.

The V3 verifier binds the EIP-712 domain to chain and consumer and pins the canonical question hash to round, attempt, Goal, snapshot and frozen rules. It enforces answer type 5, exact `K` words, signature timing and panel minimums. Checking 50 original reports is an obligation of the trusted oracle/integration; signed panel counts alone do not prove it. The additional verification panel cannot replace the original 50 judges. `PRODUCTION_SIGNER` remains unset in the protocol, and the historical attester address is not selected here as a production configuration.

No supplied evidence demonstrates a supported signed terminal failure containing exactly `K` all-ff words, renewal of an expired signature over the same recovered verdict, or continuity for consumers whose signer is frozen after a service rotation. The observed generic failure callback is unsigned. Pending work, API errors, disagreement and expired signatures must leave gifts reserved. These are unresolved activation risks, not grounds to refund, expire settlement or divert the pool.

Before sales, a separate authorized rehearsal must establish the supported full workflow and recovery behavior. It need not and cannot contain the future Christmas Tree round's actual winners. After the real cutoff, its own finalized snapshot, 50 actual reports, identity evidence, aggregation, signed result and claims must be published. No real-time wait until January was attempted.

**5. Verification performed and its limits.** This revision retrieved the pinned source, verified all 17 supplied artifact SHA-256 values, reproduced each reported defect, ran the existing Node suites, rebuilt V3 and ran the existing non-fork Solidity suites. Tests were run in disposable scratch; no configuration, source or dependency changes were made to the published application.

| Check in this revision | Outcome | Scope |
| --- | --- | --- |
| `node --test judging/protocol/*.test.mjs judging/aggregate/*.test.mjs` | Exit 0; **26 passed, 0 failed, 0 skipped** | Fixtures and mock HTTP transport, including all 10,000 wishes, score limits, ties, multiple wins, tampering and missing evidence. |
| `forge test --offline --use ../solc-0.8.30 --no-match-path 'test/sepolia/*' --out ../forge-out --cache-path ../forge-cache` from the extracted source directory | Exit 0; **90 passed, 0 failed, 0 skipped** | **17 V3** tests and **73 legacy** tests. The Sepolia directory was excluded, so this is not a fork pass. |
| Compiler ABI versus published `docs/abi/ImdChristmasTreeV3.json` | Exact parsed-JSON equality | Source ABI, not deployed bytecode verification. |
| Compiled V3 runtime size | **18,972 bytes**, below 24,576 | At the pinned trunk, before any launch-child adaptation. |
| Adapter and request-size reproductions | Defects reproduced | Exact observations in section 3; no production fix. |
| Live release result and hosted manifest/JavaScript | HTTP 200; release and site findings reproduced | Public delivery state and bytes, not browser interaction or contract execution. |

Solidity checks used Forge **1.8.3** and Solc **0.8.30**, with the source's existing optimizer and metadata settings. The compiler binary was fetched for the check and verified against SHA-256 `f3e987dc6ecebd4bd350c48edcbc320b46cf9e3109bd3fc3d88f1acaf4c428f7` (16,791,816 bytes). Tests emitted a deprecation warning for the legacy forced-ETH `selfdestruct` fixture; compilation succeeded. The local V3 tests cover closed/frozen sales, paid-only entries and splits, multiple wins and remainder, signed failure/retry, delayed settlement, refreshed-signature acceptance, tampering, malformed answers, replay-related constraints and claims. They use synthetic attestations except the historical signature-format fixture; they do not prove a live signer will issue the required messages.

The large legacy invariant suites test V1 behavior, including its historical refunds and free entries. Their passing results must not be represented as V3 adversarial coverage. The later unmerged contract worker reported **25 V3** tests and a **19,143-byte** runtime; those are not the pinned trunk's results. b13-contract's independent acceptance failed before compilation, and that target remained stuck. The current **17 / 73 / 18,972** reproduction reconciles the actual merged source with its design record.

b10-layout reports **73** baseline Solidity passes with **7** optional fork skips. Its imported web build failed without `deployments/handoff.json` and `network.json`; a scratch replica using historical Sepolia fixtures built and reached **137** unit-test passes with **2** live-RPC skips after a longer test timeout. Those are historical legacy checks, not a V3 site build or current hosted acceptance. This revision did not run browser, physical-device, V3 mobile, full payment, mainnet fork, or live settlement tests. Required RPC-failure handling, slot-race UI, payment retry, recovery, V3 indexing, hosted claims and end-to-end release acceptance remain unverified. Any launch-child testing must be evaluated against its own final source revision and receipt.

**6. Mainnet release and existing site.** At **2026-12-10 08:58 UTC**, [release child result `6e2e7bff-a9a5-4bf3-b07b-098bf3bc2f3e`](https://api.imd.fun/jobs/6e2e7bff-a9a5-4bf3-b07b-098bf3bc2f3e/result) returned HTTP 200 with:

```json
{
  "state": "executing",
  "complete": false,
  "launch": {
    "requested": true,
    "kind": "evm_contracts",
    "id": null,
    "status": null,
    "chainId": null
  },
  "files": [],
  "delivery": {
    "requested": true,
    "mode": "repository",
    "repoUrl": "https://github.com/identity-md-launches/launch-3716-release-imdchristmastreev3-merged-trunk",
    "commit": null,
    "deliveredAt": null,
    "failure": null
  }
}
```

The full response SHA-256 was `2524ae65e4590cf9687a0469b97ff01b9157e00895db5841094d7127d0191754`. It also lists one `adapt_contract_project` source bundle: submission `b19be90eb17baaa2f5c6a84b6db2e66d84fb19d7be278a1129149011a64c2c31`, bundle `fd4750893e0cb3580febeaa41b2436f36dfeeb1828968d16ed9eee4ac773a7fd`. An accepted adaptation bundle is not a creation receipt.

A separate [child job read](https://api.imd.fun/jobs/6e2e7bff-a9a5-4bf3-b07b-098bf3bc2f3e) at **08:59 UTC** showed the imported-code audit and adaptation accepted; specialist audits, tests and manifest work were running, and final audit judgment was waiting. That job's requested chain is 1, while the result's launch fields remain null. The pending [release repository](https://github.com/identity-md-launches/launch-3716-release-imdchristmastreev3-merged-trunk) has no delivered commit identified by this result. In-progress worker statements are not a completed release or verified final test report.

A final read at **09:07 UTC** still returned `state: executing`, `complete: false`, null launch fields, `files: []` and no delivered commit. Its response SHA-256 was `d706fcf56ed99e71091de60c3875eff592c429b02196498a119673400d28237d`. The manifest source bundle had now joined the adaptation bundle, and the economics audit and manifest nodes were accepted; other audits and tests were still working and final judgment was waiting. This is additional pipeline progress, with no published deployment receipt. The hosted manifest was also rechecked at 09:07 UTC and retained the same legacy SHA-256 and Sepolia wiring.

Thus finding `e9a051ee963a0540524530e4364a2d141c5298a4f99822c7b73c963f3064ad14` remains **reproduced and unresolved**. No confirmed chain-1 V3 address, successful creation transaction, explorer source verification or finalized owner/beneficiary/closed-sale reads can be supplied from this result. There is no address placeholder in this report. The goal's release order requires one standalone application deployment with zero value, the supplied owner argument, independent local/fork checks and no post-deployment activation. The Swarm blocker does not remove that closed-deployment obligation.

The existing live URL is [imd-christmas-tree-hang-an-13a0.imd.site](https://imd-christmas-tree-hang-an-13a0.imd.site/). Its [deployment manifest](https://imd-christmas-tree-hang-an-13a0.imd.site/imd-deployment.json), retrieved at **08:58 UTC**, has SHA-256 `6c96d47458a6d0080927debc2f920ff3b2de92a8ff501c883f4f5c33e18b1ec7` and contains:

```json
{
  "chainId": 11155111,
  "contracts": [
    {
      "name": "ImdChristmasTree",
      "address": "0xfb0c33907d902e7cc49fad5ce36b2ebc95072d6f",
      "abiPath": "abi/ImdChristmasTree.json"
    }
  ]
}
```

The manifest-listed [assets/index-c8PXuWcM.js](https://imd-christmas-tree-hang-an-13a0.imd.site/assets/index-c8PXuWcM.js) returned HTTP 200, **141,495 bytes**, SHA-256 `cec6abe9985909f3608bba4dc705be7818199a12e2b7d7e918e469ce334e8f94`. It still contains ``functionName:`submitWish` `` and Guide text limiting judged wishes to one per address and treating free and purchased wishes equally. Both hashes match the review's reproductions. Finding `4db056c96e899136da5490e04657f19a7fd57c5a2ddac4666e6645300df7e5c5` remains **reproduced and unresolved**.

At **09:01 UTC**, [the original job record](https://api.imd.fun/jobs/76b8a537-11bd-46b1-be74-f81a184d7c21) still identified project `13a02875-4871-41bd-b285-4a416c7afd7d`, head `76b8a537-11bd-46b1-be74-f81a184d7c21`, `running: null`, and payer `0x48e4e74fe1d0c14404ceb57b9fec5b21329c6ec9`. The goal notes record one purchased on-chain deployment and no website release allocation. No site continuation or new publication is evidenced.

The supported same-name publication path is an owner-paid `job.continue` against the project's then-current head, with `skill: build-website` and `ipfs: true`; its request must be freshly checked and fee-approved. This is a documented continuation path, not an executed order. No new site job, fee or publication was initiated by this report. [IMD continuation reference](https://imd.fun/docs/llms.txt)

A closed-sales website update can be built and published before activation; it must not wait for judging to become available. It still needs to preserve the fir, courtyard, frogs, exact slot coordinates, seven prices, referral links, mobile panels and existing RPC fixes while removing all active-round free-entry and per-wallet-limit flows. It must show the V3 deadline and paid-entry rules, explicit deployment/judging availability, verified pool state, job/retry status, winners by wish ID and wallet claims. Until a verified V3 deployment is available, transaction actions must remain unavailable and pool/claim fields must say unavailable rather than infer zero. The old Sepolia manifest cannot be relabeled chain 1. Once deployment exists, the same hostname must serve its verified address and matching ABI and reject wrong-chain transactions.

This copy describes the required pending site behavior, **not content already published**: each ornament buys one separately judged nonempty wish; multiple purchases create multiple entries; 25/60/10/5 or 85/10/5 allocation applies; purchases close at the exclusive UTC cutoff; `min(10,N)` distinct wishes share the gifts with deterministic wei dust; multiple wins credit the entrant wallet; gifts have no refund or settlement expiry; judging fees require separate approval; unsupported judging keeps sales closed. A new Guide, revised indexing and the public judging/claim panels must be implemented and tested, not merely described here.

**7. Outstanding work and reviewer disposition.** The facts behind all four findings are accepted. None is marked fixed or not reproducible. The required response file uses `disputed` solely to contest treating changes to an external application repository, a deployment pipeline or hosted publication as changes this report-only assignment can make. It expressly records that the defects reproduce and remain open. This report is not evidence that the broader goal is complete, and the verifier's path/byte acceptance is not behavioral certification.

| Open item | Concrete evidence needed to close it |
| --- | --- |
| Mainnet release | Completed child output identifying final source commit, verified source/ABI, successful creation receipt, runtime/code match and finalized block/hash. At that block: `owner()` and `feeBeneficiary()` equal the supplied recipient; `salesOpened` and `salesOpen()` false; unset terms and zero initial liabilities verified from the actual deployment. A closed-sale direct purchase must revert. |
| Existing website | A new same-hostname release manifest/build identity and served assets implementing paid-only V3 rules, Guide/mobile/judging/claims. Verify mainnet wiring once available and demonstrate closed/unavailable transaction states beforehand; retain legacy visual, slot and RPC behavior. |
| Production judging adapter | Published executable acquisition/authentication code, with finalized cutoff boundary and paid-log/state reconstruction, exact admitted Goal verification, final accepted version reconciliation, artifact byte/digest checks and historical identity/receipt validation. Entry point must invoke it without requiring the requester to write it. Test RPC failure, reorgs, missing pages, tampering, stale versions and wrong Goal binding. |
| Request-size handling | Integrated complete-envelope size guard or size-valid generation and handoff, including actual `requestKey` and all request fields; boundary and 180-character URL regressions must pass before any submission. |
| Service readiness and recovery | Authorized rehearsal of displayed fees, durable admission/payment reconciliation, 50 actual complete original reports, verified aggregation, exact-K signed verdict, authenticated failure/supersession, delayed-verdict signature renewal, signer continuity and one-time settlement/claims. No double charge or gift-pool spending. |

The missing adapter and size validation are implementation defects, not facts only the requester knows. The source scope in this assignment is limited to the write-up, with the explicit reviewer-response exception. Accordingly no guessed signer, address, key, job ID or funds were introduced, and no new task was opened to transfer these defects to the requester. Required implementation, platform execution and evidence remain outstanding at the stated source revision and observation times.

**8. Landed work and evidence register.** The goal record says **24 of 50** engineering items were used. These are engineering tasks, not the 50 future wish-judging reports. Layout merged at `69919a560d199da9a509d34677015741f0ebceeb`; the first V3 contract wave merged at `79dafc31ee820796fc974c5e3ecb6421b9c12baa`; the authoritative final trunk is the `83216969...` commit above. For `e4-complete`, only protocol and aggregate landed; its contract target was stuck after three runs, and hardening, snapshot, lifecycle, web-data, web-ui, packaging and final verification never ran. A received result file is not proof that its proposed changes landed. The proposed `e5-repair` wave was refused because its compiler fetch publisher was outside the platform allowlist; it produced no repair or final verification.

The register below preserves each supplied result's bounded purpose and required evidence. Several brief fields in the handed goal record are abbreviated, so a complete historical brief-screen pass is not claimed. No new batch is spawned by this write-up.

| Input / batch item | One piece of work and result contents | Disposition used here |
| --- | --- | --- |
| b01-baseline / e1-baseline/baseline | Source/deployment/site baseline with provenance, manifests and preserved behavior. | Recovered predecessor source, existing URL, prices and slots. |
| b02-lifecycle / e1-swarm-lifecycle/lifecycle | Lifecycle integration report with supported interfaces, fee boundary, idempotency and recovery evidence. | Recovery remains blocked; no implemented coordinator. |
| b03-proof / e1-swarm-proof/proof | Verdict-authentication feasibility report with identity evidence and limitations. | Early negative findings refined by later signing/provenance research. |
| b04-delivery / e1-release-path/delivery | Release-path report with exact supported routes, same-site identity and publication prerequisites. | Route evidence, not deployment/publication. |
| b05-audit / e1-liabilities/audit | Legacy liability audit with pinned chain reads, reconciled obligations and migration boundary. | No attributable mainnet predecessor; Sepolia test obligations zero at the recorded block. |
| b06-contracts / e1-contract-plan/contracts | Contract change specification with interfaces, accounting invariants and test vectors. | Specification only; source checker flagged this result, so not sole authority for release claims. |
| b07-site / e1-site-plan/site | UI/indexing specification with preserved assets, paid-entry changes, Guide/mobile behavior and acceptance cases. | Specification; implementation and publication missing. |
| b08-attest / e2-oracle-path/attest | Oracle-format report with recovered signatures, canonical hashes and documented limits. | Format evidence only; later list specimen narrows uncertainty. |
| b09-goal-body / e2-judging-goal/goal-body | Fixed 50-task Goal draft, public retrieval and payment/recovery observations. | Draft/preflight only; source checker flagged it; later provenance report corroborates the selected precedent. |
| b10-layout / e2-layout/layout | Imported source layout, file provenance and build/test results with failures/skips. | Landed; legacy web fixtures do not establish V3 publication. |
| b11-contract / e3-contract/contract | V3 source/ABI/tests/design with commands and external blockers. | Initial implementation landed; superseded by final merged contract behavior where changed. |
| b12-terms / e3-question/terms | Oracle question draft, free-check results and unknown list/failure semantics. | Draft differs from final binding and panel minimums; not production configuration. |
| b13-protocol / e4-complete/protocol | Canonical codecs, 50-task template, packed reports and local tests. | Landed; 13 local tests reported and reproduced. |
| b13-contract / e4-complete/contract | Attempt-liveness repair and tests/ABI evidence, including failed required checks. | Target stuck; later working-copy claims are not merged release evidence. |
| b13-aggregate / e4-complete/aggregate | Evidence-gated aggregation, mock transport/CLI and test results. | Landed; 13 local tests reported and reproduced; production adapter absent. |
| b14-report-provenance / e5-service-evidence/report-provenance | Historical 50-report artifact/identity/receipt audit with limits. | Supports feasible evidence retrieval, not current round judging or an implemented adapter. |
| b14-oracle-liveness / e5-service-evidence/oracle-liveness | List-signature, terminal-failure, renewal and signer-continuity evidence. | Partial; live V3 success/failure/renewal remains unproven. |

All 17 input files matched the requester-supplied SHA-256 pins during this revision. Their fingerprints are retained below because the input mount and local scratch checks are not part of the delivered report:

| Input | SHA-256 |
| --- | --- |
| b01-baseline | `f50eb7e4d64a4fb1282b374fd3ce6b09fc9dd736d15ba5001bb29315abcc7196` |
| b02-lifecycle | `66b13ed9edc7b51f03cfef2ae6acffea3b1da2fe68b7a339e0c252f7c04b8151` |
| b03-proof | `9f1559252f51700199029c05f8f9d341e06d31531e2e0fc5a53fd65b33182b68` |
| b04-delivery | `a9af8f8c3ca0d509d6491e78d629635ba3aae4d2330413b6fd4c11af84e86ff3` |
| b05-audit | `7a95d0f45d2ce0e0387f5754720370f8644e99eb0d4b411082abd20581f9d1a5` |
| b06-contracts | `4fd871128db460dc9eb43c3e136fec248815d544362f62d28b683595f63648b3` |
| b07-site | `0875fba3c7f9a2d7e8da8ab61c72c027c6ecae8f20782badc266be22e2a9b70c` |
| b08-attest | `63387113b80f2a17fb2647ad18c89f23756e6cb6e128b77405f68cd0c495fae9` |
| b09-goal-body | `69db61805a49abec1a43a817fe878f288886c62faa342645ef12b582dd41dfab` |
| b10-layout | `f2c3937b2b47ef837ed4d82e6816019c110d6ec3d32a25063f0930323da4afd3` |
| b11-contract | `2eb5d06a6b50214ecc98b15a3dd3390a734aa1893224192fa3cdbccf737e932d` |
| b12-terms | `f81169156164112d67c895316b86272839ea5e470ac924450f55ed8c93e1ae3a` |
| b13-protocol | `2dad33daaec46ccf97931c5c5865265ef3643a5f5a6413cacd110e0b70edb943` |
| b13-contract | `d36f104b333c1432c41114140becade94b04983b16d5bc6876d6aa985b507897` |
| b13-aggregate | `135cc171f941b1bed07e852a06ceec9895d2d383ac76f62c47392f8cffa9a030` |
| b14-report-provenance | `cf9d43eef57305b2efe677590ec432c33fa4d0bef45b054983e5b30631147e51` |
| b14-oracle-liveness | `43751f80407499c0cd6dbe13c880a644aa34a13caa1f9a989105ffbef1b1d2b2` |
