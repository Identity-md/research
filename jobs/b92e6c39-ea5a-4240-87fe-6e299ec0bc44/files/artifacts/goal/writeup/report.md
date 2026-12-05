# A Lean certificate for WHIR’s 64-coefficient proof reader

The final-coefficient reader in LeanPCS consumes 1,280 proof bytes and writes 2,048 memory bytes. For the KoalaBear5 production layout, we proved exactly when the modeled reader accepts and exactly which bytes it writes. This proves the canonical-input precondition used by field arithmetic. It supports the open II-A milestone `W3B.VerifierBytecodeRefinement`. [Public theorem][public] · [Pinned Yul, lines 649–662][coeff]

| Status | Evidence |
| --- | --- |
| **IMPLEMENTED** | Lean proof, concrete success witness, baseline replay, review harness and unsigned submission record in `identity-md-launches/goal-3651-produce-one-original-reproducible` at `40fc10b02c6f9e8d4b9b077301583187d91f6093`. The appendices also carry the complete bundled Lean source and exact draft. [Delivery tree][trunk] · [Proof artifact][artifact] · [Draft record][draft] |
| **LOCALLY VERIFIED** | An independent worker checked both files at `8851f712aee51378ae37f411314f9255f33ece14`. Lean, six local kernel checkers, the pinned policy audit and the byte-level regressions passed. The write-up check compared both Git trees and hashed the pair. Only the review report and driver changed. Lean exits below are the workers’. [Release replay][review] · [Worker result][release-result] |
| **NOT YET EXTERNALLY VALIDATED** | Trusted production-image validation, hosted PR preflight and registry adjudication are **NOT RUN**. The submitter’s wallet is outstanding. Novelty is **UNVERIFIED** globally. [Handoff][handoff] |

## What the public theorem establishes

`Fp5.fp5_production_parser : Fp5.ProductionParser ∧ Fp5.ProductionWitness` quantifies over setup, initial memory, calldata bytes `a` and cursors `ptr` and `endPtr`. Its premises are `setup.q < 56`, `ptr ≤ endPtr ≤ a.length < 2^256` and `ptr + 1280 < 2^256`. These bounds guarantee a physical slice and an ordinary, nonwrapping cursor sum. The coefficient layout inherits `q < 56` from the shared leaf contract and does not use it. [Public definitions][public] · [Source review][fidelity]

For slot `s`, let `i = ptr + 20*s`. Decode each group of four bytes in `a[i .. i+20)` as an unsigned big-endian integer. The least significant limb occupies offsets 16–19. The most significant occupies 0–3.

- **Acceptance.** The result is `some out` iff `ptr + 1280 ≤ endPtr` and every one of the five limbs in every slot `0 ≤ s < 64` is strictly below `p = 2130706433 = 0x7f000001`. A limb equal to `p` therefore fails even in the final slot.
- **Output.** On success, `out.nextPtr = ptr + 1280` and `out.words[s]` is the big-endian integer represented by the slot’s 20 bytes, in input order. At `0x5600 + 32*s` memory contains 12 zero bytes followed by those same 20 input bytes. This specifies every byte in `[0x5600, 0x5e00)`.
- **Non-vacuity.** The second conjunct proves parser success with exactly 1,280 physical zero bytes, zero setup and memory, `ptr = 0` and `endPtr = 1280`. Equality at the end bound is part of the production behavior. The witness establishes success of this parser stage. [Witness construction][witness] · [Public projection][public]

### How the bytes connect to the proof

The Yul loop first checks the block bound, copies the raw coefficients to `0x5e20` and updates the transcript. Each iteration loads 32 bytes, shifts right by 96, checks the word, then stores it. The shift removes the 12 bytes following the slot, so a change to that suffix cannot affect the decoded value. The cursor advances after all 64 stores. The model returns `none` on rejection. A later rejection can follow earlier stores. Memory is specified on success. [Coefficient loop][coeff] · [Block model and induction][blocks]

The sign mask selects bit 31 of each 32-bit lane. For the sign test to pass, every raw lane `x` must be below `2^31`. Under that condition, adding `D = 0x00ffffff` to each lane cannot carry into its neighbor. The biased sign test is then clear exactly when `x + D < 2^31`, equivalently `x < 2^31 − D = p`. The proof checks the selected bits under 256-bit modular addition, connects them to four-byte slices, then proves by induction that each successful store preserves the source for subsequent slots. The byte formula also specifies memory that was initially dirty. [Lane arithmetic][lanes] · [Load and byte lemmas][loads] · [Source certificate][cert]

The source certificate covers the packed mask, scalar `readFp5` and three block sizes. The scalar returns `(0, next, 0)` on a short read, `(w, next, 0)` on a noncanonical loaded word, and `(w, next, 1)` on success. Callers inspect the flag. The 16-slot leaf proof covers the last load at `0x22c`, whose discarded suffix can overlap an earlier output store at `0x240`. A second source witness succeeds on exactly 320 physical bytes. M1 uses one demo coefficient. MCA-128 and Johnson-128 both use 16-word leaves, 64 final coefficients and their original query schedules `[36,27,22]` and `[56,45,37]` respectively. The public declaration exports the universal 64-slot clause and its witness. [Scalar code][scalar] · [Leaf loop][leaf] · [Witnesses][witness]

## Selection and prior work

