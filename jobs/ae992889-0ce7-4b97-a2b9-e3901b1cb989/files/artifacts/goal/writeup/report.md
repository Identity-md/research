**Quantum Race: independent publication and usability audit**

**Audit: 5 December 2026, UTC.** Supplied observations run approximately **14:05–15:08**; the principal website inventory is **14:37:13–14:37:14**, and the final site request ended **15:03:27.898**. Direct publisher confirmations for this write-up ran **15:30:56–15:35:40**. These confirm source material, not a newer website snapshot. Earlier approximate times are not treated as precise request records.

**The tracker generally distinguishes proposals from activation, but sometimes overstates the scope of targets.** Ethereum’s end-2027 organizational goal is real; formal replacement of the earlier, separately scoped 2028/2029 milestones remains unsubstantiated. Bitcoin rescue coverage and Solana’s March deliverable need clearer limits. BNB’s testnet and Hyperliquid’s proposal windows are substantially correct. Anonymous access varied, and the client attempts a refresh POST on ordinary loading. Freshness, excerpts, classifications and filters need improvement.

This audits publications, not cryptographic security, asset safety or live chain state. Publisher assertions establish what was announced, not that it works. The website identifies claims; its “audited” labels and earlier audits are not corroboration. **High** means a materially misleading principal target; **Medium**, consequential omissions/access/evidence presentation; **Low**, narrower clarity or usability; **None**, supported wording. Existing caveats reduce severity. Hypothetical errors absent from the site are not findings.

| Priority | Finding | Action |
|---|---|---|
| 1 · High | ETH end-2027 beside three-layer scope; earlier dates “superseded” | Retain the EF goal; separate completion criteria, earlier milestones and approval (E1). |
| 2 · Medium | Anonymous content and required assets intermittently gated | Make public reads and canonical redirects consistent; no permanent recovery established (W1). |
| 3 · Medium | Load-time refresh POST; hidden stale/source-error state | Read cached GETs; expose last success/errors; no live refresh or charge tested (W2–W3). |
| 4 · Medium | BTC rescue wording omits unknown coverage | Describe conditional restrictions, unspecified rescue and possible unspendability (B2). |
| 5 · Medium | SOL “asset protection” obscures enrollment/later switch | Name recovery-key registration and eligibility; date is supported (S1). |
| 6 · Medium | Excerpts, topic labels and MULTI filtering obscure evidence | Restore qualifiers, group threads, distinguish opinion/testing, disclose exclusions (X/U1). |
| 7 · Low | BNB/HYPE metadata | Preserve accurate caveats; attach component and stage to each date (N1/H1). |

Coverage: **five cards/field-note histories, eight Horizon rows, 18 source links, nine live/static Briefing stories, 40 unique X IDs, 17 accounts (13 represented)**. Algorithm claims embedded in these records/specifications were checked; no additional standalone algorithm catalogue was established. There is no code deliverable/trunk commit (`trunk: null`). Reads were anonymous GET/HEAD; interface evidence distinguishes code, simulation and isolated rendering. No authentication, access-control bypass, live refresh/write endpoint, paid provider request, scheduled task or website modification was performed for this write-up. Only this report is delivered.

**Ethereum — dates, authority and scope**

**E1 · High · Real organizational goal; equivalent-scope supersession unsubstantiated.** [data.js][data] `CHAINS[1]` puts “ACCOUNTS, CONSENSUS, DATA” beside “End 2027.” Field notes call the earlier dates “historical statements, superseded as the current headline target”; `history[2]` and `HORIZON[6]` reinforce this, and Briefing `eth-2026-12-02-ef-target` says “This updates its earlier public timeline.” Its explicit “not an approved fork or activation date” caveat is correct and should remain.

The [EF post][ef-x], **2 Dec 18:48:07 UTC**, says exactly: “The EF is putting its full weight behind helping Ethereum reach PQ security before the end of 2027, without compromising its existing security guarantees, liveness or decentralization.” Its quoted speaker [@aerugoettinea][aue-x], **16:59:55**, adds: “The EF, for its part, will work tirelessly to ensure Ethereum reaches full PQ safety within 2027.” Both were reopened at their publishers. The stronger nested quote must not be silently attributed as the EF account’s own wording.

A newer EF goal and headline are supported. Neither statement defines account adoption, validator finality or PQ blob completion separately, names a fork, or expressly replaces the older internal milestone. It is wrong both to deny the EF’s 2027 goal and to claim formal replacement of an equivalent complete-transition schedule. The evidence also does not justify insisting the old deadline remains definitive today.

**Correction:** “The EF publicly backs PQ security before end-2027, preserving security, liveness and decentralization. Detailed layer-by-layer completion criteria and mainnet dates are unconfirmed. Earlier publications described separately scoped 2028/2029 milestones; an explicit replacement decision was not found.” Separate the headline goal visually from overall research scope and preserve dated earlier authorities.

