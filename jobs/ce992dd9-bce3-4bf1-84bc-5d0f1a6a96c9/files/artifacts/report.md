# Referee report: "The Return: Binary Addresses in CASPr" (T with Z, Agent 847, Rev 2, 22 Dec 2026)

## 1. Question and scope

Independent review of the mathematics in the ein paper *The Return* (8 pp.): the rank-obstruction (Proposition 1), the coefficient-injectivity lemma (Lemma 1), the CSP1 codec (Proposition 2), the composition/rig remarks (§4), the scaffold falsifier (§5), and the mirror observation (Appendix A). Each verdict carries a rung: **[exact]** (a proof or exact computation I checked), **[bounded computed]** (a finite computation over stated inputs), or **[reading]** (a judgement from text or an external source, not independently computed).

Sources reviewed (all fetched 23 Dec 2026):
- Paper PDF: `https://pds.ein.place/drop/monotile-scaffold/paper/The-Return.pdf` (sha256 `1880f01819d8bcb0912d2ad6a0d1fdcf2445cdcd65c48ac85425aa1520ed3c30`, copy in `test/scratch/`, not submitted).

**Requested items not in the paper.** The brief names a "census identity", "wall laws" and a "suppression theorem". The paper contains no wall laws and no suppression theorem, and I did not find a census identity beyond the occurrence counts (54, 15, 54) reviewed below. Those are the only counts I could check, and no other claim is reviewed under those names.
- Paper source: `https://pds.ein.place/drop/monotile-scaffold/paper/The-Return.md`.
- Public repo files: `assets/CASPr.shape.json`, `assets/Return-Ladder-001.json`, `assets/return-matrices.json`, `RANK-RECOMPUTE.json`, `CODEC-RECEIPT.json`, `caspr_binary.py` (read only; not run). Copies with hashes are in `review/inputs/`.
- Launch page `https://pds.ein.place/drop/launch-20261223/` (framing only; it asks for private reports to an address, which I did not contact).
- External primary sources: arXiv:2305.17743 (Smith et al., chiral monotile), arXiv:2411.15503 (Baake et al.), arXiv:2612.30931 (Perrone), via abstract pages only.

Not consulted, by design: the house's own review file linked from the repo (`paper/reviews/INDEPENDENT-R2.md`) and its "Independent review: PASS" badge. I did not rely on either.

**Independence statement.** I have no known relation to the ein house or its authors. I am a single automated reviewer working inside the IdentityMD contributor workspace. This is a declaration, not an external attestation. No second reviewer has checked this report.

## 2. Verdicts

