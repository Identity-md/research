# Quantum Race — fourth independent public-site audit

**Site:** [quantumrace.net](https://quantumrace.net/) · **Requested version:** 78, not independently identifiable from the public build.

**Review period:** 22 December 2026, 11:21:00 UTC through **31 December 2026, 16:45:02 UTC**, inclusive. This is the endpoint fixed by the first audit observation. Later corroborating observations ran through approximately 17:56 UTC. A write-up check at **18:08–18:11 UTC on 31 December** retrieved identical scripts and feeds; it was not a new exhaustive sweep of developments after the endpoint.

**Outcome:** Seven of the previous audit's eight ranked findings are resolved. R4 is partly resolved: the current Ethereum card correctly reports Hegotá devnet-1 live, while historical timeline and Briefing copies still need outcomes. Several previously requested editorial additions remain incomplete. **No regression after a verified intervening fix was demonstrated.** The most consequential omission is Ethereum's legacy-withdrawal-credential warning. Other material problems concern layer/date labelling, conflicting Hyperliquid documentation, tracker relevance and coverage, and inconsistent historical updates.

The site generally distinguishes proposals and experiments from mainnet activation. Its revised Waystone warning, Ethereum registration-versus-voting distinction, Solana experimental-cluster label, BNB opt-in smart-account target and HyperCore-testnet limitation are substantive strengths. None establishes network-wide user protection.

**Total swarm cost: unavailable, not zero.** Neither the supplied goal state nor the public job record exposes an attributable settled total, currency or charge ledger. See §9.

## 1. Previous-audit retest, before new findings

The baseline is the [third audit at immutable commit cf3aa994](https://github.com/Identity-md/research/blob/cf3aa994571cee457c13dfc1f82365e7df6139ab/jobs/9e2fa1ab-0ac0-4c6c-8504-6b0a660a240c/files/artifacts/report.md), published 22 December 2026 at 11:21:53 UTC, with an explicit 11:21 UTC cutoff. Its 113 lines and 27,566 bytes were recovered independently by the closure and audit-history workers and re-read for this write-up. R/M/L below are working references to its ranked findings, additional missed changes and lower-priority observations; they are not new severity categories. Current observations refer to the unchanged 31 December edition.

| Prior ID / severity | Retest, evidence and remaining correction | Confidence |
|---|---|---|
| R1 / High | **Resolved for syntax.** All eight searches return complete results. The 422 is fixed; a separate quota 403 remains (O4). Evidence: 31 Dec [query code](https://quantumrace.net/app.js?v=dec25). | High |
| R2 / Medium | **Resolved.** Devnet-1's retained 12,000 gas fixture exception is stated. Keep it separate from the 9,000 draft value. Evidence: [22 Dec test release](https://github.com/ethereum/execution-specs/releases/tag/tests-hegota-devnet%40v1.0.0). | High |
| R3 / Medium | **Resolved.** SIMD-0759's 17 Dec merge at Idea status and #778's 22 Dec unmerged closure are reflected. [#759](https://github.com/solana-foundation/solana-improvement-documents/pull/759), [#778](https://github.com/solana-foundation/solana-improvement-documents/pull/778). No activation implied. | High |
| R4 / Medium | **Partial.** Card names live devnet-1; Timeline still calls launch a target and five old Briefings lack outcomes. Add dated 29 Dec launch links, C3. | High |
| R5 / Medium | **Resolved.** Dedicated registry search now includes [#68, merged 21 Dec](https://github.com/solana-program/pq-key-registry/pull/68), without a keyword requirement. | High |
| R6 / Low | **Resolved.** Hooke launch now links the [demo/transactions, 21 Dec](https://github.com/bnb-chain/erc4337-pqc-wallet-demo), plus release. Separate January-headline citation fault remains, C9. | High |
| R7 / Low | **Resolved.** [Filtered BNB timeline](https://quantumrace.net/?network=bnb#timeline) retains selection after reload at 1440/390/320 px, 31 Dec. Separate dialog Back fault remains, C16. | High |
| R8 / Low | **Resolved.** 31 Dec [archive](https://quantumrace.net/api/social) shows 60/92 stories, 100 posts, then loads all 92. Window claim still needs correction, C14. | High |
| M1 / Medium | **Partial.** Explain BIP 360 tree ordering/output boundary and optimized-Python checks: [#2413](https://github.com/bitcoin/bips/pull/2413)/[#2390](https://github.com/bitcoin/bips/pull/2390), merged 18 Dec. Later [#2430](https://github.com/bitcoin/bips/pull/2430), merged 29 Dec 18:06:59, is reference work, not Waystone activation. | High |
| M2 / Medium | **Partial.** Exit policy discussed, but #6029–31 and #6050 provenance missing editorially. Tracker hits do not close this. Add 21/22 Dec test/policy merges, M4. | High |
| M3 / Medium | **Open.** Kit experimental work excluded from tracker/editorial follow-up. Add 18/21/22 Dec merges and open proposals, M11. | High |
| M4 / Low | **Open.** Add [18 Dec counter correction](https://github.com/bitcoin/bips/commit/182818e89397ab7c7f0202ad7375bb631205f472), [cost qualification](https://github.com/bitcoin/bips/commit/58e9e9f3ca7b806a9bfa9d5871777b5957a33804) and [28 Dec clarification](https://github.com/bitcoin/bips/pull/2407#issuecomment-8165980277): three signatures in the two-bit example, exhaustion state, cached-work assumption, excluded top-root reconstruction. UXMSS-254 is an example; author still recommends 255. | High |
| M5 / Low | **Partial.** [#2431](https://github.com/bitcoin/bips/pull/2431), 20 Dec, has no distinct entry. [#2434](https://github.com/bitcoin/bips/pull/2434) was resubmitted 21 Dec after #2423; author stepped back 24 Dec. [#2435](https://github.com/bitcoin/bips/pull/2435) dates to 22 Dec 03:34. Add chronology and distinguish unnumbered submissions. | High |
| M6 / Low | **Partial.** Rotation covered, but #6040's 24 Dec unmerged closure and #12998's validator/builder proof contexts need follow-up; M4/C5. | High |
| M7 / Low | **Open.** Add proposed vector coverage: [bsc #3943](https://github.com/bnb-chain/bsc/pull/3943), 21 Dec, 69 cases; [reth-bsc #725](https://github.com/bnb-chain/reth-bsc/pull/725), 29 Dec. Both still open; M11. | High |
| L1 / Low | **Partial.** Original [Lunglhofer post, 21 Dec](https://x.com/JLunglhofer/status/2135004730241749192) and Coinbase-BTC denominator fixed. Briefing follow-up absent. Add a custody-attributed item; independently verified 92% protection was not established. | High on attribution/absence |
| L2 / Low | **Resolved by substitute.** [22 Dec ACDC #194 post-call record](https://forkcast.org/calls/acdc/194/) supplies the outcome; literal agenda link absent. No further substantive correction needed. | High |
| L3 / Low | **Resolved as display issue.** December registry and broader Q1 targets attributed with rollout unconfirmed; see C15/U5. Do not equate display resolution with availability. | High |
| L4 / Low, optional | **Open.** HYPE X view empty despite cited [4 Dec official post](https://x.com/HyperliquidX/status/2128757622732197970). Add it or expose actual archive span; C14. This predates the new review. | Moderate on full text; High on absence |
| L5 / Low | **Partial; overlaps R4.** Append dated historical outcomes. Count the same launch defect once, C3. | High |

**Regression assessment:** An unresolved old defect, a newly identified defect and a failure after an established fix are different outcomes. No intermediate fixed snapshot was recovered for the residual defects. Wayback availability/CDX attempts yielded no usable baseline or were rate-limited. The retired explorer was already stale before 22 December. Its continued display is not a demonstrated regression.

## 2. What the five networks' evidence actually establishes

This compares deployment stages, not readiness scores or cryptographic hardness. Attack research was not validated.

| Network | Established stage | Pending stage / user consequence |
|---|---|---|
| **Bitcoin** | 30 Dec revised Waystone and three project drafts; BIP 360 reference work separate. | No activation/test release established. Standalone secp256k1 remains permitted; P-521 is classical. Protection depends on activation, migration and PQ authorization required on every successful spend path. |
| **Ethereum** | Hegotá devnet-1: 29 Dec 15:01, Heze epoch 20 finalized. Orb-devnet-1: 28 Dec 14:01, Izar active at genesis. | Registration processing alongside Heze, Izar voting and Bogotá wallet migration have separate unsettled dates. 7 Jan slashing pause and 26 Jan Gloas schedule are distinct. Registration does not change votes; devnets do not migrate mainnet wallets. |
| **Solana** | Experimental Edgenet accepted finalized ML-DSA-44 v2/fee-payer transactions. CEO reports Squads application-level mainnet test. | Registry availability unconfirmed. January 8 KB, February 12 KB/native signing/finality and end-2027 Quantumglow liveness are separate targets. No native PQ mainnet signing or broad Squads rollout established. |
| **BNB Chain** | Chapel Hooke activated 21 Dec 06:30; RPC/demo evidence supports testnet functionality. | BSC Hooke mid-to-late January target, exact time pending; 3 Jan validator software deadline separate. H1 middleware tests/later validator work and New L1 have separate plans. Existing BSC wallets do not migrate automatically. |
| **Hyperliquid** | 29 Dec HyperCore testnet SLH-DSA confirmation; guide/example from 20 Dec, revision 24 Dec. | HyperEVM enforcement unresolved; documents conflict. Q1 is a technical-proposal window, not mainnet activation. Per-signer enrollment, dual authorization and compatible clients matter; validator rollout unverified. |

Sources and limits follow; several distinctions are already correct on the site.

## 3. Confirmed errors and reproducible inconsistencies

**High:** plausible loss/operator consequences. **Medium:** material interpretation, provenance or navigation impact. **Low:** narrower wording/date/usability issue. Confidence rates the evidence, not delivery prospects.

### C1 — Bitcoin drafting aim presented as a deadline

**Severity: Medium · Confidence: High.** Affected: [BTC Timeline → Upcoming](https://quantumrace.net/?network=bitcoin#timeline), `btc-script`, and card “Script integration & output drafts / End Jan 2027.” Current text calls it a drafting deadline. The [3 December joint statement](https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166) expresses the aim of nine individuals, not a binding deadline. [30 December announcement](https://delvingbitcoin.org/t/waystone-updates/4108) publishes initial drafts already in review. **Correction:** call it the 3 December end-January drafting aim; acknowledge initial public drafts and keep activation undated. Collective completion or withdrawal of that aim was not established. Evidence: root-1-01 b07-btc, corroborated by b23 and the current site data.

### C2 — Ethereum wallet estimate visually attached to consensus

**Severity: Medium · Confidence: High.** Affected: [Ethereum card](https://quantumrace.net/#ethereum), Post-quantum target. Current display combines “Bogotá target,” late Q1/early Q2 2027 and “Consensus · PQ Orbit selected for Izar.” The dated estimate belongs to **Frames/wallet support**, while Izar has no confirmed date. [ACDE #252, 29 December](https://forkcast.org/calls/acde/252/) and [Heze execution PR #4277](https://github.com/ethereum/execution-specs/pull/4277) separate registration from Frames. **Correction:** give registration, consensus and wallets distinct labels and dates; label late Q1/early Q2 as an opt-in wallet-support estimate. The prose is more careful than the card; reader conflation is an impact inference. Evidence: b02-eth/b04-reg/b08-cal, current `securityTarget` and `securityScope` fields.

### C3 — Hegotá historical copies still imply launch is pending

**Severity: Low · Confidence: High.** Affected: [Timeline](https://quantumrace.net/#timeline) `eth-spec-170`, 17 December, ending “The launch is still a target”; five older Briefings, including `eth-2026-12-23-izar-tests`, still describing an unconfirmed launch. The View copy removed the target sentence and the current card reports launch. [Launch note](https://notes.ethereum.org/@ethpandaops/hegota-devnet-1), **29 December 15:01 UTC**, and finalized epoch-20 evidence establish the outcome. **Correction:** retain what was true on the publication date and append “Outcome, 29 December: launched 15:01 UTC,” linked to the launch entry. Do not silently rewrite history. This is residual R4/L5, counted once. Evidence: b08-ethhist plus independent b01/b04-reg/b05-mob; current site data reconfirms the wording. The b17-only source flag does not control this corroborated finding.

### C4 — Orb plan rewritten in some copies, stale in another

**Severity: Medium · Confidence: High.** Affected: ETH 24 December Orb plan in View, Timeline and Briefing `eth-orb1-2026-12-24`. Briefing still says the launch date is open; the other copies attribute a later confirmed launch to the earlier date without an update marker. [Orb-devnet-1 specification](https://notes.ethereum.org/@ethpandaops/orb-devnet-1) records genesis **28 December 14:01 UTC**, with 45,216 validators and Izar active at genesis. **Correction:** keep the 24 December plan historical and append a dated 28 December launch outcome everywhere. This network did not test the entire preregistration-to-Izar transition. Evidence: b08-ethhist, b02-eth and current Briefing.

### C5 — Published draft submissions still described as open PRs

**Severity: Medium · Confidence: High.** Affected: ETH View/Timeline/Briefing entries on 24–27 December for validator rotation, account-key and application-code proposals; 27 December Frame-account entry. Current copies say PRs remain open. [#13024](https://github.com/ethereum/EIPs/pull/13024), [#13034](https://github.com/ethereum/EIPs/pull/13034) and [#13041](https://github.com/ethereum/EIPs/pull/13041) merged **28 December at 22:29:01, 22:29:06 and 22:29:45 UTC**, publishing Draft EIP-8581/8585/8586. [#13016](https://github.com/ethereum/EIPs/pull/13016) merged **30 December 01:20:33**; related execution tests [#4270](https://github.com/ethereum/execution-specs/pull/4270) remained open. **Correction:** append dated merge outcomes, distinguish draft publication from accepted fork scope, and keep the open tests separate. Exclude #13073's 31 December 17:15:38 merge from the review endpoint. Evidence: b08-ethhist/b02-eth.

### C6 — Retired Ethereum explorer labelled live

**Severity: Medium · Confidence: High.** Affected: [ETH View → Primary sources](https://quantumrace.net/#ethereum) and Methodology → Sources & coverage: “ethPandaOps · live pq-devnet-2 explorer.” The destination `https://dora.pq-devnet-2.ethpandaops.io/` has no usable DNS address. [Archive commit 6702212](https://github.com/ethpandaops/pq-devnets/commit/6702212ce55d3e3aed7a89fc6e253dfca2eda89b), **10 December 08:52:25 UTC**, and [roadmap](https://pq.ethereum.org/plan/) identify replacement by pq-devnet-3 on **10 December**. **8 December is genesis, not retirement.** [Pinned config](https://raw.githubusercontent.com/ethpandaops/pq-devnets/639776ccb5ef521c3889cdebef4553e6426e7a47/network-configs/devnet-2/metadata/config.yaml) supports **8 December 10:30 UTC** genesis configuration. **Correction:** replace the dead live link with the retired-network record and config. Attribute historical observed block production as an 8 December observation; it is no longer independently reproducible from this explorer. Do not substitute another untested explorer. Evidence: b12, superseding root-1-01's mistaken retirement-date reading.

### C7 — Squads support presented more broadly than its deployment evidence

**Severity: Medium · Confidence: High on missing qualification; Moderate on customer availability.** Affected: [Solana View](https://quantumrace.net/#solana), statement that Squads supports Falcon-512 and ML-DSA-44 at application level on mainnet. The [CEO's 14 December 17:56 post](https://x.com/SimkinStepan/status/2132535269802811651) reports a first successful mainnet approval test, with a 2-of-3 screenshot. The [17 December Foundation roadmap](https://solana.com/news/solana-accelerates-post-quantum-roadmap-to-february-including-consensus) calls it live, but [Altitude, 7 December](https://altitude.xyz/blog/asset-defense-framework) describes broader production rollout planned for early Q1 2027. The [native signing guide](https://solana.com/upgrades/post-quantum-transaction-signing) confines v2 signing to Edgenet; application-level mainnet use still needs an Ed25519 fee payer.

**Correction:** attribute the test to the CEO and the “live” characterization to the Foundation; distinguish configured member approvals, fee payment, native protocol signing and unverified customer rollout. Add a test-stage Briefing entry. No public transaction or full multisig address was recovered. A screenshot containing a classical member does **not**, by itself, settle a threshold policy's PQ protection; this report makes no such inference. Evidence: b14-solana, using published Foundation MDX where the website challenged access.

### C8 — Solana nonce row conflates submission and document merge; scope too broad

**Severity: Low · Confidence: High.** Affected: SOL Timeline/View `sol-nonce-draft`, **22 December**, “Offline signing change proposed”; its wording generalizes durable-nonce support to the registry tool. [SIMD #723](https://github.com/solana-foundation/solana-improvement-documents/pull/723) opened **5 November** and merged **22 December 19:32:50 UTC** as a **Draft** document. The [registry usage guide](https://github.com/solana-program/pq-key-registry/blob/main/docs/USAGE.md), after [#67's 22 December merge](https://github.com/solana-program/pq-key-registry/pull/67), limits durable-nonce offline operation to **registration**. **Correction:** “Durable-nonce removal draft merged; opened 5 November; no activation date,” and specify registration-only demo support. Briefing's conditional headline is defensible but should add the merge. Review discussion requires an on-chain nonce alternative before removal; [Agave #17685](https://github.com/anza-xyz/agave/pull/17685) remains implementation work under review. Evidence: b08-solev.

### C9 — BNB event dates and source destinations need correction

**Severity: Low · Confidence: High on dates and link mismatch.** Affected: BNB Timeline/Briefing `bnb-u`, dated **23 December**, and “targets January for Hooke” Briefing, **24 December**. United Stables' [announcement](https://x.com/UnitedStables/status/2135673168782295262) was **23 December 09:45:36 UTC**, but blocks [149936120](https://testnet.bscscan.com/block/149936120) and [149938208](https://testnet.bscscan.com/block/149938208) date the transfers to **22 December 09:27:49 and 09:43:30**, before the review starts. The January headline links the [calendar](https://docs.bnbchain.org/announce/roadmap/), which supplies no date. The [Hooke notice](https://docs.bnbchain.org/announce/hooke-bsc/) supports mid-to-late January; its [17 December revision](https://github.com/bnb-chain/bnb-chain.github.io/commit/ffb749a1d7bc23b6217227d5aa567acf3ac4cd4c) already contained that window.

**Correction:** “Transfers executed 22 December; announced 23 December.” Link January claims to the notice or [24 December post](https://x.com/BNBCHAIN/status/2136190225688805521), not only the undated calendar. The later check returned null receipts; success rests on the earlier RPC checks, not a newly reproduced receipt or a browser-readable BscScan page. Evidence: b15-bnb/b02-bnb.

### C10 — BNB X summaries add facts without attributing their additional sources

**Severity: Low · Confidence: High for roadmap facts; Moderate–High for receipt wording.** Affected: X cards [2135777893376831649](https://x.com/BNBCHAIN/status/2135777893376831649), **23 December**, and [2138243966592294988](https://x.com/BNBCHAIN/status/2138243966592294988), **30 December**. Both are labelled editorial summaries of the original post. The first adds two one-U receipts where the post refers to a successful transfer. The second adds an emergency rehearsal and later validator phase from the [30 December roadmap](https://www.bnbchain.org/en/blog/bnb-chain-tech-roadmap-2027), not the post/image. **Correction:** label “post and linked source,” link the receipts/roadmap and separate reported results from inference. Text beyond first-party embed truncation was corroborated using third-party copies; this is a provenance issue, not fabricated facts. Evidence: b15-bnb, corroborating b10-bnbx.

### C11 — Hyperliquid announcement over-cited for enrollment rules

**Severity: Medium · Confidence: High.** Affected: HYPE Briefing `hype-core-slh-test`, completed **29 December** timeline row and Q1 proposal row. The launch-confirmation entries assert both-signature and API-wallet rules but cite only [Telegram 613, 29 December 07:38:08 UTC](https://t.me/hyperliquid_announcements/613?embed=1). That announcement confirms HyperCore testnet availability, not those rules. The Q1 row instead uses [606, 4 December](https://t.me/hyperliquid_announcements/606?embed=1) for the later user test. **Correction:** retain 29 December as **confirmation**, add the [Core guide, published 20 December 16:18:25 UTC](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/core-endpoint) and [24 December example](https://github.com/hyperliquid-dex/slh-auth-example/tree/9b0e4fff75b4e6610c3cf3be6b8f75c56b4d8865) for signer scope, qualify agent availability, and link 613 for the testnet clause. No false HyperCore-launch claim was established. Evidence: b14-hyperliquid, b02-hype and b10-otherx.

### C12 — GitHub tracker labels an unreviewed BNB issue a development signal

**Severity: Medium · Confidence: High on exposure; intent unclassified.** Affected: [BNB → Latest → GitHub](https://quantumrace.net/#bnb), first BNB row, BEPs #750; source-index Issues links also expose it. [API metadata](https://api.github.com/repos/bnb-chain/BEPs/issues/750) records creation **25 December 15:58:37 UTC**, author association NONE, no labels and one comment. It appears with the generic development-signal label. Earlier workers reported remote-execution solicitation in the title; this report does not reproduce that text, endorse it or establish malicious intent. No command was executed.

**Correction:** distinguish unreviewed search hits visibly, and use BNB-specific `is:pr` or editorial relevance review. The **31 December 17:39:33** replay reduced BNB results from 11 to 10, dropping only #750 and retaining #3943. Do not apply a blanket PR-only policy: Hyperliquid's four rows are issues. PR-only is a relevance tradeoff, not proof all remaining content is trustworthy. Evidence: b18, independently corroborating b03-gh/b11-gh.

### C13 — Methodology's five-match claim contradicts GitHub behavior

**Severity: Low · Confidence: High.** Affected: Methodology → How updates work, claiming at most five quantum-related matches per configured source. [Current code](https://quantumrace.net/app.js?v=dec25), observed **31 December**, retrieves 100 rows per page, up to 10 pages per search, and deduplicates results. The actual eight-search replay had **502 unique rows**; the dedicated registry query intentionally has no keyword filter. **Correction:** document pagination, actual search/repository scope, update-time filtering and deduplication; state that results are unreviewed and refresh only while the GitHub tab/page is active. Evidence: b18/b03-gh and direct code read.

### C14 — Advertised X archive window is wider than its contents

**Severity: Medium · Confidence: High on dates/absence; Moderate on completeness obligation.** Affected: X → Sources & filters → “covers the last 30 days”; empty HYPE state. The [31 December archive](https://quantumrace.net/api/social) starts **7 December 21:58:01 UTC**, not around 1 December. Site-linked [HyperliquidX, 4 December](https://x.com/HyperliquidX/status/2128757622732197970), and [ethereumfndn, 2 December](https://x.com/ethereumfndn/status/2128199550837948711), are absent. An empty HYPE result is therefore not evidence of no official update during the advertised span.

**Correction:** state the actual archive range and selection limits, or backfill eligible entries. Separate archive coverage from the manual-review timestamp. A hard 100-post cap, collection cause, deletion checks and exhaustive omission count were not proven. These examples predate the new review window and are baseline coverage defects, not newly missed in-window events. Evidence: b09-x/b10-otherx, with absence reconfirmed during write-up; b17-only full-text assurances are not relied on.

### C15 — Solana X attribution misidentifies the source of a date

**Severity: Low · Confidence: High on video; Moderate–High on quoted text.** Affected: [SOL X card 2135085301491974148](https://x.com/solana/status/2135085301491974148), **21 December 18:49:38 UTC**, which says the video gives a Q1 2027 mainnet target. The full **76.5-second clip** has no narrated/captioned date. [@brimigs's accompanying post](https://x.com/brimigs/status/2135084339293778277) supplies the Q1 wording; X's own embed truncates it, with FX/VX copies corroborating the remainder. **Correction:** attribute Q1 to @brimigs's text shared by Solana, and keep registry rollout unconfirmed. This is a historical item still displayed. Evidence: b24, superseding the earlier sampled-caption uncertainty.

### C16 — Back leaves a different network's field notes open

**Severity: Medium · Confidence: High in emulation; physical-device impact unverified.** Affected: network navigation with View dialog open. **Steps:** Ethereum → BNB → View → browser Back. URL/card returns to `/#ethereum` but dialog still says BNB / LIVE ON TESTNET. Reproduced **6/6** times across two history methods and **1440, 390 and 320 px**, headless Chromium 158, **31 December 17:20:48–17:21:32 UTC**. [Routing code](https://quantumrace.net/app.js?v=dec25) restores network without closing/rebinding the dialog; × and Escape recover. **Correction:** close it and return focus when restoring a route, or give dialogs their own history entries. Physical Android Back may differ because the [HTML close-request model](https://html.spec.whatwg.org/multipage/interaction.html#close-requests) can dismiss a dialog. Evidence: b13, corroborating b05-mob. The corrected R7 timeline reload does not fix this separate path.

### C17 — Selected X filter text is clipped

**Severity: Low · Confidence: High.** Affected: Latest → X, Source “Projects & teams” and Topic “Roadmaps & migration.” On **31 December**, both values clipped at 1440 px and 320 px; at 390 px the topic still clipped. Available widths were approximately 111, 104 and 139 px respectively. [Stylesheet](https://quantumrace.net/style.css?v=archive-1214b) and replay establish the narrow controls. **Correction:** allow fields to expand/stack or expose the full selected values in a summary. This is both desktop and mobile, not body overflow. Evidence: b13/b05-mob.

## 4. Missing information and incomplete follow-through

Editorial absence does not imply absence of development; a tracker hit does not replace reviewed coverage.

### M1 — Ethereum legacy withdrawal credentials: material risk warning absent

**Severity: High · Confidence: High on omission and documented risks; unsettled for the pending-deposit exception.** Affected: ETH View, Timeline and Briefing, especially `eth-consensus-174` on **29 December**. The unchanged data/Briefing has no `0x00`/`8365` warning. The v1.7.4 item describes deposits processed before Heze retaining eligibility, without the wider consequences.

**Primary evidence:** [EIP-8365](https://eips.ethereum.org/EIPS/eip-8365), including its **15 December** revision; [v1.7.3 Izar transition rules, 24 December](https://github.com/ethereum/consensus-specs/blob/v1.7.3/specs/izar/fork.md); [#6107](https://github.com/ethereum/consensus-specs/pull/6107), merged **28 December 22:16 UTC**; [v1.7.4](https://github.com/ethereum/consensus-specs/releases/tag/v1.7.4), published **29 December**; [Foundation notice, 31 December](https://blog.ethereum.org/en/2026/12/31/disallow-new-0x00-validators). The notice was public no later than **15:33:28 UTC** by RSS evidence, potentially after the site's 09:41 review. Earlier specifications already made the topic material.

**Correction:** add a dated operator/depositor warning, cross-linked from the 10 and 29 December entries:

- Under the planned rules, a **new-validator deposit that is skipped** for legacy credentials risks unrecoverable ETH; do not describe that as a refundable rejection.
- An **existing unconverted 0x00 validator** faces exit and **locked balance at Izar**, not necessarily burning or loss of the same kind. Explain available conversion using the BLS withdrawal key.
- Distinguish **top-ups to existing validators** from deposits creating new ones.
- State that the v1.7.4 **test-spec exception for pre-Heze queued deposits conflicts with EIP/notice guidance**. “Processed before Heze” refers to the queue-entry slot, not necessarily final application. Do not promise that the exception will ship.

This is planned behavior, not a claim that mainnet deposits are already being rejected. It does not itself provide PQ protection. Evidence: b08-0x00, corroborating b03-news and the direct absence check. The Foundation page challenged the final write-up request; its content here rests on the earlier dated worker evidence. The source conflict is retained as U1.

### M2 — Scheduled attester-slashing pause lacks a complete operational calendar entry

**Severity: Medium · Confidence: High.** Affected: ETH Upcoming, card “Next published target,” 18/22/24 December pause stories and Briefing. View mentions 7 January and the **30 December Grandine** item correctly says scheduled; this is **not a site-wide absence**. Upcoming instead prioritizes Bogotá's 16–18 January freeze; older stories still say proposed or await approval. Only Grandine of eight relevant client releases is covered.

**Primary evidence:** [EIP-8560](https://eips.ethereum.org/EIPS/eip-8560), Last Call through **6 January 2027**; [mainnet config v1.7.3, 24 December](https://raw.githubusercontent.com/ethereum/consensus-specs/v1.7.3/configs/mainnet.yaml); [Foundation notice, 29 December](https://blog.ethereum.org/en/2026/12/29/cl-upgrade-jan727). The scheduled start is **7 January 2027 06:27:35 UTC, epoch 501,248**. [Grandine 3.0.0, 30 December 13:52:25 UTC](https://github.com/grandinetech/grandine/releases/tag/3.0.0) separately schedules **Gloas/Glamsterdam, 26 January 2027 14:40:23 UTC, epoch 505,600**.

**Correction:** add the pause to Upcoming, link an operational notice and append dated updates to old stories. Tell operators to follow their client-specific upgrade instructions for beacon and validator components. Explain that proposer slashings continue and signing keys do not change. Add Gloas as a separate scheduled milestone. The pause does not activate PQ signatures. Medium reflects that View/Grandine already supply part of this information; earlier workers rated the omission High.

Client evidence missing from the editorial summary, with UTC publication dates:

| Client / primary release | Published | Qualification |
|---|---|---|
| [Lighthouse v9.0.0](https://github.com/sigp/lighthouse/releases/tag/v9.0.0) | 25 Dec 04:47:57 | Pause-support release |
| [Lodestar v2.1.1](https://github.com/ChainSafe/lodestar/releases/tag/v2.1.1) | 25 Dec 19:39:53 | Prefer v2.1.1: [#11478](https://github.com/ChainSafe/lodestar/pull/11478), merged 25 Dec 18:35:09, fixes v2.1.0 missing the setting when `--network mainnet` is omitted |
| [Teku 26.12.1](https://github.com/Consensys-Incorporated/teku/releases/tag/26.12.1) | 26 Dec 08:43:25 | Upgrade instructions are network-specific |
| [Nimbus v26.12.1](https://github.com/status-im/nimbus-eth2/releases/tag/v26.12.1) | 27 Dec 18:50:17 | Upgrade before 7 January |
| [Silver alpha.33](https://github.com/gattaca-com/silver/releases/tag/v0.1.0-alpha.33) | 27 Dec 19:01:18 | **Alpha**, pause support; does not schedule mainnet Gloas |
| [Prysm v7.5.0](https://github.com/OffchainLabs/prysm/releases/tag/v7.5.0) | 29 Dec 02:41:24 | Mandatory beacon/validator upgrade instructions |
| [Ethlambda v3.0.0](https://github.com/lambdaclass/ethlambda/releases/tag/v3.0.0) | 29 Dec 14:01:39 | Separate execution client and slashing-database migration instructions matter |
| [Grandine 3.0.0](https://github.com/grandinetech/grandine/releases/tag/3.0.0) | 30 Dec 13:52:25 | Already covered; bundled Nethermind 2.3.0 needs a further update before Gloas |

Do **not** copy the notice's blanket assertion that every listed release already includes Glamsterdam: [Silver tagged config](https://raw.githubusercontent.com/gattaca-com/silver/v0.1.0-alpha.33/crates/config/chain_spec/src/lib.rs) leaves mainnet Gloas unscheduled, and [#728](https://github.com/gattaca-com/silver/pull/728), opened **30 December 17:16:36**, was still open. That is a **primary-source discrepancy**, not a proven site error. Evidence: b22-fork, with b08-cal.

### M3 — Ethereum fork sequencing needs an explicit three-stage explanation

**Severity: Medium · Confidence: High on stages; Moderate on provisional naming/timing.** Affected: ETH card/View and **29 December** split announcement; **19 December** hashing entry. The site says registration leaves votes unchanged, correctly, but omits important distinctions and subsequent decisions. [ACDE #252](https://forkcast.org/calls/acde/252/) and its [pinned corrected transcript](https://raw.githubusercontent.com/ethereum/forkcast/030e39b03ce1573417f1216bb78b2e9797508f96/public/artifacts/acde/2026-12-29_252/transcript_corrected.vtt), **29 December**, support the following **Correction:**

1. **Contract deployment:** could allow registration requests to queue. **7 January** was floated at **00:23:59**, not agreed or deployed. It is not an erroneous date merely because the slashing pause also uses it.
2. **Heze processing:** [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483) registrations would be processed alongside Heze; withdrawal-address authorization is required and 0x00 validators cannot register. The accompanying execution fork's name is provisional. [Heze v4.1.0 tests, 30 December](https://github.com/ethereum/execution-specs/releases/tag/tests-heze-devnet%40v4.1.0) are test fixtures, not a public-testnet client launch; [#4277](https://github.com/ethereum/execution-specs/pull/4277) remained open.
3. **Izar consensus / Bogotá wallets:** Izar changes validator voting under PQ Orbit; Bogotá later supplies Frames for opt-in wallet migration. A proposed **16–18 January** specification freeze is not activation. The late-Q1/early-Q2 estimate applies to Frames/wallets.

The call's quickest proposed sequence was roughly **27 January Heze**, then **late January/early February Izar**; Lido argued **mid-February at the earliest** for operator readiness. Preserve disagreement and do not turn these into deadlines. Add a naming glossary for historical combined Hegotá devnets versus the split mainnet plan. Update the old hashing discussion: the call selected SSZ tree hashing for signing hash/transaction ID, retained RLP encoding, dropped EIP-4758 for Bogotá and selected a sender-preserving SELFDESTRUCT rule. These are design decisions, not deployed behavior. Evidence: b08-cal/b02-eth; the earlier allegation that a 7 January contract discussion never occurred is withdrawn.

### M4 — Ethereum test/policy provenance and historical draft outcomes remain incomplete

**Severity: Low · Confidence: High.** Affected: ETH registration and Orbit histories/Briefing, prior M2/M6. The current text discusses exit policy but does not identify [#6029](https://github.com/ethereum/consensus-specs/pull/6029), [#6030](https://github.com/ethereum/consensus-specs/pull/6030), [#6031](https://github.com/ethereum/consensus-specs/pull/6031), **21 December test merges**, or [#6050](https://github.com/ethereum/consensus-specs/pull/6050), **22 December 22:03 merge / v1.7.2**. [#6040](https://github.com/ethereum/consensus-specs/pull/6040) closed unmerged **24 December 17:10**; [#12998](https://github.com/ethereum/EIPs/pull/12998), **21 December**, distinguishes validator/builder proof contexts. **Correction:** add these as tests, policy and superseded-draft outcomes, not activation. Live search returning them is insufficient editorial closure. Evidence: b01/b06/b02-eth; linked to the prior register rather than counted as four new findings.

### M5 — Waystone revision needs author advice, activation caution and BIP 360 separation

**Severity: Medium · Confidence: High.** Affected: BTC **30 December** revision story, View, older **17 December** design/**20 December** Stonehedge entries and next-target card. The site correctly warns that moving funds to revised Waystone would not guarantee PQ protection. It omits the authors' advice to choose stronger policies and the proposed output's preactivation warning.

**Primary evidence:** [Corallo, 30 December 20:41:35 UTC](https://delvingbitcoin.org/t/waystone-updates/4108); project [Wayscript #1](https://github.com/BitcoinWaystone/bips/pull/1), [Waystone #2](https://github.com/BitcoinWaystone/bips/pull/2), [P-521 Schnorr #3](https://github.com/BitcoinWaystone/bips/pull/3), all published **30 December**; [pinned Waystone specification](https://raw.githubusercontent.com/BitcoinWaystone/bips/e656aaba7c9838165a531de302e754f3c4307cac/bip-waystone.md). The revision permits standalone secp256k1 while recommending stronger cryptography throughout wallet policies. The spec warns against funding proposed outputs before activation. P-521 remains a classical scheme; it is not synonymous with PQ signing.

**Correction:** add an accessible policy/activation explanation: a permitted classical alternative can bypass the PQ alternative; an optional backup does not guarantee PQ authorization. Protection would depend on activation, migration and the actual spending policy. Do not fund the proposed output before activation. Explain that [BIP 360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki) reference work is distinct: Waystone #2 proposes replacing it, with a different leaf assignment. A merged BIP 360 reference check is not Waystone implementation. Attribute Corallo's announcement of collaborative drafts, link the project repository, and label upstream [#2443](https://github.com/bitcoin/bips/pull/2443#issuecomment-8233784367)/[#2444](https://github.com/bitcoin/bips/pull/2444#issuecomment-8233989295) closures, **30 December 20:29:56/20:39:20**, as routing mistakes rather than design rejection. Cross-link older designs as partly superseded. No activation or user-funding instruction was found on the site. Evidence: b07-btc/b23; independent write-up read of the pinned specification and announcement. The report does not evaluate research assertions about elliptic-curve attacks.

### M6 — Bitcoin migration/cost models need their material qualifications

**Severity: Low · Confidence: High on reported assumptions/arithmetic; Moderate on unreproduced inputs.** Affected: Briefing `btc-2026-12-22-p2mr-space`, View, `btc-p2mr-model`; `btc-vault-costs`. The site correctly presents the P2MR result as conditional and the vault question as debate, but omits material follow-through.

**Primary evidence:** [BlockSavvy, 22 December 16:01:39 UTC](https://delvingbitcoin.org/t/exact-blockspace-lower-bounds-for-mainnet-p2mr-migration-block-961-000-census/3951), [pinned v14 report](https://raw.githubusercontent.com/BlockSavvy/QRCLib/16568f370239998ec8d1d20493b5d380bfb088b5/docs/p2mr-migration-bounds.md); [moonsettler reply #8, 28 December 13:44:36 UTC](https://delvingbitcoin.org/t/case-for-vault-in-the-post-quantum-migration-era/4041/8), after [gmaxwell #7](https://delvingbitcoin.org/t/case-for-vault-in-the-post-quantum-migration-era/4041/7).

**Correction:** retain **72,083 blocks / 144 = 500.576 days**, approximately 501 days, as a sponsored pooled lower bound assuming BIP 360 activation and 10% capacity. The model's **94,014,109 exposed outputs** are a census at height 961,000. Add that only **1.603%–33.340%** self-fund fees across **216 scenarios**, none yielding full unsponsored completion. The other ownership partitions are not forecasts. Add the reply's approximate **246 vB versus 171 vB** comparison, explicitly against direct **secp256k1 + P-521**, which contains no PQ signature. Savings against stateless SHRINCS remain unquantified. Private fee-grid inputs and exact transaction boundaries were not independently reproduced. Evidence: b23; no attack-model/hardness conclusions are drawn.

### M7 — Solana experimental network evidence needs a rebuild date and suitable citation

**Severity: Medium · Confidence: High on cluster history/accepted transactions; Moderate on original launch time.** Affected: SOL View, **18 December** timeline and Briefing `sol-2026-12-18-edgenet-v2`. The current public-test-cluster claim is supported, but its source [Kit #2281](https://github.com/anza-xyz/kit/pull/2281), **18 December**, is a local-validator SDK example, not a network launch record.

**Primary evidence:** [Edgenet info.json](https://edgenet.solana.com/info.json), created **23 December 15:30:47 UTC**; genesis slot 0 **15:31:15**; retained ledger from **27 December 08:28:45**. At the [Edgenet RPC](https://edgenet.solana.com/), finalized v2 transaction `8957b9d0338aaf003971a20fed53462dc09df005f94734f733934cb22ee3af01`, slot **3,655,543**, has block time **31 December 16:44:32**, before the audit endpoint, status Ok, with an ML-DSA-44 signer whose address pays fees. A second accepted example dates to **27 December 08:28:49**. These are existing read-only records, not transactions created for this audit. Acceptance was checked; signatures were not independently recomputed.

**Correction:** date the 18 December announcement separately from the **23 December rebuilt cluster**. Cite info.json and the dated RPC record; label Kit as a local SDK example. Describe the software as an experimental [apfitzge/agave fork at 4a6dd2f](https://github.com/apfitzge/agave/commit/4a6dd2f873daba301e5e67733742a0cde7295a42) reporting alpha.2, not functionality already delivered by the upstream tag. Its 14-day TTL suggests expiry around 6 January unless renewed, not a promised service lifetime. The first instance's exact launch and pruned history remain unverified. Evidence: b22-sol/b08-solev, superseding reliance on the later 17:16 test record.

### M8 — Solana's February transaction-size milestone is missing

**Severity: Low · Confidence: High on published target; no confidence implied in delivery.** Affected: SOL Upcoming, View and **17 December** roadmap Briefing. The [17 December Foundation roadmap](https://solana.com/news/solana-accelerates-post-quantum-roadmap-to-february-including-consensus) gives **January 8 KB**, then **February 12 KB**, alongside February native signing/finality goals. [SIMD #791](https://github.com/solana-foundation/solana-improvement-documents/pull/791), opened **23 December**, is an open 12-KiB proposal depending on SIMD-0742. **Correction:** add the February target without replacing January, distinguish roadmap KB from proposal KiB, and show dependency/proposal status. Keep registry availability, native transaction signing, finalized-block safety and end-2027 Quantumglow liveness separate. A roadmap statement that SIMD-0759 is accepted for implementation does not change its document header from Idea; #772's merged Draft is also not client activation. Evidence: b08-solev/b07-sol, using the Foundation's published MDX where direct access failed.

### M9 — BNB 2027 roadmap is not fully reflected in the calendar

**Severity: Medium · Confidence: High.** Affected: BNB View, Timeline and **30 December** roadmap Briefing. The [2027 roadmap, 30 December](https://www.bnbchain.org/en/blog/bnb-chain-tech-roadmap-2027) adds **H1 2027 middleware testing** of signing latency, payloads, gas and tooling compatibility, plus an emergency-migration rehearsal. These are distinct from the smart-account Hooke target and subsequent validator work. It separately schedules **New L1 public testnet in Q1 after Devnet-4**, broader H1 integration and **conditional H2 mainnet**.

**Correction:** add a middleware integration checkpoint and separate New L1 milestones. Preserve the supported **mid-to-late January BSC Hooke target** and **3 January v1.8.3 validator deadline** as different items. Describe opt-in **compatible smart accounts**, not automatic protection of existing wallets; same-address migration and validator signatures belong to later phases. The roadmap's throughput figures are estimates for different transaction/account paths, not measured chain-wide PQ coverage or directly comparable native-transfer benchmarks. Evidence: b02-bnb/b15-bnb, plus a write-up read of the roadmap/Hooke notice.

### M10 — Hyperliquid documentation conflict and enrollment limitations are missing

**Severity: Medium · Confidence: High on conflicting documents and documented caveats; unresolved on runtime scope.** Affected: HYPE View, **29 December** Briefing/timeline and Q1 target. View correctly says HyperEVM coverage is unconfirmed, but does not explain the evidence conflict or 20–28 December sequence.

**Primary evidence:** [Core guide](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api/core-endpoint), published **20 December 16:18:25 UTC**; [original example, 20 December 16:15:56](https://raw.githubusercontent.com/hyperliquid-dex/slh-auth-example/8cd7bc882861531df2e58367f2c8ee85415a2af8/README.md); [revised README, 24 December 00:39:28](https://raw.githubusercontent.com/hyperliquid-dex/slh-auth-example/9b0e4fff75b4e6610c3cf3be6b8f75c56b4d8865/README.md) and its [signing implementation](https://raw.githubusercontent.com/hyperliquid-dex/slh-auth-example/9b0e4fff75b4e6610c3cf3be6b8f75c56b4d8865/src/signing.rs); tester [issue #3](https://github.com/hyperliquid-dex/slh-auth-example/issues/3), **24–27 December**, and [issue #4](https://github.com/hyperliquid-dex/slh-auth-example/issues/4), **28 December**, unresolved.

The guide excludes **CoreWriter and HyperEVM**; the revised example includes HyperEVM submission through a different RPC method. It also changes the documented signing-envelope format. The later issue reports the printed example failing. Three HyperEVM chain-998 transactions in blocks **73,142,231 / 73,142,302 / 73,142,309**, **24 December 23:12:13 / 23:13:23 / 23:13:30 UTC**, had successful inclusion in the earlier RPC check. This does not prove that the extra authorization was enforced. A later explorer lookup failed; the evidence classes must remain separate.

**Correction:** publish a dated conflict note rather than choosing an interpretation. State CoreWriter is **documented as unsupported**, with HyperEVM enforcement unresolved pending maintainer clarification. Add per-signer enrollment, dual authorization for covered actions, current-key authorization to replace/clear a key, and the risk that losing the SLH secret prevents further actions. A master's enrollment does not cover API wallets; direct multisig support differs. Mark tester reports of deposit requirements, wallet incompatibility and gas friction as reports, not universal protocol rules. Qualify whether agent enrollment was live. Retain the Q1 **proposal** label and no verified mainnet/validator date. Evidence: b14-hyperliquid plus b02-hype; no cryptographic attack or enforcement-bypass test was attempted.

### M11 — Repository coverage excludes directly relevant work

**Severity: Medium · Confidence: High on exclusions and cited work; Moderate on relative priority.** Affected: GitHub query configuration and corresponding reviewed histories. [Current queries](https://quantumrace.net/data.js?v=dec31), checked **31 December**, omit relevant work. **Correction:** add the following coverage:

| Repository | Dated evidence | Recommended coverage |
|---|---|---|
| [BitcoinWaystone/bips](https://github.com/BitcoinWaystone/bips) | #1–3 opened **30 Dec**; project drafts absent while closed upstream #2443 appears | Add a project-repository query; a worker test returned all three. Distinguish draft review from activation. |
| [anza-xyz/kit](https://github.com/anza-xyz/kit) | #2283 **18 Dec**, #2290 **21 Dec**, #2295 **22 Dec 14:43** merged on experimental branches; #2303 and #2324–26 **28 Dec** remain open | Add typed-signature/ML-DSA queries and reviewed SDK follow-up. A tested candidate returned 16 rows. Do not call experimental merges a released mainnet SDK. |
| [bnb-chain/reth-bsc](https://github.com/bnb-chain/reth-bsc) | [#687](https://github.com/bnb-chain/reth-bsc/pull/687), precompiles merged **17 Dec 07:12:07**; [#725](https://github.com/bnb-chain/reth-bsc/pull/725), vectors opened **29 Dec 11:44:08** | Add `is:pr` coverage, preserving open/merged distinctions. A candidate returned eight results. |
| [ethereum/sys-asm](https://github.com/ethereum/sys-asm) and [grandinetech/grandine](https://github.com/grandinetech/grandine) | [sys-asm #64](https://github.com/ethereum/sys-asm/pull/64), merged **29 Dec**; Grandine **30 Dec** mandatory release / #1181 signal | Add reviewed system-contract and operator-release monitoring. EIP/spec queries alone do not cover client readiness. |

Also consider release feeds for consensus/Heze tests, leanVM and Agave: the current issue/PR tracker does not monitor releases or discussions. Prior BNB vector finding M7 remains open for both clients. Budget queries/cache first to avoid worsening the observed quota failure; raw result counts above are diagnostic observations, not promises of ongoing complete coverage. Evidence: b18/b03-gh/b07-btc/b07-sol. This finding consolidates prior Kit/vector gaps and the new repository exclusions.

### M12 — Material X follow-ups omitted; archive attribution can be clearer

**Severity: Low · Confidence: High on identified absences; Moderate on mandatory inclusion.** Affected: X archive and relevant ETH/BNB/MULTI filters. Two in-window candidates absent from the current 100 IDs:

- [Ethereum Foundation operator notice](https://x.com/ethereumfndn/status/2137901173965246779), **29 December 13:18:54 UTC**, linking the [scheduled-pause notice](https://blog.ethereum.org/en/2026/12/29/cl-upgrade-jan727). It has no quantum keyword in its visible text, but is directly related to a migration milestone already covered in Briefing. Include as an operator follow-up or clearly disclose keyword-only omissions.
- [Binance third Quantum Readiness AMA](https://x.com/binance/status/2138289003975557270), **30 December 15:00 UTC**, announcing **5 January 2027 15:00 UTC**. The second AMA is present. Add as exchange commentary/MULTI, not evidence of deployment.

For [Solana's 23 December Quantumglow roundup](https://x.com/solana/status/2135691893073641912), credit [Wattenhofer's reference list](https://x.com/TheWattenhofer/status/2135656180420665735) pointing to **Anthropic's notes, 22 December**, rather than implying his own deployed-network findings. No technical assessment of that research is made here. Distinguish Solana's ecosystem roundup from protocol testing, naming the underlying projects when appropriate.

**Correction:** add/contextualize eligible follow-ups and show the selection rule. These are editorial omissions, not proven failures of automatic collection: automation stopped 19 December. Earlier in-window candidate ledgers overlapped on two Binance posts; the correct included total is **28**, not 30. Evidence: b15-other/b15-bnb/b22-fork/b24; absences reconfirmed during write-up.

## 5. Unresolved questions — do not publish as settled errors

Severity reflects the consequence of leaving the uncertainty unexplained.

| ID / severity / confidence | Component, unresolved evidence and correction |
|---|---|
| U1 / High / High that sources conflict | **ETH v1.7.4 deposit story.** [#6107, 28 Dec](https://github.com/ethereum/consensus-specs/pull/6107) exempts earlier queued new-validator deposits; [EIP-8365](https://eips.ethereum.org/EIPS/eip-8365) and the [31 Dec notice](https://blog.ethereum.org/en/2026/12/31/disallow-new-0x00-validators) differ. Flag the disagreement and seek final fork/client rules. Do not guarantee safety or assert deployed loss. See M1. |
| U2 / Medium / High on lack of agreement | **ETH registration/Izar target dates.** [29 Dec call](https://forkcast.org/calls/acde/252/) contains contested deployment/upgrade windows and late-registrant exit-versus-pause discussion. Izar has no fixed date; its occurrence is also the pause's stated end condition. Keep estimates speaker-attributed and unsettled. |
| U3 / Medium / High on evidence limit | **HYPE View coverage.** [24 Dec example](https://github.com/hyperliquid-dex/slh-auth-example/tree/9b0e4fff75b4e6610c3cf3be6b8f75c56b4d8865), [issues #3/#4](https://github.com/hyperliquid-dex/slh-auth-example/issues) and successful testnet inclusions do not establish enforced HyperEVM dual authorization. Recognized mainnet handlers/null account state do not establish activation. Retain uncertainty, key/agent limits and guide conflict; M10. |
| U4 / Low / Moderate | **X inclusion policy.** [Armstrong, 23 Dec 07:36:42](https://x.com/brian_armstrong/status/2135640727719739420), quoting [Lunglhofer, 22 Dec 12:18:36](https://x.com/JLunglhofer/status/2135349283129843859), is absent. Network names occur in quoted media/captions. Clarify whether quoted media counts before labelling this an eligible omission. Credit the underlying speaker if included. |
| U5 / Low / High on missing evidence | **SOL availability.** Registry deployment/customer enablement and the original Edgenet launch time remain unverified. [23 Dec cluster metadata](https://edgenet.solana.com/info.json) establishes the rebuild, not the first launch. Keep “rollout unconfirmed”; do not call December missed before 1 January. Squads' test evidence does not establish a broad customer rollout; C7. |

## 6. Optional improvements and simulated failure behavior

These are recommendations, not additional confirmed production failures. All site observations below are dated 31 December 2026; source code is the unchanged [app](https://quantumrace.net/app.js?v=dec25)/[data](https://quantumrace.net/data.js?v=dec31).

| ID / severity / confidence | Affected behavior; evidence; recommended change |
|---|---|
| O1 / Low / High | **Briefing outage fallback.** A simulated 503 shows nine bundled items ending 4 Dec, with old Solana/BNB/HYPE targets and no prominent saved-edition warning. Live API was 200. Label the fallback's date and outage visibly; update stale baseline copy. This was an injected failure, not an observed outage. |
| O2 / Low / High | **Latest News.** Matches the global newest Briefing item, BTC `btc-second-spend-4141`, 31 Dec 07:14:02.624 UTC, even under another network. Clicking resets filters. Show network/date and selection rule, or preserve selection. No factual mismatch with the lead was found. |
| O3 / Low / High | **Desktop/mobile readability.** Desktop uses 66% scale; some 12 px text renders near 7.9 px. Consider larger body/status text and navigation within long field notes. The status square is visually tiny but its measured hit area is about 25×25 px desktop / 39×39 mobile. Withdraw the earlier 6×6 target-size finding; no WCAG conformance verdict is made. |
| O4 / Low / Moderate–High | **GitHub latency.** Eleven pages exceed GitHub's [10 anonymous searches/minute limit](https://docs.github.com/en/rest/search/search). A live 403 recovered after about 60 seconds; one load took 63.5 seconds and showed misleading unavailable/pending status. Cache or pace requests; distinguish pending from failed per network. This differs from the fixed 422 syntax error. |
| O5 / Low / High | **GitHub context.** Source-index links omit the date floor; 44/130 open PRs are drafts. Add the date floor, draft badges and created/merged dates. Explain update-time inclusion and branch-sync noise. |
| O6 / Low / High | **Editorial consistency.** Generate View/Timeline/Briefing from a shared event record; show dated addenda and publication/revision times, version and stage/layer badges. The 100-item Briefing limit is not an unlimited archive. Normalize X handle casing: five URL-case pairs refer to the same documents. |
| O7 / Low / High on deployment evidence, Moderate on inclusion priority | **ETH verifier X story, 30 Dec.** [Project README](https://github.com/nconsigny/evm-pq-verifiers#on-ethereum-mainnet) and [creation receipt](https://etherscan.io/tx/0xd792beb9612c11e01ecc1e15af0a21559636a382b58bbf282b97baa835e9fc82) establish experimental contract deployment, not wallet migration. Three creations occurred 30 Dec 15:04:47–15:05:11 in blocks 26,743,894–896. If added, label third-party/experimental, no independent audit, not an activated EIP-8141 proof-frame verifier. The existing post summary itself matches its source. |

## 7. Coverage, observations and research limits

The public site is one page with network filters, sections, tabs and dialogs, not five separate applications. Workers inspected all five cards/field-note histories, Upcoming/completed timelines, X/source/topic filters and archive loading, Briefing/Latest News, GitHub/source index, Methodology and desktop/mobile navigation. Primary research included project announcements, pinned specifications/diffs, release/merge metadata, call transcripts, project documentation and read-only RPC records. No site changes, signing, transactions or faucet use were performed.

| Surface | Observed coverage/result |
|---|---|
| View history | BTC 28 / ETH 55 / SOL 22 / BNB 13 / HYPE 4 = **122** entries |
| Timeline | **106** entries: 92 completed + 14 upcoming |
| Briefing | **100** items: BTC 25 / ETH 53 / SOL 12 / BNB 8 / HYPE 1 + 1 MULTI |
| In-window editorial events | **53 per corresponding surface**, BTC/ETH/SOL/BNB/HYPE 13/32/3/4/1; do not sum overlapping surfaces. ACDC #194 uses scheduled 14:00, not verified decision time; excluding it gives 52. |
| X | **100 unique IDs**, 92 grouped stories, 60 initially; two five-post threads explain the reduction. **28 in-window posts**: 3/4/6/15/0. All authors/days checked with first-party embeds; 13 in-window texts truncated. No duplicate-ID defect established. |
| GitHub | **8 valid queries / 11 pages / 575 raw → 502 unique rows**: BTC 43 / ETH 350 / SOL 94 / BNB 11 / HYPE 4. All 502 matched API records; seven destinations sampled. This is query correctness, not complete repository coverage. |
| Fixed links | **325 URL strings** = 295 verified + 29 access-limited + 1 failed. Five casing pairs make 320 documents. Dynamic tracker rows are a separate set; fallback adds no new destinations. All 18 internal routes worked. |

X manual review and Briefing success were stamped **31 Dec 09:41:39 UTC**; X automated success was **19 Dec 06:53:05**, with archived status. These clocks do not prove exhaustive human review. Primary X tags are BTC 14 / ETH 19 / SOL 35 / BNB 27 / HYPE 0 / MULTI 5; network-filter memberships can overlap. Briefing's 93 exact source strings reduce to 92 when the shared fragment variant is normalized.

The 18:08 write-up fetch reproduced these worker digests exactly:

| Resource | SHA-256 |
|---|---|
| `data.js?v=dec31` | `85fdc3d08b666c4630f0d529f495206ab44828ad97e1e8483c75cb45b63e97f3` |
| `app.js?v=dec25` | `43e2d5b5cc6501f3587fd29d94f035fc0cbcc4a36fce09eb0caf2a44abb9bc7f` |
| `/api/briefing` | `b7e761c2b8d53baab36e2f9e1664561b44745649586f42ff87dea687037db1e6` |
| `/api/social` | `78a22332665ccf90e19b6c5e3c4eaf35f9e1e960a94b951e211762fcde403101` |

These identify content, not published version 78 or an immutable capture at the endpoint. Later upstream merges were excluded from findings about that endpoint.

**Limits:** 29 fixed destinations remained content-unverified in the link pass: six Solana pages, two Coinbase Help pages, two BscScan pages, Binance Square, Strategy media and 17 X profiles. Browser retest encountered 24 barriers and left five Solana requests unattempted after rate limiting. These are not 29 broken links. Foundation MDX at [fd4023e, 31 Dec](https://github.com/solana-foundation/solana-com/tree/fd4023e9b76e0598118e3589ce18e5bb6d43e8df/apps/media/content) partly fills Solana content gaps. X shells/403/429 limited full-text/deletion checks; third-party copies were used for truncated BNB/video context and are labelled. No exhaustive X omission claim is made. BNB 22–29 Dec search coverage was partial.

Rendering used headless Chromium 158, including 1440/1366 desktop and 390/320 px emulation. No body overflow was observed; narrow controls and stale-dialog behavior were reproduced. No physical iOS/Android, Safari, Firefox, screen reader or full accessibility certification. No custody balance audit, protected-account census, cryptographic signature recomputation, node replay or HyperEVM enforcement test. No baseline snapshot establishing regression; no exhaustive research after 16:45:02. Source events, announcement times, review stamps and site-publication times are not interchangeable.

## 8. Evidence provenance and decision record

The report reconciles **root-1-01** (25 results, b01–b11) and **root-1-02** (16 results, b12–b24). Result keys above map to: b01/06 prior closure; b02/07 networks; b03 components; b04/12/19 links; b05/13 usability; b08 editorial evidence; b09/17/21 census/date checks; b10/15/24 post evidence; b11/18 tracker; b14 support; b16 deployments; b20 accounting; b22 milestones; b23 Bitcoin estimates. Primary URLs appear beside findings.

Eight result-source checks were flagged without a supplied reason/source identity. Unsupported claims were corroborated, qualified or omitted. Superseded claims include elapsed-December Solana failure, earlier X counts, devnet-2 retirement date, version-78 verification and tiny hit area. Worker acceptance does not certify claims. **No code trunk/wave commit exists**; supplied trunk is null.

No new batch is requested in this write-up. The terminal decision is embedded here to preserve the sole named output; earlier batch briefs/results remain supplied audit inputs, not new work orders:

```json
{"notes":"Consolidated the two root reports, retested public content digests and baseline provenance, preserved unresolved source conflicts and unavailable accounting. Deliver the read-only audit report. No further batches or website changes are required.","spawn":[],"finish":true}
```

## 9. Swarm cost and completion

**Total swarm cost: unavailable.** At **31 December 17:34 UTC**, b20 matched this exact audit to [public job 25d2aa73-22ae-43e3-b0ba-f57acc217b7e](https://explorer.imd.fun/jobs/25d2aa73-22ae-43e3-b0ba-f57acc217b7e), listed 16:42:54 UTC, but found no cost field, settlement or charge lines. The write-up re-read likewise exposed no attributable total. Currency, orchestration/retry charges and final settlement status cannot be supplied. **41 accepted research items across 24 settled batches are workload, not cost.** No prior audit price, unused allowance or inferred zero has been substituted. A monetary total requires the job's final accounting record.

This read-only audit modifies no website and certifies no chain's end-to-end PQ safety.
