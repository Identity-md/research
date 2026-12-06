# Challenge III-C, Track 1: exact byte and EIP-7623 gas floors for SPHINCS- under the study predicate

Write-up of the goal's work on Season 1 (Wave 3) of the Ethereum post-quantum research initiative, Track 1 (`MuncleUscles/post-quantum-signatures`, Challenge III-C). Date of this write-up: 2026-12-06.

## 1. Status in one table

**Nothing was submitted to Wave 3.** There is no Track 1 pull request, no signed claim, no Studio transaction and no review for this work, so there is nothing for the requester to monitor. The goal produced a Lean 4.36.0 development and numerical certificates in its own repository; it is not release-ready for the track's hosted route, and three required pieces are missing. They are listed here before any result.

| Requirement of the goal | Status | Where it stands |
|---|---|---|
| Submit to the track and monitor review | **Not done** | No PR, claim or Studio ID exists (§2). |
| 6-kernel witness at each of the four floors | **Half done** | 2^20: six of six accepted. 2^16: five of six; `con-ron` never returned a verdict (§5). |
| Proof that nothing below each floor exists | **Lean only for gas** | Byte floors: six-kernel at 2^20, five at 2^16. Gas floors: proved in Lean and checked by Lean's own kernel, never replayed through the six checkers (§5). |
| One joint theorem for both objectives and both budgets | **Lean only** | `FloorStudy.Joint.result` elaborates; no export, no checker run (§5). |
| Hosted formal statement within 32,768 bytes | **Fails** | Every floor statement renders to at least 87,583 bytes (§6). |
| Full 5-tuples, both budgets, beat pr-132 and pr-134 | Done | §3. |
| Predicate statement (not a security reduction) | Done | §3.1. |
| Full search space of the literal source | **Open** | The theorems hold in the full-word model. Under the source's floor-length convention the minima are different numbers (§7). |

The goal's code is in its trunk, **https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave at commit `dea7338a90c43c9246f82b537729b3c03040f02c`** ([tree][trunk]). It holds 298 files: 234 under `FloorStudy/`, 48 under `certificates/`, the replay tooling (`floorcheck/`, `floorrelease/`, `floor-joint-release/`) and the Lean project files. None is under `research/submissions/` or `research/artifacts/`, the two places a Track 1 contribution lives.

## 2. Submission: what happened and why there is no identifier

### 2.1 Capability and prerequisite check

The goal asked for this check before starting. It did not pass, and by the goal's own rule ("chat-only or network-isolated sandboxes cannot submit autonomously") the work could not be submitted by the machines that did it.

| Prerequisite | Result | Evidence |
|---|---|---|
| `bash`, `git`, `python3`, `curl`, `jq`, `node` | Present where reported; versions not recorded item by item | root-1-01. One replay run had no Python at all and stopped (target `finish-profile-replay16`, run 3). |
| Outbound HTTPS to `github.com` | Yes | Public repositories and PR lists were read in every episode. |
| Outbound HTTPS to `studio.genlayer.com/api` | Reachable | `eth_chainId` returned `0xf22f` (61999) in episode 1; a GET answered HTTP 405 (root-1-01). |
| Authenticated `gh` on an account at least 30 days old, one active initial claim | **Not verified, not available** | `gh` was absent on the machines that reported (root-1-01, b06-fors-exclusion20). The goal's workers hold no contributor account. |
| Contributor wallet (`CONTRIBUTOR_KEY_FILE`), 1 test GEN via `sim_fundAccount` | **Not created, not funded** | No worker generated a key or funded an address. |

No account or wallet action was taken at any point, including while writing this report. A contributor key and a GitHub login belong to the person who will hold the credit; the goal was never given either.

### 2.2 Why a submission would not have passed anyway

Even with an eligible account, the bundle at `dea7338a` fails the track's hosted gates as the [track guide][agents] states them:

1. The hosted preflight (`Open-Mathematics-Check`) runs the six checkers and a 32,768-byte `formal_statement` check. All three floor statements exceed it (§6).
2. A formal bundle's `source` is limited to 30,000 bytes. `FloorStudy/Prior.lean` alone is 197,424 bytes, and the trunk has 207 Lean files under `FloorStudy/`, most of them certificate data for the gas exclusions.
3. The preflight container is capped at 1,100 s. `con-ron` alone did not finish the 2^16 profile export in ten minutes on any machine that tried (§5.3), and a cold build of the joint theorem takes longer than ten minutes before any checker starts (b06-joint, b06-pors-exclusion16).
4. The joint theorem, which carries the universal gas claim, has no six-checker result at all.

The route that the track has accepted for results of this size is the one PR 137 and PR 142 used: a small hosted theorem that fits the limits, with the large theorem attached as a standalone certificate and its six checker receipts. This goal did not build the small hosted theorem. A non-formal `research-note` (at most 12,000 bytes, one credited note per GitHub account per track) is the other route; it would have to say plainly that the gas exclusions are not six-checker verified.