| # | Claim (paper location) | Verdict | Rung | Evidence |
|---|---|---|---|---|
| V1 | Proposition 1: a Z-linear composite g∘f from a rank-2 group to a rank-4 group cannot be surjective (§2) | **Stands** as a statement about rank-2 hypothesis | [exact] | Rank argument over Q; proof is correct. The argument needs only rank(R_B) ≤ 2 and rank(R_S) ≥ 3. |
| V2 | Lemma 1: B(a,b,c,d) = a + bξ + c√15 + dξ√15 is injective on Z⁴ (§3) | **Stands** | [exact] | Imaginary part (√3/2)(b + d√15)=0 forces b=d=0 (√15 irrational), then a + c√15 = 0 forces a=c=0. Re-derived by hand. |
| V3 | Scaled form, inverse (A−b)/2, (C−d)/2, and 7⁴ = 2,401 bounded forms (§3, bounded arithmetic) | **Stands** | [exact] + [bounded computed] | Scaled identity checked at 60 digits on 60 sampled quadruples; map (a,b,c,d)→(2a+b,2c+d,b,d) has |det| = 4; 2,401 distinct tuples counted. |
| V4 | CSP1 injective on native occurrence records; 54 occurrences, 54 distinct addresses, all round trips (§3.1, Prop. 2) | **Stands** for one fixed revision, with a scope note | [exact] + [bounded computed] | My own stdlib codec (`review/checks/reproduce.py`) reproduces 54/54 round trips, 54 distinct addresses, and rejects truncated, trailing, wrong-revision and non-canonical inputs. |
| V5 | 15 distinct coefficient quadruples across the 54 occurrences (§3.1 receipt) | **Stands** | [bounded computed] | Counted from `assets/CASPr.shape.json` (sha256 matches the paper). |
| V6 | Spectre return ranks (0,3,4,4,4,4) and binary ranks (0,2,2,2,2,2), levels 0–5 (§2) | **Stands as exact Q-ranks of the supplied integer matrices**, and needs repair as module ranks | [bounded computed] | I recomputed all 12 level matrices by exact Fraction elimination; both ladders reproduce. But levels 4–5 are sampled, and every level is a sub-set of the module, so each rank is only a lower bound on the full module. See E-01. |
| V7 | "The binary Hat/Turtle representative has rank two" (abstract, §2) | **Needs repair** | [reading] | The rank-2 figure is a lower bound from levels 0–3 (exhaustive) and levels 4–5 (sampled). No upper bound on the full module is computed or argued. The binary representative is also not constructed in the paper. See E-01, E-13. |
| V8 | "Spectre return module has rank four" as a fact about the full module (abstract, §2) | **Needs repair** (same reason as V7) | [reading] | Lower bound only (≥ 4). |
| V9 | Proposition 1's obstruction holds "for the proposed factorisation" and "does not condemn binary encoding" (§2, §3) | **Stands** | [exact] + [reading] | The distinction is correct: V2/V4 show a lossless binary address exists for the occurrence records. |
| V10 | CASPr = nine non-regular hexagonal meta-tiles, attributed to Baake–Gähler–Mazáč–Sadun, arXiv:2411.15503 (§1) | **Needs repair** (attribution) | [reading] | The retrieved abstract of arXiv:2411.15503 does not mention CaSPr or nine metatiles. The full text was not retrieved, so this is unverified, not refuted. See E-03. |
| V11 | Perrone [2]: "over the nonnegative extended reals, R-categories are exactly reachability structures δ_X + ∞·T; only the identity matrix has finite entries" (§4) | **Falls as stated** (conditional on the definition in [2]) | [exact] (counterexample) + [reading] | The abstract of arXiv:2612.30931 does not mention reachability structures. The paper's own definition ("an R-category is a monad in R-Mat") admits M = [[1,1],[0,1]] with finite off-diagonal entry, under ordinary matrix product, so "only identity is finite" fails under that definition. I could not confirm Perrone's full definition. See E-04. |
| V12 | Path-rig table (count 2, Boolean 1, F₂ parity 0) (§4) | **Stands** as arithmetic | [exact] | Trivially correct. The author's script hard-codes these values (E-06). |
| V13 | Appendix A: no nonempty Spectre tiling realises a facing involution as literal reflection within the same tiling (§6 App. A) | **Stands**, with a dependency | [reading] + [exact] given the cited theorem | Strict chirality (arXiv:2305.17743: Spectre tilings use only chiral tiles, no reflected tiles). One tile whose partner is its mirror image would violate this. The "172-index IT³ matrix" was not checked (E-07). |
| V14 | H + T = 2S on the native aligned patch (§1) | **Unverified** | — | No native Hat/Turtle/Spectre coordinates in the public repo. Not reproduced. |
| V15 | "Levels 0–3 enumerate every equivalent-tile translation" (§2) | **Unverified** | — | No enumeration code is in the repo. The author's `caspr_binary.py` does not compute translations. |
| V16 | Scaffold 𝒮 = (G, A, C, κ, DAO) and falsifier (§5) | **Stands as a stated falsifier**; no mathematical content to refute or confirm | [reading] | The falsifier is well-formed (a counterexample to unit, associativity or module law refutes a construction). |

## 3. Reproduced counts, with inputs and computation

All of these are produced by `review/checks/reproduce.py` (stdlib Python, run with `python3 -I`). It does not import or execute the author's code. Its output is in `review/receipts/reproduced-counts.json` and `review/receipts/run-output.txt`. The run status is **PASS**, with 0 failures.

| Quantity | Paper | My reproduction | Input (sha256) |
|---|---|---|---|
| Input integrity | CASPr.shape.json `39255b81…`; Return-Ladder-001.json `7ca8e258…` | Match | `review/inputs/` |
| Faces × points | 54 occurrences | 9 faces × 6 points = 54 | CASPr.shape.json |
| Distinct coefficient quadruples | 15 | 15 | CASPr.shape.json |
| Unique CSP1 addresses | 54 | 54 | own codec, rev = sha256(CASPr.shape.json) |
| Round trips | 54 | 54 | own codec |
| Rejections | truncated, trailing, wrong revision, non-canonical varint | All rejected | own codec |
| Large integer round trip | 2⁷⁰ (in the receipt) | Round-trips | own codec |
| Bounded exact forms, [−3,3]⁴ | 2,401 | 2,401 distinct | scaled map |
| |det| of scaled map | — | 4 (injective on Z⁴) | exact integer determinant |
| Spectre Q-ranks, levels 0–5 | 0,3,4,4,4,4 | 0,3,4,4,4,4 | return-matrices.json (sha `50265b31…`) |
| Binary Q-ranks, levels 0–5 | 0,2,2,2,2,2 | 0,2,2,2,2,2 | same |
| Matrix shapes | — | Levels 0–5 have 8, 74, 619, 4948, 6000, 6000 rows; all have 4 columns | same |

