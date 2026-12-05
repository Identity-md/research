# SPHINCS- parameter search for ethpq.org Track 1 (Challenge III-C)

Report only. Nothing was submitted, no pull request was opened and no wallet was created.

## 1. Verdict

**NEW RECORD at q_s = 2^16** against the requester's ledger, by gas, with a power-of-two radix, where the pinned model's chain count applies as written. **At q_s = 2^20 the answer depends on the radix**: NO IMPROVEMENT with the radices the pinned model handles as written (4 and 16), NEW RECORD in bytes and in gas once the other listed radices are admitted under the track README's chain-count rule (section 7.1 explains the difference).

Tuples are (sig_bytes, verifier_hashes, gas, signing_hashes, q_s). Parameters are (h, d, k, a, w, l, S, m) with n = 16: S is the WOTS+C target sum and m the PORS+FP Octopus cap, which the script derives itself. Every record row is WOTS+C with PORS+FP. "Record" means strictly fewer bytes or strictly less gas than the requester's fixed ledger (2,920 B or 148,750 gas at 2^16; 3,096 B or 160,228 gas at 2^20). It is not a claim of public novelty (section 8) or of a global optimum (section 4).

| Tier | q_s | Verdict | Objective | Parameters | 5-tuple | Against the ledger |
|---|---|---|---|---|---|---|
| Exact radices (w = 4, 16) | 2^16 | **NEW RECORD** | gas | (15, 1, 10, 15, 4, 64, 129, 114) | (3284, 205, 131360, 9992863, 65536) | gas 17,390 lower; bytes 364 higher |
| Exact radices | 2^16 | (bytes: no improvement) | bytes | (24, 2, 9, 13, 16, 32, 356, 83) | (2920, 369, 154499, 9352009, 65536) | the ledger's own row |
| Exact radices | 2^20 | **NO IMPROVEMENT** | closest set | (24, 2, 8, 16, 16, 32, 354, 95) | (3096, 384, 160228, 9470293, 1048576) | the ledger's own row, gap 0 in both |
| Listed radices | 2^16 | **NEW RECORD** | bytes | (24, 2, 9, 13, 24, 28, 480, 83) | (2792, 449, 167987, 9698479, 65536) | bytes 128 lower; gas 19,237 higher |
| Listed radices | 2^16 | **NEW RECORD** | gas | (14, 1, 9, 17, 5, 56, 160, 118) | (3188, 208, 127520, 9980271, 65536) | gas 21,230 lower; bytes 268 higher |
| Listed radices | 2^20 | **NEW RECORD** | bytes | (24, 2, 8, 16, 22, 29, 450, 95) | (3000, 450, 171509, 9903881, 1048576) | bytes 96 lower; gas 11,281 higher |
| Listed radices | 2^20 | **NEW RECORD** | gas | (26, 2, 9, 14, 6, 50, 180, 92) | (3672, 272, 147693, 8717353, 1048576) | gas 12,535 lower; bytes 576 higher |

- No single set beats the ledger in both bytes and gas: each byte winner costs more gas than the ledger, each gas winner more bytes. The goal asks for either.
- At 2^20 in the exact tier the closest admitted set is the ledger row itself; the nearest row of the other family is the FORS+C minimum in section 5.3.
- The 2^20 byte row sits exactly on the verifier cap (450, inclusive). The two 2^16 gas rows are within 7,137 and 19,729 signing hashes of the 10,000,000 cap.
- The two listed-radix byte rows are the same parameter sets public PR #137 already reports (section 8).

All five goal parts are delivered: the calibrated script (sections 2, 3), the bounded search (section 4), the verdicts (sections 1, 5), the script source (appendix B) and a Lean 4 draft for every record row (appendix A).

## 2. The script, and how to replay it

The goal's code is in its own repository (the trunk): https://github.com/identity-md-launches/goal-3649-goal-produce-verified-reproducible at commit `dac02639c1b3aabbda7a549db6f0eeb9db76bd6d`, folder `sphincs_search/`. It needs Python 3 and its standard library only: no network, Sage or packages.

| File | Role |
|---|---|
| `search.py`, `model.py` | the script: calibration gate, evaluator and search; cost model, PORS chooser, risk enclosure (appendix B) |
| `baselines.json` | the three ledger fixtures |
| `canonical.json`, `wide/<shard>.json` | the search manifests (1 + 18 files) |
| `wide/<shard>.result.json` | each shard's saved output of `search.py search` |
| `wide_summary.py`, `wide_summary.json` | the gated reduction of the 18 shards and its output: tiers, rows, counts, coverage |
| `WideWitness.lean` | Lean 4 draft for the five record rows (appendix A) |
| `tests.py`, `README.md`, `CanonicalWitness.lean` | unit tests, usage, Lean draft for the first grid's FORS+C row |

Browse them at https://github.com/identity-md-launches/goal-3649-goal-produce-verified-reproducible/tree/dac02639c1b3aabbda7a549db6f0eeb9db76bd6d/sphincs_search . sha256: `search.py` `e6489e9b69f2f215b8a6490bbb8fba53db8e24d82f37c09d65dd71f68fa1b4ec`, `model.py` `ce7ae998749300b0a4d6ad1011011b5944d360ee183dc844a9e89ae7e8a6998a`, `wide_summary.json` `f6d0a4c8ae3bf92d86ca9b3e4ecc644144db8a6972c26755ded3eadd563e51f9`, `WideWitness.lean` `fe2edcd3026e37690a79efcfabfa6f2bc26047330944629934353f6101cc2510`.

`search.py` and `model.py` are byte-identical at `4a2c0aa27222e012dbcee050ba60193f80412877`, the commit the 18 shards ran at; the later commit added only the reduction, the Lean draft and README text.

```
git clone https://github.com/identity-md-launches/goal-3649-goal-produce-verified-reproducible && cd goal-3649-goal-produce-verified-reproducible && git checkout dac02639c1b3aabbda7a549db6f0eeb9db76bd6d
python3 -B sphincs_search/search.py selftest   # part 1: exits 0 only if the ledger fixtures reproduce
python3 -B sphincs_search/tests.py   # 10 unit tests
python3 -B sphincs_search/wide_summary.py --check   # replays selftest, tests, the first grid and shard pors-g1,
    # regenerates wide_summary.json and WideWitness.lean, compares bytes
python3 -B sphincs_search/search.py search --input sphincs_search/wide/<shard>.json   # one shard of the search
python3 -B sphincs_search/search.py evaluate --input <file with one parameter object>   # one set, e.g. example.json
```

`selftest` takes about a second; `--check` and each shard take minutes on one core. An `evaluate` input for the exact-tier record is `{"scheme":"W+C_P+FP","n":16,"h":15,"d":1,"k":10,"a":15,"w":4,"l":64,"S_wn":129,"q_s":65536}`; m is derived, and a supplied `mmax` that differs from the derived one is refused.

## 3. Part 1: the ledger records, reproduced exactly

`search.py selftest` evaluates the fixtures in `baselines.json` and compares the tuple, every cost component, the WOTS word count, the Octopus counts and the derived m. Output of the run made for this write-up (gates `baselines: pass`, `model: pass`, no failures, exit 0):