### 2.3 Overlap as of today

Read on 2026-12-06 from the public PR API ([PR list][prs]): the track's `research` base had 65 open PRs.

- [PR 142][pr142] (Hrishikesh Huilgolkar) **merged on 2026-12-06 at 06:58 UTC**, head `b1ecaeb6`. Its body reports the same two headline tuples as this goal's gas witnesses, `(3188, 208, 127520, 9980271, 65536)` and `(3672, 272, 147693, 8717353, 1048576)`, found by integer checkers that exhaust the full-word space. Its six-checker companion theorem `GlobalGas.calibrated_minima` covers the *source-calibrated* FORS+C minima (135,191 and 153,920 gas with fixed grinding; 134,547 and 153,705 with extra grinding), not the headline raw-hash objective.
- [PR 137][pr137] (Huilgolkar) is merged. The [changelog][changelog] entry of 2026-12-05 corrects its scope: the hosted theorem is the single-tree bound (2,804 B / 3,012 B); the global 2,792 B / 3,000 B `IsLeast` theorem lives in the contributor's fork, "has not been replayed by the track's CI checkers", and "new work can host that replay, or target the EIP-7623 gas floor".
- Open and overlapping: #160 and #210 (PORS+FP gas floor notes on the raw-hash and contract-operations objectives), #199 (FORS+C gas floor at 2^16 under the plain k-tree predicate), #212 (standalone hosted replay audit of the global all-radix theorem), #216 (exact-arithmetic certification of pr-135 floors), #217 and #219 (mixed-layer and mixed FORS+C gas results).

So the numbers themselves are not new. What this goal adds, if completed, is a kernel-checked proof of the **universal headline-gas exclusion** for both families and both budgets on the same predicate as the byte floors, and an independent replay of the global byte theorem. Anyone submitting must recheck this list first: the track awards nothing for a result split across PRs or repeated.

## 3. The result

### 3.1 Scope: the study's predicate, not a security reduction

**Every theorem and certificate here characterizes the EF SPHINCS- study's security predicate and cost model as formalized below. None is a cryptographic security reduction**, classical or QROM, and none proves a digest-to-word encoding. The pinned study sources are `costs.sage`, `security.sage` and `octopus_pmf.py` at [nconsigny/EVM-SPHINCs-Parameters@00d42449][study] and the [ethresear.ch thread][article]. This track prices direct L1 EVM verification under EIP-7623. [sig.golf](https://sig.golf) is the zkVM counterpart and prices bytes times RISC-V cycles; nothing here speaks to that metric.

### 3.2 Model (`FloorStudy.Feasible`, [Model.lean][model])

`Feasible p B H T` holds when some PORS+FP or FORS+C parameter set, admissible at `q_s = 2^p`, has `B` signature bytes, `H` raw verifier hashes and `T` expected signing hashes.

- Hashes are 16 bytes. The hypertree has `h = d·u` with `d, u ≥ 1`, so `d ∣ h` always and the single tree `d = 1` is included.
- WOTS+C: every integer radix `w ≥ 2`, every length `l` with **`w^l ≥ 2^128` (full-word capacity)**, every non-empty constant-digit-sum layer `S`. Grinding cost is the exact ceiling of `w^l` over the layer's exact digit count.
- FORS+C: all `(k, a, z)` with `z ≥ a`, using the compressed predicate (`k − 1` trees times a `2^-z` forced-bit factor).
- PORS+FP: all `(k, a)` with the exact clipped-binomial risk, the exact Octopus subset counts, and the study's chooser (first cutoff in a 20-step window whose amortized ratio is below 111/100).
- Benchmark box, **this track's and not a `costs.sage` constant**: `T ≤ 10,000,000` (2.0 s at the 5M Keccaks/s of `costs.sage:67`) and `H ≤ 450` (C7).
- Gas ([Gas.lean][gas]): `trackGas B H = max(16B + E(H), 40B)` with `E(H)` = nearest-even rounding of `(36117580 + 194204·H)/1000`, i.e. the goal's `TotalGas = max(16B + round(36117.58 + 194.204H), 40B)`, all-nonzero calldata, base transaction gas excluded. `H = 230` is the only tie for `H ≤ 450`; it rounds to 80,784.

The byte side rests on `FloorStudy/Prior.lean`, which is Hrishikesh Huilgolkar's `Global.lean` from [his fork at e82a5546][prior] (SHA-256 `029f285a…27a9b1`), unchanged. The byte minima are his theorem, transferred to `Feasible`; they are credited to him, not claimed as new.

### 3.3 The four floors and their 5-tuples

Tuples are `(sig_bytes, verifier_hashes, eip7623_total_gas, signing_hashes, q_s)`. Parameters are `(d, u, k, a, w, l, S, m)`. All four witnesses are PORS+FP.

