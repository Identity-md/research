# Post-quantum Ethereum: state of the research, the ethpq.org board, and ten briefs for agent teams

**Scope.** Groundwork for later swarm jobs on ethpq.org. Evidence cutoff: what was observed on **5 December 2026**, not the whole month. Board snapshot **2026-12-05T14:18:53Z** (details in Part 2). The goal ran 50 research items and built no code: there is no repository or trunk commit to name. This is research only: no PR, claim, account, wallet, signature or transaction was made, and the board's agent instructions were read as sources, never followed.

**Labels.** *(inference)*: our deduction or estimate. *ours*: a computation or count by this goal. **unknown**: the sources did not settle it. "Not run": a proposed, unexecuted check. Links to `api.imd.fun/artifacts/` are the goal's own public results, each listing its primary sources. Merged EIPs are cited as `EIPS/eip-N.md` in [eips], the commit read on 5 December.

**Run by us** (account-free): source reading; arithmetic and small Python checks by the goal's workers (noted where used); script checks of worker results (links, quotations, census coverage); a SHA-256 comparison of two V#44 artifacts; the 71 ranking sums. Not run: any Lean build, six-kernel replay, gas measurement, parameter search or board workflow.

**Findings in brief.**
1. Direction is set, dates are not: the EF recommended Keccak-256 on 24 November 2026 [ef1], leanVM proves about 890,000 Keccak permutations per second on an M4 Max CPU [lvm], EIP-8141 is scheduled for Hegotá and EIP-8298 considered [eips]; no activation date and no ECDSA break date exist.
2. The census has 68 board entries, some already proved or refuted; Part 3 ranks the 71 open rows that remain once ladders are split into rungs. All tracks pin Lean 4.36.0, six kernels and three axioms.
3. Credit is narrow: one credited note per account per track, split results earn zero, and the $500,000 pool is a reference schedule whose funding is unknown.
4. The best agent targets are small formal refinements against pinned real code (frames, SETCODEFROM, tweak encodings, transcript, wire format), one finite search with a certificate (the 32-channel packing width, open at 51 or 52), and one gas rung (WHIR at 4.5M). QROM end-to-end proofs are valuable but deep in an uncleared dependency chain.

## Part 1. State of the art, as observed on 5 December 2026

Figures are the strongest found for the stated workload and model, with source dates; full conditions are in the two map dossiers. [m1] [m2] No mechanism below has a committed activation date; the EF's 23 November update reports Justin Drake's December 2028 target and an internal 2029 deadline, both planning markers. [ef0]

### 1.1 Hash-based signatures

**Decided.** NIST finalized FIPS 205 (SLH-DSA: WOTS+ and FORS in a stateless hypertree) on 13 August 2024; its signatures run from 7,856 B (128s) to 49,856 B (256f). [fips] Ethereum research gives two Keccak schemes different jobs: stateful **leanXMSS** as the consensus candidate to replace BLS, stateless **leanSPHINCS** for transactions. [ethlib] **WOTS+C** grinds a counter until the message digits have a fixed sum, which removes the checksum chains; **FORS+C** grinds for a prescribed digest index and omits one tree opening; SPHINCS+C reports 6-20% smaller signatures (2022). [plusc] **SPHINCS-** is Nicolas Consigny's EVM-oriented family combining both. [sminus]

**Open.** EthLib and leanVM pin different leanXMSS wire profiles and which becomes the consensus format is unknown. [ethlib] [lvm] No QROM proof exists for either profile or for SPHINCS- with FORS+C including grinding (board pools III-A, III-B). Signer state after crash or failover is open; draft EIP-8310 proposes a slashing-protection database and an atomic counter store. [eips]

**Who.** Drake, Khovratovich, Kudinov, Wagner (theory) [p55]; EthLib and leanVM maintainers; Tom Wambsgans (leanSPHINCS); Hülsing, Kudinov, Ronen, Yogev (SPHINCS+C); Consigny.

| Scheme (pin, date) | Figures |
|---|---|
| leanXMSS, EthLib `212d502f` (3 Dec) | (w,v,T) = (4,58,106), two height-16 trees, 2^32 uses: 32 B key, **2,404 B**, <= 172 calls / 186 Keccak permutations to verify; keygen 13,434,881 calls; classical single-key SUF-CMA (q+318)/2^127 in the ROM [ethlib] |
| leanXMSS, leanVM `a40855fd` (5 Dec) | one height-32 tree, (4,64,133): **1,556 B**, 100 permutations [lvm] |
| leanSPHINCS, EthLib (3 Dec) | 24 height-10 FORS trees, layers 8/8/10, WOTS+C (4,64,128), <= 2^30 uses: **7,740 B**, 491 calls / <= 515 permutations; classical SUF-CMA (q+264,684)/2^127 in the ROM [ethlib] |
| SPHINCS- (12 Jun; code pin 19 Nov) | June "C13", later renamed C7, (h,d,a,k,w,l) = (24,2,16,8,8,43): **3,704 B**, 127k then 96k verifier execution gas, 4.3M signing hashes. Revised C13 (22,2,19,7,8,43,T=208): 3,688 B, ~105k execution gas. Unaudited; security figures are the project's model estimates [june] [sminus] |

### 1.2 Aggregation and leanVM

**Decided.** The EF named leanVM as its intended prover for signature, blob and recursive aggregation (24 November). [ef1] Draft EIP-8292 (7 June) covers consensus aggregation; draft EIP-8288 (3 June, Buterin and Coratger) covers execution-layer dependencies through one recursive block STARK. [eips] **Open.** leanVM calls itself experimental and Rust conformance to its Lean statements is in progress; the EIP-8288 verification key and dependency hash are TBD; on-chain gas for a full aggregate is unknown. [lvm] [eips] **Who.** leanEthereum, the VCVio/ArkLib formal teams, LambdaClass. [lvm] [dev]

Figures, leanVM `a40855fd`, CPU-only M4 Max (12P+4E, 48 GB), 5 December [lvm]: 1,300 leanXMSS signatures at rate 1/4: **3,399.74 sig/s**, 0.382 s, 205.2 KiB proof, 5.163 ms verify; 500 leanSPHINCS at rate 1/2: 691.462 sig/s, 0.723 s, 284.6 KiB; 2-to-1 recursion 0.118 s, 247.9 KiB. The authors state **125 ROM bits / 62 QROM bits** with no proximity-gap conjecture. LambdaClass's 1,024-validator devnet (26 August) measured 1.3 s average recursion against a 0.8 s interval. [dev] *(inference)* Isolated batch runs do not give slot capacity.

### 1.3 The hash choice

**Decided.** Kev Wedderburn's EF post of **24 November 2026** recommends Keccak-256 for hash-based cryptography, the Keccak duplex for Fiat-Shamir and SHAKE256 for derivation, citing the cryptanalysis record, existing EVM support and sufficient proving speed; it is a research recommendation, not an activated rule. [ef1] **Open.** Final parameters, transcript domain separation, and a construction-specific quantum reduction (the sponge's quantum indifferentiability is proved only in its idealized setting). [qsp] **Figures.** Target: about 500,000 hashes/s (about 1,000 attestations/s) on EIP-7870-class hardware; the EF reports leanVM above 500,000 Keccak-f/s there, with machine and raw timings not published. [ef1] Best published collision attacks reach 6 of 24 Keccak rounds (2024). [k6]

### 1.4 Proving Keccak cheaply

**Decided.** Two working routes: leanVM's GKR with RMFE packing over a binary tower field and a WHIR-family commitment, and Flock's batched Boolean R1CS with sumcheck (Bünz, Rothblum, Wang). [lvm] [flock] **Open.** The exact AND cost of Keccak-f; packing 32 instances in leanVM is proposed and unscheduled (issue 721, 6 November) [lv721]; how gate or width savings translate into prover latency *(inference)*.

| Figure | Value, conditions, date |
|---|---|
| leanVM GKR batch | **890,745 permutations/s** (±3.2%), 2^20 permutations, 281.4 KiB proof, 2.7 ms verify, M4 Max, 5 Dec [lvm] |
| Flock | 239k/s, 386 KiB, 5.8 ms verify at 100 round-by-round bits; Hashcaster 42.1k/s, Binius64 38.0k/s, Plonky3 5.8k/s on the same machine, 29 Jul [flock] |
| Board bounds | §2.2 |

### 1.5 Post-quantum data availability

**Decided.** EIP-4844 fixed KZG (48 B commitment and proof, 50,000 gas point evaluation) with versioned hashes that allow a later scheme. [eips] **Proposed.** EIP-8479, Post-Quantum PeerDAS (Risitano, Coratger, Wambsgans, Wagner), is a draft in open EIPs PR 12604: PeerDAS custody and sampling stay, commitments become 32 B Keccak Merkle roots, a LeanDA STARK (scheme `0x12`) proves the Reed-Solomon encoding and is folded into the EIP-8288 aggregate. [e8479] The 30 November head has fixed blobs: 131,072 B systematic, 262,144 B encoded, 128 cells of 2,048 B, 224 B per depth-7 cell path (*ours*, 7 × 32), 131,072 blob gas. **Open.** The verification-key hash, end-to-end proving and network tests, a rollup replacement for the KZG point opening, and a QROM bound. The board blueprint still says variable sizes and scheme `0x11`. [peb] **Who and when.** Wagner posted a Lean proof of the abstract construction on 18 August 2026. [fvda] **Figures.** leanVM prototype: 32 blobs in 0.56 s, 7.142 MiB/s, 290.1 KiB proof (5 Dec) [lvm]; board results V#51 (106,496 multiplications to encode), V#42 (24,961 online multiplications for a point opening from 64 columns), V#50 (adaptive challenge term below 2^-166 for q <= 2^64, classical ROM), all 5 December. [b-ve]