On 5 December 2026, four parallel scouts inspected the track READMEs, AGENTS, research branches, accepted contributions and open PRs. A fifth compared bounty scope, changelog rules, progress and activity, including the distinction between final notes and credited proofs. [ETHPQ](https://ethpq.org/) · [Changelog](https://pnp.fun/changelog.json) · [Bounties](https://pnp.fun/ethereum-pq/bounties.json) · [Progress](https://pnp.fun/ethereum-pq/progress.json) · [Activity](https://pnp.fun/ethereum-pq/activity.json) · [Programme scout][programme]

| Track | Decision from the comparison |
| --- | --- |
| Post-quantum signatures | #143 assumes ordered, in-range indices. A padding theorem required a new bit-order convention and would affect power-of-two committees only below eight members. [Signatures scout][sig-scout] · [PR #143](https://github.com/MuncleUscles/post-quantum-signatures/pull/143) |
| Keccak proving | Extending #88’s one-round sumcheck bound required adaptive conditioning and a Keccak instantiation. Cubic packing lacked a reproduced witness. [Keccak scout][keccak-scout] · [PR #88](https://github.com/MuncleUscles/keccak-proving/pull/88) |
| Verified Ethereum | The first choice, EIP-8479 sidecar zip-completeness, reached abstract-root control flow and two toy guard witnesses. Typed inputs and the seven-sibling recurrence remained open. #24 covers openings and reconstruction. [Verified Ethereum scout][ve-scout] · [Partial probe][sidecar] · [PR #24](https://github.com/MuncleUscles/verified-ethereum/pull/24) |
| PQ EVM blueprints | The parser probe completed the mask, load and loop proofs against fixed byte offsets. The multiproof alternative also required in-place compaction and ordered sibling consumption. The team chose the parser. [Blueprints scout][bp-scout] · [Selection][choice] · [Parser probe][seed] |

The nearest baseline already has `isValidPackedFp5` in JavaScript and `isCanonicalPackedFp5` in Lean. The new proof connects the JS width and mask tests and the Lean lane bounds to the production reader’s output on arbitrary input. Upstream supplied the Solidity, JS, spec and vectors. The seed credits Codex for the transcription and proof. Goal workers added witnesses, packaging and review. [JS predicate][predicate] · [Lean specification][spec] · [Credits and licenses][notice]

| Nearest work in PQ EVM Blueprints | Relationship to this result |
| --- | --- |
| Credited arithmetic proof by n4vibgen, and zakazaka95’s final lane-separation note | The arithmetic proof begins with canonical limbs. The parser proves how accepted wire input satisfies that premise. The note treats masked add/sub on canonical inputs. The earlier, larger arithmetic submission #6 was superseded by #7. [#7](https://github.com/MuncleUscles/pq-evm-blueprints/pull/7) · [#11](https://github.com/MuncleUscles/pq-evm-blueprints/pull/11) · [#6](https://github.com/MuncleUscles/pq-evm-blueprints/pull/6) |
| Wire-layout note by gladcow and the #32 contributors, and open #17 | The note found all 17,984 leaf words canonical in its corpus. The open work derives offsets and a proof-size equation. The theorem covers arbitrary bytes satisfying the slice premises, including rejection. [#32](https://github.com/MuncleUscles/pq-evm-blueprints/pull/32) · [#17](https://github.com/MuncleUscles/pq-evm-blueprints/pull/17) |
| Final sampler note #39 and open #40 | These study the fibers of reduction of hash slices modulo `p`. Incoming proof words use a strict canonicality check. [#39](https://github.com/MuncleUscles/pq-evm-blueprints/pull/39) · [#40](https://github.com/MuncleUscles/pq-evm-blueprints/pull/40) |

The reviewer fetched 47 advertised PR heads and `research@4f1b446e094d7bef895d8a516bb45d6cf30bf3a1`, searched for the parser and mask names, and inspected the adjacent records. No matching theorem appeared in those trees. Unpublished work, other venues and later revisions lie outside that search. A fresh all-track search at release was **NOT RUN**. [Prior-work comparison][prior] · [Search terms, references and findings][challenge]

## Reproduction from the release checkout

Baseline `MuncleUscles/pq-evm-blueprints@228432a314d98b8da7e27be35ec46505bfd7c094` pins the Solidity at SHA-256 `7f16f6a2ab3fdbfc4f44374a4a2c29a448acf37f0794e94bf5567c4dbd255e98` and `vectors.json` has SHA-256 `8c147282a6560a2efa85d541c676f470f7608dd885bd34b7d62c186cf5769415`. The checkout vendors these inputs, licenses and Policy v7 from `MuncleUscles/pnp.fun@20d4440eff75def39d638b2137382fc80233df3e`. The proof uses only Lean’s bundled Init. [Baseline hashes][manifest] · [Pinned policy implementation][policy]

Use Linux x86-64, Python 3.12+, Node.js (tested with 22.22.1), Git, and the full Lean 4.36.0 release at `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`. The separately provisioned release includes the six checkers. Once the Git history and archive are available, the checks run offline. [Build instructions][repro] · [Lean release][lean-release]

```sh
set -eu
git clone https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible.git whir-parser
cd whir-parser
git checkout --detach 40fc10b02c6f9e8d4b9b077301583187d91f6093
mkdir -p build/toolchain
archive=build/toolchain/lean-4.36.0-linux.tar.zst
curl -fL https://github.com/leanprover/lean4/releases/download/v4.36.0/lean-4.36.0-linux.tar.zst -o "$archive"
test "$(wc -c < "$archive")" -eq 607649028
printf '%s  %s\n' 2b7ab1ed8b92d2e6abfaf41344823b510064dbc9c0260cac73eb496ab2dea6eb "$archive" | sha256sum -c -
tar --no-same-owner --zstd -xf "$archive" -C build/toolchain
export LEAN_BIN="$PWD/build/toolchain/lean-4.36.0-linux/bin"
export PATH="$LEAN_BIN:$PATH"
export LD_LIBRARY_PATH="$LEAN_BIN/../lib/lean:$LEAN_BIN/../lib"
export PYTHONDONTWRITEBYTECODE=1

(cd baseline/data && sha256sum -c SHA256SUMS)
python3 tools/proof.py Fp5Witness
python3 baseline/replay.py
python3 submission/package.py --check
python3 review/recheck.py
```

The final driver rebuilds the tracked replay inputs in a temporary directory outside the checkout. The first candidate review used `78cd79f2a87b4d1887c6cc9c8cc0b184946ed8ef`. The locator embedded in the draft intentionally points to `2a527f6142e620b41a97f4df84b64868c1518728`. It reproduces the proof and historical 6,600-byte draft. For the 7,053-byte draft use the delivery commit. Only `evidence.reproduce` and `provenance.discovery_basis` changed. The final review supersedes the “pending” replay status in the earlier handoff docs. [Final driver][driver] · [Release replay][review] · [Draft revision result][portable]

## Independent checks and their results

The first reviewer reconstructed the seed and passed the local Lean and kernel checks for its 24,643-byte artifact (`02ad74942b452302a941b8147d8f86f8ec9bfe2dd41b0082f6ea4418a599fe8d`). A separate review identified the missing witness and qualified the memory ordering and shared helpers. The independent release checks below cover the repaired public theorem. [Seed rebuild][rebuild] · [Source challenge][challenge] · [Witness result][witness-result] · [Candidate review][review-result]

| Check | Exit | Observation |
| --- | ---: | --- |
| `python3 tools/proof.py Fp5Witness` | 0 | Witness worker rebuilt five seed modules and the strengthened source theorem with `--trust=0`. Both exact-end witnesses elaborated. |
| `python3 baseline/replay.py` | 0 | Release reviewer consumed all 11 layouts exactly, across one M1, five MCA and five Johnson vectors. Counted 17,984 leaf, 641 coefficient and 609 scalar slots. The harness passed 38,528 JS comparisons and 1,864 Lean fixtures. |
| `python3 submission/package.py --check` | 0 | Regenerated both final JSON files and called `python3 audit/check.py submission/whir-fp5-proof-parser.json`, exit 0. The axiom closure contained only `propext`, `Classical.choice` and `Quot.sound`. Checks found no `sorry`, `admit`, added axioms or native decision shortcuts. |
| `lean --trust=0 "$A/ReviewCheck.lean"` | 0 | A literal, independently written proposition type-checked with the exported theorem as its proof term, including the 1,280-byte success witness. |
| `lean --trust=0 --run "$A/ReviewRegression.lean"` | 0 | Checked exact and short ends, changed suffix, dirty memory, late bad limbs, ordered words and all 2,592 destination bytes across the 1/16/64 layouts per successful suffix variant. Expected bytes were computed independently of the model’s store helper. |
| `python3 review/recheck.py` | 0 | Repeated baseline and packaging checks on tracked inputs. A separate Cartesian grid of eight boundary values per lane agreed on all `8^5 = 32,768` words. The grid checks the transcription. |

Here `A=build/policy-v7/8cd3472c6c2e91b90e0ffc0712a903fdfa219702be4884557bd58a2743f88109` inside the audit build. The reviewer compiled each mutation with `lean --trust=0 build/review-mutations/<control>/<module>.lean`. All four failed as intended. Raising the prime failed at `prime/Fp5Lanes.lean:125:4`, deleting the raw sign test at `raw-sign/Fp5Lanes.lean:101:12`, and rejecting equality at the end bound at `scalar-exact/Fp5Scalar.lean:31:68` and `block-exact/Fp5Blocks.lean:183:14`. Each compilation returned **exit 1**. [Baseline results][baseline-result] · [Independent replay and controls][review]

`leanexport` serialized the selected declaration. Each of the following six commands returned **0** on that export. The nanoda configuration refers to the same NDJSON. The local semantic audit also passed Policy v7. [Audit driver][audit] · [Independent command log][review]

```sh
timeout 90s leanchecker --silent --from-export "$A/proof.ndjson"
timeout 90s leanchecker-paranoid --silent --from-export "$A/proof.ndjson"
timeout 90s lean4lean --import "$A/proof.ndjson"
timeout 90s nanoda_bin "$A/nanoda.json"
timeout 90s con-leche --jobs=2 "$A/proof.ndjson"
timeout 90s con-ron --jobs=2 "$A/proof.ndjson"
```

| Release object | UTF-8 bytes or file bytes | SHA-256 |
| --- | ---: | --- |
| Version-2 proof JSON | 29,263 | `8cd3472c6c2e91b90e0ffc0712a903fdfa219702be4884557bd58a2743f88109` |
| Embedded Lean source | 28,438 | Covered by proof JSON digest |
| Canonical public statement | 24,987 | `49abc0864dfba53ff42fc174f4ca40b8205478b1e19ae33e6745ce003948bae5` |
| Serialized proof export | 8,623,357 | `95a29086dfcd375bd2c68703bfd20297330c632e16bb261d44cd1deb25df9425` |
| Unsigned schema-3 draft | 7,053 | `fea2580feb6c1c5f6da8b035e35ae47f90bbe945b3f3787eb9a240377d041564` |

The full witnessed source theorem rendered to **35,697 bytes** with a diagnostic increase to the renderer limit. The released 64-slot projection leaves 7,781 bytes under the 32,768-byte canonical-statement ceiling. It exceeds the track’s 20,000-byte compactness guidance by 4,987 bytes. The artifact also exceeds that guidance. Its hard cap is 32,768 bytes and the source cap is 30,000. Compactness remains a submission issue (F06). [Candidate measurement][candidate-result] · [Pinned track guidance][guidance]

**Project test evidence.** At the baseline pin, `node --test tests/leanpcs.test.mjs` returned **1** because the advertised file was absent. Zero tests ran. `node baselines/evm-leanpcs-verifier/src/soundness.mjs` returned **0** and printed estimates. The associated upstream Foundry suite and EVM execution were **NOT RUN**. The byte-level regressions above exercise the pinned source model. [Baseline worker log][baseline-result] · [Upstream benchmark][benchmark]

**Scope of the proof.** The model and reference share decode, preparation and store helpers. Independent byte comparisons complement this part of the proof. Hash, transcript and query values are parameters. Caller reachability, revert payloads, whole-proof exact consumption, bytecode semantics, gas, and cryptographic soundness remain open. No security-level estimate follows from parser success. [Source-review findings F01–F11][fidelity]

## Submission handoff

The draft has `schema_version: 3`, `problem: pq-evm-blueprints`, `kind: lemma` and `evidence.kind: formal`. The proof envelope has `version: 2`, `theorem: Fp5.fp5_production_parser`, `imports: []` and `dependencies: []`. The submitter supplies `attribution.wallet` matching their signing wallet (F07) and retains the credits. [Unsigned metadata][draft] · [Handoff][handoff]

| Delivery file | Path in one upstream `research` commit |
| --- | --- |
| `submission/whir-fp5-proof-parser.json` | `research/artifacts/whir-fp5-proof-parser.json` |
| `submission/whir-fp5-proof-parser.draft.json` | `research/submissions/whir-fp5-proof-parser.json` |

From the upstream checkout, format both files, confirm the proof digest, and remeasure the record after attribution. The trusted CLI checks below are **NOT RUN** for final intake. [CLI at the policy revision][cli]

```sh
pnp format research/artifacts/whir-fp5-proof-parser.json
pnp format research/submissions/whir-fp5-proof-parser.json
pnp check research/submissions/whir-fp5-proof-parser.json
pnp check research/submissions/whir-fp5-proof-parser.json --lean
```

For a separately authorized PR, the remaining hosted check is `pnp preflight PR_NUMBER --wait` on its actual head. Platform six-kernel validation, registry/ledger review, signing and submission are **NOT RUN**. The goal used no paid child jobs and made no deployment, PR, signed claim or wallet transaction. [Release handoff evidence][handoff-result]

## Research and code batches

Seven batches settled with 21 accepted items. Parallel code targets had disjoint scopes. Both code waves passed every target check (8/8 and 3/3).

| Batch | One item’s assignment and required result |
| --- | --- |
| `scout` (5) | Scout one source. Return pins, candidates and nearby work. |
| `select` (1) | Rank candidates. Return the choice, runner-up and rationale. |
| `probe` (2) | Probe one candidate. Return code, exits and verdict. |
| `fp5-rebuild` (1) | Rebuild the seed. Return hashes, check exits and controls. |
| `fp5-attack` (1) | Review seed fidelity and novelty. Return findings and evidence. |
| `fp5-certify` (8) | Return one scoped change and its check exits. Seed first, then baseline, policy, witness and prior work in parallel, then candidate, review and handoff. |
| `fp5-release-check` (3) | One target each for locators, handoff and independent replay, in order. Return the revision, digests, checks and exits. |

Episode 5 finished with the following decision (abridged).

```json
{"notes":"The witnessed 64-slot parser lemma and its unsigned draft are ready at 40fc10b02c6f9e8d4b9b077301583187d91f6093. The exact pair passed independent local replay. Global novelty and external intake remain open.","finish":true}
```

## Offline copies

Check the embedded source and draft from the directory containing `report.md`. To extract both verified JSON files, add a new directory name after `report.md` on the first line.

```sh
python3 - report.md <<'PY'
import hashlib
import json
from pathlib import Path
import re
import sys

report = Path(sys.argv[1]).read_text(encoding="utf-8")

def payload(label, language):
    opening = "<!-- " + label + " -->\n" + "`" * 3 + language + "\n"
    body = report.split(opening)[1]
    return re.split(r"^```$", body, maxsplit=1, flags=re.MULTILINE)[0]

source = payload("bundled-lean", "lean")
proof = {"version": 2, "imports": [], "source": source,
         "theorem": "Fp5.fp5_production_parser", "dependencies": []}
proof_bytes = (json.dumps(proof, indent=2, ensure_ascii=False) + "\n").encode()
draft_bytes = payload("unsigned-record", "json").encode()
stem = "whir-fp5-proof-parser"
files = {
    stem + ".json": (proof_bytes, "8cd3472c6c2e91b90e0ffc0712a903fdfa219702be4884557bd58a2743f88109"),
    stem + ".draft.json": (draft_bytes, "fea2580feb6c1c5f6da8b035e35ae47f90bbe945b3f3787eb9a240377d041564"),
}
for name, (content, digest) in files.items():
    if hashlib.sha256(content).hexdigest() != digest:
        raise ValueError(f"{name} digest mismatch")
    print(name, len(content), digest)
if len(sys.argv) == 3:
    out = Path(sys.argv[2])
    out.mkdir()
    for name, (content, _) in files.items():
        (out / name).write_bytes(content)
PY
```

<details>
<summary>Bundled Lean source (28,438 bytes)</summary>

<!-- bundled-lean -->
```lean

namespace Fp5

-- Constants and mask transcribed from MuncleUscles/pq-evm-blueprints
-- 228432a314d98b8da7e27be35ec46505bfd7c094
-- baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol
-- (MIT, pq-evm-blueprints baseline contributors).
abbrev P : Nat := 2130706433
abbrev B : Nat := 2^32
abbrev U : Nat := 2^256
abbrev D : Nat := 0x00ffffff
def bias5 : Nat := 0x00000000000000000000000000ffffff00ffffff00ffffff00ffffff00ffffff
def sign5 : Nat := 0x0000000000000000000000008000000080000000800000008000000080000000

def lane (w j : Nat) : Nat := w / B^j % B
def mask (w : Nat) : Nat := (w &&& sign5) ||| (((w + bias5) % U) &&& sign5)

private theorem sign_support (i : Nat) :
    sign5.testBit i = true ↔ ∃ j < 5, i = 32*j+31 := by
  have hs : sign5 = (2^31 ||| 2^63 ||| 2^95 ||| 2^127 ||| 2^159) := by decide
  rw [hs]
  simp only [Nat.testBit_or, Nat.testBit_two_pow, Bool.or_eq_true, decide_eq_true_eq]
  constructor
  · intro h
    rcases h with (((h | h) | h) | h) | h
    · exact ⟨0, by decide, by omega⟩
    · exact ⟨1, by decide, by omega⟩
    · exact ⟨2, by decide, by omega⟩
    · exact ⟨3, by decide, by omega⟩
    · exact ⟨4, by decide, by omega⟩
  · rintro ⟨j, hj, hi⟩
    omega

private theorem masked_zero (w : Nat) :
    w &&& sign5 = 0 ↔ ∀ j < 5, w.testBit (32*j+31) = false := by
  rw [Nat.eq_iff_testBit_eq]
  simp only [Nat.testBit_and, Nat.zero_testBit]
  constructor
  · intro h j hj
    have hs := (sign_support _).2 ⟨j, hj, rfl⟩
    simpa [hs] using h (32*j+31)
  · intro h i
    cases hs : sign5.testBit i
    · simp
    · obtain ⟨j, hj, rfl⟩ := (sign_support i).1 hs
      simp [h j hj]

private theorem lane_sign (w j : Nat) :
    w.testBit (32*j+31) = false ↔ lane w j < 2^31 := by
  have hp : B^j = 2^(32*j) := by rw [Nat.pow_mul]
  have hb : (lane w j).testBit 31 = w.testBit (32*j+31) := by
    unfold lane
    rw [Nat.testBit_mod_two_pow, hp, Nat.testBit_div_two_pow]
    simp [Nat.add_comm]
  rw [← hb]
  constructor
  · intro h
    have hlt : lane w j < 2^32 := Nat.mod_lt _ (by decide)
    by_cases hn : lane w j < 2^31
    · exact hn
    · have htrue : (lane w j).testBit 31 = true :=
        Nat.testBit_of_two_pow_le_and_two_pow_add_one_gt (by omega) hlt
      simp [h] at htrue
  · exact Nat.testBit_lt_two_pow

private theorem lane_succ (w j : Nat) : lane w (j+1) = lane (w / B) j := by
  simp only [lane, Nat.div_div_eq_div_mul, Nat.pow_succ']

private def repeatBias : Nat → Nat
  | 0 => 0
  | n+1 => D + B * repeatBias n

-- Low sign bits clear imply that bias addition can be divided lane by lane.
private theorem lane_bias (n w : Nat)
    (h : ∀ j < n, lane w j < 2^31) (j : Nat) (hj : j < n) :
    lane (w + repeatBias n) j = lane w j + D := by
  induction n generalizing w j with
  | zero => omega
  | succ n ih =>
    have h0 : w % B < 2^31 := by simpa [lane] using h 0 (by omega)
    have hcarry : w % B + D < B := by
      simp only [B, D] at *
      omega
    have he : w + repeatBias (n+1) = (w % B + D) + B * (w / B + repeatBias n) := by
      have hw := Nat.mod_add_div w B
      simp only [repeatBias, Nat.mul_add, B, D] at *
      omega
    cases j with
    | zero =>
      simp only [he, lane, Nat.pow_zero, Nat.div_one, Nat.add_mul_mod_self_left]
      exact Nat.mod_eq_of_lt hcarry
    | succ j =>
      rw [lane_succ, he, Nat.add_mul_div_left _ _ (by decide),
        Nat.div_eq_of_lt hcarry, Nat.zero_add, lane_succ]
      exact ih (w / B) (fun k hk => lane_succ w k ▸ h (k+1) (by omega)) j (by omega)

theorem mask_iff (w : Nat) : mask w = 0 ↔ ∀ j < 5, lane w j < P := by
  have hb : bias5 = repeatBias 5 := by decide
  rw [mask, Nat.or_eq_zero_iff, masked_zero, masked_zero]
  have wrapped (j : Nat) (hj : j < 5) :
      ((w+bias5)%U).testBit (32*j+31) = (w+bias5).testBit (32*j+31) := by
    unfold U
    rw [Nat.testBit_mod_two_pow]
    have hi : 32*j+31 < 256 := by omega
    simp [hi]
  constructor
  · rintro ⟨raw, biased⟩ j hj
    have h k hk := (lane_sign w k).1 (raw k hk)
    have ht := biased j hj
    rw [wrapped j hj, lane_sign, hb, lane_bias 5 w h j hj] at ht
    simp only [P, D] at *
    omega
  · intro canonical
    have h (j : Nat) (hj : j < 5) : lane w j < 2^31 := by
      have := canonical j hj
      simp only [P] at *
      omega
    refine ⟨fun j hj => (lane_sign w j).2 (h j hj), ?_⟩
    intro j hj
    rw [wrapped j hj, lane_sign, hb, lane_bias 5 w h j hj]
    have := canonical j hj
    simp only [P, D] at *
    omega

theorem fp5_mask_iff (u : Nat) :
    mask (u >>> 96) = 0 ↔ ∀ j < 5, lane (u / 2^96) j < P := by
  rw [Nat.shiftRight_eq_div_pow]
  exact mask_iff _

end Fp5


namespace Fp5

abbrev Bytes := Nat → UInt8

def calldata (a : List UInt8) : Bytes := fun i => a[i]?.getD 0

def be (bytes : Bytes) (ptr n : Nat) : Nat :=
  Nat.rec (motive := fun _ => Nat → Nat)
    (fun _ => 0)
    (fun i tail p => (bytes p).toNat * 256^i + tail (p+1))
    n ptr

@[simp] theorem be_zero (bytes : Bytes) (ptr : Nat) : be bytes ptr 0 = 0 := rfl

theorem be_succ (bytes : Bytes) (ptr n : Nat) :
    be bytes ptr (n+1) = (bytes ptr).toNat * 256^n + be bytes (ptr+1) n := rfl

theorem be_congr (x y : Bytes) (ptr n : Nat)
    (h : ∀ i, ptr ≤ i → i < ptr+n → x i = y i) : be x ptr n = be y ptr n := by
  induction n generalizing ptr with
  | zero => rfl
  | succ n ih =>
    rw [be_succ, be_succ, h ptr (by omega) (by omega), ih (ptr+1)]
    intro i hl hr
    exact h i (by omega) (by omega)

theorem be_bound (bytes : Bytes) (ptr n : Nat) : be bytes ptr n < 256^n := by
  induction n generalizing ptr with
  | zero => simp
  | succ n ih =>
    have hbyte : (bytes ptr).toNat + 1 ≤ 256 := (bytes ptr).toFin.isLt
    have h := ih (ptr+1)
    calc
      be bytes ptr (n+1) < ((bytes ptr).toNat + 1) * 256^n := by
        rw [be_succ, Nat.add_mul, Nat.one_mul]
        omega
      _ ≤ 256 * 256^n := Nat.mul_le_mul_right _ hbyte
      _ = 256^(n+1) := (Nat.pow_succ' ..).symm

theorem be_split (bytes : Bytes) (ptr m n : Nat) :
    be bytes ptr (m+n) = be bytes ptr m * 256^n + be bytes (ptr+m) n := by
  induction m generalizing ptr with
  | zero => simp
  | succ m ih =>
    rw [show m+1+n = (m+n)+1 by omega, be_succ, be_succ, ih (ptr+1),
      Nat.pow_add, ← Nat.mul_assoc, Nat.add_mul, Nat.add_assoc]
    simp only [Nat.add_assoc, Nat.add_comm 1 m]

-- SHR(96, CALLDATALOAD/ MLOAD) at the pinned Solidity source extracts the
-- first 20 bytes, even if the last 12 bytes differ. See Fp5Lanes for the pin.
def loadWord (bytes : Bytes) (ptr : Nat) : Nat := be bytes ptr 32 >>> 96

theorem loadWord_eq (bytes : Bytes) (ptr : Nat) : loadWord bytes ptr = be bytes ptr 20 := by
  have h := be_bound bytes (ptr+20) 12
  unfold loadWord
  rw [Nat.shiftRight_eq_div_pow, show 32 = 20+12 by decide, be_split,
    show (2:Nat)^96 = 256^12 by decide, Nat.add_comm,
    Nat.add_mul_div_right _ _ (by decide), Nat.div_eq_of_lt h, Nat.zero_add]

theorem loadWord_congr (x y : Bytes) (ptr : Nat)
    (h : ∀ i, ptr ≤ i → i < ptr+20 → x i = y i) :
    loadWord x ptr = loadWord y ptr := by
  simpa only [loadWord_eq] using be_congr x y ptr 20 h

theorem lane_be (bytes : Bytes) (ptr j : Nat) (hj : j < 5) :
    lane (be bytes ptr 20) j = be bytes (ptr+(16-4*j)) 4 := by
  let pre := 16-4*j
  let post := 4*j
  have hlen : 20 = (pre+4)+post := by dsimp [pre, post]; omega
  have hradix : B^j = 256^post := by
    change (2^32)^j = (256:Nat)^(4*j)
    rw [Nat.pow_mul]
  have hpost := be_bound bytes (ptr+(pre+4)) post
  have hlimb : be bytes (ptr+pre) 4 < B := be_bound bytes (ptr+pre) 4
  unfold lane
  rw [hradix, hlen, be_split bytes ptr (pre+4) post, Nat.add_comm,
    Nat.add_mul_div_right _ _ (Nat.pow_pos (by decide)), Nat.div_eq_of_lt hpost, Nat.zero_add,
    be_split bytes ptr pre 4, Nat.add_comm, Nat.add_mul_mod_self_right, Nat.mod_eq_of_lt hlimb]

def copyBytes (mem src : Bytes) (dst start count : Nat) : Bytes :=
  fun i => if dst ≤ i ∧ i < dst+count then src (start+(i-dst)) else mem i

def storeWord (mem : Bytes) (dst word : Nat) : Bytes :=
  fun i => if dst ≤ i ∧ i < dst+32
           then UInt8.ofNat (word / 256^(31-(i-dst)))
           else mem i

theorem storeWord_outside (mem : Bytes) (dst word i : Nat)
    (h : i < dst ∨ dst+32 ≤ i) : storeWord mem dst word i = mem i := by
  unfold storeWord
  split
  · omega
  · rfl

theorem loadWord_copy (mem src : Bytes) (dst start count off : Nat)
    (h : off+20 ≤ count) :
    loadWord (copyBytes mem src dst start count) (dst+off) = be src (start+off) 20 := by
  rw [loadWord_eq]
  let translated : Bytes := fun i => src (start+(i-dst))
  have hmem : be (copyBytes mem src dst start count) (dst+off) 20 =
      be translated (dst+off) 20 := by
    apply be_congr
    intro i hlo hhi
    have hin : dst ≤ i ∧ i < dst+count := by omega
    simp [copyBytes, hin, translated]
  rw [hmem]
  have translate (p n : Nat) (hp : dst ≤ p) :
      be translated p n = be src (start+(p-dst)) n := by
    induction n generalizing p with
    | zero => rfl
    | succ n ih =>
      rw [be_succ, be_succ, ih (p+1) (by omega)]
      have he : start+(p+1-dst) = start+(p-dst)+1 := by omega
      simp only [translated, he]
  simpa using translate (dst+off) 20 (by omega)


theorem decode_be_byte (data : Bytes) (ptr n j : Nat) (hj : j < n) :
    UInt8.ofNat (be data ptr n / 256^(n-1-j)) = data (ptr+j) := by
  let post := n-1-j
  have hn : n = (j+1)+post := by dsimp [post]; omega
  have hpost := be_bound data (ptr+(j+1)) post
  change UInt8.ofNat (be data ptr n / 256^post) = data (ptr+j)
  have hword : be data ptr n = be data ptr (j+1) * 256^post + be data (ptr+(j+1)) post :=
    hn ▸ be_split data ptr (j+1) post
  rw [hword, Nat.add_comm, Nat.add_mul_div_right _ _ (Nat.pow_pos (by decide)),
    Nat.div_eq_of_lt hpost, Nat.zero_add, be_split data ptr j 1]
  apply UInt8.toNat_inj.1
  simp [be_succ, Nat.add_comm]

end Fp5


namespace Fp5

def canonical (bytes : Bytes) (ptr : Nat) : Prop :=
  ∀ j : Fin 5, be bytes (ptr+(16-4*j.val)) 4 < P

theorem word_canonical (bytes : Bytes) (ptr : Nat) :
    mask (be bytes ptr 20) = 0 ↔ canonical bytes ptr := by
  rw [mask_iff]
  unfold canonical
  exact ⟨fun h j => lane_be bytes ptr j.val j.isLt ▸ h j.val j.isLt,
         fun h j hj => (lane_be bytes ptr j hj).symm ▸ h ⟨j, hj⟩⟩

instance (bytes : Bytes) (ptr : Nat) : Decidable (canonical bytes ptr) :=
  Nat.decidableForallFin (fun j : Fin 5 => be bytes (ptr+(16-4*j.val)) 4 < P)

-- Pinned readFp5 (w, nextPtr, good); both unassigned returns start at zero.
def readFp5 (a : List UInt8) (ptr endPtr : Nat) : Nat × Nat × Nat :=
  let nextPtr := (ptr+20) % U
  if nextPtr > endPtr then (0, nextPtr, 0)
  else
    let w := loadWord (calldata a) ptr
    (w, nextPtr, if mask w = 0 then 1 else 0)

def referenceRead (bytes : Bytes) (ptr endPtr : Nat) : Nat × Nat × Nat :=
  if ptr+20 > endPtr then (0, ptr+20, 0)
  else (be bytes ptr 20, ptr+20, if canonical bytes ptr then 1 else 0)

theorem readFp5_spec (a : List UInt8) (ptr endPtr : Nat) (hwrap : ptr+20 < U) :
    readFp5 a ptr endPtr = referenceRead (calldata a) ptr endPtr := by
  simp only [readFp5, referenceRead, Nat.mod_eq_of_lt hwrap, loadWord_eq, word_canonical]

theorem readFp5_suffix (a b : List UInt8) (ptr endPtr : Nat) (hwrap : ptr+20 < U)
    (h : ∀ i, ptr ≤ i → i < ptr+20 → calldata a i = calldata b i) :
    readFp5 a ptr endPtr = readFp5 b ptr endPtr := by
  simp only [readFp5, Nat.mod_eq_of_lt hwrap, loadWord_congr _ _ _ h]

end Fp5


namespace Fp5

-- Parser loops of LeanPcs8288Verifier.sol at the pin in Fp5Lanes.
-- The production profiles have the same coefficient count and layout.
abbrev Block := Fin 3

def Block.leaf : Block := 0
def Block.demoCoefficients : Block := 1
def Block.productionCoefficients : Block := 2

def Block.count (b : Block) : Nat :=
  if b = Block.leaf then 16 else if b = Block.demoCoefficients then 1 else 64

def Block.src (b : Block) : Nat := if b = Block.leaf then 0x100 else 0x5e20

def Block.dst (b : Block) : Nat := if b = Block.leaf then 0x240 else 0x5600

def Block.bytes (b : Block) : Nat := 20*b.count

theorem Block.separation (b : Block) :
    b.src+b.bytes ≤ b.dst ∨ b.dst+32*b.count ≤ b.src := by
  revert b
  decide

-- Only the values of the pre-loop Yul writes are parameters. Hashing and
-- query-index generation are outside the parser-block claim.
structure Setup where
  q : Nat
  queryIndex : Nat
  leafHash : Nat
  oldTranscript : Nat
  newTranscript : Nat

def prepare (b : Block) (setup : Setup) (mem data : Bytes) (ptr : Nat) : Bytes :=
  if b = Block.leaf then
    let mem := copyBytes mem data b.src ptr b.bytes
    let mem := storeWord mem (0x3800+32*setup.q) setup.queryIndex
    storeWord mem (0x4200+32*setup.q) setup.leafHash
  else
    let mem := storeWord mem 0x5e00 setup.oldTranscript
    let mem := copyBytes mem data b.src ptr b.bytes
    storeWord mem 0x860 setup.newTranscript

private theorem prepare_copied (b : Block) (setup : Setup) (mem data : Bytes)
    (ptr p : Nat) (hl : b.src ≤ p) (hr : p < b.src+b.bytes) :
    prepare b setup mem data ptr p = copyBytes mem data b.src ptr b.bytes p := by
  by_cases hb : b = Block.leaf
  · have hlo : 0x100 ≤ p := by simpa [Block.src, hb] using hl
    have hhi : p < 0x100+320 := by simpa [Block.src, Block.bytes, Block.count, hb] using hr
    simp only [prepare, hb, ↓reduceIte]
    rw [storeWord_outside _ _ _ _ (by omega), storeWord_outside _ _ _ _ (by omega)]
  · have hlo : 0x5e20 ≤ p := by simpa [Block.src, hb] using hl
    simp only [prepare, hb, ↓reduceIte]
    rw [storeWord_outside _ _ _ _ (by omega)]
    simp [copyBytes, hl, hr]

def Copied (b : Block) (mem data : Bytes) (ptr : Nat) : Prop :=
  ∀ p, b.src ≤ p → p < b.src+b.bytes → mem p = data (ptr+(p-b.src))

private theorem prepare_preserves (b : Block) (setup : Setup) (mem data : Bytes)
    (ptr : Nat) : Copied b (prepare b setup mem data ptr) data ptr := by
  intro p hl hr
  rw [prepare_copied b setup mem data ptr p hl hr]
  simp [copyBytes, hl, hr]

theorem store_preserves (b : Block) (mem data : Bytes) (ptr i w : Nat)
    (hi : i < b.count) (h : Copied b mem data ptr) :
    Copied b (storeWord mem (b.dst+32*i) w) data ptr := by
  intro p hl hr
  rw [storeWord_outside _ _ _ _ ?_, h p hl hr]
  rcases b.separation with hsep | hsep <;> omega

theorem block_load (b : Block) (mem data : Bytes) (ptr i : Nat)
    (hi : i < b.count) (h : Copied b mem data ptr) :
    loadWord mem (b.src+20*i) = be data (ptr+20*i) 20 := by
  have hoff : 20*i+20 ≤ b.bytes := by unfold Block.bytes; omega
  rw [← loadWord_copy mem data b.src ptr b.bytes (20*i) hoff]
  apply loadWord_congr
  intro p hl hr
  have hstart : b.src ≤ p := by omega
  have hend : p < b.src+b.bytes := by omega
  rw [h p hstart hend]
  simp [copyBytes, hstart, hend]

def scan (b : Block) (n i : Nat) (mem : Bytes) : Option (List Nat × Bytes) :=
  Nat.rec (motive := fun _ => Nat → Bytes → Option (List Nat × Bytes))
    (fun _ m => some ([], m))
    (fun _ remaining idx m =>
      let w := loadWord m (b.src+20*idx)
      if mask w = 0 then
        (remaining (idx+1) (storeWord m (b.dst+32*idx) w)).map (fun r => (w::r.1, r.2))
      else none)
    n i mem

@[simp] theorem scan_zero (b : Block) (i : Nat) (mem : Bytes) :
    scan b 0 i mem = some ([], mem) := rfl

theorem scan_succ (b : Block) (n i : Nat) (mem : Bytes) :
    scan b (n+1) i mem =
      let w := loadWord mem (b.src+20*i)
      if mask w = 0 then
        (scan b n (i+1) (storeWord mem (b.dst+32*i) w)).map (fun r => (w::r.1, r.2))
      else none := rfl

def expected (b : Block) (data : Bytes) (ptr : Nat) : Nat → Nat → Bytes → List Nat × Bytes
  | 0, _, mem => ([], mem)
  | n+1, i, mem =>
    let w := be data (ptr+20*i) 20
    let (ws, out) := expected b data ptr n (i+1) (storeWord mem (b.dst+32*i) w)
    (w::ws, out)

def ValidSlots (data : Bytes) (ptr i n : Nat) : Prop :=
  ∀ s : Fin n, canonical data (ptr+20*(i+s.val))

instance (data : Bytes) (ptr i n : Nat) : Decidable (ValidSlots data ptr i n) := by
  unfold ValidSlots
  infer_instance

private theorem validSlots_succ (data : Bytes) (ptr i n : Nat) :
    ValidSlots data ptr i (n+1) ↔ canonical data (ptr+20*i) ∧ ValidSlots data ptr (i+1) n := by
  constructor
  · intro h
    refine ⟨?_, ?_⟩
    · simpa using h ⟨0, by omega⟩
    · intro s
      have hh := h s.succ
      simpa only [Fin.val_succ, Nat.add_assoc, Nat.add_comm s.val 1] using hh
  · rintro ⟨h0, hs⟩ ⟨s, hsn⟩
    cases s with
    | zero => simpa
    | succ s =>
      have hh := hs ⟨s, by omega⟩
      simpa only [Nat.succ_eq_add_one, Nat.add_assoc, Nat.add_comm s 1] using hh

theorem scan_spec (b : Block) (data : Bytes) (ptr n i : Nat) (mem : Bytes)
    (hn : i+n ≤ b.count) (h : Copied b mem data ptr) :
    scan b n i mem =
      if ValidSlots data ptr i n then some (expected b data ptr n i mem) else none := by
  induction n generalizing i mem with
  | zero =>
    have hv : ValidSlots data ptr i 0 := fun s => Fin.elim0 s
    simp [expected, hv]
  | succ n ih =>
    have hi : i < b.count := by omega
    simp only [scan_succ, block_load b mem data ptr i hi h, word_canonical]
    by_cases hw : canonical data (ptr+20*i)
    · rw [ite_eq_left hw, ih _ _ (by omega) (store_preserves b mem data ptr i _ hi h)]
      simp only [validSlots_succ, hw, true_and, expected]
      split <;> rfl
    · rw [ite_eq_right hw, ite_eq_right]
      intro hv
      exact hw ((validSlots_succ data ptr i n).1 hv).1

structure BlockResult where
  words : List Nat
  memory : Bytes
  nextPtr : Nat

def parseBlock (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8)
    (ptr endPtr : Nat) : Option BlockResult :=
  let nextPtr := (ptr+b.bytes) % U
  if nextPtr > endPtr then none
  else (scan b b.count 0 (prepare b setup mem (calldata a) ptr)).map
    (fun (words, out) => ⟨words, out, nextPtr⟩)

def referenceBlock (b : Block) (setup : Setup) (mem data : Bytes)
    (ptr endPtr : Nat) : Option BlockResult :=
  if ptr+b.bytes ≤ endPtr ∧ ValidSlots data ptr 0 b.count then
    let (ws, out) := expected b data ptr b.count 0 (prepare b setup mem data ptr)
    some ⟨ws, out, ptr+b.bytes⟩
  else none

theorem parseBlock_spec (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8)
    (ptr endPtr : Nat) (hwrap : ptr+b.bytes < U) :
    parseBlock b setup mem a ptr endPtr = referenceBlock b setup mem (calldata a) ptr endPtr := by
  unfold parseBlock referenceBlock
  rw [Nat.mod_eq_of_lt hwrap]
  by_cases hb : ptr+b.bytes ≤ endPtr
  · simp only [Nat.not_lt.mpr hb, ↓reduceIte, hb, true_and]
    rw [scan_spec b (calldata a) ptr b.count 0 _ (by simp) (prepare_preserves b setup mem (calldata a) ptr)]
    split <;> rfl
  · have hb' : endPtr < ptr+b.bytes := by omega
    simp [hb, hb']

theorem parseBlock_pass (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8)
    (ptr endPtr : Nat) (hwrap : ptr+b.bytes < U) :
    (parseBlock b setup mem a ptr endPtr).isSome = true ↔
      ptr+b.bytes ≤ endPtr ∧ ∀ s : Fin b.count, canonical (calldata a) (ptr+20*s.val) := by
  rw [parseBlock_spec b setup mem a ptr endPtr hwrap, referenceBlock]
  simp only [ValidSlots, Nat.zero_add]
  split <;> simp_all


theorem expected_words (b : Block) (data : Bytes) (ptr n i : Nat) (mem : Bytes) :
    (expected b data ptr n i mem).1 =
      (List.range' i n).map (fun s => be data (ptr+20*s) 20) := by
  induction n generalizing i mem with
  | zero => rfl
  | succ n ih =>
    simp only [expected, List.range'_succ, List.map_cons]
    rw [← ih (i+1)]

theorem expected_preserves_before (b : Block) (data : Bytes) (ptr n i : Nat) (mem : Bytes)
    (p : Nat) (hp : p < b.dst+32*i) : (expected b data ptr n i mem).2 p = mem p := by
  induction n generalizing i mem with
  | zero => rfl
  | succ n ih =>
    change (expected b data ptr n (i+1)
      (storeWord mem (b.dst+32*i) (be data (ptr+20*i) 20))).2 p = mem p
    rw [ih (i+1) _ (by omega)]
    exact storeWord_outside _ _ _ _ (Or.inl hp)

theorem expected_memory (b : Block) (data : Bytes) (ptr n i : Nat) (mem : Bytes)
    (s k : Nat) (hs : s < n) (hk : k < 32) :
    (expected b data ptr n i mem).2 (b.dst+32*(i+s)+k) =
      UInt8.ofNat (be data (ptr+20*(i+s)) 20 / 256^(31-k)) := by
  induction n generalizing i mem s with
  | zero => omega
  | succ n ih =>
    change (expected b data ptr n (i+1)
      (storeWord mem (b.dst+32*i) (be data (ptr+20*i) 20))).2 _ = _
    cases s with
    | zero =>
      simp only [Nat.add_zero]
      rw [expected_preserves_before _ _ _ _ _ _ _ (by omega)]
      simp [storeWord, hk]
    | succ s =>
      simpa only [Nat.succ_eq_add_one, Nat.add_assoc, Nat.add_comm s 1] using
        ih (i+1) (storeWord mem (b.dst+32*i) (be data (ptr+20*i) 20)) s (by omega)

theorem leading_store_zero (data : Bytes) (ptr k : Nat) (hk : k < 12) :
    UInt8.ofNat (be data ptr 20 / 256^(31-k)) = 0 := by
  have hb := be_bound data ptr 20
  have hpow : (256:Nat)^20 ≤ 256^(31-k) :=
    Nat.pow_le_pow_right (by decide) (by omega)
  rw [Nat.div_eq_of_lt (Nat.lt_of_lt_of_le hb hpow)]
  rfl

theorem parseBlock_output (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8)
    (ptr endPtr : Nat) (hwrap : ptr+b.bytes < U) (out : BlockResult)
    (h : parseBlock b setup mem a ptr endPtr = some out) :
    out.nextPtr = ptr+b.bytes ∧
    out.words = (List.range' 0 b.count).map (fun s => be (calldata a) (ptr+20*s) 20) ∧
    ∀ s < b.count, ∀ k < 32, out.memory (b.dst+32*s+k) =
      UInt8.ofNat (be (calldata a) (ptr+20*s) 20 / 256^(31-k)) := by
  rw [parseBlock_spec b setup mem a ptr endPtr hwrap, referenceBlock] at h
  split at h
  · have hh := Option.some.inj h
    cases hh
    refine ⟨rfl, expected_words .., ?_⟩
    intro s hs k hk
    simpa using expected_memory b (calldata a) ptr b.count 0
      (prepare b setup mem (calldata a) ptr) s k hs hk
  · contradiction

end Fp5


namespace Fp5

def MaskContract : Prop :=
  ∀ u : Nat, u < U → (mask (u >>> 96) = 0 ↔ ∀ j < 5, lane (u / 2^96) j < P)

def ReadContract : Prop :=
  ∀ (a : List UInt8) (ptr endPtr : Nat),
    ptr ≤ endPtr → endPtr ≤ a.length → a.length < U → ptr+20 < U →
    readFp5 a ptr endPtr = referenceRead (calldata a) ptr endPtr ∧
    ∀ b : List UInt8,
      (∀ i, ptr ≤ i → i < ptr+20 → calldata a i = calldata b i) →
      readFp5 a ptr endPtr = readFp5 b ptr endPtr

def BlockContract : Prop :=
  ∀ (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8) (ptr endPtr : Nat),
    setup.q < 56 → ptr ≤ endPtr → endPtr ≤ a.length → a.length < U → ptr+b.bytes < U →
    ((parseBlock b setup mem a ptr endPtr).isSome = true ↔
      ptr+b.bytes ≤ endPtr ∧ ∀ s : Fin b.count, canonical (calldata a) (ptr+20*s.val)) ∧
    ∀ out, parseBlock b setup mem a ptr endPtr = some out →
      out.nextPtr = ptr+b.bytes ∧
      out.words = (List.range' 0 b.count).map (fun s => be (calldata a) (ptr+20*s) 20) ∧
      ∀ s < b.count, ∀ k < 32, out.memory (b.dst+32*s+k) =
        if k < 12 then 0 else calldata a (ptr+20*s+(k-12))

theorem fp5_parser_certificate : MaskContract ∧ ReadContract ∧ BlockContract := by
  refine ⟨fun u _ => fp5_mask_iff u, ?_, ?_⟩
  · intro a ptr endPtr _ _ _ hwrap
    exact ⟨readFp5_spec a ptr endPtr hwrap, fun b h => readFp5_suffix a b ptr endPtr hwrap h⟩
  · intro b setup mem a ptr endPtr _ _ _ _ hwrap
    refine ⟨parseBlock_pass b setup mem a ptr endPtr hwrap, ?_⟩
    intro out hout
    obtain ⟨hnext, hwords, hmem⟩ := parseBlock_output b setup mem a ptr endPtr hwrap out hout
    refine ⟨hnext, hwords, ?_⟩
    intro s hs k hk
    rw [hmem s hs k hk]
    by_cases h : k < 12
    · simp [h, leading_store_zero (calldata a) (ptr+20*s) k h]
    · have hpost : 31-k = 20-1-(k-12) := by omega
      simp only [h, ↓reduceIte, hpost]
      exact decode_be_byte (calldata a) (ptr+20*s) 20 (k-12) (by omega)

end Fp5



namespace Fp5

-- Non-vacuity witness for Fp5.fp5_parser_certificate (finding F05).
-- Input: ptr = 0, endPtr = 20*N, N*20 zero calldata bytes, q = 0, zero memory.

def zeroSetup : Setup := ⟨0, 0, 0, 0, 0⟩

def zeroMemory : Bytes := fun _ => 0

def zeroCalldata (b : Block) : List UInt8 := List.replicate b.bytes 0

-- Every BlockContract hypothesis holds, the pass condition holds, and parseBlock succeeds.
def BlockWitness (b : Block) (setup : Setup) (mem : Bytes) (a : List UInt8)
    (ptr endPtr : Nat) : Prop :=
  setup.q < 56 ∧ ptr ≤ endPtr ∧ endPtr ≤ a.length ∧ a.length < U ∧ ptr+b.bytes < U ∧
    ptr+b.bytes ≤ endPtr ∧ (∀ s : Fin b.count, canonical (calldata a) (ptr+20*s.val)) ∧
    (parseBlock b setup mem a ptr endPtr).isSome = true

def ParserWitness : Prop :=
  Block.leaf.count = 16 ∧ Block.productionCoefficients.count = 64 ∧
    BlockWitness Block.leaf zeroSetup zeroMemory (zeroCalldata Block.leaf) 0 320 ∧
    BlockWitness Block.productionCoefficients zeroSetup zeroMemory
      (zeroCalldata Block.productionCoefficients) 0 1280

private theorem calldata_replicate_zero (n i : Nat) (hi : i < n) :
    calldata (List.replicate n 0) i = 0 := by
  simp [calldata, hi]

private theorem be_zero_bytes (n ptr : Nat) : be (fun _ => (0 : UInt8)) ptr n = 0 := by
  induction n generalizing ptr with
  | zero => rfl
  | succ n ih => rw [be_succ, ih]; simp

private theorem zero_canonical (n ptr : Nat) (hend : ptr+20 ≤ n) :
    canonical (calldata (List.replicate n 0)) ptr := by
  intro j
  have hlane := be_congr (calldata (List.replicate n 0)) (fun _ => 0)
    (ptr+(16-4*j.val)) 4 (fun i _ hi => calldata_replicate_zero n i (by omega))
  rw [hlane, be_zero_bytes]
  decide

theorem Block.bytes_le (b : Block) : b.bytes ≤ 1280 := by
  revert b
  decide

theorem zero_block_witness (b : Block) :
    BlockWitness b zeroSetup zeroMemory (zeroCalldata b) 0 b.bytes := by
  have hb := b.bytes_le
  have hlen : (zeroCalldata b).length = b.bytes := List.length_replicate ..
  have hwrap : 0+b.bytes < U := by unfold U; omega
  have hcan : ∀ s : Fin b.count, canonical (calldata (zeroCalldata b)) (0+20*s.val) :=
    fun s => zero_canonical _ _ (by
      have hs := s.isLt
      unfold Block.bytes
      omega)
  refine ⟨by decide, Nat.zero_le _, by omega, by unfold U; omega, hwrap,
    by omega, hcan, ?_⟩
  exact (parseBlock_pass b zeroSetup zeroMemory (zeroCalldata b) 0 b.bytes hwrap).2
    ⟨by omega, hcan⟩

theorem parser_witness : ParserWitness :=
  ⟨rfl, rfl, zero_block_witness Block.leaf, zero_block_witness Block.productionCoefficients⟩

theorem fp5_parser_with_witness :
    (MaskContract ∧ ReadContract ∧ BlockContract) ∧ ParserWitness :=
  ⟨fp5_parser_certificate, parser_witness⟩

end Fp5



namespace Fp5

-- Public projection of Fp5.fp5_parser_with_witness (Fp5Certificate.lean, Fp5Witness.lean),
-- which stays in the same artifact and is kernel-checked with it. The full canonical
-- statement (35,697 bytes) exceeds the 32,768-byte Policy v7 cap, so this theorem exports
-- exactly: BlockContract at the N=64 production layout (Block.productionCoefficients,
-- bytes = 1280, dst = 0x5600), with all of its premises and clauses, and the 1280-byte
-- production success witness of ParserWitness. Parser semantics are unchanged.
def ProductionParser : Prop :=
  ∀ (setup : Setup) (mem : Bytes) (a : List UInt8) (ptr endPtr : Nat),
    setup.q < 56 → ptr ≤ endPtr → endPtr ≤ a.length → a.length < U → ptr+1280 < U →
    ((parseBlock Block.productionCoefficients setup mem a ptr endPtr).isSome = true ↔
      ptr+1280 ≤ endPtr ∧ ∀ s : Fin 64, canonical (calldata a) (ptr+20*s.val)) ∧
    ∀ out, parseBlock Block.productionCoefficients setup mem a ptr endPtr = some out →
      out.nextPtr = ptr+1280 ∧
      out.words = (List.range' 0 64).map (fun s => be (calldata a) (ptr+20*s) 20) ∧
      ∀ s < 64, ∀ k < 32, out.memory (0x5600+32*s+k) =
        if k < 12 then 0 else calldata a (ptr+20*s+(k-12))

-- Zero setup and memory, 1280 zero calldata bytes, ptr = 0, endPtr = 1280.
def ProductionWitness : Prop :=
  (parseBlock Block.productionCoefficients ⟨0, 0, 0, 0, 0⟩ (fun _ => 0)
    (List.replicate 1280 0) 0 1280).isSome = true

theorem fp5_production_parser : ProductionParser ∧ ProductionWitness :=
  ⟨fun setup mem a ptr endPtr =>
    fp5_parser_with_witness.1.2.2 Block.productionCoefficients setup mem a ptr endPtr,
   fp5_parser_with_witness.2.2.2.2.2.2.2.2.2.2.2⟩

end Fp5

```

</details>

<details>
<summary>Unsigned submission record (7,053 bytes)</summary>

<!-- unsigned-record -->
```json
{
  "schema_version": 3,
  "problem": "pq-evm-blueprints",
  "kind": "lemma",
  "title": "Production KoalaBear5 WHIR proof-word parser: bounds, per-slot canonical mask, stores and final cursor, with an in-kernel success witness",
  "research_direction": "Challenge II-A, expression-level parser lemmas toward W3B.VerifierBytecodeRefinement",
  "claim": "Fp5.fp5_production_parser : Fp5.ProductionParser ∧ Fp5.ProductionWitness. ProductionParser: for every setup, memory, calldata list a and cursors with setup.q < 56, ptr ≤ endPtr ≤ a.length < 2^256 and ptr+1280 < 2^256, parseBlock on the 64-slot final-coefficient layout of the pinned LeanPcs8288Verifier Yul (bounds check first, then per slot the shifted 20-byte load, the SIGN5/BIAS5 mask and the 32-byte store at 0x5600+32*s, then the cursor) returns some result iff ptr+1280 ≤ endPtr and every 4-byte limb of all 64 slots is below p = 2130706433; a successful result has final cursor ptr+1280, the 64 big-endian words in input order, and memory[0x5600+32*s+k] = 0 for k<12 and a[ptr+20*s+k-12] for 12≤k<32. ProductionWitness: parseBlock succeeds on 1280 zero bytes with ptr=0, endPtr=1280, zero setup and memory, checked in the kernel. Both are projections of Fp5.fp5_parser_with_witness : (Fp5.MaskContract ∧ Fp5.ReadContract ∧ Fp5.BlockContract) ∧ Fp5.ParserWitness, which is compiled and checked in the same artifact; the exported statement omits MaskContract, ReadContract, the N=16 leaf and N=1 demo layouts and the 16-slot leaf witness.",
  "novelty": "Unverified beyond the scoped search of 47 advertised PR heads and the research branch. The closest records prove canonical-input arithmetic (#7), lane separation (#11), wire layout (#32, #17) or sampler fibers (#39, #40).",
  "limitations": "Expression-level model of the pinned Yul under the stated cursor bounds; failure is modeled as none (revert). Hash, transcript and query values are parameters. EVM bytecode refinement, verifier soundness, gas and security parameters are outside the statement. The exported canonical statement is 24987 bytes, above the 20000-byte guidance, because the parseBlock definition closure alone renders to about 18.9 kB; the full theorem renders to 35697 bytes, above the 32768-byte cap. The artifact is 29263 bytes, above the 20000-byte bundle guidance, because the seed proof modules it must contain total over 22 kB. Global novelty is unverified.",
  "prior_art": [
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/src/koalabear5.mjs#L339-L344",
      "relationship": "Baseline JS isValidPackedFp5 rejects bits above the 160-bit word and raw or biased sign bits; this lemma proves the shifted Yul predicate equal to five canonical limbs inside the production loop."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/lean/WhirVerifierSpec.lean#L73-L75",
      "relationship": "isCanonicalPackedFp5 states width and lane bounds on words; this lemma connects them to calldata bytes, cursor and stores."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/pull/7",
      "relationship": "Credited limb arithmetic assuming canonical inputs; this parser result establishes those bounds for accepted proof words. #7 supersedes #6."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/pull/11",
      "relationship": "Written sign/bias lane-separation argument for packed add/sub on canonical inputs; here arbitrary incoming words are covered."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/pull/32",
      "relationship": "Wire-layout and vector audit; corroborates the offsets and empirical canonicality on its corpus."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/pull/17",
      "relationship": "Per-query offsets and proof-size equation; whole-proof consumption remains separate from this block lemma."
    },
    {
      "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/pull/40",
      "relationship": "Exact sampleFp5 fibers (after note #39); concerns sampled challenges, not rejection of noncanonical proof bytes."
    }
  ],
  "provenance": {
    "mode": "formalization",
    "sources": [
      {
        "reference": "https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol",
        "authors": [
          "pq-evm-blueprints baseline contributors"
        ],
        "title": "LeanPcs8288Verifier source",
        "relationship": "MIT-licensed pinned contract (SHA-256 7f16f6a2ab3fdbfc4f44374a4a2c29a448acf37f0794e94bf5567c4dbd255e98) supplying every transcribed expression and the vectors.",
        "priority_evidence": "Exact pinned public baseline commit 228432a314d98b8da7e27be35ec46505bfd7c094."
      },
      {
        "reference": "https://raw.githubusercontent.com/MuncleUscles/pq-evm-blueprints/52f35946c5a1660e7734a559e895e88081de3fe0/research/notes/whir-round0-leaf-width-audit.md",
        "authors": [
          "Contributors to pq-evm-blueprints PR #32"
        ],
        "title": "Round-0 leaf width audit",
        "relationship": "Prior wire-layout walker used to cross-check the layout offsets.",
        "priority_evidence": "Final PR #32 research note and immutable research-branch snapshot."
      }
    ],
    "discovery_basis": "Reviewed the pinned source, research branch, nearest open PRs and public track records (https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/2a527f6142e620b41a97f4df84b64868c1518728/docs/PRIOR-WORK.md). Global novelty was not established."
  },
  "evidence": {
    "kind": "formal",
    "artifact_path": "research/artifacts/whir-fp5-proof-parser.json",
    "reproduce": "In the immutable goal checkout https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/tree/2a527f6142e620b41a97f4df84b64868c1518728, from the repository root, run python3 submission/package.py --check. It regenerates the proof artifact (expected SHA-256 8cd3472c6c2e91b90e0ffc0712a903fdfa219702be4884557bd58a2743f88109, 29263 bytes, source 28438 bytes) from proof/*.lean and the draft as committed at that revision (a historical draft without these locators), compares both byte for byte, and runs python3 audit/check.py with Lean 4.36.0 bundled Init: compile with --trust=0, axiom report, six local kernels and the pinned Policy v7 auditor. Then run the trusted platform check on the research PR."
  },
  "dependencies": [],
  "attribution": {
    "contributions": "Baseline contributors and prior PR authors are credited above. The seed credits Codex with the parser transcription and five-module proof; IdentityMD goal workers added the non-vacuity witness, the public production projection and this package."
  }
}
```

</details>

[trunk]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/tree/40fc10b02c6f9e8d4b9b077301583187d91f6093
[public]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Public.lean
[artifact]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/submission/whir-fp5-proof-parser.json
[draft]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/submission/whir-fp5-proof-parser.draft.json
[review]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/review/INDEPENDENT-REVIEW.md#release-handoff-replay
[driver]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/review/recheck.py
[handoff]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/docs/HANDOFF.md
[fidelity]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/docs/SOURCE-REVIEW.md
[witness]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Witness.lean
[cert]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Certificate.lean
[scalar]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Scalar.lean
[blocks]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Blocks.lean
[lanes]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Lanes.lean
[loads]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/proof/Fp5Loads.lean
[coeff]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol#L649-L662
[leaf]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/contracts/LeanPcs8288Verifier.sol#L700-L716
[repro]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/docs/REPRODUCE.md
[prior]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/docs/PRIOR-WORK.md
[notice]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/NOTICE.md
[manifest]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/baseline/data/SHA256SUMS
[predicate]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/src/koalabear5.mjs#L339-L344
[spec]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/lean/WhirVerifierSpec.lean#L73-L75
[benchmark]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/baselines/evm-leanpcs-verifier/BENCHMARK-128BIT.md
[guidance]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/4f1b446e094d7bef895d8a516bb45d6cf30bf3a1/AGENTS.md
[policy]: https://github.com/MuncleUscles/pnp.fun/tree/20d4440eff75def39d638b2137382fc80233df3e
[cli]: https://github.com/MuncleUscles/pnp.fun/blob/20d4440eff75def39d638b2137382fc80233df3e/scripts/open-agent.mjs
[audit]: https://github.com/identity-md-launches/goal-3651-produce-one-original-reproducible/blob/40fc10b02c6f9e8d4b9b077301583187d91f6093/audit/check.py
[lean-release]: https://github.com/leanprover/lean4/releases/tag/v4.36.0
[programme]: https://api.imd.fun/artifacts/75f7d11b97b3ef1efaa37cf67ab6f09f4d8537e7ef85e8c1831174c0fe8639a7
[sig-scout]: https://api.imd.fun/artifacts/7ee1acddab57052d91cc5110c39127e61b15e44b464268a0d669d0240d633aac
[keccak-scout]: https://api.imd.fun/artifacts/f933c550b57fd3cad5e33ce1c715c4401a91c4a80e7c3ba95495d6567863f510
[ve-scout]: https://api.imd.fun/artifacts/6e4d8bacee909120bc7d2ad0af6fcb0e494b5b704ec00c09cb71a2a773048354
[bp-scout]: https://api.imd.fun/artifacts/c313e6f3b72d564cc1f9cec16aa5b99a7abfb147c1a241d1d15bd8d720bff367
[choice]: https://api.imd.fun/artifacts/1ae4605e8a9fb1fbc48ee9e41d88b2db34ed9ae341e32ae001751a88d5033da4
[sidecar]: https://api.imd.fun/artifacts/0bd786d392ec2404cf06a06f4682d2a3660df5e5b19239ee15f5617c476c9c10
[seed]: https://api.imd.fun/artifacts/b1243543c5c1f845cfeabe3b2b795756e4e8cee9319fc31fd61ee9413d507f72
[rebuild]: https://api.imd.fun/artifacts/46a74293b1cff18ab715a0ce6808c267d408630e1984c65178cba58a5ae72527
[challenge]: https://api.imd.fun/artifacts/99676913f941a897846bda67c5f923d6cb57e15f1c00be7281d24b73a5f6b913
[witness-result]: https://api.imd.fun/artifacts/385f38a588b0a233c28445b6dd2b178d239ec6b9f6cad69af7139b3049eda566
[baseline-result]: https://api.imd.fun/artifacts/19d3b5c725eabb98b6db6742857af03b7e288a9eb884697e546f35cf19319d9a
[candidate-result]: https://api.imd.fun/artifacts/dab19afdec0e8080cbe7511ef7cbf2308d2f3f5d2316134629e0f2e0b66a7425
[review-result]: https://api.imd.fun/artifacts/f0db49f40245c535093693a5c4bf46408ed7c0c1485fe42ed2edad14dfd64458
[release-result]: https://api.imd.fun/artifacts/e71450cf3a0b8214a385d63b46258a5551ec8cf40645fe827205895decb17250
[handoff-result]: https://api.imd.fun/artifacts/10b2989e87fa03572970b1d29af5dadb87896cc6f767dff6841155c05686a409
[portable]: https://api.imd.fun/artifacts/22f7d46cd83d6b1e5bcfe7b43ae5c684a493f7c486b64e417bccdb9235504e01