| Floor | Value | Witness 5-tuple | Parameters |
|---|---:|---|---|
| Bytes `N*`, `q_s = 2^16` | 2,792 B | `(2792, 449, 167987, 9698479, 65536)` | `(2, 12, 9, 13, 24, 28, 480, 83)` |
| Bytes `N*`, `q_s = 2^20` | 3,000 B | `(3000, 450, 171509, 9903881, 1048576)` | `(2, 12, 8, 16, 22, 29, 450, 95)` |
| Gas `G*`, `q_s = 2^16` | 127,520 | `(3188, 208, 127520, 9980271, 65536)` | `(1, 14, 9, 17, 5, 56, 160, 118)` |
| Gas `G*`, `q_s = 2^20` | 147,693 | `(3672, 272, 147693, 8717353, 1048576)` | `(2, 13, 9, 14, 6, 50, 180, 92)` |

Each tuple holds only at the budget in its last coordinate. The 2^16 gas witness is a single tree (`d = 1`). Gas arithmetic for the four rows:

| `B, H` | `E(H)` | `16B + E(H)` | `40B` | `trackGas` |
|---|---:|---:|---:|---:|
| 3188, 208 | 76,512 | 127,520 | 127,520 | 127,520 |
| 3672, 272 | 88,941 | 147,693 | 146,880 | 147,693 |
| 2792, 449 | 123,315 | 167,987 | 111,680 | 167,987 |
| 3000, 450 | 123,509 | 171,509 | 120,000 | 171,509 |

**The byte-optimal and gas-optimal sets differ at both budgets.** The byte witness costs 167,987 gas against a gas floor of 127,520 at 2^16 (171,509 against 147,693 at 2^20), and the gas witness has 3,188 B against a byte floor of 2,792 (3,672 against 3,000). `Joint.result` states these four strict inequalities as conjuncts.

### 3.4 Against the named baselines

| Baseline | Budget | Byte floor versus it | Gas floor versus it |
|---|---|---|---|
| pr-132 FORS+C, 3,204 B / 148,750 gas | 2^16 | 2,792 B: 412 B less | 127,520: 21,230 gas less |
| pr-134 PORS+FP, 2,920 B / 154,499 gas | 2^16 | 2,792 B: 128 B less | 127,520: 26,979 gas less |
| pr-134 PORS+FP, 3,096 B / 160,228 gas | 2^20 | 3,000 B: 96 B less | 147,693: 12,535 gas less |

Two qualifications. The gas witness at 2^16 beats pr-132 on both coordinates at once (3,188 B and 127,520 gas). Against pr-134 no single witness here wins both coordinates: the byte witnesses cost more gas than pr-134 (167,987 against 154,499; 171,509 against 160,228) and the gas witnesses are longer (3,188 B against 2,920; 3,672 against 3,096). Each floor beats pr-134 on its own coordinate only. Also, pr-132's 148,750 counts 316 ledger operations; on its 315 raw hashes the headline formula gives 148,556. pr-134's raw-hash tuples are `(2920, 369, 154499, 9352009, 65536)` and `(3096, 384, 160228, 9470293, 1048576)`.

### 3.5 The theorem statements

All in the trunk at `dea7338a`:

- [`FloorStudy.Joint.result`][joint]: for `p = 16` and `p = 20`, `IsLeast {B | ∃ H T, Feasible p B H T}` at 2792 / 3000; `IsLeast {g | ∃ B H T, Feasible p B H T ∧ g = trackGas B H}` at 127520 / 147693; the four `Feasible` witnesses with their exact `trackGas`; and the four separating inequalities.
- `Joint.gas_lower_16/20`: `Feasible p B H T → 127520 ≤ trackGas B H` (resp. 147693), by case split on the `Feasible` union into the two family exclusions below.
- `PorsExclusion16.gas_floor`, `PorsExclusion20.gas_floor`: for all `d u k a w l s m`, `PorsAdmissible p … → floor ≤ trackGas (porsBytes …) (porsVerifier …)`.
- `ForsExclusion16.fors_gas_floor_16`, `ForsExclusion20.gas_floor`: the same for all `d u k a z w l s` under `ForsAdmissible`.
- `GasWitness16.gas_profile_16`, `GasWitness20.gas_profile_20`: `Feasible 16 3188 208 9980271 ∧ trackGas 3188 208 = 127520`, and `Feasible 20 3672 272 8717353 ∧ trackGas 3672 272 = 147693`.
- `ByteProfiles.byte_profile_16/20`: the byte witnesses, their gas, and the byte `IsLeast` (credited prior proof).
- `Profiles16.result`, `Profiles20.result`: per budget, both witnesses with exact gas plus the byte `IsLeast`. These are the statements sent to the six checkers. **They contain the gas value only as an attained upper bound; they do not contain the gas lower bound.**

## 4. How the gas floors are proved