| Ledger record | Parameters | Tuple from the script | Admitted by the script |
|---|---|---|---|
| 2,920 B, PORS+FP, 2^16 (PR #134) | (24, 2, 9, 13, 16, 32, 356, 83) | (2920, 369, 154499, 9352009, 65536) | yes |
| 3,204 B, FORS+C, 2^16 (PR #132) | (h, d, k, a, w, l, S, z) = (13, 1, 10, 16, 16, 32, 335, z=16) | (3204, 316, 148750, 6170357, 65536) | cost yes, predicate see below |
| 3,096 B, PORS+FP, 2^20 (PR #134), control | (24, 2, 8, 16, 16, 32, 354, 95) | (3096, 384, 160228, 9470293, 1048576) | yes |

Both records the goal names reproduce exactly, and so do the two gas thresholds: 148,750 is the script's gas for the 3,204 B row and 160,228 its gas for the 3,096 B row.

One thing the requester should know about the 3,204 B row. Its costs reproduce, but the script reports `within_box: false` for it, and the selftest expects exactly that. The row passes the track's FORS+C predicate (k−1 trees and a 2^−a factor for the forced-zero tree: risk upper bound 1.81902E-39) and fails the pinned `security.sage` path, which treats FORS+C as plain FORS over all k trees (risk upper bound 2.70208E-38, above 2^−128 ≈ 2.93874E-39). The script admits a new FORS+C row only when both forms pass, so no FORS+C row reported here depends on the more lenient reading. Its verifier count is the ledger's 316, which is the study's 315 plus one; PORS+FP rows use the study's count unchanged.

## 4. Part 2: the search space

The search is bounded, not exhaustive over all SPHINCS- sets. It ran `search.py search` over 18 manifests whose union is exactly this grid:

- n = 16; q_s ∈ {2^16, 2^20}; h = 10..30; d every divisor of h with d ≤ 6 (d = 1 included).
- WOTS+C with radix w ∈ {3, …, 24, 27, 31, 35, 41}; l the least integer with w^l ≥ 2^128; S every integer from ⌈0.62·l·(w−1)⌉ to ⌊0.86·l·(w−1)⌋ (table below; w^l = 2^128 exactly only for w = 4 and 16).
- FORS+C: k = 6..15, a = 11..20, z = a.
- PORS+FP: k = 6..16, a = 8..18, m not an axis: derived for each row by the pinned gas-weighted chooser (first of 20 cutoffs whose weighted cost is under 1.11 times the FORS+C equivalent).

| w | l | S range | | w | l | S range |
|---|---|---|---|---|---|---|
| 3 | 81 | 101–139 | | 16 | 32 | 298–412 |
| 4 | 64 | 120–165 | | 17 | 32 | 318–440 |
| 5 | 56 | 139–192 | | 18 | 31 | 327–453 |
| 6 | 50 | 155–215 | | 19 | 31 | 346–479 |
| 7 | 46 | 172–237 | | 20 | 30 | 354–490 |
| 8 | 43 | 187–258 | | 21 | 30 | 372–516 |
| 9 | 41 | 204–282 | | 22 | 29 | 378–523 |
| 10 | 39 | 218–301 | | 23 | 29 | 396–548 |
| 11 | 38 | 236–326 | | 24 | 28 | 400–553 |
| 12 | 36 | 246–340 | | 27 | 27 | 436–603 |
| 13 | 35 | 261–361 | | 31 | 26 | 484–670 |
| 14 | 34 | 275–380 | | 35 | 25 | 527–731 |
| 15 | 33 | 287–397 | | 41 | 24 | 596–825 |

That is 70,957,354 parameter sets in 11,466 complete, pairwise disjoint (family, h, a, w) slices; the reduction checks that their union equals an independently generated expected set. Every set is accounted for:

| Shard | Family | Radices | Enumerated | Pruned | Evaluated | Admitted |
|---|---|---|---|---|---|---|
| fc-exact | FORS+C | 4, 16 | 1,706,600 | 561,200 | 1,145,400 | 34,211 |
| fc-g1 | FORS+C | 3, 5, 6, 7 | 2,332,000 | 730,400 | 1,601,600 | 100,862 |
| fc-g2 | FORS+C | 8–11 | 3,455,600 | 1,173,600 | 2,282,000 | 77,506 |
| fc-g3 | FORS+C | 12–14 | 3,201,200 | 1,087,200 | 2,114,000 | 36,954 |
| fc-g4 | FORS+C | 15, 17, 18 | 3,826,600 | 1,299,600 | 2,527,000 | 19,889 |
| fc-g5 | FORS+C | 19–21 | 4,409,600 | 1,555,600 | 2,854,000 | 12,393 |
| fc-g6 | FORS+C | 22–24 | 4,801,800 | 1,812,000 | 2,989,800 | 11,313 |
| fc-g7 | FORS+C | 27, 31 | 3,763,000 | 1,420,000 | 2,343,000 | 4,865 |
| fc-g8 | FORS+C | 35, 41 | 4,611,000 | 1,740,000 | 2,871,000 | 1,428 |
| pors-exact | PORS+FP | 4, 16 | 2,064,986 | 679,052 | 1,385,934 | 50,521 |
| pors-g1 | PORS+FP | 3, 5, 6, 7 | 2,821,720 | 883,784 | 1,937,936 | 143,107 |
| pors-g2 | PORS+FP | 8–11 | 4,181,276 | 1,420,056 | 2,761,220 | 115,683 |
| pors-g3 | PORS+FP | 12–14 | 3,873,452 | 1,315,512 | 2,557,940 | 61,872 |
| pors-g4 | PORS+FP | 15, 17, 18 | 4,630,186 | 1,572,516 | 3,057,670 | 34,458 |
| pors-g5 | PORS+FP | 19–21 | 5,335,616 | 1,882,276 | 3,453,340 | 18,525 |
| pors-g6 | PORS+FP | 22–24 | 5,810,178 | 2,192,520 | 3,617,658 | 15,879 |
| pors-g7 | PORS+FP | 27, 31 | 4,553,230 | 1,718,200 | 2,835,030 | 8,124 |
| pors-g8 | PORS+FP | 35, 41 | 5,579,310 | 2,105,400 | 3,473,910 | 3,266 |
| **all 18** | | | **70,957,354** | **25,148,916** | **45,808,438** | **750,856** |

- "Pruned" rows were skipped without evaluation because d·(2^(h/d)·(l·w+2) − 1) alone exceeds 10,000,000: that is the hypertree's fixed signing cost, and every other signing term is non-negative, so no pruned row can be inside the box.
- Evaluated rows that were not admitted (45,057,582 in all) fail a cap or the predicate. Errors, invalid rows and rows whose risk enclosure straddles 2^−128: 0 in every shard.
- Exact tier = shards `fc-exact` and `pors-exact` (w = 4 and 16), a subset of the above: 3,771,586 enumerated, 1,240,252 pruned, 2,531,334 evaluated, 2,446,602 rejected, 84,732 admitted.
- A first, small grid (`canonical.json`: shapes near the ledger rows, radices 4 and 16, FORS+C, plain FORS and PORS+FP) has 18,480 enumerated, 2,640 pruned, 15,840 evaluated, 14,991 rejected, 849 admitted. It overlaps the wide grid: the counts must not be added.

Outside the search, so nothing is claimed about it: n ≠ 16, h > 30 or h < 10, d > 6, radices above 24 other than 27, 31, 35 and 41, S outside the stated band, k and a outside the stated ranges, FORS+C with z ≠ a, PORS+FP with an m other than the chooser's, and plain FORS in the wide grid (it is in the first grid only, where FORS+C beat it).

## 5. Part 3: results in detail

### 5.1 Ledger and record rows

Rows as numbered in `wide_summary.json`. All are WOTS+C with PORS+FP, n = 16, inside the box, predicate passed.

| Row | Role | bytes = randomness + PORS + hypertree | hashes = message + PORS + hypertree | signing = hypertree fixed + WOTS+C grinding + PORS | gas: execution / 40·B floor | cap slack: signing / verifier | m: first tried → chosen | risk upper bound |
|---|---|---|---|---|---|---|---|---|
| row-1 | ledger 2^16 (PR #134) | 32 + 1,472 + 1,416 | 1 + 92 + 276 | 4,210,686 + 4,273,534 + 867,789 | 154,499 / 116,800 | 647,991 / 81 | 82 → 83 | 2.37261E-39 |
| row-2 | exact tier, 2^16, gas | 32 + 1,984 + 1,268 | 1 + 124 + 80 | 8,454,143 + 22,373 + 1,516,347 | 128,473 / 131,360 | 7,137 / 245 | 113 → 114 | 1.63176E-39 |
| row-3 | ledger 2^20 (PR #134) | 32 + 1,648 + 1,416 | 1 + 103 + 280 | 4,210,686 + 2,919,048 + 2,340,559 | 160,228 / 123,840 | 529,707 / 66 | 90 → 95 | 4.14397E-40 |
| row-4 | listed radices, 2^16, bytes | 32 + 1,472 + 1,288 | 1 + 92 + 356 | 5,521,406 + 3,309,284 + 867,789 | 167,987 / 111,680 | 301,521 / 1 | 82 → 83 | 2.37261E-39 |
| row-5 | listed radices, 2^16, gas | 32 + 2,032 + 1,124 | 1 + 127 + 80 | 4,620,287 + 1,070,847 + 4,289,137 | 127,520 / 127,520 | 19,729 / 242 | 114 → 118 | 1.72771E-39 |
| row-6 | listed radices, 2^20, bytes | 32 + 1,648 + 1,320 | 1 + 103 + 346 | 5,242,878 + 2,320,444 + 2,340,559 | 171,509 / 120,000 | 96,119 / 0 | 90 → 95 | 4.14397E-40 |
| row-7 | listed radices, 2^20, gas | 32 + 1,616 + 2,024 | 1 + 101 + 170 | 4,947,966 + 2,771,356 + 998,031 | 147,693 / 146,880 | 1,282,647 / 178 | 90 → 92 | 9.94375E-41 |

Gas is the larger of the two gas columns. The 40·B calldata floor binds on row-2, the two branches tie on row-5, and execution binds on the rest. Risk upper bounds are truncated, from the script's 100-digit directed enclosure, and are all below 2^−128 ≈ 2.93874E-39. Rows 4 and 6 keep the ledger rows' (h, d, k, a, m) and change only the WOTS+C radix (16 → 24 and 16 → 22) with its l and S, which is why their PORS parts equal those of rows 1 and 3.

### 5.2 Minimum of every shard

(sig_bytes, verifier_hashes, gas) of the admitted row with the fewest bytes and with the least gas, per shard, from the saved shard outputs. These are the closest sets found in each radix group.

| Shard | 2^16 fewest bytes | 2^16 least gas | 2^20 fewest bytes | 2^20 least gas |
|---|---|---|---|---|
| fc-exact | (3240, 397, 165057) | (3588, 217, 143520) | (3352, 398, 167043) | (3352, 398, 167043) |
| fc-g1 | (3300, 240, 135527) | (3364, 233, 135191) | (3800, 300, 155179) | (3800, 300, 155179) |
| fc-g2 | (3188, 267, 138978) | (3252, 248, 136312) | (3544, 354, 161570) | (3704, 312, 155973) |
| fc-g3 | (3252, 299, 146217) | (3284, 280, 143039) | (3416, 382, 164960) | (3480, 360, 161711) |
| fc-g4 | (3208, 421, 169205) | (3364, 301, 148397) | (3320, 424, 171580) | (3384, 392, 166390) |
| fc-g5 | (3176, 443, 172966) | (3332, 328, 153128) | (3288, 446, 175341) | (3320, 442, 175076) |
| fc-g6 | (3192, 450, 174581) | (3300, 341, 155141) | (4500, 421, 189877) | (4516, 412, 188386) |
| fc-g7 | (3268, 376, 161426) | (3380, 356, 159334) | (4484, 437, 192729) | (4484, 437, 192729) |
| fc-g8 | (3332, 414, 169830) | (3348, 389, 165231) | none admitted | none admitted |
| pors-exact | (2920, 369, 154499) | (3284, 205, 131360) | (3096, 384, 160228) | (3096, 384, 160228) |
| pors-g1 | (3028, 225, 128261) | (3188, 208, 127520) | (3544, 284, 147976) | (3672, 272, 147693) |
| pors-g2 | (2980, 239, 130212) | (2980, 239, 130212) | (3272, 357, 157800) | (3448, 298, 149158) |
| pors-g3 | (2980, 267, 135650) | (2980, 267, 135650) | (3160, 366, 157756) | (3224, 342, 154119) |
| pors-g4 | (2888, 393, 158648) | (3012, 285, 139658) | (3064, 408, 164377) | (3128, 376, 159186) |
| pors-g5 | (2856, 415, 162408) | (3092, 305, 144822) | (3032, 430, 168137) | (3064, 426, 167872) |
| pors-g6 | (2792, 449, 167987) | (3076, 314, 146314) | (3000, 450, 171509) | (3032, 444, 170856) |
| pors-g7 | (3028, 352, 152925) | (3044, 334, 149686) | (4132, 443, 188262) | (4148, 415, 183080) |
| pors-g8 | (2996, 393, 160376) | (3012, 368, 155777) | none admitted | none admitted |

### 5.3 Best FORS+C sets

No FORS+C row beats the PORS+FP rows above, but several beat the ledger's gas. Parameters are (h, d, k, a, w, l, S, z):

| q_s | Objective | Parameters | 5-tuple | Shard |
|---|---|---|---|---|
| 2^20 | bytes | (24, 2, 8, 16, 20, 30, 422, z=16) | (3288, 446, 175341, 9532368, 1048576) | fc-g5 |
| 2^20 | gas | (24, 2, 8, 16, 7, 46, 201, z=16) | (3800, 300, 155179, 9202786, 1048576) | fc-g1 |
| 2^16 | bytes | (22, 2, 7, 18, 20, 30, 420, z=18) | (3176, 443, 172966, 9983115, 65536) | fc-g5 |
| 2^16 | gas | (14, 1, 9, 17, 6, 50, 180, z=17) | (3364, 233, 135191, 9741510, 65536) | fc-g1 |

In the exact tier, FORS+C reaches gas 143,520 at 2^16 (shard `fc-exact` above; the first grid's row (14, 1, 9, 17, 4, 64, 136, z=17) gives (3588, 219, 143520, 8282621, 65536), the same bytes and gas at another S) and 3,352 B / 167,043 gas at 2^20, which is the nearest non-ledger family at 2^20 and does not beat the ledger.

## 6. What was checked, and by whom

At write-up, on a fresh clone of the trunk commit (Python 3.12.3, Lean 4.36.0 from the official release archive):

- `search.py selftest`: exit 0, both gates pass (section 3). `tests.py`: 10 tests OK.
- `wide_summary.py --check`: exit 0, `check: true`, gates `baselines`, `canonical`, `coverage`, `model`, `replay` all pass. This re-ran the first grid and shard `pors-g1` in full with `search.py`, matched every saved field, and regenerated `wide_summary.json` and `WideWitness.lean` byte for byte.
- `model.evaluate` on the seven rows of section 5.1 without an m hint, and on the FORS+C rows quoted: the tuples, derived m and admission flags above. This report's tables were generated from `wide_summary.json`, the saved shard outputs and those evaluations, with assertions that they agree and that the 18 shards' counts sum to the totals.
- `lean sphincs_search/WideWitness.lean` and `lean sphincs_search/CanonicalWitness.lean`: exit 0. A copy of the first with gas 131361 in place of 131360 is rejected by `decide`.

By the goal's workers (44 items in 11 batches, all accepted):

- **Full replay of the search.** The five `e04-grid-replay` items re-ran all 18 manifests with the frozen `search.py` at `4a2c0aa27222e012dbcee050ba60193f80412877` and compared counts, minima and verdicts with the saved outputs: no mismatch in any shard. Together with the shard runs themselves (`e03-wide-search`), every one of the 18 shards has been run in full at least twice, in separate items. `wide_summary.py --replay all` was never completed as a single run.
- **Independent arithmetic for the record rows.** The four `e04-finalist-audit` items and `e03-blind-audit/q16-pors-w4` each recomputed one record row with code of their own from the parameters alone (WOTS word count, Octopus subset counts, the chooser's m, grinding, risk enclosure). All five tuples equal the script's; the derived m agree (83, 118, 95, 92 and 114); in the four finalist audits the exact Octopus ceilings equal the pinned floating-point `octopus_pmf.py` ceilings at every step visited.
- **Independent shards of the first grid.** Four `e02-independent-shards` items, with their own code, admitted 849 rows in total, the script's count, with the same minima.
- **Model and ledger audits.** `e01-model-audit/spec` and two `e01-baseline-audit` items derived the conventions of section 7 from the pinned sources and reproduced the fixtures; `e01-ledger-audit/provenance` traced the ledger rows and the newer public claims.

## 7. Conventions, limits and what is missing

1. **Two tiers of radix.** For w other than 4 and 16, the pinned `costs.sage` chain-count helper takes a floor, giving 27 chains at w = 24, 28 at w = 22, 55 at w = 5 and 49 at w = 6: fewer than 2^128 code words. The script refuses that (`evaluate` requires w^l ≥ 2^128) and uses the track README's least l (28, 29, 56, 50), with the study's uniform base-w digit model for the grinding cost. The listed-radix tier rests on this extension of the pinned model; the exact tier does not. Whether the requester's "study's 128-bit predicate" admits these radices is the one open question that decides between the two readings of the verdict; the track's own ledger work (PR #135, PR #137) admits them.
2. **verifier_hashes is the ledger's count**: the study's hash count for PORS+FP, and that count plus one for FORS+C. The finalist audits note that the study's separate calibrated-operations proxy is larger (643 for row-4, 666 for row-6, 480 for row-7) and would exceed 450 if it were the capped quantity. The ledger's own rows (369, 384) are hash counts, so the script caps and prices the hash count.
3. **Gas is the requester's formula**, max(16·B + round(36117.58 + 194.204·H), 40·B), evaluated in integers with ties to even. It is a model figure, not a measured cost.
4. **signing_hashes is an expected count**: fixed tree hashes plus the expected WOTS+C and PORS+FP grinding attempts, each rounded up (exact integer ceilings, no floating point).
5. **The 128-bit predicate is the study's conditional occupancy bound** (clipped hypergeometric for PORS+FP; both forms of section 3 for FORS+C), evaluated with directed 100-digit bounds and a certified tail. It is not a proof of the scheme's security, and nothing here adds one.
6. **Not a floor.** The verdicts hold inside the grid of section 4. A NO IMPROVEMENT there is not a proof that no better set exists; a NEW RECORD is a witness and holds regardless.
7. **FORS+C is scored conservatively** (section 3). Under the track's forced-zero predicate alone more FORS+C rows would count; for instance the repository's `example.json` (13, 1, 10, 16, 16, 32, 359, z=16) evaluates to (3204, 292, 144089, 9959808, 65536) with `within_box` false (literal fail, forced-zero pass). Such rows are not reported as records.
8. **The Lean file is an arithmetic draft** (appendix A), not a certified proof of the claim, and no six-kernel certification was run.
9. Nothing was submitted to the track, as instructed.

## 8. Public work, for attribution

The ledger the goal fixes is PR #132 (3,204 B FORS+C) and PR #134 (2,920 B and 3,096 B PORS+FP) of `MuncleUscles/post-quantum-signatures`. `e01-ledger-audit/provenance` found two later public claims there, read as attributed and not replayed by that audit:

- **PR #137** claims byte floors of 2,792 B (2^16) and 3,000 B (2^20) with the parameter sets of row-4 and row-6. The script reproduces those two sets' bytes, verifier hashes and signing hashes exactly, so the listed-radix byte records here are **not new to the public**; they confirm PR #137's witnesses under this script's conventions. PR #137's floor theorem is outside this report.
- **PR #135** claims gas 136,356 at 2^16 with FORS+C (h, d, k, a, w, l, S) = (14, 1, 9, 17, 6, 50, 174) and 155,364 at 2^20 with (24, 2, 7, 18, 6, 50, 174). For the first, the script evaluates it to (3364, 239, 136356, 8494809, 65536), equal to the attributed figures, and admits it (both FORS+C predicate forms pass). For the second, the script evaluates it to (3848, 297, 155364, 7994811, 1048576), equal to the attributed figures, and does not admit it: the caps hold and the forced-zero form passes, but the full-k form fails (section 3), so by this report's rule it is not a record. The gas rows of section 1 (131,360 and 127,520 at 2^16; 147,693 at 2^20) are below PR #135's figures, but the public record was not searched after that audit, so no novelty is claimed for them either.

## 9. Results this report rests on

`e04-wide-integrate/summary` (the reduction, equal to the committed `wide_summary.json`); `e04-grid-replay/exact`, `g1-g2`, `g3-g4`, `g5-g6`, `g7-g8`; `e04-finalist-audit/q16-bytes`, `q16-gas`, `q20-bytes`, `q20-gas`; `e03-blind-audit/q16-pors-w4`; `e03-wide-search/pors-exact`, `pors-g1`, `pors-g6`; `e02-canonical-search/engine`; `e01-model-audit/spec`; `e01-ledger-audit/provenance`; root merges 1-01 and 1-02. The root merges predate the reduction; where they list a partial minimum (for example 2,888 B), `wide_summary.json` over all 18 shards supersedes it.

## Appendix A. Lean 4 draft of the arithmetic witnesses

`sphincs_search/WideWitness.lean`, verbatim, generated by `wide_summary.py` from the script's values. One namespace per record row (`row_2`, `row_4`, `row_5`, `row_6`, `row_7`), each with `parameterDomain` (the set lies in the grid of section 4, d divides h, l is least) and `arithmeticWitness`: the grinding ceilings, the byte, hash and signing sums, both gas branches with the rounding, the 5-tuple, both caps, the strict comparison with the ledger, and risk upper bound ≤ 2^−128.

Status: a draft that compiles. It needs only Lean's core (`import Init`) and every theorem closes by `decide`; Lean 4.36.0 accepts it (checked at write-up and by the integrator, who also reports that the arithmetic theorems use no axioms). It proves the arithmetic from the stated constants. It does **not** prove that `nu`, `favorable` and `total` are the WOTS and Octopus counts, that m is the chooser's output, that the risk bound is valid, or that the search is complete: those are the Python script's results, taken as given.

````lean
/- Generated by wide_summary.py. Self-contained Lean 4 arithmetic DRAFT.
   All distinct record rows from both tiers, compared only with the fixed ledger.
   Python computes nu (WOTS inclusion-exclusion), favorable/total Octopus subset
   counts, the first qualifying m (or fallback), and the certified occupancy
   enclosure. Those combinatorial identities, minimality of m, validity of the
   enclosure, and search completeness are NOT proved here. Numeric upper-bound
   inequalities below do not turn those Python results into a security proof.
   No claim of global optimality, QROM security or six-kernel certification.
   Each record happens to be PORS+FP; there are no record FORS+C rows to encode.
-/
import Init

set_option maxRecDepth 10000
set_option maxHeartbeats 0
namespace SphincsSearch.Wide

structure Params where
  n : Nat
  h : Nat
  d : Nat
  k : Nat
  a : Nat
  z : Nat
  w : Nat
  l : Nat
  s : Nat
  q : Nat
  m : Nat

def ceilDiv (x y : Nat) : Nat := (x + y - 1) / y
def roundEvenMilli (x : Nat) : Nat :=
  let quotient := x / 1000
  let remainder := x % 1000
  if remainder < 500 then quotient
  else if remainder > 500 then quotient + 1
  else quotient + quotient % 2

def domain (p : Params) : Prop :=
  p.n = 16 ∧ 10 ≤ p.h ∧ p.h ≤ 30 ∧ 1 ≤ p.d ∧ p.d ≤ 6 ∧ p.d ∣ p.h ∧
  6 ≤ p.k ∧ p.k ≤ 16 ∧ 8 ≤ p.a ∧ p.a ≤ 18 ∧ p.z = 0 ∧
  ((3 ≤ p.w ∧ p.w ≤ 24) ∨ p.w = 27 ∨ p.w = 31 ∨ p.w = 35 ∨ p.w = 41) ∧
  1 ≤ p.l ∧ p.w^(p.l-1) < 2^128 ∧ 2^128 ≤ p.w^p.l ∧
  ceilDiv (62*p.l*(p.w-1)) 100 ≤ p.s ∧ p.s ≤ (86*p.l*(p.w-1))/100 ∧
  (p.q = 2^16 ∨ p.q = 2^20) ∧
  (p.k-1)*p.a-ceilDiv 350 16 ≤ p.m ∧ p.m ≤ (p.k-1)*p.a-ceilDiv 350 16+19

def ftsBytes (p : Params) : Nat := 16*(p.k+p.m)
def hyperBytes (p : Params) : Nat := p.d*(16*(p.l+p.h/p.d)+4)
def sigBytes (p : Params) : Nat := 32+ftsBytes p+hyperBytes p
def studyHashes (p : Params) : Nat := 1+(p.k+p.m)+p.d*((p.w-1)*p.l-p.s+2)+p.h
def ledgerHashes (p : Params) : Nat := studyHashes p -- PORS adjustment is zero.
def hyperFixed (p : Params) : Nat := p.d*(2^(p.h/p.d)*(p.l*p.w+2)-1)
def wotsAttempts (p : Params) (nu : Nat) : Nat := ceilDiv (p.w^p.l) nu
def octopusAttempts (favorable total : Nat) : Nat := ceilDiv total favorable
def ftsSigning (p : Params) (favorable total : Nat) : Nat :=
  3*(p.k*2^p.a)-1+2*octopusAttempts favorable total
def signingHashes (p : Params) (nu favorable total : Nat) : Nat :=
  hyperFixed p+p.d*wotsAttempts p nu+ftsSigning p favorable total
def computeGas (p : Params) : Nat := roundEvenMilli (36117580+194204*ledgerHashes p)
def executionGas (p : Params) : Nat := 16*sigBytes p+computeGas p
def floorGas (p : Params) : Nat := 40*sigBytes p
def totalGas (p : Params) : Nat := max (executionGas p) (floorGas p)

-- row-2: Fixed-ledger comparison; PR135 is related prior gas-search work; roles: exact/q16/gas, exact/q16/closest.
namespace row_2
def p : Params := { n := 16, h := 15, d := 1, k := 10, a := 15, z := 0, w := 4, l := 64, s := 129, q := 65536, m := 114 }
-- Values supplied by Python; their combinatorial interpretation is external.
def nu : Nat := 15209906312654375080212147052792128
def favorable : Nat := 14747892918776083856023875439593041239703552
def total : Nat := 3932571929085410202059376120657550902969812090880
def riskUpperNumerator : Nat := 1631767973182006838754278496996694504417007141756829710484068214491476882975570077938438783889393439
def riskUpperDenominator : Nat := 1000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

theorem parameterDomain : domain p := by
  unfold domain
  decide

theorem arithmeticWitness :
    0 < nu ∧ 0 < favorable ∧ favorable ≤ total ∧
    wotsAttempts p nu = 22373 ∧
    (wotsAttempts p nu-1)*nu < p.w^p.l ∧ p.w^p.l ≤ wotsAttempts p nu*nu ∧
    octopusAttempts favorable total = 266654 ∧
    (octopusAttempts favorable total-1)*favorable < total ∧
    total ≤ octopusAttempts favorable total*favorable ∧
    ftsBytes p = 1984 ∧ hyperBytes p = 1268 ∧
    hyperFixed p = 8454143 ∧
    ftsSigning p favorable total = 1516347 ∧
    studyHashes p = 205 ∧
    (36117580+194204*ledgerHashes p)/1000 = 75929 ∧
    (36117580+194204*ledgerHashes p)%1000 = 400 ∧
    computeGas p = 75929 ∧
    executionGas p = 128473 ∧ floorGas p = 131360 ∧
    (sigBytes p, ledgerHashes p, totalGas p, signingHashes p nu favorable total, p.q) =
      (3284, 205, 131360, 9992863, 65536) ∧
    signingHashes p nu favorable total ≤ 10000000 ∧ ledgerHashes p ≤ 450 ∧
    (sigBytes p < 2920 ∨ totalGas p < 148750) ∧
    0 < riskUpperDenominator ∧ riskUpperNumerator*2^128 ≤ riskUpperDenominator := by
  decide
end row_2

-- row-4: Same byte witness as public PR137; roles: all/q16/bytes.
namespace row_4
def p : Params := { n := 16, h := 24, d := 2, k := 9, a := 13, z := 0, w := 24, l := 28, s := 480, q := 65536, m := 83 }
-- Values supplied by Python; their combinatorial interpretation is external.
def nu : Nat := 267430424425333060053132225839458
def favorable : Nat := 548413957504506183422573325328384
def total : Nat := 177303365288203386173299471715986841600
def riskUpperNumerator : Nat := 59315371452368840984397930051317988695547043247228129947436140923882026313307301755502591094061769
def riskUpperDenominator : Nat := 25000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

theorem parameterDomain : domain p := by
  unfold domain
  decide

theorem arithmeticWitness :
    0 < nu ∧ 0 < favorable ∧ favorable ≤ total ∧
    wotsAttempts p nu = 1654642 ∧
    (wotsAttempts p nu-1)*nu < p.w^p.l ∧ p.w^p.l ≤ wotsAttempts p nu*nu ∧
    octopusAttempts favorable total = 323303 ∧
    (octopusAttempts favorable total-1)*favorable < total ∧
    total ≤ octopusAttempts favorable total*favorable ∧
    ftsBytes p = 1472 ∧ hyperBytes p = 1288 ∧
    hyperFixed p = 5521406 ∧
    ftsSigning p favorable total = 867789 ∧
    studyHashes p = 449 ∧
    (36117580+194204*ledgerHashes p)/1000 = 123315 ∧
    (36117580+194204*ledgerHashes p)%1000 = 176 ∧
    computeGas p = 123315 ∧
    executionGas p = 167987 ∧ floorGas p = 111680 ∧
    (sigBytes p, ledgerHashes p, totalGas p, signingHashes p nu favorable total, p.q) =
      (2792, 449, 167987, 9698479, 65536) ∧
    signingHashes p nu favorable total ≤ 10000000 ∧ ledgerHashes p ≤ 450 ∧
    (sigBytes p < 2920 ∨ totalGas p < 148750) ∧
    0 < riskUpperDenominator ∧ riskUpperNumerator*2^128 ≤ riskUpperDenominator := by
  decide
end row_4

-- row-5: Fixed-ledger comparison; PR135 is related prior gas-search work; roles: all/q16/gas, all/q16/closest.
namespace row_5
def p : Params := { n := 16, h := 14, d := 1, k := 9, a := 17, z := 0, w := 5, l := 56, s := 160, q := 65536, m := 118 }
-- Values supplied by Python; their combinatorial interpretation is external.
def nu : Nat := 1295964608183054071268961816955863
def favorable : Nat := 32497708478716516262133498433013263338962944
def total : Nat := 12189773472376794717912264438305398978561985085440
def riskUpperNumerator : Nat := 69108589685893736322402298970497542549693337597326839928780618615003441529569404101688634845193569
def riskUpperDenominator : Nat := 40000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

theorem parameterDomain : domain p := by
  unfold domain
  decide

theorem arithmeticWitness :
    0 < nu ∧ 0 < favorable ∧ favorable ≤ total ∧
    wotsAttempts p nu = 1070847 ∧
    (wotsAttempts p nu-1)*nu < p.w^p.l ∧ p.w^p.l ≤ wotsAttempts p nu*nu ∧
    octopusAttempts favorable total = 375097 ∧
    (octopusAttempts favorable total-1)*favorable < total ∧
    total ≤ octopusAttempts favorable total*favorable ∧
    ftsBytes p = 2032 ∧ hyperBytes p = 1124 ∧
    hyperFixed p = 4620287 ∧
    ftsSigning p favorable total = 4289137 ∧
    studyHashes p = 208 ∧
    (36117580+194204*ledgerHashes p)/1000 = 76512 ∧
    (36117580+194204*ledgerHashes p)%1000 = 12 ∧
    computeGas p = 76512 ∧
    executionGas p = 127520 ∧ floorGas p = 127520 ∧
    (sigBytes p, ledgerHashes p, totalGas p, signingHashes p nu favorable total, p.q) =
      (3188, 208, 127520, 9980271, 65536) ∧
    signingHashes p nu favorable total ≤ 10000000 ∧ ledgerHashes p ≤ 450 ∧
    (sigBytes p < 2920 ∨ totalGas p < 148750) ∧
    0 < riskUpperDenominator ∧ riskUpperNumerator*2^128 ≤ riskUpperDenominator := by
  decide
end row_5

-- row-6: Same byte witness as public PR137; roles: all/q20/bytes.
namespace row_6
def p : Params := { n := 16, h := 24, d := 2, k := 8, a := 16, z := 0, w := 22, l := 29, s := 450, q := 1048576, m := 95 }
-- Values supplied by Python; their combinatorial interpretation is external.
def nu : Nat := 734034997610577817650969011613712
def favorable : Nat := 368856360913341826384007936050397184
def total : Nat := 141584471342030731003842360805798998638592
def riskUpperNumerator : Nat := 1035994302136776634142080372526124127163104834904673784785424034010316056785413380055380669909600823
def riskUpperDenominator : Nat := 2500000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

theorem parameterDomain : domain p := by
  unfold domain
  decide

theorem arithmeticWitness :
    0 < nu ∧ 0 < favorable ∧ favorable ≤ total ∧
    wotsAttempts p nu = 1160222 ∧
    (wotsAttempts p nu-1)*nu < p.w^p.l ∧ p.w^p.l ≤ wotsAttempts p nu*nu ∧
    octopusAttempts favorable total = 383848 ∧
    (octopusAttempts favorable total-1)*favorable < total ∧
    total ≤ octopusAttempts favorable total*favorable ∧
    ftsBytes p = 1648 ∧ hyperBytes p = 1320 ∧
    hyperFixed p = 5242878 ∧
    ftsSigning p favorable total = 2340559 ∧
    studyHashes p = 450 ∧
    (36117580+194204*ledgerHashes p)/1000 = 123509 ∧
    (36117580+194204*ledgerHashes p)%1000 = 380 ∧
    computeGas p = 123509 ∧
    executionGas p = 171509 ∧ floorGas p = 120000 ∧
    (sigBytes p, ledgerHashes p, totalGas p, signingHashes p nu favorable total, p.q) =
      (3000, 450, 171509, 9903881, 1048576) ∧
    signingHashes p nu favorable total ≤ 10000000 ∧ ledgerHashes p ≤ 450 ∧
    (sigBytes p < 3096 ∨ totalGas p < 160228) ∧
    0 < riskUpperDenominator ∧ riskUpperNumerator*2^128 ≤ riskUpperDenominator := by
  decide
end row_6

-- row-7: Fixed-ledger comparison; PR135 is related prior gas-search work; roles: all/q20/gas, all/q20/closest.
namespace row_7
def p : Params := { n := 16, h := 26, d := 2, k := 9, a := 14, z := 0, w := 6, l := 50, s := 180, q := 1048576, m := 92 }
-- Values supplied by Python; their combinatorial interpretation is external.
def nu : Nat := 583311340952280327232898573684065
def favorable : Nat := 326821890900201289947108204322242560
def total : Nat := 90801489931839956755924649077045739929600
def riskUpperNumerator : Nat := 4971877437725331893635280219390970679429456286231818079002844062022863944961624982462369749381935531
def riskUpperDenominator : Nat := 50000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000

theorem parameterDomain : domain p := by
  unfold domain
  decide

theorem arithmeticWitness :
    0 < nu ∧ 0 < favorable ∧ favorable ≤ total ∧
    wotsAttempts p nu = 1385678 ∧
    (wotsAttempts p nu-1)*nu < p.w^p.l ∧ p.w^p.l ≤ wotsAttempts p nu*nu ∧
    octopusAttempts favorable total = 277832 ∧
    (octopusAttempts favorable total-1)*favorable < total ∧
    total ≤ octopusAttempts favorable total*favorable ∧
    ftsBytes p = 1616 ∧ hyperBytes p = 2024 ∧
    hyperFixed p = 4947966 ∧
    ftsSigning p favorable total = 998031 ∧
    studyHashes p = 272 ∧
    (36117580+194204*ledgerHashes p)/1000 = 88941 ∧
    (36117580+194204*ledgerHashes p)%1000 = 68 ∧
    computeGas p = 88941 ∧
    executionGas p = 147693 ∧ floorGas p = 146880 ∧
    (sigBytes p, ledgerHashes p, totalGas p, signingHashes p nu favorable total, p.q) =
      (3672, 272, 147693, 8717353, 1048576) ∧
    signingHashes p nu favorable total ≤ 10000000 ∧ ledgerHashes p ≤ 450 ∧
    (sigBytes p < 3096 ∨ totalGas p < 160228) ∧
    0 < riskUpperDenominator ∧ riskUpperNumerator*2^128 ≤ riskUpperDenominator := by
  decide
end row_7

end SphincsSearch.Wide
````

## Appendix B. Script source

Verbatim from the trunk commit; the sha256 values are in section 2.

### `sphincs_search/model.py`

````python
"""Offline integer and certified-decimal SPHINCS- study cost model.

This is a transcription of the pinned costs.sage/security.sage conventions, with
an exact combinatorial Octopus frontier count. No Sage or SciPy is required.
"""
from __future__ import annotations

from decimal import Decimal, localcontext, ROUND_FLOOR, ROUND_CEILING
from functools import lru_cache
from fractions import Fraction
from math import comb


SCHEMES = ("W+C_F+C", "W+C", "W+C_P+FP")
LIMIT = Fraction(1, 2 ** 128)
TAIL_TARGET = Decimal("1e-55")
SIGNING_LIMIT = 10_000_000
VERIFIER_LIMIT = 450


def ceildiv(x: int, y: int) -> int:
    return (x + y - 1) // y


def chain_length_audit(w: int, n: int = 16) -> dict:
    """Integer floor/ceil of log_w(2^(8n)), without floating-point logs."""
    if w < 2 or n < 1:
        raise ValueError("bad chain length parameters")
    target = 1 << (8*n)
    value, ceil_l = 1, 0
    while value < target:
        value *= w
        ceil_l += 1
    floor_l = ceil_l if value == target else ceil_l-1
    return {"radix":w,"digest_bytes":n,"floor_chains":floor_l,
            "ceil_chains":ceil_l,"floor_word_space":w**floor_l,
            "ceil_word_space":value,"digest_word_space":target}


@lru_cache(maxsize=None)
def wots_words(w: int, l: int, target: int) -> int:
    """Inclusion/exclusion coefficient of (1+x+...+x^(w-1))^l."""
    if w < 2 or l < 1 or target < 0 or target > l * (w - 1):
        return 0
    return sum((-1) ** j * comb(l, j) * comb(target - j*w + l-1, l-1)
               for j in range(min(l, target // w) + 1))


@lru_cache(maxsize=None)
def frontier_counts(t: int, kcap: int, mcap: int) -> dict[tuple[int, int], int]:
    """Count k-subsets by Octopus authentication frontier size in a left-filled tree.

    An empty child contributes one sibling when its peer contains selections.
    The split is the pinned PORS-FP left-filled geometry, recursively applied.
    """
    if t < 1 or kcap < 0 or mcap < 0:
        raise ValueError("bad Octopus geometry")
    if t == 1:
        return {(0, 0): 1, (1, 0): 1} if kcap else {(0, 0): 1}
    e = (t - 1).bit_length()
    left = min(1 << (e-1), t - (1 << (e-2))) if e >= 2 else 1
    right = t - left
    a = frontier_counts(left, min(kcap, left), mcap)
    b = frontier_counts(right, min(kcap, right), mcap)
    out: dict[tuple[int, int], int] = {}
    for (ka, ma), ca in a.items():
        for (kb, mb), cb in b.items():
            kk = ka + kb
            mm = ma + mb + (1 if (ka == 0) != (kb == 0) else 0)
            if kk <= kcap and mm <= mcap:
                key = (kk, mm)
                out[key] = out.get(key, 0) + ca * cb
    return out


@lru_cache(maxsize=None)
def octopus_cdf(k: int, a: int, cutoff: int) -> tuple[int, ...]:
    t = k << a
    histogram = frontier_counts(t, k, cutoff)
    cumulative = [0]
    for m in range(cutoff + 1):
        cumulative.append(cumulative[-1] + histogram.get((k, m), 0))
    return tuple(cumulative[1:])


def octopus_attempts(k: int, a: int, mmax: int) -> tuple[int, int, int]:
    cutoff = max(0, (k-1)*a - ceildiv(350, 16) + 19, mmax)
    favorable = octopus_cdf(k, a, cutoff)[mmax]
    if favorable == 0:
        raise ValueError("Octopus threshold has zero accepted subsets")
    total = comb(k << a, k)
    return ceildiv(total, favorable), favorable, total


def derive_mmax(u, l, w, wots_work, d, k, a):
    """Pinned 20-step chooser with exact ceilings and an integer gas ratio."""
    def keccak(size):
        return 30 + 6*ceildiv(size, 32)

    leaves = 1 << a
    t = k * leaves
    prf, th1, th2, th1c = map(keccak, (44, 44, 60, 48))
    message = keccak(96) + keccak(84)
    xmss_leaves = 1 << u
    merkle = xmss_leaves*(l*prf + l*(w-1)*th1 + keccak(28+16*l)) + (xmss_leaves-1)*th2
    hyper = d*merkle + wots_work*th1c
    fors = ((k-1)*(leaves*(prf+th1) + (leaves-1)*th2)
            + keccak(28+16*(k-1)) + leaves*message)
    pors_fixed = t*(prf+th1) + (t-1)*th2
    start = (k-1)*a - ceildiv(350, 16)
    cutoff = start + 19
    if cutoff < 0:
        raise ValueError("PORS chooser ends below zero")
    cdf = octopus_cdf(k, a, cutoff)
    total = comb(t, k)
    for m in range(max(0, start), cutoff + 1):
        favorable = cdf[m]
        if not favorable:
            continue
        attempts = ceildiv(total, favorable)
        passes = 100*(hyper+pors_fixed+attempts*message) < 111*(hyper+fors)
        if passes or m == cutoff:
            return m, {"first_m":start, "step":m-start+1, "fallback":not passes,
                       "pors_weighted_gas":hyper+pors_fixed+attempts*message,
                       "fors_c_weighted_gas":hyper+fors}
    raise ValueError("PORS chooser has no feasible threshold")


def _op(mode: str, action):
    with localcontext() as ctx:
        ctx.prec = 100
        ctx.rounding = mode
        return action()


def _power(base, exponent):
    # Decimal's general power operation need not be correctly rounded.
    result = Decimal(1)
    while exponent:
        if exponent & 1:
            result *= base
        exponent >>= 1
        if exponent:
            base *= base
    return result


@lru_cache(maxsize=None)
def security_interval(q: int, h: int, k: int, a: int, scheme: str, z: int = 0):
    """Directed 100-digit interval for the study's conditional occupancy risk.

    Binomial masses use a recurrence. Once the ratio declines below one, the
    remaining mass is bounded by the next mass divided by 1 - the next ratio.
    The conditional forgery factor is at most one, so this is a valid tail.
    """
    if q < 1 or h < 1 or k < 1 or a < 1 or scheme not in SCHEMES:
        raise ValueError("bad security parameters")
    H = 1 << h
    A = 1 << a
    p0lo = _op(ROUND_FLOOR, lambda: _power(Decimal(H-1) / H, q))
    p0hi = _op(ROUND_CEILING, lambda: _power(Decimal(H-1) / H, q))
    lo = hi = Decimal(0)
    tail = Decimal(1)
    miss_base_lo = _op(ROUND_FLOOR, lambda: Decimal(A-1) / A)
    miss_base_hi = _op(ROUND_CEILING, lambda: Decimal(A-1) / A)
    miss_lo = miss_hi = Decimal(1)
    for r in range(1, min(q, 20000) + 1):
        ratio_num, ratio_den = q-r+1, r*(H-1)
        p0lo = _op(ROUND_FLOOR, lambda: p0lo * ratio_num / ratio_den)
        p0hi = _op(ROUND_CEILING, lambda: p0hi * ratio_num / ratio_den)
        if scheme == "W+C_P+FP":
            num, den = comb(min(r*k, k*A), k), comb(k*A, k)
            f_lo = _op(ROUND_FLOOR, lambda: Decimal(num) / den)
            f_hi = _op(ROUND_CEILING, lambda: Decimal(num) / den)
        else:
            m = k-1 if scheme == "W+C_F+C" else k
            miss_lo = _op(ROUND_FLOOR, lambda: miss_lo * miss_base_lo)
            miss_hi = _op(ROUND_CEILING, lambda: miss_hi * miss_base_hi)
            f_lo = _op(ROUND_FLOOR, lambda: _power(1-miss_hi, m) / (1 << z))
            f_hi = _op(ROUND_CEILING, lambda: _power(1-miss_lo, m) / (1 << z))
        lo = _op(ROUND_FLOOR, lambda: lo + p0lo * f_lo)
        hi = _op(ROUND_CEILING, lambda: hi + p0hi * f_hi)
        if r < q:
            ratio = _op(ROUND_CEILING, lambda: Decimal(q-r) / ((r+1)*(H-1)))
            if ratio < 1:
                next_mass = _op(ROUND_CEILING, lambda: p0hi * ratio)
                denominator = _op(ROUND_FLOOR, lambda: 1-ratio)
                tail = _op(ROUND_CEILING, lambda: next_mass / denominator)
                if tail < TAIL_TARGET:
                    break
    else:
        if r == q:
            tail = Decimal(0)
        else:
            return {"verdict":"unresolved","lower":str(lo),"upper":None,
                    "tail_upper":None,"terms":r,"precision_digits":100,
                    "reason":"20,000-term computation cap before a certified tail"}
    hi = _op(ROUND_CEILING, lambda: hi + tail)
    if Fraction(lo) > LIMIT:
        verdict = "fail"
    elif Fraction(hi) <= LIMIT:
        verdict = "pass"
    else:
        verdict = "unresolved"
    return {"verdict": verdict, "lower": str(lo), "upper": str(hi),
            "tail_upper": str(tail), "terms": r, "precision_digits": 100}


def gas(B: int, H: int) -> int:
    """EIP-7623 model with exact decimal coefficients and ties to even."""
    quotient, remainder = divmod(36117580 + 194204*H, 1000)
    compute = quotient + int(remainder > 500 or (remainder == 500 and quotient % 2))
    return max(16*B + compute, 40*B)


def within_limits(signing, verifier):
    return signing <= SIGNING_LIMIT and verifier <= VERIFIER_LIMIT



def evaluate(p: dict) -> dict:
    required = ("scheme", "n", "h", "d", "k", "a", "w", "l", "S_wn", "q_s")
    for field in required:
        if field not in p:
            raise ValueError(f"missing {field}")
    scheme = p["scheme"]
    if scheme not in SCHEMES:
        raise ValueError("unsupported scheme")
    n,h,d,k,a,w,l,S,q = (p[x] for x in ("n","h","d","k","a","w","l","S_wn","q_s"))
    z = p.get("z", 0)
    if not all(type(v) is int for v in (n,h,d,k,a,w,l,S,q,z)):
        raise ValueError("parameters must be integers")
    if n != 16 or h < 1 or d < 1 or h % d or a < 1 or k < (2 if scheme == "W+C_F+C" else 1) or w < 2 or l < 1 or not 1 <= q <= 1_048_576:
        raise ValueError("outside supported study domain")
    chain_audit = chain_length_audit(w,n)
    if l < chain_audit["ceil_chains"]:
        raise ValueError("WOTS word space has fewer than 2^128 words")
    if scheme == "W+C_F+C":
        if z != a:
            raise ValueError("FORS+C requires z = a")
    elif z != 0:
        raise ValueError("z applies only to FORS+C")
    nu = wots_words(w,l,S)
    if nu == 0:
        raise ValueError("target sum has no WOTS encodings")
    u = h//d
    wots_attempts = ceildiv(w**l, nu)
    chooser = None
    if scheme == "W+C_P+FP":
        mmax, chooser = derive_mmax(u, l, w, d*wots_attempts, d, k, a)
        if "mmax" in p and (type(p["mmax"]) is not int or p["mmax"] != mmax):
            raise ValueError(f"mmax must match derived threshold {mmax}")
        pors_attempts, favorable, subsets = octopus_attempts(k,a,mmax)
        t = k * (1 << a)
        largest = 1 << (t.bit_length()-1)
        pors_fixed = 2*t + largest-1 + (t-largest)
        fts_bytes = 16*(k+mmax)
        fts_verify = k+mmax
        fts_sign = pors_fixed + 2*pors_attempts
    elif scheme == "W+C_F+C":
        mmax = None
        favorable = subsets = pors_attempts = None
        fts_bytes = 16*(k-1)*(a+1)
        fts_verify = (k-1)*(a+1)+1
        fts_sign = (k-1)*(3*(1 << a)-1)+1+2*(1 << z)
    else:
        mmax = None
        favorable = subsets = pors_attempts = None
        fts_bytes = 16*k*(a+1)
        fts_verify = k*(a+1)+1
        fts_sign = k*(3*(1 << a)-1)+1+2
    hyper_fixed = d*((1 << u)*(l*w+2)-1)
    sign = hyper_fixed+d*wots_attempts+fts_sign
    bytes_ = 32 + fts_bytes + d*(16*(l+u)+4)
    study_verify = 1+fts_verify+d*((w-1)*l-S+2)+h
    ledger_adjustment = int(scheme == "W+C_F+C")
    verify = study_verify+ledger_adjustment
    primary_scheme = "W+C" if scheme == "W+C_F+C" else scheme
    literal = security_interval(q,h,k,a,primary_scheme)
    track = security_interval(q,h,k,a,scheme,z) if scheme == "W+C_F+C" else None
    verdicts = {literal["verdict"], track["verdict"] if track else "pass"}
    verdict = "fail" if "fail" in verdicts else "unresolved" if "unresolved" in verdicts else "pass"
    risk = {"verdict":verdict, "literal":literal, "track":track,
            "literal_model":"clipped_hypergeometric" if scheme == "W+C_P+FP" else "full_k_fors",
            "track_model":"forced_zero_k_minus_one" if track else None}

    components = {"randomness_bytes":32, "fts_bytes":fts_bytes,
                  "hypertree_bytes":d*(16*(l+u)+4), "fts_verify_hashes":fts_verify,
                  "hypertree_verify_hashes":d*((w-1)*l-S+2)+h,
                  "message_verify_hashes":1, "study_verifier_hashes":study_verify,
                  "ledger_hash_adjustment":ledger_adjustment,
                  "hypertree_fixed_signing_hashes":hyper_fixed,
                  "wots_words":nu, "wots_attempts_per_layer":wots_attempts,
                  "chain_length_audit":chain_audit,
                  "wots_search_hashes":d*wots_attempts,
                  "fts_signing_hashes":fts_sign,
                  "octopus_attempts":pors_attempts, "mmax_chooser":chooser,
                  "octopus_favorable_subsets":favorable,
                  "octopus_total_subsets":subsets}
    admissible = (within_limits(sign, verify) and risk["verdict"] == "pass")
    return {"parameters": {**{x:p[x] for x in required}, "z":z, "mmax":mmax},
            "tuple": [bytes_,verify,gas(bytes_,verify),sign,q],
            "components":components,"security":risk,
            "within_box":admissible,
            "caps":{"signing":sign<=SIGNING_LIMIT,"verifier":verify<=VERIFIER_LIMIT,
                    "predicate":risk["verdict"]=="pass"}}
````

### `sphincs_search/search.py`

````python
#!/usr/bin/env python3
"""Offline SPHINCS- study evaluator, calibration gate and bounded search."""
from __future__ import annotations

import argparse
import itertools
import json
import sys
from fractions import Fraction
from pathlib import Path

from model import evaluate, gas, wots_words, security_interval, chain_length_audit, within_limits, SIGNING_LIMIT, ceildiv


HERE = Path(__file__).resolve().parent
FIELDS = ("scheme","n","h","d","k","a","z","w","l","S_wn","mmax","q_s")
THRESHOLDS = {65536: {"bytes":2920,"gas":148750},
              1048576: {"bytes":3096,"gas":160228}}


def load_json(path: str):
    if path == "-":
        return json.load(sys.stdin)
    with open(path, encoding="utf-8") as f:
        return json.load(f)


def dump(obj, path: str | None):
    data = json.dumps(obj, indent=2, sort_keys=True) + "\n"
    if path:
        Path(path).write_text(data, encoding="utf-8")
    else:
        sys.stdout.write(data)


def selftest():
    fixtures = load_json(str(HERE / "baselines.json"))
    cases = []
    failures = []
    for row in fixtures["cases"]:
        try:
            found = evaluate(row["parameters"])
            costs = {
                "tuple":found["tuple"] == row["tuple"],
                "study_verifier_hashes":found["components"]["study_verifier_hashes"] == row["study_verifier_hashes"],
                "components":all(found["components"][key] == value for key,value in row["components"].items()),
                "wots_words":found["components"]["wots_words"] == row["wots_words"],
                "octopus_favorable_subsets":found["components"]["octopus_favorable_subsets"] == row["octopus_favorable_subsets"],
                "octopus_attempts":found["components"]["octopus_attempts"] == row["octopus_attempts"],
                "derived_m":found["parameters"]["mmax"] == row["parameters"].get("mmax"),
            }
            admission = {
                "literal_predicate":found["security"]["literal"]["verdict"] == (
                    "fail" if row["parameters"]["scheme"] == "W+C_F+C" else "pass"),
                "track_predicate":found["security"]["track"] is None or found["security"]["track"]["verdict"] == "pass",
                "caps":found["caps"]["signing"] and found["caps"]["verifier"],
                "primary_admission":found["within_box"] == (row["parameters"]["scheme"] != "W+C_F+C")
            }
            for name, passed in {**costs, **admission}.items():
                if not passed:
                    failures.append(f"{row['id']}: {name}")
            cases.append({"id":row["id"],"cost_checks":costs,"admission_checks":admission,"computed":found})
        except Exception as exc:
            failures.append(f"{row['id']}: {type(exc).__name__}: {exc}")
    example = evaluate(load_json(str(HERE / "example.json")))
    model_checks = {
        "track_only_example":not example["within_box"] and example["security"]["literal"]["verdict"] == "fail"
            and example["security"]["track"]["verdict"] == "pass",
        "inclusive_caps":within_limits(10_000_000,450),
        "signing_over_cap":not within_limits(10_000_001,450),
        "verifier_over_cap":not within_limits(10_000_000,451),
        "ceil_exact_and_partial":ceildiv(16,4) == 4 and ceildiv(17,4) == 5,
        "wots_exact_small": wots_words(2, 4, 2) == 6,
        "wots_zero_outside": wots_words(4, 3, 10) == 0,
        "gas_execution": gas(2920,369) == 154499,
        "gas_floor": gas(4000,0) == 160000,
        "gas_half_even_down": gas(0,230) == 80784,
        "gas_half_even_up": gas(0,480) == 129336,
        "fors_c_height12_rejected": security_interval(65536,12,10,16,"W+C_F+C",16)["verdict"] == "fail",
        "plain_fors_height13_rejected": security_interval(65536,13,10,16,"W+C",0)["verdict"] == "fail",
        "radix8_floor_ceil": (chain_length_audit(8)["floor_chains"],chain_length_audit(8)["ceil_chains"]) == (42,43),
        "radix16_exact_length": (chain_length_audit(16)["floor_chains"],chain_length_audit(16)["ceil_chains"]) == (32,32),
    }
    for name, passed in model_checks.items():
        if not passed:
            failures.append(f"model: {name}")
    baseline_pass = len(cases)==len(fixtures["cases"]) and all(all(c["cost_checks"].values()) for c in cases)
    return {"gates":{"baselines":"pass" if baseline_pass else "fail",
                     "model":"pass" if baseline_pass and not failures else "fail"},
            "model_checks":model_checks,
            "chain_audits":[chain_length_audit(w) for w in (4,8,16)],
            "baselines":cases,"track_only_example":example,"failures":failures,
            "discrepancies":["PR #132 ledger has 316 verifier hashes; pinned costs.sage gives 315. This tool adds the ledger's one hash for the reported tuple and gas.",
                             "PR #134's body reports gas from the study's different calibrated execution proxy. This tool uses the task's exact decimal B/H gas formula."],
            "limitations":["Predicate is the study's conditional classical occupancy model, not end-to-end cryptographic security.",
                           "PORS thresholds and grinding work use exact Octopus counts in the pinned gas-weighted chooser."]}


def options(value):
    if isinstance(value, dict):
        if set(value) != {"start","stop","step"}:
            raise ValueError("range must have start, stop, step")
        a,b,s = value["start"],value["stop"],value["step"]
        if any(type(x) is not int for x in (a,b,s)) or s <= 0 or b < a:
            raise ValueError("invalid range")
        return list(range(a,b+1,s))
    return value if isinstance(value,list) else [value]


def enumerate_manifest(manifest):
    if manifest.get("schema") != 1 or not isinstance(manifest.get("cases"),list):
        raise ValueError("manifest requires schema 1 and cases array")
    for case in manifest["cases"]:
        if not isinstance(case,dict) or any(x not in FIELDS for x in case):
            raise ValueError("unknown candidate field")
        keys = [x for x in FIELDS if x in case]
        values = [options(case[x]) for x in keys]
        if any(not v for v in values):
            raise ValueError("empty candidate list")
        for combination in itertools.product(*values):
            yield dict(zip(keys,combination))


def cheap_prune(p):
    try:
        h,d,w,l = (p[x] for x in ("h","d","w","l"))
        if not all(type(v) is int for v in (h,d,w,l)) or h < 1 or d < 1 or h%d or w < 2 or l < 1:
            return "invalid_domain"
        if d*((1 << (h//d))*(l*w+2)-1) > SIGNING_LIMIT:
            return "signer_lower_bound"
    except (KeyError,OverflowError,ValueError):
        return "invalid_domain"
    return None


def search(manifest, partition_index=0, partition_count=1):
    if partition_count < 1 or not 0 <= partition_index < partition_count:
        raise ValueError("invalid partition")
    counts = {"enumerated":0,"partition_assigned":0,"evaluated":0,
              "pruned_signer_lower_bound":0,"pruned_invalid_domain":0,
              "rejected_box":0,"unresolved":0,"errors":0,"accepted":0}
    minima = {str(q):{"bytes":None,"gas":None,"closest":None} for q in THRESHOLDS}
    error_details = []
    pors_minima = {str(q):{"bytes":None,"gas":None} for q in THRESHOLDS}
    rejected_by_gate = {"predicate":0,"signing":0,"verifier":0}
    for idx,p in enumerate(enumerate_manifest(manifest)):
        counts["enumerated"] += 1
        if idx % partition_count != partition_index:
            continue
        counts["partition_assigned"] += 1
        prune = cheap_prune(p)
        if prune:
            counts["pruned_"+prune] += 1
            continue
        try:
            v = evaluate(p)
        except ValueError as exc:
            counts["pruned_invalid_domain"] += 1
            if len(error_details) < 10:
                error_details.append({"index":idx,"reason":str(exc)})
            continue
        except Exception as exc:
            counts["errors"] += 1
            if len(error_details) < 10:
                error_details.append({"index":idx,"reason":f"{type(exc).__name__}: {exc}"})
            continue
        counts["evaluated"] += 1
        if v["security"]["verdict"] == "unresolved":
            counts["unresolved"] += 1
            continue
        if not v["within_box"]:
            counts["rejected_box"] += 1
            for key, passed in v["caps"].items():
                rejected_by_gate[key] += int(not passed)
            continue
        counts["accepted"] += 1
        q = str(v["tuple"][4])
        if q not in minima:
            minima[q] = {"bytes":None,"gas":None,"closest":None}
        m = minima[q]
        for key,metric in (("bytes",0),("gas",2)):
            old = m[key]
            if old is None or (v["tuple"][metric],v["tuple"]) < (old["tuple"][metric],old["tuple"]):
                m[key] = v
        if p["scheme"] == "W+C_P+FP" and q in pors_minima:
            for key,metric in (("bytes",0),("gas",2)):
                old = pors_minima[q][key]
                if old is None or (v["tuple"][metric],v["tuple"]) < (old["tuple"][metric],old["tuple"]):
                    pors_minima[q][key] = v
        threshold = THRESHOLDS.get(v["tuple"][4])
        if threshold:
            gap = min(Fraction(v["tuple"][0]-threshold["bytes"],threshold["bytes"]),
                      Fraction(v["tuple"][2]-threshold["gas"],threshold["gas"]))
            old = m["closest"]
            if old is None or (gap,v["tuple"][2],v["tuple"][0],v["tuple"]) < (
                Fraction(old["relative_gap"]["numerator"],old["relative_gap"]["denominator"]),
                old["evaluation"]["tuple"][2],old["evaluation"]["tuple"][0],old["evaluation"]["tuple"]):
                m["closest"] = {"relative_gap":{"numerator":gap.numerator,"denominator":gap.denominator},
                                "evaluation":v}
    improvements = {}
    for q, m in minima.items():
        th = THRESHOLDS.get(int(q))
        improvements[q] = bool(th and ((m["bytes"] and m["bytes"]["tuple"][0] < th["bytes"])
                                        or (m["gas"] and m["gas"]["tuple"][2] < th["gas"])))
    complete = not any(counts[key] for key in ("unresolved","errors","pruned_invalid_domain"))
    q_verdicts = {q:("INCOMPLETE" if not complete or partition_count != 1 else
                     "NEW RECORD" if better else "NO IMPROVEMENT")
                  for q,better in improvements.items()}
    return {"manifest":manifest,"partition":{"index":partition_index,"count":partition_count,
                                                "complete":complete,"whole_manifest_complete":complete and partition_count==1},
            "counts":counts,"rejected_by_gate_nonexclusive":rejected_by_gate,
            "minima":minima,"pors_minima":pors_minima,"thresholds":THRESHOLDS,
            "improvements":improvements,"q_verdicts":q_verdicts,"error_details":error_details,
            "verdict":"INCOMPLETE" if not complete or partition_count != 1 else
                      "NEW RECORD" if any(improvements.values()) else "NO IMPROVEMENT"}


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    sub = parser.add_subparsers(dest="command", required=True)
    sub.add_parser("selftest")
    ev = sub.add_parser("evaluate")
    ev.add_argument("--input", required=True, help="JSON parameter object, or - for stdin")
    ev.add_argument("--output")
    sr = sub.add_parser("search")
    sr.add_argument("--input", required=True, help="JSON manifest, or - for stdin")
    sr.add_argument("--output")
    sr.add_argument("--partition-index",type=int,default=0)
    sr.add_argument("--partition-count",type=int,default=1)
    args = parser.parse_args()
    try:
        if args.command == "selftest":
            result = selftest()
            dump(result,None)
            if "fail" in result["gates"].values():
                return 1
        elif args.command == "evaluate":
            dump(evaluate(load_json(args.input)),args.output)
        else:
            dump(search(load_json(args.input),args.partition_index,args.partition_count),args.output)
    except (ValueError,KeyError,TypeError) as exc:
        print(f"{type(exc).__name__}: {exc}",file=sys.stderr)
        return 2
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
````