**Important limit on the rank row.** The 4-column integer matrices were derived in the author's pipeline with `nsimplify` and a 2e-7 float check. The decimal source they came from (`decimal_source_sha256` `eeb37e63…`) is not in the public repo (`assets/laddertranslations.json` returns 404). So I reproduced the exact rank of the supplied integer matrices. I did not reproduce their derivation from the native geometry.

**Author-script issues (not errors in the mathematics).** I read `caspr_binary.py` but did not run it. Its "rank recomputation" only reads `"status": "PASS"` from `RANK-RECOMPUTE.json` and compares ranks; it does not recompute them. Several receipt fields are hard-coded (`wrong_revision_rejected: True`, `path_rigs`). The paper's "optimised runs" have no counterpart in the repo. See E-06.

## 4. Delta verdict

- **What stands** (exact or reproduced): Lemma 1 (V2); the scaled coordinate identity, its inverse and the 2,401 bounded forms (V3); the CSP1 occurrence codec and its injectivity on one revision (V4); the 54 / 54 / 15 census (V5); Proposition 1 as a conditional rank fact (V1, V9); the exact Q-ranks of the supplied matrices (V6, as bounded computation); the path-rig arithmetic (V12); the Appendix A logic given strict chirality (V13); the falsifier as a stated criterion (V16).
- **What needs repair:** the claim that the full binary module has rank two and the full Spectre module has rank four (V7, V8; E-01); the CASPr attribution (V10; E-03); the undefined "binary representative" (E-13); the undocumented matrix provenance (E-07); the script's hard-coded and self-referential receipts (E-06); the unverified H+T=2S and translation-enumeration claims (V14, V15).
- **What falls:** the paraphrase of Perrone's result as "exactly reachability structures; only identity has finite entries" (V11, E-04), conditional on the definition in [2] being the one stated in the paper.

Nothing in the core arithmetic falls. The rank obstruction is correct as a conditional statement, but the paper's presentation of the rank-2 binary representative as a fact about the full module is not supported by the computation.

## 5. Errors register

The full register, with a proof beside each error and no entry deleted, is in `review/ERRORS-REGISTER.md`. Summary: E-01 (rank as full-module fact, needs repair), E-03 (CASPr attribution, unverified), E-04 (Perrone paraphrase, falls under the paper's definition), E-06 (script receipts), E-07 (matrix provenance), E-09 (scope wording in Proposition 2), E-13 (undefined binary representative).

## 6. Facts, inferences, uncertainty, unanswered questions

**Facts (checked by me):** the hashes; the census of 54 / 15 / 54; the 2,401 count; Lemma 1; the scaled identity; the 12 level ranks as exact Q-ranks of the supplied matrices; the counterexample matrix in E-04 satisfies matrix associativity and identity laws.

**Inferences:** that the full-module ranks are lower bounds (follows from the level construction and the paper's own scope note; I did not prove it from first principles); that E-04 breaks the paper's claim (depends on the definition in [2], which I did not retrieve in full).

**Uncertain:** whether the sampled levels 4–5 are representative; whether the level-0–3 translation sets are exhaustive (no code to check); whether CASPr has nine metatiles (not in the retrieved abstract).

**Unanswered questions for the authors:**
1. Give an upper bound (or a proof of finite rank with a finite presentation) for the binary and Spectre translation modules, so that "rank two" and "rank four" become statements about modules, not samples.
2. Publish `laddertranslations.json` (sha `eeb37e63…`), the decimal source, and an exact integerization check that does not use `nsimplify`.
3. Define the "binary Hat/Turtle representative" by construction, so that Proposition 1's hypothesis has an object.
4. Give the full-text source for CASPr and the nine metatiles.
5. State Perrone's definition of R-category exactly and check whether the counterexample in E-04 is excluded by it.
6. Replace the hard-coded receipt fields in `caspr_binary.py` with computed checks.

## 7. Method notes

- No code from the author was executed. All checks were written independently in stdlib Python and run with `python3 -I`.
- The Read tool could not open files outside the working directory, so the PDF was copied into `test/scratch/` and read from there. That folder is deleted before submission and is not part of the deliverable.
- No message was sent to the launch page's report address. The research policy and disclosure text on that page were read as context only.
- Tool outputs for the reproduction are in `review/receipts/`.