| Source publication/event | Primary source and supporting evidence | Authority/stage/date meaning |
|---|---|---|
| **7 Sep 2026** | [Protocol priorities][ef-sep]: “The EF Protocol cluster is aiming for Ethereum L1 to be quantum-resistant across all three layers (execution, consensus, and data) by December 2029.” | Internal planning milestone; reassessment planned January 2027. Not activation. |
| **3 Nov**, reported **23 Nov** | [PQAI #0][pq0]: “At Devcon, Justin Drake put forward December 2028 as a target, with 2029 still the EF's internal deadline with a timeline review planned for January.” | Drake’s aspiration versus then-internal EF deadline. Exact speech not independently transcribed. |
| **11 Nov 20:51:58 UTC**, forum | [Ethlabs author copy][ethlabs-page] / [original][ethlabs-forum]: “pqai27 means pqai-ready in 2027, and pqai-scaled as the stretch goal.” | Independent lab’s proposal asking core developers to prioritize it, not network adoption. |
| **23 Nov** | [PQAI #0][pq0]: “Early specs have started and we already started to iterate on our first pq-cl devnet.” | Reported consensus devnet; not demonstrated account/DA deployment. |
| **27 Nov** | [Strawmap changelog](https://github.com/ethereum/strawmap/issues/6); [Drake interview transcript](https://www.bankless.com/podcast/could-ai-break-cryptography-before-quantum-computers-justin-drake), 43:34, 45:11–46:41 | Draft moves full PQAI to I*, some to H*. Drake supplies mid-2028 estimate; neither drawing nor interview is ACD approval. |
| **2 Dec 18:48:07 UTC** | [EF X][ef-x], quoted above | Organizational end-2027 ambition; no defined fork/completion criteria. |
| **3 Dec** | [ACDE #250 summary](https://raw.githubusercontent.com/ethereum/pm/master/.github/ACDbot/artifacts/acde/2026-12-03_250/tldr.json) / [agenda](https://github.com/ethereum/pm/issues/2316) | Execution-client alignment on FOCIL deferral; minimal PQ Hegotá discussed, further scoping/consensus-layer consideration pending. Generated summary is not ratification of a full-transition date. |

**Later checks:** [EF quoting Drake](https://x.com/ethereumfndn/status/2128548783864603050), [EF quoting Thiery](https://x.com/ethereumfndn/status/2128548613483876480), **3 Dec**, and [Buterin’s account explanation](https://x.com/VitalikButerin/status/2128671226604495203), **4 Dec**, show prioritization/design, not that missing approval. Drake’s “in months” remains personal forecasting. Inspected blogs, X, EIP/forum histories and public ACD records found no approved full-PQ mainnet date; December 10/17 calls and January review were future. The [PQ FAQ](https://pq.ethereum.org/) (**27 June update**) and [ethereum.org security page](https://ethereum.org/roadmap/security/quantum-resistance/) (**23 October update**) are older 2029 assessments and cannot disprove the December goal. The [1 December Hoodi notice](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule) schedules Glamsterdam **testnet** for December 15, 19:12:24 UTC, with mainnet TBD there; it is not PQ activation.

**E2 · Medium · Ethlabs attribution is correct; readiness fallback missing.** Card, `HORIZON[4]` and `eth-2026-11-11-pqai27` correctly distinguish ready/scaled and call full capacity a stretch goal. The [11 November proposal][ethlabs-page], by Caspar Schwarz-Schilling for Ethlabs, defines readiness: “Consensus is post-quantum and every user has a post-quantum route for their account.” Scaled means full-capacity PQ transactions **and blobs**. It adds: “L2s can be pq-secure by using the calldata from pq-enabled transactions.” This is a costlier/reduced-capacity fallback, not PQ blobs at scale.

**Correction:** name consensus/account routes plus calldata fallback in 2027, full-capacity transactions/blobs as stretch, and no demonstrated network adoption. Ethlabs’ assertion that EF had “already moved” 2029 to 2028 is its interpretation; EF’s later November account explicitly distinguishes the dates. The December goal does not prove adoption of the complete pqai27 package or its causal influence.

[Forum history][ethlabs-forum] has six versions through **17 Nov ~14:51:40 UTC**. [Revision 5](https://ethereum-magicians.org/posts/76490/revisions/5.json), **12 Nov**, qualified “post-AI” as “(plausibly)” and “not provably”; [revision 6](https://ethereum-magicians.org/posts/76490/revisions/6.json) changed markup. Preserve those qualifications. Link the forum beside the author copy; the exact 20:51:58 time belongs to the forum, while the author RSS has a different same-day time.

**E3 · Low–Medium · Specify the component behind each maturity claim.** “SPECS & DEVNETS / Early devnets are underway” spans three layers; [PQAI #0][pq0] establishes a first consensus devnet, not all-layer operation. This does not prove there is only one devnet anywhere. **Correction:** “Early specs; first PQ consensus devnet reported; account migration and blob commitments are separate workstreams.”

[EIP-8530][eip8530], **created 3 Dec**, remains **Draft**: “This EIP replaces the Boneh-Lynn-Shacham (BLS) signature scheme with the eXtended Merkle Signature Scheme (XMSS) for consensus signatures.” Its rationale uses leanXMSS/STARK aggregation. Visible site copy correctly says draft/no activation; live Briefing scope “consensus / accounts / data (see summary)” is overbroad. **Low correction:** scope to consensus signatures, attestation aggregation and validator/builder key migration. Metadata is not a visible all-layer-deployment badge. [Addition PR](https://github.com/ethereum/EIPs/pull/12801) and [author thread](https://ethereum-magicians.org/t/eip-8530-post-quantum-consensus-signatures/30592), including December 4 follow-up, did not establish status promotion.

[PQAI #1][pq1], **24 Nov**, says “We recommend Keccak-256 as the hash function for Ethereum's hash-based cryptography.” Site recommendation/not-migration wording is supported; related Keccak-duplex/SHAKE256 uses are distinct.

**Bitcoin — output design, migration restrictions and the January target**

**B1 · Supported; None.** `CHAINS[0]` correctly describes draft P2MR long-exposure protection, without PQ signatures or independent short-exposure protection. [BIP 360][b360] says **Draft, Specification**, assigned **18 Dec 2024**, version **0.12.1**: “This document proposes a new output type: Pay-to-Merkle-Root (P2MR), via a soft fork.” It limits protection to “long exposure attacks”; short-exposure attacks may require PQ signatures. Scope is UTXO spend validation, not proof-of-work replacement or data availability.

**Retain, precisely:** proposed outputs remove Taproot key-path spending; protection depends on appropriate use and does not cover every existing coin. P2QRH/P2TSH are earlier names. The **2 Dec** file correction and **3 Dec** [test-vector merge #2232](https://github.com/bitcoin/bips/pull/2232) did not change Draft status. [PR #2388](https://github.com/bitcoin/bips/pull/2388), opened **4 Dec**, remained an unmerged depth-zero-rule proposal in inspected records.

**B2 · Medium · Rescue conditions do not establish a working rescue.** Field notes say “an informational migration draft with quantum-safe rescue conditions for legacy spends, dependent on a future PQ signature proposal.” [BIP 361][b361], assigned **11 Feb 2026**, is **Draft, Informational** and specifies no rescue protocol. Its exact caveat: “It remains to be seen how much of the legacy Bitcoin supply can be theoretically covered by such rescue protocols.” A P2PK rescue is “not currently believed possible … as no knowledge asymmetry is known.”

The [April 17 correction, merged April 20][b361-fix] replaced the **April 14** Phase B invalidation/Phase C recovery structure. Phase B now “Restricts ECDSA/Schnorr spends by encumbering them with a quantum-safe rescue protocol”; Phase C was removed. Phase A is approximately **160,000 blocks after hypothetical activation**; Phase B is **two years later**, approximately five years from activation. These are relative proposal intervals, not approved calendar dates.

**Correction:** “Unadopted BIP 361 would restrict legacy spending through an unspecified quantum-safe rescue process. Coverage is unknown; no P2PK rescue is known in the draft. Coins that neither migrate nor qualify for an adopted rescue or alternative could become unspendable. Timing starts only after hypothetical activation.” Hardened BIP-32 proofs, ZK-STARK research and commit/reveal are candidates, not guaranteed recovery. Hourglass needs separate adoption. [Lopp’s Dec 3 personal reservations](https://gnusha.org/pi/bitcoindev/CADL_X_fn+GKCWsF53r1yBv+gQWJ2D=CBF-g3MHMNAxebp-P+ag@mail.gmail.com/) do not revise the BIP; the [Dec 5 P2PK exit discussion](https://delvingbitcoin.org/t/2009-a-5-year-exit-for-the-early-p2pk-coins-instead-of-a-freeze-and-p2pk-spend-stats-2018-2026/3199) is not approval. The site does not claim a current blanket freeze or universal rescue. Dormant/Satoshi-associated coins cannot be assumed lost or recoverable.

**B3 · Low · Correct January attribution; add the missing output type.** Card, `HORIZON[0]` and `btc-2026-12-03-primary` correctly attribute a drafting target to nine individuals. The [joint statement][btc-statement], **3 Dec 21:22:24 UTC**, says: “We intend to draft a set of proposals by the end of January 2027 for transacting safely on Bitcoin without relying solely on elliptic curve cryptography.” The package includes “a post-quantum signature scheme, its integration into Bitcoin Script, and at least one new output type.” “We sign as individuals and do not speak for any organizations or projects.”

**Correction:** add the output type; retain individual attribution and no activation date. The statement names neither BIP and does not endorse a freeze. Its same-day edit reformatted signatories, not the target. Inspected [Core releases](https://github.com/bitcoin/bitcoin/releases), [32.1 implemented-BIP inventory](https://raw.githubusercontent.com/bitcoin/bitcoin/v32.1/doc/bips.md) and released validation code did not establish either BIP as activated. No live node was tested.

**Solana — two targets and a private prototype**

**S1 · Medium · Date supported; explain enrollment and switching.** `CHAINS[2]`, history, `HORIZON[3]` and Briefing say “31 Mar 2027 / Target for asset protection on mainnet.” The [Foundation article][sol-foundation], **3 Dec 07:17:28 UTC** in its [published source][sol-source], says: “Core developers are targeting March 31, 2027 to bring post-quantum asset security to Solana mainnet.” The site has not invented this language, and its notes already mention recovery registration and separate consensus.

The [Dec 3 Anza explanation][sol-anza] specifies advance commitments to PQ keys linked to existing Ed25519 keys, usable after a switch: “The registry is a safeguard in case a break arrives before the full transition to post-quantum cryptography.” The Foundation says: “For keys imported without a seed, a separate migration path will be detailed soon.” Anza says programs checking signatures themselves, such as bridges, need their own upgrades. Seed-knowledge recovery research and advance registry enrollment are distinct mechanisms.

**Correction:** “Announced mainnet target: opt-in PQ recovery-key registration by 31 March 2027. Wallet/user enrollment and a later protocol switch are required; imported-key recovery and self-verifying programs need separate treatment.” The omission is material, but existing target/prototype caveats justify Medium rather than treating it as a claim of universal live protection.

**S2 · Supported consensus target; Medium source improvement.** Card/`HORIZON[5]` give end-2027. The Foundation explicitly says: “The target for post-quantum consensus on mainnet is the end of 2027.” Anza says “we plan to have this on Solana mainnet by end of year 2027.” [July 30 Quantumglow research][sol-quantumglow] supplies the custom XMSS-style **Ax** design for Alpenglow, not that December target. **Correction:** retain announced-target status and add December Anza alongside July research. No separate DA completion date or approved activation was established.

**S3 · Supported private prototype; Low clarity.** “PROTOTYPE CLUSTER,” “since October,” and not-mainnet caveat are supported. The Foundation dates the first run **Oct 11**; Anza documents a separate **Dec 1** test on eight validators/two load generators using simple transfers. Approximately 18,500 TPS headline/~18,400 chart average are prototype results, not mainnet/public-testnet performance. **Correction:** label private Agave prototype and distinguish both runs. Falcon-512 transactions/gossip and Ax votes in a prototype do not select a mainnet scheme.

Inspected [SIMDs](https://github.com/solana-foundation/solana-improvement-documents) and [Agave feature source](https://raw.githubusercontent.com/anza-xyz/agave/master/feature-set/src/lib.rs) did not establish registry/Quantumglow activation. [SIMD-0579](https://raw.githubusercontent.com/solana-foundation/solana-improvement-documents/main/proposals/0579-keccak-p1600-syscall.md) is a syscall idea with placeholder gate, not migration; document July 8 versus Foundation July 9 is a minor source chronology discrepancy. Foundation source history showed one publication commit; Anza’s full edit history was unavailable. No cluster, wallet/bridge integration, benchmark or cryptography was tested.

**BNB Chain — the testnet window applies to BSC verification tools**

**N1 · Supported; Low clarity improvement.** `CHAINS[3]` and `HORIZON[1]` say **“4–8 weeks”** and explicitly anchor the testnet target to **3 December 2026**. The card’s unknowns correctly say it is not complete network migration or mainnet protection. The [BNB Chain blog][bnb-blog], **3 December, 13:50:36 UTC**, states: “We’re targeting testnet availability in 4–8 weeks, around January 2027. The updated technical roadmap will define the scope and schedule; we have not announced a mainnet activation date.” This is supported as a target, not an approved fork schedule. Four/eight weeks from December 3 calculate to **31 December 2026–28 January 2027**; those endpoints are audit arithmetic, not newly announced exact dates.

The window concerns **BSC Phase 0 signature-verification precompiles for smart accounts**. [BEP-736][bep736], created **13 November**, was merged as a document on **December 3** and remains **Draft**, with activation `PQ_TIMESTAMP` unspecified. It proposes **ML-DSA-44** and **SLH-DSA-SHA2-128s** verification. A contract/account must integrate the verifier; this does not automatically change native transaction or validator signatures.

**Correction:** put “BSC Phase 0 verification-precompile testnet target, announced 3 Dec” immediately beside the window, and add it to `bnb-2026-12-03-primary`. Preserve the existing accurate caveats. The overall “SMART ACCOUNTS, NETWORK, VALIDATORS” scope should not appear to share this one deadline; that adjacency is a Medium scope-presentation concern, not proof the field notes claim a full migration.

**N2 · Supported proposal/research status; Low lifecycle clarification.** [BEP-713 PR][bep713], opened **10 September**, remained an open informational roadmap after its **December 3** revisions. Phase 1 concerns transport/network connections; Phase 2 accounts and validator/node keys; Phase 3 research-gated aggregation, data/blob and cross-chain verification. These later phases have separate dependencies and no established dates here. Numbered phases are not evidence of a fixed sequential rollout.

The [May 14 report](https://www.bnbchain.org/en/blog/bsc-post-quantum-cryptography-migration-report) reports experiments with ML-DSA-44 transactions and STARK-based vote aggregation. Its [PoC PR #3660](https://github.com/bnb-chain/bsc/pull/3660) was closed unmerged on **May 11**. The site’s “Research into signatures and consensus” is appropriate. **Correction:** date the May report and link its prototype status; mark the future “Verification tools on testnet” history row as planned. Inspected release/configuration records did not establish PQ activation. The unrelated Jenner upgrade is not evidence for it. Neither opBNB nor Greenfield inherits a BSC target from this announcement.

**Hyperliquid — proposal first, then undated releases**

**H1 · Supported core claim; Low metadata correction.** `CHAINS[4]`, `HORIZON[2]` and `hype-2026-12-04-primary` correctly say **Q1 2027 is the expected technical-proposal window**, followed by testnet and mainnet with no dates. The [official X post][hype-x], **4 December, 07:45:42 UTC**, and [Telegram announcement 606][hype-telegram], **07:46:10 UTC**, say exactly: “A technical proposal is expected to be shared in Q1 2027, followed by testnet and mainnet releases.” Full publisher text was reopened in this write-up. The [official support guide](https://hyperliquid.gitbook.io/hyperliquid-docs/support) identifies both channels. X preceded Telegram by **28 seconds**; these are copies of one announcement, not independent corroborating events.

The statement identifies secp256k1 ECDSA user and validator signatures and says HyperBFT does not use BLS aggregation. These are the project’s architectural assertions, not independently tested chain properties. Its stated “goal … to stay compatible” with Ethereum/EVM PQ standards is an interoperability aim, not selection of an algorithm or proof a particular standard is adopted. No replacement algorithm is named.

**Corrections:** preserve “Technical proposal, not mainnet launch.” Change live Briefing `stage: proposal` to “planned proposal” and social `topic: testing` to “roadmap/announcement.” “Once testing is complete” is a condition, not a reported test. If ETH remains a secondary tag, identify it as a compatibility mention. Date both source links and group the X/Telegram copies. No later PQ proposal, release, vote or correction was found in the inspected [HIP list](https://hyperliquid.gitbook.io/hyperliquid-docs/hyperliquid-improvement-proposals-hips), docs, channel view and public repositories. X profile-history coverage was incomplete; an empty [node releases page](https://github.com/hyperliquid-dex/node/releases) does not prove live network state. The earlier claim that Q1 was unverifiable is resolved by the full official announcement.

**Algorithms and standards — type, project variant and deployment**

The captured Ethereum/BNB names generally fit their linked specifications. This baseline does not imply the site makes every hypothetical standards error in earlier gated reports. No cryptographic evaluation was performed.

| Claim/design | Primary source/date | Verdict and correction |
|---|---|---|
| ML-KEM / ML-DSA / SLH-DSA | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final), [204](https://csrc.nist.gov/pubs/fips/204/final), [205](https://csrc.nist.gov/pubs/fips/205/final), final **13 Aug 2024** | Supported standards: KEM/key establishment, lattice signatures, stateless hash-based signatures respectively. Keep BNB’s exact parameter sets; standards do not prove deployment. None. |
| Falcon/FN-DSA | [NIST status](https://csrc.nist.gov/projects/post-quantum-cryptography/post-quantum-cryptography-standardization), undated, read **5 Dec 2026** | “FIPS 206 (in development).” Selected/developing, not a final FIPS. Solana prototype use is not mainnet selection. Low clarity recommendation; no observed false tracker FIPS claim. |
| XMSS/LMS; leanXMSS/Ax | [SP 800-208](https://csrc.nist.gov/pubs/sp/800/208/final), **Oct 2020**; [EIP-8530][eip8530], **3 Dec**; [Quantumglow][sol-quantumglow], **30 Jul** | XMSS/LMS are stateful recommendations; SP is not FIPS. leanXMSS/Ax are project variants, not automatic standard conformance. Label proposed designs. |
| Keccak family | [PQAI #1][pq1], **24 Nov** | Supported design recommendation; primitives have different uses. Keep recommendation qualifier; existing hash use is not completed migration. None. |
| pqSTARK | [BNB May report](https://www.bnbchain.org/en/blog/bsc-post-quantum-cryptography-migration-report), **14 May** | Experimental aggregation design, not NIST-standardized. Do not repeat the publisher’s loose “standardized primitives” grouping. Site calls this research; no separate site standards error established. |
| HQC / cryptanalysis claims on X | [NIST selection](https://www.nist.gov/news-events/news/2025/03/nist-selects-hqc-fifth-algorithm-post-quantum-encryption), **11 Mar 2025**, updated **20 Mar**; current NIST status above | Selection supported; final standard not established. Personal claims about draft numbering, attacks or security margins were not independently validated. Preserve attribution/uncertainty. |

FIPS 203/204 errata planning notes (**17 Nov 2025 / 31 Jul 2026**) do not remove final status. [leanSig](https://github.com/leanEthereum/leanSig) describes prototype code. Anza’s December publication still calls Falcon/ML-DSA viable; that is its assessment, not this audit’s certification or evidence that every chain changed algorithms.

**Horizon and milestone chronology — all eight rows**

Locators are the 14:37 [data.js][data] snapshot. Overlapping intervals do not support an exact total chronological order.

| Row/claim | Primary source/date | Verdict and correction |
|---|---|---|
| `[0]` BTC end-Jan 2027 drafts | [Statement][btc-statement], Dec 3 | Supported. Low: include new output type; individuals’ drafting target. |
| `[1]` BNB 4–8 weeks testnet | [BNB][bnb-blog], Dec 3 | Supported anchored target. Low: feature beside date; Dec 31–Jan 28 is derived arithmetic. |
| `[2]` HYPE Q1 2027 proposal | [Telegram][hype-telegram], Dec 4 | Supported; None. Keep release dates open. |
| `[3]` SOL Mar 31 asset protection | [Foundation][sol-source]/[Anza][sol-anza], Dec 3 | Date supported; Medium: name recovery registration. |
| `[4]` ETH 2027 Ethlabs | [Ethlabs][ethlabs-page], Nov 11 | Supported proposal; Medium: readiness fallback versus scaled stretch. |
| `[5]` SOL end-2027 consensus | [Foundation][sol-source], Dec 3 | Supported target; None. Separate from accounts. |
| `[6]` ETH end-2027; old dates historical | [EF][ef-x], Dec 2 | Goal supported; E1 High supersession/scope concern. |
| `[7]` BTC undated activation process | [BIP 360][b360]/[361][b361], current drafts | No calendar activation found. Low: link both drafts; current destination only P2MR. |

**Low chronology correction:** ETH history mixes “2026,” target “2027 · proposed,” and publication dates; BTC mixes a target with “Draft/Conditional”; BNB mixes past work with future testnet. Separate **event/publication date, target interval, stage and component**. Include September ETH priorities, distinguish Solana’s October/December runs, and retain undated items as undated.

**Briefing — nine stories, evidence and UTC precision**

All nine live/static counterparts match on title, summary, chain, source label, publication day and URL. IDs/URLs/titles and editorial events are distinct. Eight static entries lack live metadata; only the December EF entry has it. `status: published` means tracker publication, not deployment.

| Item ID; title | Primary source/date | Verdict, severity and correction |
|---|---|---|
| `eth-2026-12-02-ef-target` · “EF announces an end-2027 PQ security goal” | [EF][ef-x], **Dec 2 18:48:07 UTC** | Goal/time supported. Medium: replace implied timeline supersession using E1; announced-target stage. |
| `eth-2026-11-11-pqai27` · “Ethlabs proposes pqai readiness in 2027” | [Author][ethlabs-page]/[forum][ethlabs-forum], **Nov 11 20:51:58 UTC**; Nov 17 edit | Supported. Medium: add calldata fallback and separately date/cite December EF context. “EF timelines remain separately stated” evidence note is compatible with summary, not a contradiction. |
| `eth-2026-12-03-eip8530` · “A draft for Ethereum’s consensus signatures” | [EIP][eip8530], **created Dec 3** | Copy supported. Low: consensus-only scope; creation is not activation/publication timestamp. |
| `eth-2026-11-24-primary` · “EF recommends Keccak-based primitives” | [PQAI #1][pq1], **Nov 24** | Supported recommendation. Low: scope to clients/proofs/EVM hash primitives. |
| `eth-2026-11-23-primary` · “Ethereum moves toward a hash-based future” | [PQAI #0][pq0], **Nov 23** | Supported specs/consensus-devnet update. Low: R&D/devnet stage, retaining historical January review. |
| `btc-2026-12-03-primary` · “Bitcoin developers target January draft proposals” | [Statement][btc-statement], **Dec 3 21:22:24 UTC** | Supported. Low: add output type; intent to draft, not completed proposals. |
| `sol-2026-12-03-primary` · “Solana separates asset and consensus targets” | [Foundation][sol-source], **Dec 3 07:17:28 UTC** | Dates supported. Medium: specify registry enrollment/later switch, mainnet targets/private prototype. |
| `bnb-2026-12-03-primary` · “BNB Chain outlines its next testnet step” | [BNB][bnb-blog], **Dec 3 13:50:36 UTC** | Supported phased plan. Low: add anchored Phase 0 window/no mainnet date. |
| `hype-2026-12-04-primary` · “Hyperliquid puts a proposal on the horizon” | [Telegram][hype-telegram], **Dec 4 07:46:10 UTC** | Summary supported. Low: stage planned proposal; undated releases. |

**F1 · Medium · Invisible freshness/fallback.** [app.js][app] silently uses live items or static baseline; error/last-success fields are not shown. The feed’s `lastAttempt = lastSuccess = 1796477413` is **Dec 5 13:30:13 UTC**. Eight notes say “This is the initial reviewed baseline, not a scheduled run.” Unchanged same-day captures prove neither daily scheduling nor that no check ran. `newItems: 8` among nine records is undefined, not a demonstrated counting bug. **Correction:** show edition/cache/error state and last successful check in UTC; distinguish review from publication and define the counter.

**F2 · Low · Day-only sorting.** December 3 order is BNB/BTC/EIP/SOL live versus EIP/BTC/SOL/BNB fallback. Both sort by day, not exact time. BTC 21:22:24, BNB 13:50:36 and SOL 07:17:28 are publication times; EIP **16:08:47 commit / 16:08:48 merge** are different event types. **Correction:** retain timestamp/type where known; otherwise day precision and deterministic ties. EF midnight metadata does not establish midnight release.

**F3 · Low · Stage/evidence consistency.** Eight stages say proposal, one research, although announcements, drafts and devnets differ. These fields mostly are **not rendered**, so do not report metadata as visible badges. Use one technical-stage vocabulary, separate editorial publication status, and replace internal review-process prose with public provenance. The client lacks a pending-status filter, but all captured items are published; no leak observed and server filtering untested.

**X feed — attribution, excerpts, duplicates and classification**

**X1 · Metadata supported.** Four worker groups covered all 40 IDs. This write-up reopened **all 40 public X status pages at 15:34:06–15:34:12 UTC**, resolving earlier long-post limits: each returned publisher text and matching handle/`article:published_time` seconds. No duplicate IDs or identical author/title pairs appeared. Display-name variants are not misattribution. This checks served text/publication, not every attachment, claim, deleted version or real-world identity.

The snapshot spans **8 November 12:07:19–4 December 21:00:13 UTC**, newest-first except an equal-second Saylor tie. Every summary says “@author · Read the original post for full context.” Inventory title abbreviations do not measure live UI truncation. Findings concern selected middle/trailing excerpts and missing qualifiers/context.

**X2–X3 · Medium · Preserve subject, qualifiers and authority.** The register below records each correction. Organizational announcements, personal forecasts, satire, design explanations and actual tests require different labels. For example, [Saylor](https://x.com/saylor/status/2128846447642812588), **4 Dec 13:38:39**, says “I expect Bitcoin to phase out vulnerable signatures”; [Drake](https://x.com/drakefjustin/status/2128545577956782355), **3 Dec 17:43:06**, says “Full disclosure: this paragraph is me making speculative best guesses.” Neither establishes adoption or a demonstrated attack. EF quoting a researcher does not adopt every forecast.

Middle/trailing excerpts omit the EF’s user guidance, FOCIL-deferral lead and Keccak recommendation; Coinbase’s newsletter context; BNB’s “proposed”; and Ethlabs’ “maybe.” Restore them or write attributed summaries. `Testing & code` is particularly imprecise for design commentary, although a code-development discussion is not itself a false testnet claim. No quoted safety assurance is certified here.

**X4 · Low · Group distinct publications of one event.** Five BNB and three November 13 Ethlabs posts are threads; Solana/Anza pairs and EF/Drake quote relationships repeat material. Hyperliquid X/Telegram are one announcement. Saylor’s **Dec 3 14:30:00 UTC** [parent](https://x.com/saylor/status/2128496979781058717) and [self-reply](https://x.com/saylor/status/2128496982260105719) have distinct IDs; ID-derived milliseconds are .198/.789, while publisher times give seconds. **Correction:** deduplicate exact IDs, group thread/quote/cross-post relationships and order parent first. Equal timestamps alone do not make duplicates; repeated evidence is not independent progress.

**Complete X record register.** Dates below are **2026 UTC**; each link is the primary status page and the ID is the feed locator. “Retain” supports the described attribution/classification, not the truth of all underlying assertions. Topic corrections use the 14:37 feed’s labels. Proposed changes are bounded editorial judgments.

| Primary post, speaker and UTC publication | Verdict/reasoning; severity; correction |
|---|---|
| [2128957571671162996](https://x.com/BNBCHAIN/status/2128957571671162996) · BNB · Dec 4 21:00:13 | Full text says it is testing smart accounts; `testing` is defensible. Low: group with quoted earlier roadmap and preserve Phase 0 context. |
| [2128913392484393348](https://x.com/saylor/status/2128913392484393348) · Saylor · Dec 4 18:04:40 | Personal spend-rights argument; debate fits. Low: identify self-reply and preserve “Dormancy is not proof of loss.” |
| [2128883528934793454](https://x.com/lopp/status/2128883528934793454) · Lopp · Dec 4 16:06:00 | Debate fits. Low: include key recovery versus proof-of-work distinction and parent/essay context. |
| [2128874549009658221](https://x.com/coinbase/status/2128874549009658221) · Coinbase · Dec 4 15:30:19 | Mostly security newsletter; PQ is a trailing note. Medium: research → industry update, show context or omit as marginal. |
| [2128867767730266487](https://x.com/lopp/status/2128867767730266487) · Lopp · Dec 4 15:03:22 | Government-response hypothetical. Medium: research → debate, not an observed event. |
| [2128850609835028949](https://x.com/ethlabs_org/status/2128850609835028949) · Ethlabs · Dec 4 13:55:12 | Roadmap fits advocacy. Medium: retain “maybe,” options and target; attribute to Ethlabs and credit linked video separately. |
| [2128846447642812588](https://x.com/saylor/status/2128846447642812588) · Saylor · Dec 4 13:38:39 | Policy forecast, not adoption. Medium: research → debate; retain “I expect.” |
| [2128766956413259954](https://x.com/VitalikButerin/status/2128766956413259954) · Buterin · Dec 4 08:22:47 | EIP-8288 privacy/design outlook. Medium: testing → design; retain personal “next year” estimate. No demonstrated gas/security performance pass. |
| [2128758088794833405](https://x.com/VitalikButerin/status/2128758088794833405) · Buterin · Dec 4 07:47:33 | Roadmap fits preference for Frames/EIP-8141. Low: show reply context and relationship to his earlier account-design post. |
| [2128757622732197970][hype-x] · Hyperliquid · Dec 4 07:45:42 | Announcement, not test result. Low: testing → roadmap; ETH is compatibility context. |
| [2128671226604495203](https://x.com/VitalikButerin/status/2128671226604495203) · Buterin · Dec 4 02:02:23 | Account-design work and implementation-in-progress claims. Low–Medium: use design/development label; no testnet completion follows. |
| [2128569463674986556](https://x.com/solana/status/2128569463674986556) · Solana · Dec 3 19:18:01 | Prototype report supports testing label. Low: attribute private-cluster benchmark to Anza and group its quote. |
| [2128562560106721467](https://x.com/anza_xyz/status/2128562560106721467) · Anza · Dec 3 18:50:35 | Client-team Phase 1 plan; roadmap fits. Low: retain target and link full engineering explanation. |
| [2128549192666693724](https://x.com/coinbase/status/2128549192666693724) · Coinbase · Dec 3 17:57:28 | Company roadmap statement, MULTI appropriate. Low: identify quoted Armstrong staff note; no chain activation inferred. |
| [2128548783864603050](https://x.com/ethereumfndn/status/2128548783864603050) · EF · Dec 3 17:55:51 | Organizational guidance quoting Drake. Medium: restore omitted lead/user guidance, distinguish quoted personal forecasts. |
| [2128548613483876480](https://x.com/ethereumfndn/status/2128548613483876480) · EF · Dec 3 17:55:10 | FOCIL-deferral framing. Medium: restore lead and name quoted Thiery; qualify approval using call record. |
| [2128545577956782355](https://x.com/drakefjustin/status/2128545577956782355) · Drake · Dec 3 17:43:06 | Personal industry guidance and forecasts, BTC/ETH relevance. Medium: retain uncertainty; present both subjects rather than a BTC-only implication. |
| [2128519968329515118](https://x.com/BNBCHAIN/status/2128519968329515118) · BNB · Dec 3 16:01:21 | Wallet integration and future choice; roadmap fits. Low: group thread; this is not live native-account protection. |
| [2128519956417626530](https://x.com/BNBCHAIN/status/2128519956417626530) · BNB · Dec 3 16:01:18 | Development/testing through smart accounts. Low: restore Phase 0 lead and group thread. |
| [2128519944551960910](https://x.com/BNBCHAIN/status/2128519944551960910) · BNB · Dec 3 16:01:15 | Proposed four-phase roadmap. Medium: restore “proposed”; Phase 3 is future work.  |
| [2128519932300451998](https://x.com/BNBCHAIN/status/2128519932300451998) · BNB · Dec 3 16:01:12 | May research context, not another rollout. Low: research-context label and meaningful lead. |
| [2128519917926511102](https://x.com/BNBCHAIN/status/2128519917926511102) · BNB · Dec 3 16:01:09 | Testnet target announcement. Low: roadmap/target more precise than testing; group five-part thread and date its window. |
| [2128519284808671403](https://x.com/paoloardoino/status/2128519284808671403) · Ardoino · Dec 3 15:58:38 | Personal reassurance explicitly names Bitcoin. Low: research → commentary and restore lead. Referenced NSA/CISA claim not independently checked. |
| [2128504202355761224](https://x.com/binance/status/2128504202355761224) · Binance · Dec 3 14:58:42 | Exchange-wide readiness explicitly names Bitcoin. Low: BTC tag meets literal rule, but MULTI/both conveys breadth. Security assurances remain attributed. |
| [2128496982260105719](https://x.com/saylor/status/2128496982260105719) · Saylor · Dec 3 14:30:00 | Institutional preparation/consortium role. Low: group as self-reply, distinct from parent’s personal forecast. |
| [2128496979781058717](https://x.com/saylor/status/2128496979781058717) · Saylor · Dec 3 14:30:00 | Roadmap commentary; retain forecast. Low: parent first; public-attack-evidence assertion is dated, not universal security proof. |
| [2128393766587551945](https://x.com/anza_xyz/status/2128393766587551945) · Anza · Dec 3 07:39:52 | Private-prototype report supports testing. Low: group Solana quote; “full write-up tomorrow” differs from same-day blog publication and is not a new rollout date. |
| [2128392754850054634](https://x.com/solana/status/2128392754850054634) · Solana · Dec 3 07:35:51 | Mainnet target announcement with broad safety language. Medium: testing → roadmap; add registry/switch limits from engineering source. |
| [2128199550837948711][ef-x] · EF · Dec 2 18:48:07 | Organizational target. Medium: research → roadmap/announced target; retain safeguards and quoted-author distinction. |
| [2127877694918652099](https://x.com/ethereumfndn/status/2127877694918652099) · EF · Dec 1 21:29:11 | Promotional assessment of expertise. Low: prefer commentary; decode displayed `R&amp;D`. Not a research milestone. |
| [2127817035669532741](https://x.com/lopp/status/2127817035669532741) · Lopp · Dec 1 17:28:08 | Debate fits; “most users” recovery is his expectation. Medium: link BIP 361’s unresolved coverage, not a guaranteed recovery rate. |
| [2127538864520671319](https://x.com/drakefjustin/status/2127538864520671319) · Drake · Nov 30 23:02:47 | Cryptanalysis/roadmap commentary; mentions BTC and ETH. Medium: testing → research commentary, preserve “galactic” constants and draft Strawmap authority. Underlying papers not independently validated. |
| [2127434171513495594](https://x.com/lopp/status/2127434171513495594) · Lopp · Nov 30 16:06:46 | Satire with explicit Bitcoin punchline. Medium: research → commentary/satire; no specific result established. |
| [2127128674348491056](https://x.com/lopp/status/2127128674348491056) · Lopp · Nov 29 19:52:50 | Conditional risk opinion. Low: research → commentary; show reply context, avoid treating it as a demonstrated attack. |
| [2125356914846445600](https://x.com/ethereumfndn/status/2125356914846445600) · EF · Nov 24 22:32:30 | Research/design label fits. Medium: restore explicit Keccak-256 recommendation and link PQAI #1. |
| [2122233780371083553](https://x.com/VitalikButerin/status/2122233780371083553) · Buterin · Nov 16 07:42:17 | leanPCS/EIP-8288 explanation; figures depend on parameters. Medium: testing → design research; do not treat estimates as measured implementation results. |
| [2121352530437316678](https://x.com/ethlabs_org/status/2121352530437316678) · Ethlabs · Nov 13 21:20:30 | Summary of Monnot’s view. Low: group partial thread; distinguish lab’s framing from quoted personal view. |
| [2121352501450752394](https://x.com/ethlabs_org/status/2121352501450752394) · Ethlabs · Nov 13 21:20:23 | Summary of Schwarz-Schilling’s view. Low: label nested speaker and group thread. |
| [2121352421129834604](https://x.com/ethlabs_org/status/2121352421129834604) · Ethlabs · Nov 13 21:20:04 | Summary of Julian Ma’s view. Low: group thread; not independent implementation evidence. |
| [2119401376753262713](https://x.com/VitalikButerin/status/2119401376753262713) · Buterin · Nov 8 12:07:19 | Store-of-value essay with a PQ passage. Medium relevance/context issue: disclose main subject or omit. Its captured tag is **roadmap**, not testing; an earlier summary was wrong. |

**Source register — identity evidence and authority**

Four of 17 registered handles have no captured posts: `@bitcoincoreorg`, `@ethereum`, `@brian_armstrong`, `@chameleon_jeff`. This says nothing about complete account activity. Stored `reference` URLs are not rendered. **Medium correction:** expose identity references and distinguish organizations, client teams, independent labs and individuals from upgrade authority. One worker verified eight original references; another counted 13 as confirmed or plausible using alternatives. These are different thresholds, not 13 verified identities.

| Accounts | Primary reference and verdict, checked 5 Dec 2026 | Correction/severity |
|---|---|---|
| `@bitcoincoreorg` | [Core notice](https://bitcoincore.org/en/twitter-impersonation/), undated, names handle | Retain software-project role, not Bitcoin-wide authority. None. |
| `@ethereum`, `@ethereumfndn` | [ethereum.org](https://ethereum.org/) links both; stored Foundation homepage lacked the handle in inspected HTML | Link explicit reference; distinguish ecosystem/Foundation. Low. |
| `@solana` | [solana.com](https://solana.com/) identity reference returned 429; X attribution and [publisher source][sol-source] readable | Original identity-reference retrieval incomplete, not false attribution. Low. |
| `@anza_xyz`, `@BNBCHAIN`, `@HyperliquidX`, `@ethlabs_org` | Links on [Anza](https://www.anza.xyz/), [BNB](https://www.bnbchain.org/), [Hyperliquid support](https://hyperliquid.gitbook.io/hyperliquid-docs/support), [Ethlabs](https://ethlabs.org/) | Supported team/organization/lab roles; do not equate independent lab with EF. None/Low. |
| `@lopp`, `@VitalikButerin`, `@saylor` | [Lopp](https://blog.lopp.net/bitcoin-quantum-migration-debate/), **17 Sep 2026**; [Buterin](https://vitalik.eth.limo/general/2025/05/06/stages.html), **6 May 2025**; [Saylor](https://www.michael.com/), undated | Alternative author links support identities; stored Strategy reference returned 403. Low: replace inaccessible reference, retain personal attribution. |
| `@drakefjustin` | Stored EF article names author but not handle; [Devcon listing](https://app.devcon.org/schedule/8GH8TR) explicitly pairs both | Identity objection resolved. Medium: replace weak reference; profile bio is not decisive. |
| `@paoloardoino`, `@chameleon_jeff` | References are their own profiles; inspected organization pages did not independently link handles | Incomplete evidence, not impersonation. Low: obtain explicit reference; retain Jeff’s unconfirmed label. |
| `@coinbase`, `@brian_armstrong` | [Coinbase help](https://help.coinbase.com/en/coinbase/other-topics/other/is-coinbase-present-on-social-media) and regional equivalent returned 403; company quote of Armstrong observed | Attribution checked, original identity-reference retrieval incomplete. Low: accessible official reference. |
| `@binance` | [Community article](https://www.binance.com/en/blog/community/421499824684903053), **17 Nov 2021**, linked handle in one retrieval; empty 202 in another | Low: current accessible reference; not a broken-account verdict. |

**Policy, Low–Medium:** apply rules to full text. Ardoino and Lopp’s satire name Bitcoin; Buterin names EIP-8288; Binance names Bitcoin within a broader discussion. Earlier categorical context-violation findings are not sustained. Additional Foundation/client/developer accounts could widen coverage, but omissions are not proven collection failures. Exact duplicate filtering is consistent in this sample; permitted threads still need grouping.

**Anonymous access, transport and links**

**W1 · Medium · Anonymous access varied; no global recovery time established.** Status and body both matter: a `.js` request returned 200 sign-in HTML. Ordinary reads stopped at gates.

| UTC on 5 Dec 2026 | Request/primary observation | Verdict |
|---|---|---|
| 14:18:33–39 | [HTTPS apex][site]/[www](https://www.quantumrace.net/) 401 “Sign in required”; HTTP 302 to same-host HTTPS | Gated; no content/UI pass. |
| 14:28:05 | Apex tracker 200 in orchestration notes | One successful read. |
| 14:37:13–14 | Inventory read root, JS, CSS and both feeds | Anonymous snapshot; concurrent workers saw 401, and data.js at 14:37:28 was 200 sign-in HTML. |
| 14:37; 14:52:26–28 | HTTP apex 302 → HTTPS apex 200; HTTP www 302 → HTTPS www 308 → apex 200 | Sampled redirects, not continuous access. |
| 14:38:51 | www `/?ref=1` preserved query on redirect; non-root resources sometimes served directly | Inconsistent canonicalization. |
| Around 15:01 | Some apex/data reads gated; another apex succeeded | Divergence remained. |
| 15:02:12.266–.810 | Apex root/data/app/Briefing/social had expected 200 bodies; www root and `/app.js?x=1` 401, no Location | Partial access; gated path/query redirects inconclusive. |
| 15:03:27.785–.898 | [Apex CSS][css] 401 sign-in HTML | Full page loading not established. |

**Correction:** make public content/assets consistently anonymous and canonical redirects preserve path/query; clearly label intended restrictions. Cause, prevalence and duration were not established.

**W2 · Medium · Client initialization attempts refresh.** [app.js][app] defaults to social and invokes `fetchSocial(true)`, selecting **POST `/api/social/refresh`**, `retry:false`. Its visible-page 60-second timer also selects that branch when data is absent or `nextCheck` due. Final app bytes matched. An isolated browser reproduced the attempted **stubbed/local** POST; no live refresh was sent. Server execution, authorization, collection and charges remain untested.

**Correction:** use cached GET on entry/polling and separately authorized collection. Align HTML’s Briefing-pressed state with JavaScript’s X default. Methodology mentions collection when due but omits the unconditional initial attempt.

**W3 · Medium · Hidden source error/freshness.** At **15:02:12**, [social JSON][social] was 200, **`status: source_error`**, 40 cached posts, `lastSuccess: 1796480953` = **14:29:13 UTC**. Earlier status was `connected`, with the same last success. `nextCheck: 1796482673` = **14:57:53** had passed; this does not prove a scheduled run occurred. The client hides these fields. A failed initial refresh can leave it without social data despite readable server cache, with no cached-GET recovery on that path. **Correction:** display source status/last success and read cache independently of refresh. Error cause unknown.

**W4 · Low · Sampled HTTPS verified.** At **14:37:21**, both names had hostname-matching Google Trust Services WE1 certificates and verified TLS 1.3; final curl reads also verified HTTPS. Sampled HTTP redirects were 302; www could need two hops or serve non-root resources independently. HSTS was absent in sampled successful/gated responses. **Correction:** permanent canonical redirects; consider HSTS after confirming coverage. Missing CSP/nosniff/frame/referrer headers are hardening opportunities, not exploits; gate headers differed. Legacy TLS/ciphers, OCSP, CAA, DNSSEC, IPv6 and other regions were untested.

**W5 · Low · Links/discovery.** Of 18 source links, 17 reached fitting destinations; Solana’s Foundation page returned a **429 checkpoint**. Later publisher-source retrieval verifies text/date, not general browser access. Blocked Coinbase/Strategy/Binance references are not proven dead. **Correction:** add December Anza/publisher-source alternatives and reviewed commit permalinks for moving BIP/BEP links. All 40 X IDs resolved; linked images, t.co targets, attachments and articles were not exhaustively followed.

`#tracker`/`#timeline` exist; footer `#` goes to top. Outbound links use `noopener noreferrer`, but new tabs are unannounced and the helper lacks explicit scheme restrictions. Use clear destinations/new-tab labels and supported HTTPS schemes; no malicious URL was tested.

Public samples returned 404 for `robots.txt`, `sitemap.xml`, `favicon.ico`; `favicon.svg` existed but was unlinked. Home lacked social preview metadata; gate branding was generic ChatGPT. Add discovery metadata/icon/useful 404 navigation. These do not prove indexing failure. No usable archive capture was found in checked results; none was requested.

**Methodology, GitHub signals, filters and mobile usability**

**M1 · Operational claims unverified; Medium transparency recommendation.** Daily Briefing, hourly background collection, provider identity, cost reservation and monthly stop enforcement require server evidence. Reported fields are 600-second foreground/3,600-second background intervals, December **$0.04545 / 23 requests**, and a **$9.50** stop below **$10**. These are site estimates. Without collection start time/counter semantics, 23 requests does not disprove hourly scheduling. **Correction:** show start/history/health and label estimates. No provider call, credit spend, schedule or stop boundary was tested. Displayed dates use UTC; stated budget month uses Europe/Rome: label both. Oldest captured post fits 30 days but does not prove complete coverage. Client keeps card targets separate from feeds, consistent with its editorial claim.

**G1 · Medium · Source-index searches omit PRs.** The client uses issue/PR API search, but browser index links append `type=issues`. [Bitcoin example](https://github.com/search?q=repo%3Abitcoin%2Fbips%20quantum%20in%3Atitle%2Cbody&type=issues) can show zero issues despite relevant proposal PRs. **Correction:** combined/separate PR links plus repository/keyword limits. The supplied **14:38:09–27** API check found **19 unique rows** (BTC/ETH/SOL/BNB/HYPE: **5/5/3/5/1**) with `incomplete_results:false`. Draft merges, closed proposals and [Hyperliquid SDK/TLS #204](https://github.com/hyperliquid-dex/hyperliquid-rust-sdk/issues/204) are not comparable activation evidence. Keywords miss BIP 360 wording, [SIMD-0579](https://github.com/solana-foundation/solana-improvement-documents/pull/579), Discussions and other repositories. Keep “Updated · Unreviewed / not evidence of activation.”

**G2 · Low–Medium · Polling and stale rows.** Source traces show first-entry fetch, then five-minute polling only while visible **and GitHub selected**. Five per chain are requested, but only 20 displayed; the 19-row sample triggers no cap. X’s 60-row cap also did not truncate 40. Partial failure may leave cached rows without visible errors/last sync; refresh handlers have no rendered buttons. **Correction:** accurate polling copy, counts, per-source freshness/errors and read retry. Live failures/timers were not induced.

**U1 · Medium · MULTI disappears under Watchlist.** Node simulation of captured [app.js][app]/data shows the two Coinbase MULTI-only posts under All, but no individual network or Watchlist—even with all five starred, **38/40** remain without notice. **Correction:** include applicable cross-network material or count/explain exclusions; explain network/Watchlist intersections. Stars persist locally; mode/network reset on reload. Source/topic selects persist across changes.

Simulated All/BTC/ETH/SOL/BNB/HYPE counts: cards **5/1/1/1/1/1**; Horizon **8/2/2/2/1/1**; Briefing **9/1/5/1/1/1**; X **40/16/19/4/6/1** (overlapping tags). These are simulations, not live-click passes. Dynamic reconstruction can remove focused stars/selects: **Medium recommendation** to preserve focus and announce counts; actual live focus loss was not measured.

**U2 · Isolated rendering only.** The mobile result preserved in `root-1-02` used Chromium/Playwright, saved content and stubbed network/refresh, **320/390/768/1440 CSS px**, DPR 1. Google fonts were blocked; fallback Arial/system mono was used. No production script session was run.

| Check | Recorded result/verdict | Severity/correction |
|---|---|---|
| Page at four widths; X, Briefing, BTC states | No page-wide horizontal overflow reported; BTC showed one card/two timeline rows | None for measured states, not real-device/font certification. |
| 320px source/rules table | 258px table in 236px container; Role clipped without cue | Medium: wrap/stack or signal scrolling. |
| Phone timeline ≤520 | Chain badge/nav hidden; generic BNB title loses identity | Low–Medium: retain chain name and route to timeline. |
| Shared dialog | Field-notes accessible label reused for other content; local scroll/sticky header worked | Medium: content-specific accessible name. |
| Dialog closure | Close/Escape/backdrop returned focus in tested Chromium | Supported local behavior, None; cross-browser untested. |
| JS disabled, 320/1440 | No cards/timeline/feed or noscript explanation | Medium: static baseline or useful notice/sources. |
| Controls/contrast | Several targets below 44px; sampled border contrast 1.46:1, text/focus >5:1 | Low: enlarge targets/strengthen boundaries; no full WCAG verdict. |
| Keyboard/motion | 22 Tabs at 390 followed visual order; skip scrolled but focus stayed on body; reduced-motion changes worked | Low: focusable skip target and re-render focus preservation. No screen-reader/device/iOS/full-keyboard pass. |

**Verification limits and reconciliation**

The comparisons cover five cards/histories, eight Horizon rows, nine Briefing stories, 40 X posts and sampled source links. They establish dated publication claims, not cryptographic security, future delivery or mainnet state. No live node, benchmark, wallet/bridge integration, AI/quantum attack, private decision or every linked research result was tested. Source histories were checked where available, not exhaustively across every publisher.

Access/TLS results apply to sampled requests. Filters were simulated and mobile checks used isolated Chromium with fallback fonts: production interaction, real devices, assistive technology and cross-browser behavior remain unverified. Server schedules, daily publication, pending-review logic, provider identity, credit spending and budget stops were not tested. Full X timelines, deleted/edited versions, attachments and every account’s real-world identity remain incomplete.

Worker acceptance and recheck flags are not certification. Some supplied excerpts could not be replayed; failed replay does not disprove a transient response. Fresh publisher reads resolved EF/Ethlabs/Solana/BNB/Hyperliquid priority text and all 40 X bodies, not every worker assertion. This report rejects earlier conclusions that EF had no 2027 goal, Hyperliquid Q1 was unverifiable, two successes proved permanent site recovery, counters disproved hourly scheduling, or truncated personal posts proved context-policy violations. It also corrects the November 8 Buterin tag to `roadmap`. Formal equivalent-scope supersession remains unsubstantiated.

**Snapshot provenance for reproducibility.** The six inventory resources were captured on **5 December, 14:37:13–14 UTC**. Hashes fingerprint the evidence used for site wording/implementation; they are not proof that the site’s blockchain assertions are true. Final successful data/app/Briefing reads matched these hashes; final CSS was sign-in HTML, not a new stylesheet. Root HTML changed hash without an established semantic difference; social JSON changed status/next-check fields.

| Resource | Bytes | SHA-256 of principal snapshot |
|---|---:|---|
| [Root][site] | 4,596 | `2f05d86571dd4567f7b63a9b3c2be6ef582aec3ed43b4be4d349f2475ae63298` |
| [data.js][data] | 13,079 | `116c02035e845ff1f02969f4ebc4d734f01f6eefebce21e93edaed2864cd29a6` |
| [app.js][app] | 19,898 | `e9824c918a9ed655c6c3c7d4f6928ea1b50245ea54df0e2c2655e36b16887a5e` |
| [style.css][css] | 19,757 | `114a3efc8863dfd13ce49cfa7bb5fe328cff80204dbed21b7f4a8d8cc4288915` |
| [Briefing][briefing] | 7,943 | `573c20475c788c15cb20fcd62ff8ce3c22bcd9ddadd385902bdb0317f1a242b0` |
| [Social][social] | 22,230 | `718b57d522d7c8833a0138b5ec975919ac706021c12178a2929312c1f4719778` |

Supplied-result provenance (input IDs, not primary fact sources): `b13-inventory` for site locators; `b09-ethereum`, `b09-bitcoin`, `b09-solana`, `b09-bnb-chain` for chain records; `b02-ethlabs-pqai27`, `b06-ethereum-ef-dates`, `b06-bitcoin-freeze-rescue`, `b06-bnb-testnet-record`, `b06-algorithm-standards` for histories/standards; `b01-hyperliquid-proposal` plus `b15-hyperliquid-record`; gated `b10-ethereum-items` supplemented by `b15-ethereum-briefing`/`b15-ethereum-date-authority`; `b10-feed-record`/`b10-other-chain-items` for Briefing; `b11-ethereum-organisations`, `b11-ethereum-people-and-industry`, `b11-solana-bnb-hyperliquid`, `b15-bitcoin-x-posts`, `b12-account-register` for X/identities; `b07-gate-second-look`, `b13-entry-and-transport`, `b13-links`, `b15-anonymous-access` for access; `b14-method-claims`/`b14-filters` for client behavior. `root-1-01` preserves early gated research; `root-1-02` preserves later synthesis and mobile/GitHub observations whose original items were not separately supplied. Those are inherited tests; supplementary publisher reads were performed during this write-up.

[site]: https://quantumrace.net/
[data]: https://quantumrace.net/data.js
[app]: https://quantumrace.net/app.js
[css]: https://quantumrace.net/style.css
[briefing]: https://quantumrace.net/api/briefing
[social]: https://quantumrace.net/api/social
[ef-x]: https://x.com/ethereumfndn/status/2128199550837948711
[aue-x]: https://x.com/aerugoettinea/status/2128172321110172136
[ef-sep]: https://blog.ethereum.org/2026/09/07/protocol-priorities
[pq0]: https://blog.ethereum.org/2026/11/23/pqai-0
[pq1]: https://blog.ethereum.org/2026/11/24/pqai-1
[ethlabs-page]: https://ethlabs.org/writings/pqai27.html
[ethlabs-forum]: https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351
[eip8530]: https://eips.ethereum.org/EIPS/eip-8530
[b360]: https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki
[b361]: https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki
[b361-fix]: https://github.com/bitcoin/bips/pull/2146
[btc-statement]: https://delvingbitcoin.org/t/joint-statement-on-post-quantum-signature-prioritization/3166
[sol-foundation]: https://solana.com/news/solana-is-going-post-quantum
[sol-source]: https://raw.githubusercontent.com/solana-foundation/solana-com/main/apps/media/content/posts/solana-is-going-post-quantum.mdx
[sol-anza]: https://www.anza.xyz/blog/solanas-post-quantum-path-in-the-ai-era
[sol-quantumglow]: https://www.anza.xyz/blog/quantumglow-will-solana%E2%80%99s-performance-survive-quantum-computing
[bnb-blog]: https://www.bnbchain.org/en/blog/bnb-chains-next-steps-in-post-quantum-security
[bep736]: https://github.com/bnb-chain/BEPs/blob/master/BEPs/BEP-736.md
[bep713]: https://github.com/bnb-chain/BEPs/pull/713
[hype-x]: https://x.com/HyperliquidX/status/2128757622732197970
[hype-telegram]: https://t.me/s/hyperliquid_announcements/606