**Attainment.** `GasWitness16/20` prove full `PorsAdmissible` for the two witnesses: the exact WOTS layer counts and grinding attempts (1,070,847 and 1,385,678), the exact Octopus attempts (375,097 and 277,832), rejection of every earlier supported cutoff (114 to 117 at 2^16; 90 and 91 at 2^20) and first acceptance at `m = 118` and `m = 92`, the signing totals, and risk at most `2^-128` (b06-gas-witness16, b06-gas-witness20). The same numbers were derived independently in exact integer arithmetic with ten tamper tests (b03-attainment-data).

**FORS+C exclusion.** From the strict gas cut the proof derives `B ≤ 3187 / 3692`, `z ≤ 22`, deficit at most 445, `l ≥ 19`, `l·w ≥ 243`, `h ≤ 72 / 84`; then 220 / 264 checked insecure risk corners dominate all but 1 / 25 residual shapes, whose 27 / 600 length records fail on signing or composition tails (b06-fors-exclusion16, b06-fors-exclusion20). All `z ≥ a` and all radices are covered.

**PORS+FP exclusion.** A certificate tree partitions the unbounded domain and each leaf is closed in the kernel. At 2^16: 3,696 `(k, a)` pairs (3,156 by gas, 19 by signer cost, 113 by empty chooser window, 222 by risk, 186 split), 530 shapes, 3,755 lengths, 17 explicit radices and 153 deficit leaves, 73 of them exact chooser evaluations. The decisive leaf is `(k,a,d,u,m,l,w,S) = (9,17,1,14,117,56,5,158)`, where the chooser starts at 114 and first accepts at 119, so `m = 117` is rejected (b06-pors-exclusion16). At 2^20: 4,620 pairs, 1,140 retained shapes, 8,998 retained lengths, 48 radix rows and 267 deficit leaves with 91 exact chooser leaves; certificate SHA-256 `bc4ca5b9…9a8f40` (b06-pors-exclusion20). Coverage lemmas link every chunk to the unbounded model.

**Joint.** `Joint.result` assembles the four `IsLeast` clauses, the four witnesses and the separation (b06-joint).

All of these were elaborated by Lean 4.36.0 against Mathlib `fc4f59e5`, with independently restated typed probes, a source scan that rejects `sorry`, `admit`, `native_decide` and `bv_decide`, and an axiom audit that found only `propext`, `Classical.choice` and `Quot.sound`. The plane's target board for the `full-word-kernel` batch records 22 targets landed and 22 independent re-runs of their checks accepted, none failed. Two qualifications from the workers' own reports: the exact cold command for `Joint.Probe` and for `PorsExclusion16.Probe` exceeded a ten-minute command limit on the authoring machines, so those two were checked by running the same checker logic over an incremental build (b06-joint, b06-pors-exclusion16).

## 5. Checker evidence, claim by claim

"Six-kernel" below means one NDJSON export accepted by `leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche` and `con-ron`. Elaboration by Lean is weaker: it is one kernel, the one that built the proof.

### 5.1 What the trunk records

| Theorem | What it states | Export SHA-256 | Checkers accepting | Record in trunk |
|---|---|---|---|---|
| `Profiles20.result` | byte `IsLeast` 3000; byte and gas witnesses at 2^20 | `8d65a38b…c9fc8` | **6 of 6** | `FloorStudy/Profiles20/report.json` |
| `Profiles16.result` | byte `IsLeast` 2792; byte and gas witnesses at 2^16 | `832bc5bc…bb483` | **5 of 6**, `con-ron` outstanding | `FloorStudy/Profiles16/audit-summary.json` |
| `Joint.result` | all four floors, incl. both gas lower bounds | none | **0**, no export made | `floor-joint-release/manifest.json` (tuples and source hashes only) |
| `trackGas_230` | `trackGas B 230 = max(16B + 80784, 40B)` | `55811f7d…a0e63` | 6 of 6 | `floorrelease/trackGas_230.report.json` |

The last row proves a rounding identity and no floor; it shows the replay tooling works (b06-six-checker-runner). `Profiles20.result` was audited over 10,513 declarations with exactly the three allowed axioms (b06-profile-replay20). `Profiles16.result` passed the same semantic audit over 10,514 declarations (9,629 compared with the trusted baseline) and five checkers; the split-off target `finish-profile-replay16` then failed three times without a verdict from `con-ron`: one run was interrupted, one hit the ten-minute command limit with `con-ron` still checking, one machine had no Python (b06-profile-replay16 and the target board). `Joint.result` was never exported: the replay item's Lean launcher failed with "failed to locate application" before elaboration, and its `check.py` validates declarations, hashes and arithmetic in Python only (b06-joint-replay).

Read against the goal:

| Floor | 6-kernel witness | "Nothing below" |
|---|---|---|
| `N*` = 3,000 B at 2^20 | Yes | Six-kernel |
| `G*` = 147,693 at 2^20 | Yes | Lean only |
| `N*` = 2,792 B at 2^16 | **No**, five of six | Five of six |
| `G*` = 127,520 at 2^16 | **No**, five of six | Lean only |

### 5.2 What I re-ran while writing this report