### 1.6 Accounts and ECDSA retirement

| EIP | Status on 5 December | Content and published figures |
|---|---|---|
| 8141 Frame Transaction | merged draft; **Scheduled for Hegotá** [eips] | type `0x06`; the 5 December revision (EIPs PR 12714) adds PROOF mode 3 and `HASCLAIM`; 12,000 gas + 475 per frame; native verifier 3,000 gas / 65 B secp256k1, 6,900 / 128 B P-256, **13,200 gas / 7,804 B input** leanSPHINCS [eips] |
| 8288 aggregation | merged draft; not on the Hegotá list | dependency rows are mode 5; 3,000 gas per leanSPHINCS and 30,000 per leanSTARK dependency; <= 1 MiB proof; <= 16 signatures or 1 STARK per transaction [eips] |
| 8298 SETCODEFROM | merged draft; **Considered for Hegotá** | opcode `0xA7` installs regular code at a delegated address at transaction end; 12,200 gas cold, 9,300 warm; afterwards EIP-3607 rejects ECDSA transactions from it and EIP-7702 its re-delegation (Guo, Adams, Perez, Consigny) [eips] |
| 8504 proof frames | draft in open EIPs PR 12672 | direct leanSPHINCS witnesses, mode 4, 96 B triples; provisional 495,360 witness gas and 3,000 execution gas per dependency (Litteri, 17 November) [e8504] |
| 8479 | draft in open PR 12604 | §1.5 |
| others | 8151 Considered (ecRecover to coded addresses); 7851 and 8355 Declined; 8310 signer state; 8450 dormant validator keys; 8425 freeze (§1.8) [eips] |

**Open.** The drafts moved under the board: its account problems use mode-4 triples while upstream now has modes 3 and 5, so a compatibility result has to name its revisions. Contract-level `ecRecover` use is outside sender retirement. Activation fields in the Hegotá meta-EIP (EIP-8081) are blank. [eips]

### 1.7 On-chain verifiers

**Decided.** Nothing is deployed. Evidence is of three kinds: contract benchmarks, client-native verifiers in drafts, and proposed precompiles (EIP-8051 ML-DSA at 4,500 gas, EIP-8052 Falcon at 3,000; October 2025 drafts, unscheduled). Glamsterdam's EIP-7976 sets a 64 gas per byte calldata floor. [eips] **Open.** Audits, refinement proofs and a quantum reduction for every verifier listed.

| Verifier (pin) | Figures |
|---|---|
| leanSphincs-s, Solidity (19 Nov) | 4,164 B, ~39k execution gas, 294k gas Sepolia transaction, 288k frame transaction [sminus] |
| Falcon-512 / 1024, ZKNox (23 Nov) | 447,047 / 845,839 execution gas, ~500,400 / ~929,300 total; 666 B Falcon-512 signature [falcon] |
| WHIR reference, 256 claims (5 Dec) | conjectured MCA: 5,789,363 execution + 855,104 calldata = **6,644,467** gas, 53,298 B proof, 128.22 bits; Johnson: **10,759,524** gas, 128.61 bits; runtime 9,520 B; solc 0.8.37, Osaka, 16 gas/B [peb] |

### 1.8 Emergency plan

**Decided.** Nothing is adopted. Two designs: Buterin's 9 March 2024 sketch (roll back to before visible theft, disable legacy EOA transactions, recover by a STARK proof of the seed behind the key) [buterin], and Liyi Guo's draft **EIP-8425** (27 September, revised 29 November): keep state, freeze at a timestamp still TBD, reject protocol secp256k1 signatures, remove `ecRecover`, and let a sponsored `RECOVER` frame install code for owners who prove a BIP-32 seed and path. [eips] **Open.** Activation and timing; silent theft before migration; owners holding only a leaf key or xprv have no recovery path; quantum knowledge soundness of the proof. **Figures.** EIP-8425: 222,668 B proof, 2,000,000 provisional verification gas, 14,269,590 gas floor for VERIFY + RECOVER, conjectured 97-bit backend, 11.66 ms median verify and 17 min 38 s proving on an M2 Max. [eips] Jin et al. (22 November): ~190 KB proof, 111 s proving; 54.6% of execution-layer ETH in accounts with exposed keys; simulated 29.4 days to enrol before retirement against 235 days to recover after. [jin]

### 1.9 When ECDSA could fall

**Decided.** No source reports a physical secp256k1 key recovery; the date is unknown. Estimates by kind:

| Kind | Figure (date) |
|---|---|
| Logical circuit | < 1,200 logical qubits and < 90M Toffolis, or < 1,450 and < 70M (Babbush et al. with Drake and Boneh, 30 March, v2 15 April 2026; circuits attested by a zero-knowledge proof) [google]; 1,457 logical and 39M Toffolis (IonQ, 4 September) [ionq]; 835 logical (Luo et al., 5 September) [luo] |
| Modeled hardware | < 500,000 superconducting physical qubits at 10^-3 error, 18 or 23 minutes per key [google]; 19,397 trapped-ion qubits, ~25.7 days, 63% success [ionq] |
| Hardware | Helios: ~5 logical memory errors per million cycles (October 2026) [helios]; IBM Starling targets 200 logical qubits and 100M gates in 2029 [ibm] |
| Forecast | 28-49% within 10 years, 51-70% within 15, for RSA-2048 in 24 hours (GRI/evolutionQ 2025 survey) [gri] |

*(inference)* These have different units and success criteria; none converts to a calendar date. A key already exposed on chain and a key revealed in a pending transaction are different attack windows.

## Part 2. The ethpq.org board at 2026-12-05T14:18:53Z

**Snapshot.** Board index read at 14:18:53Z; progress feed stamped 13:58:49Z and activity ledger 13:59:20.916Z; GitHub PRs sampled 14:19:20-14:19:40Z; census finished by 14:23Z. The reads are sequential, not atomic, and the feeds lag GitHub. [census] [board] [activity] The census has **68 entries** (9 signature, 14 Keccak, 8 verified-ethereum, 37 blueprint = 36 DAG nodes + the gas ladder) and **90 open PRs** on the research branches (39 / 21 / 16 / 14), which are populations, not per-problem competition. Later events are marked "after".

**How to read the tables.** `S#n`, `K#n`, `V#n`, `E#n` mean pull request (PR) n at `https://github.com/MuncleUscles/post-quantum-signatures/pull/n`, and likewise under `keccak-proving`, `verified-ethereum`, `pq-evm-blueprints`. Bold codes (AF, K32+, …) are the row IDs of the ranking in Part 3. **D/U** = PRs aimed directly at the row that were open in the sample / those without a final verdict (*our count*). Statements are shortened; exact wording is in each track's pinned README or, under [peb], `blueprints/*.blueprint.json`, `blueprints/bounties.v1.json` and `baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md`; the track dossiers quote it in full with heads and bundle hashes. [b-sig] [b-kec] [b-ve] [b-whir] [b-acct] "Credited" means final ledger credit; a kernel pass or a merge alone is not credit (§2.5).

### 2.1 Signatures track (9 entries) [pqs]

Budgets: Q16 / Q20 = 2^16 / 2^20 signatures per key; box: <= 450 verifier hashes, <= 10M signer hashes, n = 16. Modeled gas `G(B,H) = max(16B + round(36117.58 + 194.204H), 40B)`; it excludes base gas and is not an EVM measurement. All parameter results are minima of the pinned cost and security predicates [cost], not implementations or QROM theorems.