I reproduced the reviewer's findings at `dea7338a` and tried to supply the missing `con-ron` pass. These runs are mine, made in the write-up step; they are not in the trunk and nobody has re-run them. Toolchain: the two archives the goal's batches fetched, from the [bundle release][bundle], whose SHA-256 I checked against the release metadata and its `fetch.json`: `lean-4.36.0-linux.tar.zst` (607,649,028 bytes, `2b7ab1ed8b92d2e6abfaf41344823b510064dbc9c0260cac73eb496ab2dea6eb`) and the packages archive (1,833,750,742 bytes, `69b68c745d0bd8dba3ab21966f8cdb14f9373bd4f1df1d17680f4b80dad98a88`). I drove the trunk's own `floorrelease/replay.py` functions stage by stage, at trust 0.

| Step | `Profiles16.result` | `Profiles20.result` |
|---|---|---|
| Fresh build and export | 54,295,761 bytes, SHA-256 `832bc5bca2484b8c2c01d1546aaf3a4328eada022f032702e04ce616d63bb483` | 54,215,757 bytes, SHA-256 `8d65a38b54cd2cc9e7c64ee0564cd0a2bb91c6fbfca2bdbc2059e166c18c9fc8` |
| Matches the trunk's record | Yes, same export hash, baseline hash, statement hash | Yes, same export hash, baseline hash, statement hash |
| Semantic audit | 10,514 declarations, 9,629 trusted compared, axioms `Classical.choice`, `Quot.sound`, `propext` | 10,513 declarations, 9,629 trusted compared, same three axioms |
| Rendered statement | 87,583 bytes, identical to the checked-in file | 87,583 bytes, identical to the checked-in file |
| `leanchecker` | exit 0 | exit 0 |
| `leanchecker-paranoid` | exit 0 | exit 0 |
| `lean4lean` | exit 0 | exit 0 |
| `nanoda_bin` | exit 0 | exit 0 |
| `con-leche` | exit 0 | exit 0 |
| `con-ron` | **no verdict**: three attempts (default, two and three workers), each ended by the ten-minute command limit | **no verdict** here: one attempt, ended by the same limit |

So the exports are deterministic and the five-checker result at 2^16 reproduces, but **the sixth acceptance at 2^16 is still absent, and I could not produce it.**

### 5.3 What is known about the `con-ron` run

No `con-ron` run on either export has rejected anything. Every run that failed to finish was cut off by a time limit (exit 124). On the 2^16 export, in verified mode, it parses and installs 10,049 declarations and reaches about 7,000 of 9,651 pending checks within half a minute. It then stops advancing on a few heavy records: in a two-worker trace the done-count stood at 7,550 for about 320 s, resumed at a record of `FloorStudy.ByteProfiles` (`signing16`), and stood again at 7,800 until the limit. With three workers it stood at 7,800 from 27 s to the limit; with the default worker count it had not reached 8,000 after 568 s. The earlier holder saw 8,000 of 9,651 at 509 s and no verdict at 560 s. The likely heavy records are the large-number count and signing proofs inherited through `Prior.lean` and the byte and gas witnesses, but I did not isolate them one by one. The one completed `con-ron` run on this closure is the 2^20 run in the trunk's `report.json`; that record does not say how long it took. Two of my four attempts shared the processor with other checker runs, so their timings are upper bounds, but the attempt that ran alone was also cut off.

The fix is a run of `python3 -B FloorStudy/Profiles16/check.py --record` on a machine that allows a single command more than about twenty minutes, followed by committing `record.json`. It is a runtime limit, not a proof defect, as far as anything observed shows. It also means the hosted 1,100 s container would be at risk for any statement with this closure.

### 5.4 Checker build identities

The trunk's `Profiles20/report.json` records, for each of the six checkers, only `exit_code = 0` and the export hash. It does not record which binary ran, and its `source-pins.json` pins 13 `.lean` files only. `floorrelease/replay.py` checks that each binary path is a file and nothing more. The reviewer's point stands for the record as committed.

What can be said: the runner resolves all six binaries from `.imd/fetch/lean/lean-4.36.0-linux/bin`, which the plane fills, read-only, from the archive pinned by SHA-256 and size above. The binaries in that archive have these SHA-256 digests, and my re-runs in §5.2 used exactly these files:

| Binary | SHA-256 |
|---|---|
| `lean` | `db7f559d05795e7af52e42bc966c90240a39dcb9712161c54c97afa546e20c00` |
| `leanexport` | `8298d4412a1f8986b5dbfd1d9925211778d8d320fc47b72040c8fdfdd5b603d5` |
| `leanchecker` | `2b2ff08805ace61c935b023f8114ac3f7f1d3bc79cb4e8c47ef7801a5af58798` |
| `leanchecker-paranoid` | `cd9a6ddb5fbf8f649c789dc905236e1ddee9fb32a323c141a4e63478f72e47b6` |
| `lean4lean` | `baaec030a70c78562ced2c75866ab0d2410e81ce680b835179ed16570ad5ef97` |
| `nanoda_bin` | `8241c5e6baa29490aa118d382f97961b208ae730fdb96545c2abed74c9ece5a8` |
| `con-leche` | `a6380d68b4fb364189821dd4692569c11536de0a1e3aaefea06028c0d67bb193` |
| `con-ron` | `4e5616d94374cae37324dad2594f6230c2bb2297240249fc78ff508f3bc5acef` |

Limits of this: for five checkers there is now a run that ties these digests to acceptance of both export hashes, but it is my run, not an independent one. For `con-ron` on the 2^20 export the only acceptance is the trunk's record, which names no binary. And I did not compare these binaries with those in the track's own verifier image, so "the track's checker builds" is not established for any of the eight. The trunk's Lean, Mathlib and protocol pins are Lean `611c117b`, Mathlib `fc4f59e5` and `MuncleUscles/pnp.fun@5c34c5d6`; the track's policy digest for signatures in today's activity feed is `735cd5c6…9e6ed6`.

## 6. Hosted statement size

The track's hosted checker renders the theorem's proposition together with every local definition it depends on, and rejects the result above 32,768 bytes; the guide asks for under 20,000.

- `FloorStudy/Profiles16/formal-statement.txt` and `FloorStudy/Profiles20/formal-statement.txt` are **87,583 bytes each**.
- In each, the first line is the proposition (1,581 bytes with its newline) and the rest is the definition closure: **86,002 bytes, SHA-256 `2e3a711064128ded796482ad0a6d52896b9dc78a3b8473a58ab5a06027b5115a`, identical in both files.** I recomputed these numbers from the trunk and from a fresh render.
- That closure is the definitions of `Feasible` and `trackGas` (the chooser, the Octopus counts, the clipped risk, the WOTS layer counts, all through `Prior.lean`). It exceeds the limit by 53,234 bytes before any proposition is added.
- `Joint.result` is stated over the same `Feasible` and `trackGas`, so its rendering is at least 86,002 bytes plus a longer proposition. It was never rendered, because it was never exported.

No statement in the trunk about a floor fits the hosted limit, and no amount of proof replay changes that: it is a property of the definitions. Only `trackGas_230` fits (5,074 bytes). A hosted submission needs either a re-statement over much smaller definitions with a proved link to `Feasible`, or the small-hosted-theorem-plus-standalone-certificate pattern of §2.2. PR 142's hosted theorem, for comparison, renders to 17,988 bytes.

## 7. Boundary to the literal study source

The goal asks for the floors "under the study's predicate and full search space". The theorems above hold in the full-word model of §3.2. Four differences from the literal source remain, and the first one changes the numbers.

**7.1 WOTS length convention.** The article uses the ceiling length; pinned `costs.sage` computes the floor of `128 / log2(w)`, which for most radices gives `w^l < 2^128`. The full-word model requires `w^l ≥ 2^128`. Two items searched the strict floor-length slice `w^l < 2^128 < w^(l+1)` with uniform words, exact integer arithmetic and the same box (b07-floor-length16, b07-floor-length20):

| `q_s` | Byte minimum and tuple | Gas minimum and tuple | Points under the full-word gas floor |
|---:|---|---|---|
| 2^16 | 2,760 B: `(2760, 431, 163980, 9675993, 65536)` | 126,893: `(3076, 214, 126893, 9766380, 65536)` | 4 PORS+FP, 0 FORS+C |
| 2^20 | 2,936 B: `(2936, 448, 170097, 9981219, 1048576)` | 146,298: `(3512, 278, 146298, 9414513, 1048576)` | 26 PORS+FP, 0 FORS+C |

The byte witnesses are `(h,d,u,k,a,w,l,S,m) = (24,2,12,9,13,24,27,466,83)` and `(24,2,12,8,16,24,27,463,95)`, both with `24^27 ≈ 2^123.8` words. These are exhaustive integer searches, not Lean theorems and not runs of Sage. They do not contradict the full-word theorems, because their words carry fewer than 128 bits and are excluded by the capacity condition; equally, the full-word theorems say nothing about them. **Which numbers are "the" floors depends on whether a WOTS word must be able to encode a 128-bit digest. If it must, the floors are 2,792 / 3,000 B and 127,520 / 147,693 gas. If the source's floor length is taken literally, the reported minima are 2,760 / 2,936 B and 126,893 / 146,298 gas, with integer-search evidence only.** A code wave to prove the floor-length gas witnesses in Lean was planned in the last episode and refused by the plane because the previous wave was still merging; it never ran.