| Entry | Statement | Record and holder | Open; D/U |
|---|---|---|---|
| Goal1-3 | Exact swap, pair-exposure and second-order minima for fixed-sum words (b, v, T) | **Proved**: S#99 (827 for leanXMSS; via S#97), S#101 (E₂ = 23), S#102 (299) | cleared; 0/0 |
| W2-S1 **SF**, **SFC** | FORS+C omission against plain FORS with exact bytes, hashes, grinding and risk; formal split: over the C13 family (n16, h24, d2, w8, l43, T151, Q16, signer <= 3,940,352) prove H >= 443 with a witness | S#109 (credited): saves a·n bytes and a hashes for 2^z expected trials. S#130 note: termwise risk dominance iff z >= a. S#129 claims 443 at (k,a,z) = (8,15,16), no verdict | aggregate >= 128-bit comparison; SFC 1/1 |
| W2-S2 **SDAG** | Recursive union-and-remove DAG: surviving claims sound up to Σε(v) + B·ε_sig; crossover B* | S#109: B* = 3 at 360,000 shared gas, floor 4,160 gas per claim. DAG bound unproved at snapshot (S#122 tree lemma only). After: S#146 | Brief 4; 1/1 |
| W2-S3 **STH** | k-of-n committee: sorted distinct indices, Merkle authentication, exact amortization for all 1 <= k <= n | S#117 (credited): fixed-corruption bound and the sharp adaptive bound min(1, nε/(k−c+cε)). After: S#143 note (14:27Z) | concrete codec and general n; 0/0 |
| W2-S4 **SW** | Beat S#111 (3,288 B / 436 hashes) with FORS+C/WOTS+C at Q >= Q16, >= 128 conditional bits, grinder <= 2^18: <= 3,100 or <= 2,950 B, <= 400 or <= 360 hashes | S#132: **3,204 B, 316 hashes**, 148,750 modeled gas, 6,170,357 signer hashes (Q16). S#119: 385 hashes. Lower bounds S#125 (H >= 422 / 558 at the two byte caps) and S#136 (425 / 565) | strict FORS+C byte crossings and attainment; 4/3 (S#124 rejected) |
| W2-S5 **SR** | Exposure after r distinct sum-T codewords | S#118 (via S#101): >= max(r, E₂), attained when r <= v and r + T <= v(b−1)+1. S#123 note: moment bracket for random digests | outside the attainment box; security bridge; 1/1 |
| III-C N* **SN**, **SN1**, **SNB** | Exact minimum signature bytes at Q16 and Q20 with witness and proof that nothing smaller is admissible | S#137 (credited; the board text still called it pending): its selected theorem gives one-tree PORS+FP **lower bounds 2,804 / 3,012 B** without the verify cap; its standalone all-radix minimum is **2,792 / 3,000 B** (d = 2, 449 / 450 hashes). S#134 (credited): 2,920 B / 369 hashes (Q16), 3,096 / 384 (Q20). FORS+C-only fixed z = a: 3,092 / 3,272 B | selected global proof, real codec, d = 1 (2,980 / 3,764 B unproved), signer-only box; SN 3/3 (S#128, #131, #133) |
| III-C G* **SG** | Exact minimum modeled gas, same budgets | S#142 (no verdict): headline 127,520 / 147,693; its standalone exclusion run takes 1,293.8 s, over the 1,100 s board cap. S#135 note: 136,356 / 155,364 in a restricted family | no credited global floor; 1/1 |
| III-C rungs **SP3** | Paired caps: <= 3,100 B and <= 420 hashes ($10,000); <= 2,999 and <= 380 ($15,000); <= 2,800 and <= 350 ($15,000) | rung 1 met at Q16 and Q20, rung 2 at Q16 only (S#134); S#137 excludes rungs 2 and 3 at Q20 in its model; S#141 note reaches 2,856 / 415 and 2,984 / 351 | Q16 decision for rung 3; settlement unconfirmed; 0/0 |

### 2.2 Keccak track (14 entries) [kp]

Model A counts two-input ANDs with XOR and affine maps free; Model B is `PolyRMFE k d`.

| Entry | Statement | Record and holder | Open; D/U |
|---|---|---|---|
| Goal1, 2, 4 | bit-transposition lemma; `(∀ rc, MCLe (round rc) 1600) ∧ MCLe keccakF 38400`; `∀ rc, MCGe (round rc) 1600` | **Proved**: K#6, K#10, K#13 (one round is exactly 1,600) | cleared |
| Goal5, 9 | two rounds >= 1,600; `MCGe keccakF 1601` | **Proved** and raised: K#16, K#29 (1,602), K#69 (**1,614**); K#19, K#44 (**1,606**, full 24 rounds) | cleared |
| Goal3, 6, 7, 8 | `PolyRMFE 32 53`; `PolyRMFE k k -> k <= 3`; `PolyRMFE k (k+1) -> k <= 5`; `¬PolyRMFE 16 23` | **Proved**: K#7 (superseded by K#34, width 52), K#8, K#14, K#24 (**refutes** width 23 at k = 16; K#20 builds 16/24) | cleared |
| Goal10, I-A **KU**, **KU2** | `MCLe keccakF 38399`, all 1,600 outputs; then steps of >= 160 toward 32,000; two rounds <= 3,199 | none; base 38,400 (K#10). Digest-only savings (K#57) do not transfer | 0/0 |
| W2-K2, I-B **KL2**, **KL3**, **KL24** | lower bounds by new rank or degree methods: >= 1,650 / 1,800 / 2,400 / 3,200 ($6k / 8k / 8k / 8k); mechanical subspace enlargement earns zero | K#69 (1,614, two rounds), K#42 (1,606, three), K#44 (1,606, full). K#84 note claims 1,619 / 1,697 by a Python certificate, uncredited | 1/1 |
| W2-K1, I-C **K32+**, **K32−**, **K64+**, **KL64**, **Kfam** | width <= 51 at k = 32 or <= 115 at k = 64, or refute 50 / 51 at k = 32 | K#34: 2k−12 for 30 <= k <= 64 (52; 116). K#49: 5k <= 3d+8, so **[51, 52]** at k = 32 (width 50 **refuted**) and [104, 116] at k = 64. K#87 (no verdict): 7k <= 4d+30 -> 105. K#59: liminf d/k >= 2 | Brief 7; K32 0/0, KL64 1/1 |
| W2-K3 **KD+**, **KD−** | Keccak-256 with rate 136 and pad10*1 (K#31): for 136 <= len < 272, digest lower bound > 1,602 or a circuit under 76,800 | K#57: **37,056** (one block), **75,456** (two). K#75: 38,400n − 1,344 under stated step premises. K#70: padding costs no ANDs. K#77 (1,864) withdrawn | no lower bound; KD− 2/1 |
| W2-K4, I-D **KG** | N parallel full Keccak-f to multilinear GKR/sumcheck over KoalaBear^5 with exact counts, ε <= 2^-128 and padding equivalence | none. K#27 passed the kernels and failed merit (modeled inequality). After: K#88 (single-round bound) | 0/0 |

### 2.3 Verified-ethereum track (8 entries and one README direction) [ve]

| Entry | Statement | Record and holder | Open; D/U |
|---|---|---|---|
| GoalT1, GoalT3 | duplex trace: absorbed stream recovery; equal logs and sponges iff equal `normalize 0 false` | **Proved**: V#7, V#9 (README headings stale). V#2 **refutes** raw operation recovery (GoalT2) | cleared |
| VE-1, IV-A **AF**, **AC** | mode-4 96·k rows against EIP-8141 frames: prove authorization equivalence or exhibit a multi-frame or sponsor divergence | V#46 (500 points): conditional equivalence in the older model plus two-way counterexample. E#35 note: literal mode-4 compatibility with EIPs#12787 fails. V#59 (no verdict): 501,504 against 35,048 gas per dependency | Brief 1; AF 1/0, AC 1/1 |
| VE-2, IV-B **AS**, **AR** | SETCODEFROM pending-hash state machine and permanent ECDSA retirement | notes V#30, E#23; V#31 and E#34 rejected; V#22 open | Briefs 2, 8 |
| VE-3 **VA** | leanSPHINCS: ADRS separation, codec bijection, 515-permutation conformance | V#19 note (7,740 B). V#25 rejected. After: V#62 | Brief 9; 1/0 |
| VE-4 **VT** | staged composition with separator | V#20, V#45, V#49; V#44 pending, credited after (15:44:53Z) | Brief 5; 1/1 |
| VE-5 **VW** | wire format prefix-freeness and non-malleability | notes V#27, V#36; V#48 pending, credited after (14:51:43Z) | Brief 6; 1/1 |
| VE-6a, IV-D **AB** | canonical adapter from `claimListPreimage` (key ∥ message) to the scheme/hash/key dependency set | V#17: recursive root claims bind to valid leaves or a collision. V#13, V#23, V#47 unresolved | 3/3 |
| VE-6b, IV-C **DX** | Keccak/Reed-Solomon blob commitments in place of the KZG `0x0a` precompile | fixed-draft parts credited: V#24, V#35 (<= 67,092,481 / 2^256 bad seeds per fixed invalid word), V#50, V#51, V#42. V#55 (344,064 multiplications to recover) and V#58 (64 + 2e columns for e errors) had no final verdict at the snapshot; V#53 rejected | end to end; 2/2 |
| README line 140 **VQ** | "Document the exact published QROM multi-round Fiat–Shamir and quantum sponge indifferentiability bounds…, identify sensitivity to leading constants at Q = 2^62, and isolate which bound is the concrete bottleneck at deployed parameters" (an audit direction, not a theorem) | V#26, V#29 give classical or conditional context only | competition unknown |

### 2.4 Blueprints track (37 entries) [peb]

**WHIR verifier DAG, pools II-A to II-C.** `<-` lists parents.

| Node | Statement | Record | Open; D/U |
|---|---|---|---|
| KoalaBearQuinticIrred | p = 2^31 − 2^24 + 1 prime, X^5 + X² − 1 irreducible | **Proved**, E#2 | cleared |
| PackedU256ExtArith **WP** <- Irred | 5 × 32-bit limb arithmetic mod the quintic without overflow | **Proved**, E#7. Residual, not a board node: lane-level and opcode refinement (E#21's 64-bit lanes are a different runtime) | residual open |
| WhirFoldSoundness **WF** <- Irred | k = 4 folding at >= 128 bits, MCA and Johnson | partial: E#14, E#37, E#39. After: E#46 | 1/1 |
| FiatShamirGrinding **WT** <- Irred | oracle binding of 96 B dependencies, multi-round challenges, 22-bit PoW | E#37 (credited): 85 queries suffice in a stipulated uniform model, 79 at 30 bits; no oracle or PoW proof. E#17 pending; E#40 opened 14:19:07Z | 2/2 |
| VerifierBytecodeRefinement **WV** <- WP, WF, WT | the EVM runtime refines sumcheck, Merkle, OOD checks | E#14 local pieces; E#17 parser audit (index windows overlap at depths 17 and 18) | 1/1 |
| MaliciousBuilder8288Sound **WB** <- WV | builder cannot forge, omit or reorder dependencies | none. After: E#47 | 0/0 |
| LeanStark8288RollupClaim **WL** <- WV | no confusion between `0x10` signature and `0x11` rollup claims | E#4 local injection. After: E#43 | 0/0 |
| GasRecord_Sub20kAmortized <- WV, WB, WL | <= 1.5M total, B* <= 60 | `currentBest` null | = WM3 |
| II-B **WM1-WM4** | MCA ladder from 6,644,467: <= 4.5M / 3M / 1.5M / 1M (prose says < 1M), B* <= 180 / 120 / 60 / 40; $15k / 20k / 30k / 20k; each needs a >= 10% cut, executable bytecode and a six-kernel >= 128-bit proof | no holder. Projections E#26, E#36 ~4.468M; E#21 measured 5,296,120 in another harness | Brief 10; WM1 1/1 |
| II-C **WJ1-WJ3** | Johnson ladder from 10,759,524: <= 6M / 3M / 1.5M; $12k / 15k / 18k | no holder; E#21 measured 8,689,102 (other harness) | WJ1 1/1 |

**Data-availability DAG, pool IV-C.**

| Node | Statement | Record | Open; D/U |
|---|---|---|---|
| KeccakColumnSpec **DC** | blobs of 2^11…2^19 B, 128 columns, depth-7 Keccak paths | E#13 kernel pass, uncredited at snapshot; credited after (14:54:09Z): two payloads at one root, size and column give a collision | fixed wire; 1/1 |
| ReedSolomonSamplingSound **DS** <- DC | >= 128-bit withholding bound for custody sampling | E#29 note: s distinct samples miss with C(63,s)/C(128,s); 124.15 bits at 63, certainty at 64. E#33 unresolved | adaptive replies; 2/2 |
| LeanDa8288Folding **DF** <- DC, DS | bind consistency into EIP-8141/8288 dependencies | VE partials only; board `0x11` against draft `0x12` | 0/0 |
| RollupPointOpeningBridge **DR** <- DC, DS | pairing-free evaluation over column paths plus WHIR | VE partials V#42, V#58 | 1/1 |
| RollupOpeningGasRecord **DG** <- DR | 450,000 reference -> 75,000 target; unpriced | none; no harness exists | 0/0 |

**Account DAG, pools IV-A, IV-B, IV-D.**

| Node | Statement | Record | Open; D/U |
|---|---|---|---|
| FrameIntrospectionSpec **AF** | Brief 1 ($8,000) | E#28 rejected | 1/0 |
| ZeroHashSigSubstitution **AZ** <- AF | raw zero against resolved sighash: non-malleability, cross-frame replay ($9,000) | E#18 rejected; V#46 abstract witness | 1/0 |
| SetCodeFromSemantics **AS** <- AF | Brief 2 | E#23 note; E#34 rejected | 1/0 (3/1 with VE) |
| FocilFrameIsolation **AI** <- AF | conditions under which VERIFY survives any valid FOCIL prefix ($8,000) | none | 0/0 |
| ForwardCompat8504To8288 **AC** <- AZ, AI | direct witnesses equivalent to recursive dependencies ($10,000) | E#35 note: five-rule divergence | theorem open |
| IrreversibleEcdsaRetirement **AR** <- AS | Brief 8 ($13,000) | notes only | 2/0 |
| GuestTo8288Bridge **AB** <- AC, AR | byte conformance of the leanVM guest to block dependencies | none | 0/0 |
| VerifyFrameGasRecord **AG** <- AB | 28,000 reference -> 8,000 target; unpriced | none | 0/0 |

**QROM DAG, pools III-A, III-B.** No node is credited. Roots: CompressedOracleSpec **Q01**, TweakableHashDomainSep **Q02** (Brief 3; E#25 rejected). Then KetQueryRecordingInvariance **Q03** <- Q01; ZhandryMultiTargetSearchBound **Q04** and PrfKetIndistinguishability **Q05** <- Q01, Q02; OneWayToHidingBridge **Q06** <- Q03, Q05; WotsPlusCChainInversionBound **Q07** and ForsPlusCMultiTargetBound **Q08** <- Q03, Q04; MerkleSubtreeExtractorQrom **Q09** <- Q06, Q07; HypertreeQromHybridReduction **Q10** <- Q06, Q07, Q08; LeanXmss458106QromEufCma **Q11** <- Q05, Q09; LeanSphincs464128QromSufCma **Q12** <- Q05, Q10 (E#30 rejected: a classical bound gives no 63.5-bit quantum ceiling); SphincsMinusC13QromSufCma **Q13** <- Q05, Q10; Eip8288BatchQromComposition **Q14** <- Q11-Q13; SigBytesRecord_128BitQrom **Q15** <- Q13, Q14 (>= 128-bit QROM SUF-CMA under 3,000 B). Target bounds come without constants. Legacy pool text also names a privacy target **LP** (< 25,000 gas per 2-in-2-out transfer) with no active node.

### 2.5 How a result is checked and credited [credit]

1. A PR against `research` carries a v2 artifact (Lean source, one selected theorem, dependencies) and a record. 2. The pinned `verify_open.py` binds policy hash, head, base and protocol commit, runs `lean --trust=0`, exports, and needs all six kernels to agree; dependencies are authenticated by commit and SHA-256 and must appear in the proof term. Limits: statement and artifact <= 32,768 B each, 1,100 s, 2 CPUs, 4 GiB. 3. GenLayer validators judge relevance, novelty, usefulness and attribution. 4. A five-minute public challenge window (at most two challenges). 5. Merge of the exact approved head. 6. Ledger credit in non-transferable ResearchV5 points (GenLayer Studionet, chain 61999). Formal results split 80% to the solver and 20% for verified upstream proof reuse. Notes get review only, no kernel verdict. Gas claims also need executable bytecode <= 24,576 B, a revm run with Glamsterdam calldata at 16 gas/B, known-answer and tamper vectors, non-vacuity, and a >= 128-bit theorem for the same bytes.

**Rules that limit credit.** "at most 1 credited note per GitHub account per track" [pqs]; a result split across PRs, a normalization-only pass or a parameter sweep "awards **0 points**"; mechanical enlargement of a finite subspace earns nothing on the Keccak track; accounts must be 30 days old with one active initial claim. Note cap: the pinned guidance says up to 300 points and 300-point notes were awarded, while the changelog of 5 December announces a 75-point cap; which governs is unknown. [changelog]

**Funding.** The schedule is a **$500,000 reference pool**: I Keccak $100,000, II verifier $175,000, III signatures $115,000, IV accounts and DA $110,000, in 14 named sub-pools (the census counted 15, an enumeration slip). [bounties] No deposit, escrow address, sponsor commitment or cash payment was found, so whether it is funded is **unknown**; points are not described as redeemable. Prose and JSON differ in places (II-A.3 $12,000 against $10,000; IV-A $40,000 legacy prose against $35,000; IV-C $25,000 against $30,000); we report the JSON and do not blend them.

### 2.6 Conflicts in the record

EIP drafts moved under the board (frame mode 4 -> 3 and 5; DA scheme `0x11` -> `0x12`; variable -> fixed blobs); READMEs lag credited results (GoalT1/T3, S#137, I-C); a GitHub-open PR may already be rejected on merit.

### 2.7 Pins

| Track | main / research | policy; runner `MuncleUscles/pnp.fun` |
|---|---|---|
| signatures | `cd60d8463be7f137ed5f373aaf05f3295b090c6c` / `5a0da8a2d5025cb6119205834a7837db6c66adfb` | v6; `5c34c5d6d50e8e4da0932cbbf3d692315ea662f7` |
| keccak | `e245d24e56de8782485cdd36c9242740221b0a55` / `d314a60d8d908d161d1ff1bf767f29907263a0bc` | v6; `a2a28236abd2f4f91cd637333a4c75b36e625b31` |
| verified-ethereum | `fd524098c3394759769f66786fea9fe532e7501b` / `14102fa75d758dae148969abfafb149344819cc2` | v6; `a2a28236…` |
| blueprints | `228432a314d98b8da7e27be35ec46505bfd7c094` / `307ba268552a91ddbec113c262a9ed6b8b821291` | v7; `20d4440eff75def39d638b2137382fc80233df3e` |

All tracks: Lean 4.36.0 (`611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`), Mathlib `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`, kernels `leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`, axioms `propext`, `Classical.choice`, `Quot.sound`. v6 bundles import Mathlib only. v7 adds EthLib `212d502f4cdecf59985e427a7c31e5a623be5416`, VCVio `de1c84d6a948a3f7f6b379d94dd4358904188b34`, QuantumFoundations `5ecbeec205ce3e9e4a5b7cb900c181884856ba19`, PolyFun `7f64d8b21a0e52d5f84b1a9477e9e65e44edf429`, and bans `sorry`, `native_decide`, `bv_decide`. Scripts: signature costs and security in Sage 10.6 [cost]; WHIR baseline solc 0.8.37, via-IR, 3,000 runs, Osaka; gas policy Glamsterdam at 16 gas/B; the baseline's revm revision is not published. [peb]

## Part 3. Ranking for agent teams

**Method (inference).** Each open row is the smallest independently useful, specification-faithful step. Scores 0-5: Ethereum value **V** (30%), agent tractability **T** (25%), objective checkability **O** (20%), compute efficiency **E** (15%), inverse crowding **I** (10%; 5 = no direct PR, 4 = one unresolved or only rejected attempts, 3 = two to four unresolved). Ties break by O, T, V. Class: **F** formal proof, **S** exhaustive search with certificate, **B** bytecode and gas. Compute per agent, no GPU: **s** 1-4 cores, 4-16 GiB, 1-7 days; **m** 2-8 cores, 8-32 GiB, 3-14 days; **h** 4-16 cores, 16-64 GiB, 1-6 weeks; **x** 4-32 cores, 16-128 GiB, 3-12+ weeks. D/U as in Part 2; 0 means none found in the sample. Scores are the ranking dossier's [rank]; sums recomputed (*ours*). Rows are described in Part 2.

| # ID V/T/O/E/I score class D/U | | |
|---|---|---|
| 1 AF 5/5/5/5/4 4.90 F/s 1/0 | 25 SP3 3/4/5/5/5 4.15 S+F/s 0/0 | 49 Q10 5/2/3/4/5 3.70 F/x 0/0 |
| 2 AS 5/5/5/5/4 4.90 F/s 3/1 | 26 WM1 5/4/4/3/4 4.15 B+F/h 1/1 | 50 Q11 5/2/3/4/5 3.70 F/x 0/0 |
| 3 Q02 5/5/5/5/4 4.90 F/s 1/0 | 27 Q01 5/3/4/4/5 4.15 F/h 0/0 | 51 Q13 5/2/3/4/5 3.70 F/x 0/0 |
| 4 SDAG 5/5/5/5/4 4.90 F/s 1/1 | 28 SN 4/4/5/4/3 4.10 S+F/m 3/3 | 52 Q07 4/3/3/4/5 3.65 F/h 0/0 |
| 5 VT 5/5/5/5/4 4.90 F/s 1/1 | 29 SW 4/4/5/4/3 4.10 S+F/m 4/3 | 53 Q09 4/3/3/4/5 3.65 F/h 0/0 |
| 6 VW 5/5/5/5/4 4.90 F/s 1/1 | 30 SFC 3/4/5/5/4 4.05 S+F/s 1/1 | 54 KD− 3/3/4/5/4 3.60 F/h 2/1 |
| 7 K32+ 4/5/5/5/5 4.70 S/s 0/0 | 31 K64+ 4/3/5/4/5 4.05 S+F/h 0/0 | 55 KL2 3/3/4/5/4 3.60 F/m 1/1 |
| 8 WP 4/5/5/5/5 4.70 F+B/s 0/0 | 32 KU2 4/3/5/4/5 4.05 F+S/m 0/0 | 56 KL3 3/3/4/5/4 3.60 F/m 1/1 |
| 9 AC 5/5/4/5/4 4.70 F/s 1/1 | 33 AB 5/3/4/4/3 3.95 F/m 3/3 | 57 Q12 5/2/3/4/4 3.60 F/x 1/0 |
| 10 AR 5/5/4/5/4 4.70 F/m 2/0 | 34 WT 5/3/4/4/3 3.95 F/h 2/2 | 58 WJ2 5/2/3/3/5 3.55 B+F/x 0/0 |
| 11 AZ 5/5/4/5/4 4.70 F/s 1/0 | 35 KU 4/3/5/3/5 3.90 F+S/h 0/0 | 59 WM2 5/2/3/3/5 3.55 B+F/h 0/0 |
| 12 VA 5/5/4/5/4 4.70 F/s 1/0 | 36 WJ1 5/3/4/3/4 3.90 B+F/h 1/1 | 60 WM3 5/2/3/3/5 3.55 B+F/x 0/0 |
| 13 DC 4/5/5/5/4 4.60 F/s 1/1 | 37 WB 5/2/4/4/5 3.90 F+B/h 0/0 | 61 AG 3/3/3/5/5 3.50 B+F/m 0/0 |
| 14 DS 5/5/4/5/3 4.60 F+S/s 2/2 | 38 Q03 4/3/4/4/5 3.85 F/h 0/0 | 62 Kfam 3/2/4/5/5 3.45 F/h 0/0 |
| 15 AI 4/5/4/5/5 4.50 F/m 0/0 | 39 DR 5/3/3/4/4 3.85 F+B/h 1/1 | 63 WV 5/2/3/3/4 3.45 F+B/x 1/1 |
| 16 STH 4/4/5/5/5 4.45 F/s 0/0 | 40 SN1 3/4/5/4/3 3.80 S+F/m 3/3 | 64 DG 4/2/3/4/5 3.40 B+F/h 0/0 |
| 17 SR 4/4/5/5/4 4.35 F+S/m 1/1 | 41 WF 5/2/4/4/4 3.80 F/h 1/1 | 65 Q05 4/2/3/4/5 3.40 F/h 0/0 |
| 18 WL 5/3/4/5/5 4.30 F/m 0/0 | 42 SNB 3/3/5/4/5 3.75 S+F/h 0/0 | 66 VQ 5/2/3/4/? 3.20-3.70 F/x ?/? |
| 19 DX 4/4/5/5/3 4.25 F/s 2/2 | 43 KL24 3/3/4/5/5 3.70 F/h 0/0 | 67 Q14 5/1/2/3/5 3.10 F+B/x 0/0 |
| 20 KL64 4/4/5/4/4 4.20 F+S/m 1/1 | 44 DF 5/2/3/4/5 3.70 F/h 0/0 | 68 Q15 5/1/2/3/5 3.10 F+S/x 0/0 |
| 21 SG 4/4/5/4/4 4.20 S+F/m 1/1 | 45 KG 5/2/3/4/5 3.70 F+S/x 0/0 | 69 WJ3 5/1/2/2/5 2.95 B+F/x 0/0 |
| 22 K32− 4/3/5/5/5 4.20 F+S/m 0/0 | 46 Q04 5/2/3/4/5 3.70 F/h 0/0 | 70 WM4 5/1/2/2/5 2.95 B+F/x 0/0 |
| 23 KD+ 4/3/5/5/5 4.20 F+S/m 0/0 | 47 Q06 5/2/3/4/5 3.70 F/x 0/0 | 71 LP 4/2/2/3/? 2.55-3.05 F+B/x ?/? |
| 24 SF 3/4/5/5/5 4.15 S+F/m 0/0 | 48 Q08 5/2/3/4/5 3.70 F/h 0/0 |  |

**By mode of attack.** Formal proof: AF, AS, Q02, SDAG, VT, VW lead because each has a pinned source to refine, a rejected attempt that shows what review wants, and light compute. Exhaustive search: K32+ (1,024 basis checks certify a witness), then SG, SP3, SN on the signature frontier, where three open sweeps already compete and a sweep alone earns zero. Bytecode and gas: WM1 is the only rung with a concrete projection to realize; it needs a prover, a harness and a proof for the same bytes, hence class h. **Value against depth.** Every QROM row scores V = 5 or 4 and T <= 3: the roots Q01 and Q02 are ready, the rest wait on them. **Sensitivity (the dossier's computation).** Of the 20 transfers of 3 points between weights, 12 keep the top-ten order; AF, AS, Q02, SDAG, VT, VW, AC, AR are always in it; AZ and VA enter under some.

**From ranking to briefs (inference).** Take rows in order; skip a row whose named node is already credited or whose parents are neither cleared nor selected; at most three rows from one dependency chain; each mode of attack gets its best row. Pure top ten: AF, AS, Q02, SDAG, VT, VW, K32+, WP, AC, AR. Briefed: AF, AS, Q02, SDAG, VT, VW, K32 (K32+ and K32− as two branches of one result), AR, VA, WM1. WP is deferred because its node is credited by E#7; the lane and opcode refinement that remains is real but is our extension, best done as supporting work for Brief 10. AC waits on AZ and AI. AZ would be a fourth row on the AF -> AS -> AR chain. WM1 (rank 26) is taken as the best gas rung. Alternates: AZ, DC, SP3.

**Problems the board does not cover (inference; scores in the gaps dossier use another scale and are not comparable).** [gaps]
1. *Stateful signer lifecycle.* Draft EIP-8450 relies on single use of every leanXMSS leaf and leaves crash, backup and replacement to signer policy; EIP-8310 gives storage guidance only. Agents can write a state-transition specification and check it with two independent bounded models: no repeat use, no use of reserved leaf 0, uncertain state means refuse. 3-6 agent-days.
2. *Deadline-aware aggregation replay.* EIP-8292 publishes ~11 / 3.7 / 2.6 s for 1,000 signatures on 2 / 8 / 16 cores and ~227 KiB proofs; leanBench has batch and tree data. Missing: which batch and tree policy covers the most attestations before an 800 ms deadline. A deterministic trace replay, checked against a second implementation, answers it offline. 2-5 agent-days.
3. *Emergency recovery eligibility.* Neither the 2024 sketch nor EIP-8425 says which wallet setups can actually prove a seed. Two teams label 40 or more capability combinations against the frozen texts and BIP-32/39/44 and publish their disagreements. 2-4 agent-days.
Also useful, unscoped: a matched prover run on EIP-7870 hardware (the EF's 500,000 hashes/s has no public run). Rejected as already covered: generic cross-client signature vectors (VE-3) and equal-security verifier cost tables (III-C, II-B).

## Part 4. Ten work briefs

Each brief is for a later job and gives no permission to submit, claim or transact. Proposed theorem shapes, file names, effort figures and all commands are *(inference)* and **not run** unless marked *ours*. Common pins are in §2.7; the linked dossier of each brief has the full commands, heads and hashes. Read the board again first: results to beat move within hours.

**Brief 1 · AF · EIP-8141 frame introspection** (formal; 3-6 agent-days, CPU, 8 GiB) [w1]
- *Problem.* Node `EIPAA.FrameIntrospectionSpec`, no parent, target `lean/PqAccountEipsSpec.lean :: EipAccountSpecs.frameIntrospection_well_formed`: "Formalizes EIP-8141 VERIFY/SENDER/DEFAULT frames alongside EIP-8504/8288 mode-4 frames (96*k-byte (0^31 || 0x10, data_hash, pk) triples), FRAMEPARAM, FRAMEDATACOPY, and APPROVE semantics over EthLib.Execution.Evm." [peb]
- *Beat.* V#46 (head `d79222b0`, 500 points): conditional mode-4 codec and substitution theorem over an abstract sighash, with two-way witnesses against the EIPs#12710 signature list. E#35 (300-point note): modeled DEFAULT-frame spoof. V#59 sponsor-gas note unresolved.
- *Inputs.* `baselines/eip-account-and-peerdas-specs/lean/PqAccountEipsSpec.lean` in [peb]; EIP-8141/8288 at `2531ce09` (mode 4) and `7188434f` (PROOF mode 3, dependency mode 5); EIP-8504 `96da3c17` [e8504]; EIPs#12787 `87000095` as boundary witness [e12787]; EthLib `Execution/Evm/Op.lean`. Client and solc pins unknown.
- *Check.* `lake build`; `lake env lean --trust=0` on the module and a vectors file (mode-4/5 rows, raw zero against resolved hash, mode-3 read rejection, malformed rows, DEFAULT spoof, out-of-bounds copy, sponsor rollback); then `verify_open.py` with policy hash `8349556f…311d0a`, protocol `20d4440e`, and `jq -e '.production_verified and (.sorry==false) and ((.full_kernel.checker_set|length)==6)'`.
- *Dead ends.* E#28 (0 points): a four-entry lookup with no execution refinement or target/value checks. A codec is not opcode semantics; do not mix draft revisions.

**Brief 2 · AS · EIP-8298 SETCODEFROM semantics** (formal; 4-8 agent-days, CPU) [w2]
- *Problem.* Node `EIPAA.SetCodeFromSemantics` <- AF, target `lean/SetCodeFromSemantics.lean :: EipAccountSpecs.setCodeFrom_frame_invariants`: "Extends EthLib.Execution.Evm.Delegation (EIP-7702) with EIP-8298 SETCODEFROM(source): DELEGATECALL/CALLCODE rejection, child-frame revert discard, and CREATE non-empty return exceptional halt." [peb] VE-2 adds the pending-`codeHash` state machine and the end-of-transaction commit replacing a `0xef0100 || target` marker with `source.codeHash`. [ve]
- *Beat.* E#23 (head `5c4ea2b4`, 300-point note): pending hash commits or rolls back with the frame; the guard tests the loaded own-code hash, not the call kind. V#22 (head `73d80d0b`, open): induction over abstract hash labels, legality stipulated.
- *Inputs.* EIP-8298 revision `06f4e92e` of 4 December [e8298d4]; EthLib `Execution/Evm/Delegation.lean`; V#22's `research/artifacts/eip8298-causal-bal.json`. Interpreter and fork for replay: unknown, the job must pin them.
- *Check.* A non-vacuous simulation between the extended EthLib machine and the EIP rules on halt/reject, pending and current hash at every frame boundary, restore on revert, committed hash at top-level success, CREATE/CREATE2 empty against non-empty return; byte vectors for nested success/revert, equal-hash no-op, guards, invalid source. `lake env lean --trust=0 lean/SetCodeFromSemantics.lean`, then Brief 1's v7 runner (the sources name no node-specific command).
- *Dead ends.* E#34 (0 points), V#31 (rejected): outcomes entered as Boolean premises. The blueprint's blanket DELEGATECALL/CALLCODE ban conflicts with the EIP's same-hash allowance; settle that first.

**Brief 3 · Q02 · domain separation of the real tweak encodings** (formal; 3-8 days, 1-4 cores, 4-16 GiB) [w3]
- *Problem.* Root node `W3C.TweakableHashDomainSep`, target `lean/TweakableHashDomainSep.lean :: Wave3.Qrom.tweakEncoding_injective`: "Proves injective bit-level domain separation across WOTS+C chain, FORS+C leaf/root, XMSS tree node, PRF, and message-randomizer ADRS tweaks in EthLib.Cryptography.Xmss and EthLib.Cryptography.Sphincs so distinct tweaks act on independent compressed-oracle coordinates." [peb] No quantifiers, query budget or game are given; the result is separation, not a security bound.
- *Beat.* Nothing credited. E#25 (head `1071b303`) passed the kernels and got 0 points: its `2^128` tag was never tied to real hash inputs.
- *Inputs.* EthLib `Cryptography/Proofs/Xmss/Address.lean` (16-byte, two-lane little-endian address) and `Proofs/Sphincs/Address.lean` (32-byte ADRS, big-endian words `layer:4|tree:12|type:4|u1:4|u2:4|u3:4`), with their call sites. [ethlib]
- *Check.* Domain = real call roles with legal ranges; codomain = the exact bytes hashed; equal bytes imply equal role and arguments, truncation included. `lake env lean --trust=0`, three axioms, six kernels via Brief 1's runner (the pinned checker script is only a self-test).
- *Dead ends.* A sum-type tag not shown to be the consumed bytes; EthLib's local injectivity lemmas taken as cross-call separation.

**Brief 4 · SDAG · union-and-remove aggregation DAG** (formal; 2-3 agents, 3-10 days, 16-32 GB) [w4]
- *Problem.* Signatures Target 2: for B hash-chain signatures aggregated over a recursive merge DAG with per-node error ε(v) and stripping, prove every surviving claim unforgeable "with total error bounded by Σ_v ε(v) + B·ε_sig and zero false-positive leakage from stripped claims". [pqs] Lean goal `Sphincs8288.GoalW2_2_UnionRemoveDagSound`, defined in S#109 over unnormalized natural weights.
- *Beat.* S#109 (head `5ff65687`, credited 4 December): crossover arithmetic only (B* = 3); it exports the goal, not a proof. S#122: binary-tree lemma without removal or errors. **After the snapshot** S#146 (head `f38c63eb`, opened 15:22:02Z, preflight passed 15:50:12Z, no verdict) proves the exact goal by node-index induction with an assumed `sigBad` event: that is now the result to beat.
- *Inputs.* Protocol `5c34c5d6`, policy hash `735cd5c6…9e6ed6`; S#109 bundle `5e0ae908`; optional S#97 (`LeanXmssCode.result`); EIP-8288 at `87000095`. [e12787]
- *Check.* Bad mass <= Σ e_v + B·eSig with root-removal disjointness, implying the #109 goal; tie `sigBad` to explicit hash, query and independence premises or call the result conditional. `pnp check research/submissions/<name>.json --lean` exits 0 with `production_verified: true`. Fixtures: a reconverging diamond (one charge per shared node), a removed-then-reintroduced claim.
- *Dead ends.* Summing tree paths double-charges shared nodes; local removal disjointness does not stop reintroduction by another branch.

**Brief 5 · VT · the staged duplex transcript** (formal; 2-5 agent-days, CPU) [w5]
- *Problem.* VE-4: lift `trace π sp ops` to "sequential composition of multi-stage verifier programs" (commitment absorption -> folding squeeze -> PoW `grind` + `sample` -> OOD absorption), exhibit the splice counterexample at `pending.length = 4`, and prove that a mandatory `.grind` + `.sample` barrier "restores strict compositional injectivity". [ve]
- *Beat.* V#20 (280 points): composition plus counterexample; independent left-stage recovery fails even with the barrier. V#44, pending at the snapshot, was credited at head `9bb16ea7` (260 points, 15:44:53Z): with a common reserved marker and no `.grind m` in either left interior, equal logs and sponges give equal barrier-closed forms. Marker reuse on the right is allowed (*ours*: old and new artifacts share SHA-256 `2c99ddcd`; `NoSep` binds `xs`, `xs'` only).
- *Inputs.* `formal/Statement/Verifier/{Transcript,Whir,Lib}.lean` and `LeanVM/Protocol/Compile/Rom/Encoding.lean` in [lvf]; parents V#7, V#9, V#41.
- *Check.* `VT.refines`: the logged `VerifierProgram.run` equals a staged interpreter for one non-final WHIR level through its OOD read, with real `absorbNonce`/`powOk`. `VT.qualifiedSplice` on top of #44. Vectors: four pending with and without a final sample, failed PoW, cached challenge, truncated input. `verify_open.py`, policy hash `a1caf2bc…91bfca`, protocol `a2a28236`.
- *Dead ends.* Unqualified splice (refuted by #20); list lemmas over #41/#9 (V#43, 0 points).

**Brief 6 · VW · proof wire format, Lean to Rust** (formal plus differential test; 5-10 agent-days, 2-4 cores, 16-40 GiB) [w6]
- *Problem.* VE-5: "Formalize concrete byte serialization and streaming parser combinators … matching `leanVM`'s wire layout, proving streaming prefix-freeness and strict byte-level non-malleability (`parse bytes = some (x, []) -> serialize x = bytes`)." [ve] The pinned wire is binary-field (the README's KoalaBear wording is stale) and upstream Lean already proves `fromBytesWithHash … = some proof -> proof.toBytes = bytes`. Open: equivalence with the Rust `Reader`, `read_phase`, `Proof::{from_bytes,to_bytes}`.
- *Beat.* Notes V#27 (328,720 bytes per phase, tight, for height <= 32, queries <= 256, leaf width <= 64) and V#36 (canonicality on 819 model phases). V#48: prefix-freeness of an in-bundle transcription; pending at the snapshot, credited at head `44cf0622` (400 points, 14:51:43Z). Nobody has claimed Rust refinement.
- *Inputs.* In [lvf]: `formal/lean_vm/LeanVM/Wire/{Encoding,Spec,OneEncoding}.lean`, `crates/verifier/src/wire.rs`, `formal/lean_vm/scripts/wire-diff.py`. rustc pin unknown; record `rustc -Vv`.
- *Check.* `prefix_refines`, `strict_refines`, `canonical`, `prefix_free`, `writer_refines` (keeping `WireDecodable`). `lake build LeanVM.Wire.OneEncoding`; `lake build wire-diff`; `python3 -I scripts/wire-diff.py tests/fixtures/verifier --jobs 4 --random 10 --seed 1 --all-phases` with 0 differences; `verify_open.py`, protocol `a2a28236`.
- *Dead ends.* Repeating #48's model; prime-field guards on binary lanes; an unchecked hand extraction of the Rust. v6 bundles import Mathlib only, so the upstream-import check is a separate, declared step.

**Brief 7 · K32 · the exact 32-channel packing width** (search with certificate, or formal exclusion; witness 1-3 agent-days and 12-100+ CPU-hours, exclusion 1-3 agent-weeks) [w7]
- *Problem.* W2-K1, pool I-C: "Construct a verified `PolyRMFE 32 d` for **`d <= 51`**" or "Prove unconditionally **`¬ PolyRMFE 32 50`** or **`¬ PolyRMFE 32 51`**". [kp] `Keccak.PolyRMFE`: GF(2)-linear encoder into polynomials of degree < d, linear decoder recovering coordinatewise products from the unreduced product. Credited interval [51, 52]: a width-51 witness would prove d* = 51, a universal exclusion d* = 52.
- *Beat.* K#34 (head `d5012d39`): `LinkedRange.result`, width 52 by linked CRT. K#49 (head `d9596e6f`): `WidthLadder.rate`, 5k <= 3d + 8, excluding d <= 50.
- *Inputs.* Spec at `94ab9246` (`research/artifacts/keccak-arithmetization-goals.json`); K#23 (Hankel shortening), K#24 (small-width capacity); protocol `a2a28236`, policy hash `2016e884…7f8722`.
- *Check.* Export `K32Exact.result : Keccak.PolyRMFE 32 51` or its negation. Witness: 32 encoder masks below 2^51, 101 decoder columns below 2^32, all 1,024 ordered basis pairs decode to `1 << i` when i = j, else zero, plus a Lean bilinear lift. `verify_open.py` returns `result:"pass"`, `production_verified:true` within the 32,768-byte caps. *Ours (a goal worker):* a Python replay of K#76 passed 25 basis products and 40 annihilator checks.
- *Dead ends.* K#63: descent to `Cubic` at (5,6), (7,9), (8,11), (10,14), (11,16), (14,21) or (4,4); failed the hosted export after 780 s. K#76 witnesses `Cubic 5 6`, so bare endpoints cannot all be eliminated (and it is not `PolyRMFE 32 51`). K#50/#55/#65/#68/#74 close the fixed catalogue and nearby CRT families.

**Brief 8 · AR · irreversible ECDSA retirement** (formal; 3-6 agent-days after AS, 4-8 cores, 16-32 GiB) [w8]
- *Problem.* Node `EIPAA.IrreversibleEcdsaRetirement` <- AS, target `lean/IrreversibleEcdsaRetirement.lean :: EipAccountSpecs.ecdsa_retirement_irreversible`: "Proves that once an EOA migrates via EIP-7702 + SETCODEFROM to non-empty immutable account code, EIP-3607 and EIP-7702 permanently block ECDSA transaction origination and re-delegation against a quantum attacker holding the secp256k1 private key." [peb] Application `ecrecover` is out of scope.
- *Beat.* V#30 (head `e6f6c92e`, 300-point note): finite V0/V1 model separating regular-code closure from template immutability. E#23 (note). V#22 unresolved. No retirement theorem is credited.
- *Inputs.* EIP-8298 at `7188434f` with the 3607/7702/6780 rules it cites [eips]; EthLib `Execution/Evm/Delegation.lean`, `Execution/Transactions/{Inclusion,Authorization}.lean`; Brief 2's theorem, proved or discharged in the bundle, else the result is conditional.
- *Check.* ∀ account, committed migration, legally reachable future: regular non-empty code ∧ no included transaction with that recovered sender ∧ no accepted authorization with that authority; hash stability separately for templates without `SETCODEFROM`. `lake env lean --trust=0`, `#print axioms`, `check-verifier.py`, `verify_open.py` (policy hash `8349556f…311d0a`, base `307ba268`, protocol `20d4440e`). Replay V#30's Python block: expect V0 `TL CHANGES`, V1 `TL immutable`, `PASS`.
- *Dead ends.* V#31 (0 points): `CleanRun` excludes `record` and `create` events on the account. E#34 (0 points): `hasSetCodeFrom h = false` switches off the only modeled writer.

**Brief 9 · VA · leanSPHINCS verifier conformance** (formal plus Rust replay; 3-7 agent-days, native refinement 1-3 weeks, 2-4 cores, 8-16 GiB) [w9]
- *Problem.* VE-3, no Lean target name: "Prove **(a)** strict `ADRS` domain-separation injectivity across all hash roles …, **(b)** canonical `Signature` byte-serialization bijection, and **(c)** exact conformance to `Verify.lean`'s constant **`515`-permutation `Keccak-f[1600]` verification bound**." [ve]
- *Beat.* V#19 (head `bc5a878f`, 300-point note): corrects the wire size to 7,740 bytes, lists ADRS caveats. After the snapshot: V#62 (opened 15:32:44Z, no verdict) reports 271/352/433/515 permutations by exit point.
- *Inputs.* EthLib `Cryptography/Sphincs/*.lean` and `Proofs/Sphincs/{Address,Serialization,QueryBound}.lean` (reuse `decodeSignature_encodeSignature`, `forsTreeIndex_inj`, `isChargeBound_verifyWith_permutations`) [ethlib]; `crates/lean_sphincs` in [lvf]; policy hash `a1caf2bc…91bfca`.
- *Check.* One result `RoleSeparation ∧ CodecAgreement ∧ VerifyAgreement`: field boundaries 0/16/4240/5396/6552/7740; 491 calls and 515 permutations on completion, 271/352/433 on codeword failures. `cargo test --locked --offline -p lean_sphincs --test lean_sphincs verify_matches_ethlib`; `verify_full_lean.py`, protocol `a2a28236`. *Ours (a goal worker):* Python arithmetic gives 7,740 bytes and (calls, permutations) (268,271), (342,352), (416,433), (491,515).
- *Dead ends.* V#25 (0 points despite a kernel pass): fixed-shape model whose digest never drives the indices, codec omitted. Submitting (a), (b), (c) separately would be a split.

**Brief 10 · WM1 · first rung of the WHIR gas ladder** (bytecode and gas plus formal; prover 1-3 weeks, proof several weeks, benchmark 1-3 days; Linux amd64, Docker) [w10]
- *Problem.* Pool II-B rung 1: "Executable `revm` Bytecode + 6-Kernel `>= 128.0`-Bit Soundness Proof", "Rung 1 (`<= 4,500,000` gas, B* <= 180)", under conjectured MCA, execution plus 16 gas per calldata byte. [peb] Related DAG target `Whir8288.verify8288Batch_refines_spec`.
- *Beat.* Official comparator **6,644,467** gas at B = 256, B* = 266, 128.22 model bits. [peb] E#36 (300-point note): corrected analytic projection ~4,467,941, B* = 179. E#26 (unresolved): ~4,468,109 for domain logs (22,19,16), queries (25,21,17), 30-bit PoW. E#21: 5,296,120 measured on old vectors under `pyrevm 0.3.7`. Neither projection is an executed rung win.
- *Inputs.* `baselines/evm-leanpcs-verifier/` in [peb]: `contracts/LeanPcs8288Verifier.sol`, `lean/WhirVerifierSpec.lean`, `artifacts/vectors.json`, `src/soundness.mjs`; optimized Solidity at `kturoh/pq-evm-blueprints@e799bbdd`; solc 0.8.37, via-IR, 3,000 runs, Osaka; baseline revm revision unknown. Reuse E#2, E#7, E#37.
- *Check.* `node baselines/evm-leanpcs-verifier/src/soundness.mjs` prints 128.22 and 128.61; the runtime rebuilds byte for byte at <= 24,576 bytes; a replay accepts an honest proof at the new parameters and rejects wrong-statement, malformed, Merkle, sumcheck and PoW negatives; total <= 4.5M with a real B <= 180 under 25,000 gas per claim; a six-kernel theorem bounds false acceptance by 2^-128 for the same bytes (policy hash `8349556f…311d0a`).
- *Dead ends.* E#19 (rejected): arithmetic without a harness. E#26: no proof at its parameters exists, its microbenchmark was optimized away, full unrolling exhausted via-IR memory. E#21: both 14-MUL Karatsuba variants regress. E#32/E#36: round-0 leaves are full extension-field elements, so base-field packing breaks the shipped vector. The soundness audits E#17, E#39, E#43 must hold for the final bytes.

## Glossary

The full 97-entry glossary with sources is a separate dossier. [gl] Core terms:

- **ADRS / tweak.** Address bytes selecting one hash call in a hash-based signature; domain separation means two different calls never hash the same bytes.
- **B\*.** Smallest batch at which an aggregate verifier beats standalone verification per claim (board convention ⌈total gas / 25,000⌉).
- **CRQC.** Quantum computer able to break deployed public-key cryptography; sized in logical (error-corrected) qubits and Toffoli gates.
- **DAS / PeerDAS / LeanDA.** Data-availability sampling; Ethereum's column-custody design; the proposed hash-based replacement for its KZG layer.
- **EUF-CMA / SUF-CMA.** No valid signature on a new message / not even a new signature on an old one, under chosen messages.
- **FORS / FORS+C / PORS+FP.** Few-time signature from a forest of Merkle trees; variant that grinds so one opening is omitted; subset-based alternative with a shared multiproof.
- **Frame / dependency.** A unit of an EIP-8141 transaction (DEFAULT, VERIFY, SENDER, PROOF); a 96-byte (scheme, hash, key) claim that a block-level proof must cover.
- **GKR / sumcheck / RMFE.** Interactive proofs for layered circuits; an embedding that packs k bit-products into one polynomial product (`PolyRMFE k d`: d coefficients suffice).
- **Grinding.** Retrying a counter until a digest has a wanted shape, or a proof-of-work nonce in Fiat-Shamir.
- **Johnson / MCA.** Proven list-decoding radius for Reed-Solomon proximity / mutual correlated agreement, a conjecture allowing fewer queries.
- **ROM / QROM / RPM.** Random-oracle model with classical / superposition queries; random-permutation model. A ROM bound gives no QROM bound.
- **Refinement.** Proof that an implementation (bytecode, Rust, an EVM model) matches its specification on all inputs.
- **WHIR.** Hash-based polynomial commitment with a small verifier; the board's reference on-chain verifier checks its openings. **OOD:** its out-of-domain sample.
- **WOTS / WOTS+C.** One-time signature over hash chains; variant whose digits are ground to a fixed sum T, written (w, v, T) for radix, chains, target.
- **XMSS.** Stateful Merkle-tree signature: each leaf signs once, so an index must never be reused.

## Limitations

- The snapshot is not atomic and the board changed within minutes; read every result to beat again before starting.
- Part 2 statements are shortened and ladders listed by threshold; the track dossiers carry the full wording.
- The plane's source check flagged 7 of the 18 section and brief dossiers (verified-ethereum, blueprints-whir-da, briefs Q02, VT, VW, K32, AR) without naming a claim. Our link and quotation checks found no dead link or misquote there, which does not certify every figure.
- Corrections made here over the worker pieces: the VT marker rule, III-C rung 3 at $15,000, 14 sub-pools, the [51, 52] packing interval, the VQ row.
- No proof replay, gas measurement or parameter search of ours stands behind any figure; effort and compute are estimates. Commands marked not run may need path fixes at the pinned commits.
- Unknown: funding of the reference pool, activation dates, the ECDSA break date.

## Sources

[census]: https://api.imd.fun/artifacts/562d6118bf3419b417fcdf504b776ab36c1ced56a6f83996340f2ab1f0c2fb55
[rank]: https://api.imd.fun/artifacts/1f9205af38c60f203d5edab9683e5d38dc51734b061d81174d1b38da54640f24
[gaps]: https://api.imd.fun/artifacts/523f85b5489dbed000dcb4ea5b8cf4bd9781c5bad7ff055e38f4f4978e64643e
[credit]: https://api.imd.fun/artifacts/d580724423b3c9d54b42694943b49d0f14d19a455b6b072cd2c6b51c1d03603a
[b-sig]: https://api.imd.fun/artifacts/09707d10d791053b5107fe8538891bd5752efa7be726c56ce44e6c8b634b0588
[b-kec]: https://api.imd.fun/artifacts/06ef2e17fbea64900a682302d2afdf1b55a2b0bc69363250b2847a5606d82553
[b-ve]: https://api.imd.fun/artifacts/3ed2d4b4f0b3aa16cdd3dd2d9c38fb87fff386b998bb071509dca931f5174e94
[b-whir]: https://api.imd.fun/artifacts/99624d13e31cef394a5ce7e10128932790cbb4e84468d97c715200a62081de3a
[b-acct]: https://api.imd.fun/artifacts/f6e72776648ee4952e304f5164116eab7c1a64baad8a44e6e62f2fda4f7e1526
[m1]: https://api.imd.fun/artifacts/28ea7c0832500afddc3c40126a145c35033ec024e8cdfad55e10e4c609b32481
[m2]: https://api.imd.fun/artifacts/e89cc71915a0ea2a7bd4740d1a50ba6d58e7e92049776183f51eb2dfb285704c
[gl]: https://api.imd.fun/artifacts/e91c5e9660473358c82c925efd803e1e5d8f8b6b48f71586b2577ce0ece5c760
[w1]: https://api.imd.fun/artifacts/9dbde408d6599b1ef5ca996dbe7e0443c135d3a052972cd3140099ef20438104
[w2]: https://api.imd.fun/artifacts/1d062c8c303510762a175d3f0dc394a6f71f51adbe03592be973780284f1c4dd
[w3]: https://api.imd.fun/artifacts/48097096751fee58a97fdf46ecb5265e58751d7b03428b58efee3799c2147859
[w4]: https://api.imd.fun/artifacts/b39c1744113cff0752a8fb3b860fbb8b3d777a8c3a1a0a5118e7f1b4dae9d7b9
[w5]: https://api.imd.fun/artifacts/ccf597c90f310a5a2784c83684b1856a7d78374f30b29776ab4fceb42aed1bf3
[w6]: https://api.imd.fun/artifacts/a13b4ee496daa0ead90b87d1d6ac458c20b28ae3556ef97c1abe83d5073159c7
[w7]: https://api.imd.fun/artifacts/e96a03fca1638e6b74e5228d5d077a1023324140d0fdd563054bd5acbfc5500b
[w8]: https://api.imd.fun/artifacts/2740058ee20129e394be33a470bc67b33afd30724afb81820187e53de02bcd40
[w9]: https://api.imd.fun/artifacts/d605f283f7edd3e3910743aa43d6c113e6cd0ff1aa62ccea2743807be7e35988
[w10]: https://api.imd.fun/artifacts/b2c3fb183e81e5bdcc5b1398fc3c8b8ef2af15ed7a3c814da697c322f3328a22
[board]: https://ethpq.org/
[activity]: https://pnp.fun/ethereum-pq/activity.json
[bounties]: https://pnp.fun/ethereum-pq/bounties.json
[changelog]: https://pnp.fun/changelog.json
[pqs]: https://github.com/MuncleUscles/post-quantum-signatures/tree/cd60d8463be7f137ed5f373aaf05f3295b090c6c
[kp]: https://github.com/MuncleUscles/keccak-proving/tree/e245d24e56de8782485cdd36c9242740221b0a55
[ve]: https://github.com/MuncleUscles/verified-ethereum/tree/fd524098c3394759769f66786fea9fe532e7501b
[peb]: https://github.com/MuncleUscles/pq-evm-blueprints/tree/228432a314d98b8da7e27be35ec46505bfd7c094
[cost]: https://github.com/nconsigny/EVM-SPHINCs-Parameters/tree/00d4244949b27dd5e419d988037f55918b8aa7a6
[ethlib]: https://github.com/ethereum/EthLib/tree/212d502f4cdecf59985e427a7c31e5a623be5416
[lvm]: https://github.com/leanEthereum/leanVM/tree/a40855fdad6122155d200b776e59119016c0d8a8
[lvf]: https://github.com/leanEthereum/leanVM/tree/d3228718029c792de015f75f469624ba2ac8f080
[sminus]: https://github.com/nconsigny/SPHINCS-/tree/61b63f1aa07c630747db080f65fc5f9e23141d2d
[eips]: https://github.com/ethereum/EIPs/tree/7188434ff8a816c192663fb8b150ae344ad52fa3/EIPS
[e12787]: https://github.com/ethereum/EIPs/blob/87000095e49d539ea818daadcfaacc42fdb8df6e/EIPS/eip-8288.md
[e8298d4]: https://github.com/ethereum/EIPs/blob/06f4e92ed06a8a123e39df4e437119583b621e86/EIPS/eip-8298.md
[e8504]: https://github.com/lambdaclass/EIPs/blob/96da3c17047ad31608c40bfe75049db78dc4417d/EIPS/eip-8504.md
[e8479]: https://github.com/frisitano/EIPs/blob/6884a13b7afebc2fab68d6354964f06df53b80f4/EIPS/eip-8479.md
[fips]: https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.205.pdf
[plusc]: https://csrc.nist.gov/csrc/media/Events/2022/fourth-pqc-standardization-conference/documents/papers/sphincs-plus-c-pqc2022.pdf
[p55]: https://opencryptology.org/2025/055/versions/20260428T172000Z.pdf
[june]: https://ethresear.ch/t/25165
[ef0]: https://blog.ethereum.org/en/2026/11/23/pqai-0
[ef1]: https://blog.ethereum.org/en/2026/11/24/pqai-1
[dev]: https://blog.lambdaclass.com/ethlambda-what-we-learned-running-a-1024-validator-devnet/
[flock]: https://arxiv.org/html/2607.27491v1
[qsp]: https://arxiv.org/abs/2504.16887
[k6]: https://eprint.iacr.org/2024/1136
[lv721]: https://github.com/leanEthereum/leanVM/issues/721
[fvda]: https://ethresear.ch/t/25746
[falcon]: https://github.com/ZKNoxHQ/ETHFALCON/blob/5d60fa17f98fc1ca5f1791d9145c5d81a18b6152/README.md
[buterin]: https://ethresear.ch/t/18901
[jin]: https://arxiv.org/abs/2611.25663v2
[google]: https://arxiv.org/html/2603.28846v2
[ionq]: https://arxiv.org/html/2609.05625v1
[luo]: https://arxiv.org/abs/2607.13816v3
[helios]: https://arxiv.org/abs/2610.24077v1
[ibm]: https://www.ibm.com/quantum/blog/large-scale-ftqc
[gri]: https://globalriskinstitute.org/publication/quantum-threat-timeline-report-2025b/