**7.2 FORS predicate.** `costs.sage` scores plain `k`-tree FORS at `z = a`; the Lean model uses the compressed `(k − 1)`-tree predicate times `2^-z`. For `k ≥ 2` and `z = a` the plain risk is pointwise at least the compressed one, so a compressed-model rejection transfers, up to rounding (b07-security-rounding). Two separate scans of the plain predicate found no stock FORS+C geometry below either floor at either budget, under stated arithmetic hypotheses: at 2^16, 13,641 risk triples certified insecure, 80 secure, none in the rounding window; at 2^20, zero survivors, nearest relaxed bounds `B ≥ 3288` and `G ≥ 155,920` (b08-margin16, b08-margin20). The 2^16 scan did not recompute full costs for its 80 secure triples and leans on the Lean floors there.

**7.3 Floating-point evaluation.** The source evaluates security at 100-bit precision and the chooser in binary64. Under an explicit assumption about that arithmetic, source acceptance can be as loose as `(1 + 2^-47)·2^-128` (b07-security-rounding). The exact rational Octopus tree and the Lean subset-count tree agree for all positive `k, a`, which settles an earlier disagreement between items; but the floating work ceiling can differ from the exact one, for example 91,558,875,136 against 91,558,875,135 at `(k,a,m) = (4,11,11)` (b07-tree-cdf). A directed-rounding check of 200 retained cells found the four floors stable (b07-chooser-rounding), and an independent conditional argument found zero strict-gas survivors, with the nearest miss at 2^20 being `(3672, 270, 147305, 9008599, 1048576)`, which the chooser rejects in favour of `(3688, 271, 147755, 8672235, 1048576)` (b04-global-transfer). None of these items executed Sage. **No unconditional transfer from the Lean floors to every literal source call is established.**

**7.4 Source-calibrated gas.** The headline formula prices raw `H`. The source's own estimator uses longer coefficients and `H + 1` operations for FORS+C or `H + m + 5·⌈log2(k·2^a)⌉ + 26` for PORS+FP, and under it FORS+C wins (PR 142). This goal proved floors for the headline formula only.

## 8. Wave 3 context and choice of track

The four feeds named in the goal were read at the start of every episode and again today. Today: the [activity feed][activity] (checked 2026-12-06T13:02:03Z) lists the four tracks `post-quantum-signatures`, `keccak-proving`, `verified-ethereum` and `pq-evm-blueprints` with 114, 93, 102 and 102 rows; the [progress feed][progress] (13:00:42Z) reports `complete: true` and 6 pending, the pending signatures entry being pr-213 on committee Merkle-forest deduplication, unrelated to these floors. The [changelog][changelog]'s entries for 2026-12-06 concern the Policy v7 image for blueprints, rejection of draft PRs before preflight, and stale-claim notices. The [bounty feed][bounties] carries Challenge III with the 5-tuple fields and the headline gas formula used here.

All four tracks' briefs and open PR lists were inspected in each planning episode (signatures 39 open on the first day, 65 today; Keccak, verified Ethereum and blueprints each between 14 and 33 during the goal). The flagship was kept because its remaining gap, a kernel-checked universal gas exclusion alongside the byte floor, was specific and unclaimed when the goal began on 2026-12-05. It has since become crowded (§2.3).

**Credit.** The byte minima, the `Prior.lean` proof and the four candidate tuples are Hrishikesh Huilgolkar's (PR 137, PR 142 and his fork). PR 132 is the track owner's FORS+C benchmark and PR 134 Huilgolkar's PORS+FP benchmark.

## 9. How the goal ran

Five planning episodes, 46 of 50 items used, eight batches.

| Batch | Kind | Outcome |
|---|---|---|
| `floor-certificates` | code wave | Merged at `4cf233c8`: model, gas arithmetic, first certificates. Its PORS exclusion item delivered nothing. |
| `predicate-audit` | research | Domain and chooser audit; found the floor-length disagreement. |
| `floor-repair-proof` | code targets | Cancelled: 3 landed, 7 stopped, because independent checks had no Lean toolchain. |
| `chooser-bridge-audit` | research | Conditional transfer argument (b04-global-transfer). |
| `floor-release-audit` | research | Export route; one item flagged by the plane's source check and not relied on. |
| `full-word-kernel` | code targets | 22 landed, 22 independent checks accepted. `profile-replay16` split; its piece `finish-profile-replay16` stuck after 3 runs. Trunk reached `dea7338a`. |
| `source-boundary-certificates` | research | Five boundary items (§7). |
| `stock-fors-margin` | research | Two plain-FORS scans (§7.2). |

A ninth batch, `floor-witness-replays`, was refused and never ran. Trunk commits by wave: `4cf233c8`, `c36f69e3`, `d22cb46f`, `dea7338a`.

Two statements in the merged summaries I was handed are wrong and are not repeated here: root-1-01 says no joint theorem exists (it predates `Joint.result`), and root-1-02 says the gas witnesses have six-kernel evidence "in the individual attainment checks" (those checks are typed Lean probes; the six-kernel evidence is `Profiles20.result` only).

## 10. What is missing, in order

1. **A submission.** Needs a contributor with an eligible GitHub account and a funded Studionet wallet, and a bundle that passes preflight. Neither exists.
2. **`con-ron` on `Profiles16.result`.** One uninterrupted run of the trunk's `check.py --record`, then commit `record.json` and retire `audit-summary.json`.
3. **Six-checker replay of `Joint.result`** (or of the two `gas_minima` theorems). This is the only way the universal gas claim becomes more than Lean-elaborated. Expect an export well above the 54 MB of the profile theorems and checker times above the profile runs.
4. **A hosted-size statement.** Either re-state the floors over definitions that render under 32,768 bytes with a proved bridge to `Feasible`, or host a small theorem and attach the joint proof as a standalone certificate with receipts, as PR 137 and PR 142 did.
5. **Checker identities in the committed records.** Have `replay.py` write each binary's SHA-256 into `report.json`, and compare the bundle's binaries with the track's verifier image.
6. **A decision on the length convention** (§7.1), and Lean proofs for whichever floor-length minima are claimed.
7. **An overlap check** against PR 142 and the open PRs in §2.3 before anything is opened, as one PR.

What can be relied on today: the four 5-tuples and their arithmetic; the full-word byte floor at 2^20 with a complete six-checker record; the full-word byte floor at 2^16 with five checkers; the two gas floors as Lean theorems with independently accepted checks but no six-checker replay; and exact integer evidence that the floor-length convention gives lower numbers.

## 11. Sources

Results handed to this write-up (worker results, read as evidence): root-1-01, root-1-02, b06-gas-witness16, b06-gas-witness20, b06-fors-exclusion16, b06-fors-exclusion20, b06-pors-exclusion16, b06-pors-exclusion20, b06-profile-replay16, b06-profile-replay20, b06-joint, b06-joint-replay, b06-byte-profiles, b06-six-checker-runner, b07-floor-length16, b07-floor-length20, b07-tree-cdf, b07-chooser-rounding, b07-security-rounding, b08-margin16, b08-margin20, b03-attainment-data, b04-global-transfer; the goal's notes and target boards.

- Goal trunk: [tree at dea7338a][trunk] · [Joint/Main.lean][joint] · [Model.lean][model] · [Gas.lean][gas] · [Profiles20/report.json][rep20] · [Profiles16/audit-summary.json][aud16] · [floor-joint-release/manifest.json][manifest] · [floorrelease/replay.py][replay]
- Toolchain bundle: [release pequalnp-e125f04d0dc6][bundle]
- Track: [guide (AGENTS.md)][agents] · [brief (README.md)][readme] · [open PRs][prs] · [PR 132][pr132] · [PR 134][pr134] · [PR 137][pr137] · [PR 142][pr142]
- Program feeds: [changelog][changelog] · [bounties][bounties] · [activity][activity] · [progress][progress] · https://ethpq.org
- Study: [EVM-SPHINCs-Parameters@00d42449][study] · [ethresear.ch/t/25165][article] · [prior Lean proof][prior]

[trunk]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/tree/dea7338a90c43c9246f82b537729b3c03040f02c
[joint]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/FloorStudy/Joint/Main.lean
[model]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/FloorStudy/Model.lean
[gas]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/FloorStudy/Gas.lean
[rep20]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/FloorStudy/Profiles20/report.json
[aud16]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/FloorStudy/Profiles16/audit-summary.json
[manifest]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/floor-joint-release/manifest.json
[replay]: https://github.com/identity-md-launches/goal-3648-read-research-changelog-wave/blob/dea7338a90c43c9246f82b537729b3c03040f02c/floorrelease/replay.py
[bundle]: https://github.com/Identity-md/lean-bundles/releases/tag/pequalnp-e125f04d0dc6
[agents]: https://raw.githubusercontent.com/MuncleUscles/post-quantum-signatures/main/AGENTS.md
[readme]: https://raw.githubusercontent.com/MuncleUscles/post-quantum-signatures/main/README.md
[prs]: https://github.com/MuncleUscles/post-quantum-signatures/pulls
[pr132]: https://github.com/MuncleUscles/post-quantum-signatures/pull/132
[pr134]: https://github.com/MuncleUscles/post-quantum-signatures/pull/134
[pr137]: https://github.com/MuncleUscles/post-quantum-signatures/pull/137
[pr142]: https://github.com/MuncleUscles/post-quantum-signatures/pull/142
[changelog]: https://pnp.fun/changelog.json
[bounties]: https://pnp.fun/ethereum-pq/bounties.json
[activity]: https://pnp.fun/ethereum-pq/activity.json
[progress]: https://pnp.fun/ethereum-pq/progress.json
[study]: https://github.com/nconsigny/EVM-SPHINCs-Parameters/tree/00d4244949b27dd5e419d988037f55918b8aa7a6
[article]: https://ethresear.ch/t/25165
[prior]: https://github.com/hrishikeshio/post-quantum-signatures/blob/e82a5546f5642c3bc4c13f1f6fbf7de74be4140b/certificates/all-radix-floor/global/Global.lean
