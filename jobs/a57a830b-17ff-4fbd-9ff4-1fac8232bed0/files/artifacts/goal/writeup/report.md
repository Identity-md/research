| Target | Status | File at trunk [`9473749b`][trunk] | Build result | Axioms printed for selected result | Result to beat | Beaten? | Submission file |
|---|---|---|---|---|---|---|---|
| AF · frame introspection | partial | [lean/AF/PqAccountEipsSpec.lean][af] | [Work 0][b06-work-af], [baseline 0][b06-base-af] | `propext, Classical.choice, Quot.sound` | [E#93][E93] mode-4 layout, [V#83][V83] APPROVE and rollback | No. Interpreter dispatch and gas remain open. | None |
| Q02 · tweak encodings | partial | [lean/Q02/TweakableHashDomainSep.lean][q02] | [Work 0][b06-work-q02] | `propext, Classical.choice, Quot.sound` | [E#61][E61] address and fixed-prefix injectivity | No. Legal addressed calls covered within each scheme. | None |
| SDAG · aggregation DAG | dropped | [lean/SDAG/STATUS.json][sdrop] | [Not run][b01-sdag] | None printed | [S#146][slate] proves the exact S#109 goal | No. Earlier external proof. | None |
| VT · staged duplex | partial | [lean/VT/StagedDuplexTranscript.lean][vt] and [lean/VT/QualifiedSplice.lean][vts] | [Both files 0][b06-work-vt] | `refines` uses `propext, Quot.sound`. `qualifiedSplice` also uses `Classical.choice`. | [V#20][V20] counterexample, [V#44][V44] qualified splice, [V#76][V76] duplex primitives | No. The two proofs use different sponge definitions. | None |
| VW · proof wire format | partial | [lean/VW/WireRefinement.lean][vw] | [Work 0][b06-work-vw] | `propext, Classical.choice, Quot.sound` | [V#48][V48] prefix-freeness, [V#68][V68] reader injectivity | No. Rust correspondence remains open. | None |
| VA · leanSPHINCS verifier | partial | [lean/VA/SphincsVerifierConformance.lean][va] | [Source and bundle 0][b06-work-va], [independent replay 0][b06-base-va] | `propext, Classical.choice, Quot.sound` | [V#80][V80] codec, [V#62][V62] schedule audit | No. Seven cases agree with EthLib. Universal refinement remains open. | [Draft under lean/VA only][vah] |
| K32 · packing width | partial | [lean/K32/K32Exact.lean][k32] and [lean/K32/search/][ksource] | [Lift and fixtures 0][b06-base-k32], [width 51 UNKNOWN][kresults] | `propext, Classical.choice, Quot.sound` for the implication | [K#49][K49] lower bound 51, [K#34][K34] construction at 52 | No. Neither endpoint was eliminated. | None |
| AS · SETCODEFROM | partial | [lean/AS/SetCodeFromSemantics.lean][as] | [Author 0][b06-work-as], [independent check 127](#rebuild-record) | `propext, Classical.choice, Quot.sound` in author's run | [E#23][E23] loaded-hash guard, [V#22][V22] abstract provenance | No. Frame-boundary simulation remains open. | None |
| AR · ECDSA retirement | partial | [lean/AR/IrreversibleEcdsaRetirement.lean][ar] | [Work 0 on older AS][b06-work-ar], [integration not run](#rebuild-record) | `propext, Classical.choice, Quot.sound` | [E#92][E92] retirement in a one-account frame model | No. Reachable futures still use interpreter summaries. | None |

**Eight partial formal results, one dropped target, zero filing-ready proofs.** The delivery is `identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs` at `9473749bb96e51712ab7cdb85847bad329bcd203`. Each file link above resolves to that revision. No complete board proposition qualified for a top-level `research/submissions/<ID>.json`. VA has both a compilable bundle and a review draft, with a recorded size failure. No result from this goal went through the board's six kernels, external review, or filing. [Delivered tree][trunk] · [Wave results][root-1-02] · [VA size measurement][b04-va]

The quoted statements below come from the target repositories. The assigned interpretation, including the Rust comparison, the AS→AR dependency and the two possible K32 conclusions, comes from Part 4 of goal `3cdb32c2`. Times of round-one reads are UTC on 5 December 2026. **Ran** identifies commands evidenced by the workers. The working directory for each `bash lean/…/checks/replay.sh` or `bash research/rebuild/…/baseline/replay.sh` was the goal repository root. Inner compiler commands ran in the pinned workspace described for that target. The quoted output is an excerpt. This write-up inspected the delivered sources, scripts and records and did not rerun Lean. [Work briefs][brief] · [Round-one tree][w1] · [Early results][root-1-01] · [Replay records][root-1-02]

## AF · EIP-8141 frame introspection

> Formalizes EIP-8141 VERIFY/SENDER/DEFAULT frames alongside EIP-8504/8288 mode-4 frames (96*k-byte (0^31 || 0x10, data_hash, pk) triples), FRAMEPARAM, FRAMEDATACOPY, and APPROVE semantics over EthLib.Execution.Evm. [EIPAA.FrameIntrospectionSpec][acct]

`EipAccountSpecs.frameIntrospection_well_formed (c : Ctx) (hv : txValid c.tx)` proves five groups of facts about `step`. They cover copy bounds and memory read-back, rejection of proof-frame reads, admissible frame parameters, decoding and zero-hash substitution of 96-byte rows, and APPROVE's target, scope and payer checks. The transaction supplies the signature hash used for zero-hash substitution. The extension derives payment from balance and sender nonce, debits `maxCost`, translates the draft's wire mode 3 to the board's mode 4, and proves `runFrame_rollback` restores `appr` to its frame-entry value on failure. The comparison at 18:55 found the node open. V#46 previously treated the codec and substitution, E#35 the DEFAULT spoof. E#93 addresses layout and substitution under the same theorem name, E#52 bounds FRAMEDATALOAD observations, and V#83 covers APPROVE scope and rollback in its model. [Proof][af] · [Round-two corrections][b04-af] · [Draft revision][eip8141] · [V#46][V46] · [E#35][E35] · [E#93][E93] · [E#52][E52] · [V#83][V83]

**Ran** `bash lean/AF/checks/replay.sh`. Its scratch project ran `lake build EthLib.Execution.Evm` and `lake env lean --trust=0 Replay.lean` on the source with the inspection commands appended. Output included `OK (artifact status: partial; all stated lemmas checked)`, exit 0. The independent baseline ran `lake env lean --trust=0 PqAccountEipsSpec.lean` after 321 build jobs, with 40 warning lines and zero errors. `frameIntrospection_well_formed`, `evmStep_spec` and `evm_frameDataCopy` printed `[propext, Classical.choice, Quot.sound]`, `runFrame_rollback` and `xapprove_payment` printed `[propext, Quot.sound]`, and `mode_translation` printed `[propext]`. [Work command][af-sh] · [Output][b06-work-af] · [Baseline and axiom log][b06-base-af]

**Before filing.** The independent checks prove why the initial “proved” label was too broad. `view` and `xstep` ignore the EthLib stack and gas, and `evmStep` preserves the underlying stack, gas, state and substate. The extension receives decoded operands separately. The remaining proof must connect all three operations to interpreter dispatch, stack effects and gas charging and show outer atomic-batch rollback after APPROVE across frames. The modeled `maxCost` also omits intrinsic and blob gas. The earlier codec-only lookup in E#28 and a frame-local rollback induction both leave those obligations open. [Independent checks][abchecks] · [Work result][b06-work-af] · [E#28][E28]

## Q02 · Separation of the real tweak encodings

> Proves injective bit-level domain separation across WOTS+C chain, FORS+C leaf/root, XMSS tree node, PRF, and message-randomizer ADRS tweaks in EthLib.Cryptography.Xmss and EthLib.Cryptography.Sphincs so distinct tweaks act on independent compressed-oracle coordinates. [W3C.TweakableHashDomainSep][qboard]

The node supplies prose and a declaration name. At 19:10 the worker dropped it on the strength of the matching name in E#61. Inspection of the eight conjuncts at `072a84c5` reopened it. E#61 recovers address fields, type and fixed-length prefixes. Its later source at `b7055325` still quantifies over generic payloads. E#25 had used a tag unconnected to the hashed input. [First decision][qold] · [Scope audit][b05-q02] · [E#61's selected theorem][q61src] · [E#25][E25]

`Wave3.Qrom.tweakEncoding_injective` proves four conjuncts. Equal XMSS input **lanes** recover the public parameter and the legal addressed call. Equal SPHINCS input **bytes** recover the seed and the legal addressed call. XMSS `schemeSeed` and SPHINCS `PRF_msg` each differ from the addressed inputs in their own scheme. This uses the chain index in the XMSS payload, FORS leaf/node/root/PRF distinctions, bounded packed FORS indices, and bounds on fields narrowed to address words. Extra lemmas give truncation counterexamples when bounds are removed. `Extra.hMsg_wotsEnc_coincide` checks equality of two 84-byte preimages in the modeled domain. The witness concerns input bytes and carries no claim about finding a digest collision. [Source and exact quantifiers][q02] · [Legal domains and exceptions][q02-status] · [Work result][b06-work-q02]

**Ran** `bash lean/Q02/checks/replay.sh`. The script built the pinned EthLib/PolyFun import closure with `lean --trust=0`. In a minimal Lake workspace it invoked `lake env env LEAN_PATH="$LP" lean --trust=0 "$SRC"` on `TweakableHashDomainSep.lean`. The explicit path addressed the read-only Mathlib package layout. Output included `'Wave3.Qrom.tweakEncoding_injective' depends on axioms: [propext, Classical.choice, Quot.sound]`, `'Wave3.Qrom.Extra.hMsg_wotsEnc_coincide' depends on axioms: [propext, Quot.sound]` and `OK: Q02 replay passed`, exit 0. E#61's build was **not run** by this goal. [Replay script][q02-sh] · [Check output][b06-work-q02] · [Audit][b05-q02]

**Before filing.** Specify the legal inputs at the actual callers, finish the lane-to-byte and cross-scheme comparison, and account for unaddressed `PRF_msg` and `H_msg` inputs and the checked exception. In particular the `SCall.wotsEnc` witness uses a 32-byte `Message`. Pinned `verifyWith` calls `layerRoot` on a `Digest`, and the VA transcription uses a 16-byte digest plus a four-byte counter at that site. A reviewer needs a reachability argument before applying the 84-byte example to a verifier execution. The present theorem proves no QROM advantage bound. [Q02 source][q02] · [EthLib caller][vq] · [VA's call domains][va] · [Brief 3][brief]

## VT · Staged duplex transcript

> Importing `pr-7` (`GoalT1`) or `pr-9` (`GoalT3`), lift single-list `trace π sp ops` conformance to **sequential composition of multi-stage verifier programs** (`ops₁ ++ ops₂`: commitment absorption → folding challenge squeeze → PoW `grind` + `sample` check → OOD evaluation absorption, as executed in `WHIR` / Keccak GKR).
>
> Exhibit the concrete cross-stage splice counterexample at `pending.length = 4` where `normalize 0 false (ops₁ ++ ops₂) ≠ normalize 0 false ops₁ ++ normalize 0 false ops₂`, and prove that inserting a mandatory stage-separator `.grind` + `.sample` barrier restores strict compositional injectivity. [VE-4][ve4]

`VT.refines` relates leanVM's `VerifierProgram.run` of one non-final WHIR level through its out-of-domain (OOD) read to a staged interpreter, for every continuation, start state and lawful monad, including a logged permutation. It handles real `absorbNonce`, `powOk`, cached challenges and failed or truncated reads. `refines_whir` specializes the grinding-bits parameter. In the second file `VT.qualifiedSplice` starts two successful traces at a common state and uses a common separator `m`. With `NoSep m` in **both left interiors**, equality of logs and final sponges yields equality of the barrier-closed left normal forms and of the normalized right suffixes. The right suffixes may reuse `m`. `fourPendingCounterexample` exhibits two four-observation left stages, one ending in a sample. Their independent normal forms differ and appending the same barrier makes them equal. The splice file uses the preserved V#7, V#9 and V#44 sources and SHA-256 digests. [Staged theorem][vt] · [Splice theorem][vts] · [Dependency manifest][vtdeps] · [Upstream interpreter][trans]

**Ran** `bash lean/VT/checks/replay.sh`. From leanVM's `formal/Statement` workspace it ran `lake build Statement.Verifier.Transcript Statement.LeanVmVerifier`, then `lake env lean --trust=0` separately on the absolute paths to `lean/VT/StagedDuplexTranscript.lean` and `lean/VT/QualifiedSplice.lean`. Both exited 0. Output included `REPLAY OK (partial result: refines + qualifiedSplice proved separately; their link is not proved)`. `VT.refines` and `VT.refines_whir` printed `[propext, Quot.sound]`, `qualifiedSplice` and `qualifiedSplice_right_reuse` printed `[propext, Classical.choice, Quot.sound]`, and `fourPendingCounterexample` printed `[propext]`. The independent baseline at the earlier SHA built `Statement.Verifier.Lib`, `VT.regressionVectors`, thirteen case checks and the three dependency bundles. Its “absent” finding for the later theorems applies to that earlier file. [Script][vt-sh] · [Work output][b06-work-vt] · [Baseline][b06-base-vt] · [Wave-two build][b04-vt]

**Before filing.** Prove the relation between leanVM's `Sponge` and the dependency bundles' sponge, then state the qualified injectivity result about the actual logged execution. The 19:40 round-one attempt lacked a Lean build. The initial induction failed in round two, and importing full Mathlib to combine the two source files introduced an ambiguous `normalize`. V#20 had already refuted recovery of an arbitrary left stage. V#44 settled the qualified abstract statement, V#76 the primitive boundaries, and V#82 identified flush points. Neither checked file establishes their composition at the runtime boundary. [Work result][b06-work-vt] · [V#20][V20] · [V#44][V44] · [V#76][V76] · [V#82][V82]

## VW · Proof wire format from Lean to Rust

> Formalize concrete byte serialization and streaming parser combinators (`u32LE`, `u64LE`, `KoalaBear` `< p` canonical limb decoding, sumcheck polynomial vectors, and deduplicated Merkle multiproofs) matching `leanVM`'s wire layout, proving streaming prefix-freeness and strict byte-level non-malleability (`parse bytes = some (x, []) → serialize x = bytes`). [VE-5][ve5]

The brief pins the binary-field wire at leanVM `d3228718`. The README's KoalaBear guard describes a different layout. Round one dropped VW at 18:21 because V#48 and V#68 cover Lean reader properties. It reopened when the comparison reached Rust's `Reader`, `read_phase`, `write_phase`, and `Proof::{from_bytes,to_bytes}`. Upstream Lean already shows that re-encoding an accepted byte string reproduces it. [First decision][vwold] · [Wire-format audit][b02-verified-ethereum] · [Pinned Rust source][wire] · [V#48][V48] · [V#68][V68]

`VW.result (H : Hasher)` states two properties of a list-based transcription. Strict acceptance of `b` as `p` implies `toBytes p = b`, and two accepted strings related by prefix must be equal. `readProof_spec` additionally recovers the consumed prefix with the remaining bytes, and `read_append` preserves that remainder under appending. `writer_refines` takes `fromBytes H b = some p` as a premise. The proof thus covers re-encoding a decoded proof. The transcription omits Rust writer assertions and machine-size overflow checks and models words as naturals. [Selected theorem and lemmas][vw] · [Scope and omissions][vw-status]

**Ran** `bash lean/VW/checks/replay.sh`. It concatenated the source and `checks/Appendix.lean` in scratch and invoked direct `lean --trust=0 "$TMP/Replay.lean"` using the pinned packages on `LEAN_PATH`. The Lean fixture reconstructed the 148-byte Rust unit-test case and rejected a trailing byte. Seven declarations had their axioms checked. Output included `VW.result depends on axioms: [propext, Classical.choice, Quot.sound]` and `OK: VW replay passed (partial scope: transcription of wire.rs; see lean/VW/STATUS.json)`, exit 0. [Script][vw-sh] · [Fixture][vwapp] · [Check output][b06-work-vw]

**Before filing.** Prove reader and writer agreement against pinned `LeanVM.Wire` and the Rust implementation, including failure behavior and the `WireDecodable` domain. Preserve the v6 Mathlib-only bundle and record the separate upstream comparison. **Not run for VW** were `lake build LeanVM.Wire.OneEncoding`, `lake build wire-diff`, and `python3 -I scripts/wire-diff.py tests/fixtures/verifier --jobs 4 --random 10 --seed 1 --all-phases`. There is no Rust differential output or recorded `rustc -Vv` for this target. [Brief 6][brief] · [Work record][b06-work-vw] · [Pinned wire implementation][wire]

## VA · leanSPHINCS verifier conformance

> Transcribe `EthLib`'s concrete 32-byte `ADRS` eight-`UInt32` address layout and `verifyWith` hash-call schedule.
>
> Prove **(a)** strict `ADRS` domain-separation injectivity across all hash roles (`H_msg`, `FORS`, `WOTS+C`, and hypertree `fold` steps across `.bottom`, `.middle`, `.top`), **(b)** canonical `Signature` byte-serialization bijection, and **(c)** exact conformance to `Verify.lean`'s constant **`515`-permutation `Keccak-f[1600]` verification bound**. [VE-3][ve3]

The 19:29 read kept this target because the cited prior results covered parts of the request. `VA.result : RoleSeparation ∧ CodecAgreement ∧ VerifyAgreement` is a single theorem over a digest-driven Mathlib transcription. `RoleSeparation` quantifies over inputs satisfying `VerifyRole.HasInput`. The codec proves inversion and exact field slices, with byte boundaries 0, 16, 4,240, 5,396, 6,552 and 7,740. For every model hash function, key, message and signature, `VerifyAgreement` gives the trace cost for its exit. The bottom, middle and top codeword failures cost respectively **268/271**, **342/352**, **416/433** hash calls/permutations. Completion, including a final root mismatch, costs **491/515**. This gives a formal account of early exits that the V#19 and V#62 notes discuss. V#80 addresses the codec alone. V#25's fixed-shape model omitted the codec and failed to use the digest to select indices. [Theorem][va] · [Replay values][varep] · [V#19][V19] · [V#62][V62] · [V#80][V80] · [V#25][V25]

**Ran** `bash lean/VA/checks/replay.sh` on the standalone proof with inspection lines and on the reconstructed, namespaced bundle using direct `lean --trust=0 "$TMP/Check.lean"` and `lean --trust=0 "$TMP/Packaged.lean"` with the pinned packages. The independent baseline ran the Lake equivalent, `lake env lean --trust=0`, on both forms and audited 350 declarations, including 117 theorems. Both `VA.result` and `B_4a5023e314594cc2b3b98ebf04e55f08c14993ee95b1eba6043584732a7edd8b.VA.result` printed `[propext, Classical.choice, Quot.sound]`. Output included `replay OK (PARTIAL proof: Mathlib-only transcription, canonical size cap unmet)`, exit 0. Round two's exit 127, `lake: command not found`, concerned that run only. [Work command][va-sh] · [Work output][b06-work-va] · [Independent build][b06-base-va] · [Earlier build failure][b04-va]

The independent baseline compiled EthLib's serialization import closure and matched **7/7** cases, covering ordered queries, acceptance and costs. It also ran `cargo fetch --locked` followed by `cargo test --locked --offline -p lean_sphincs --test lean_sphincs verify_matches_ethlib` in pinned leanVM. The named test passed. The cold offline attempt had lacked `tikv-jemallocator`. The separate work replay did **not** run the EthLib differential test. [Independent Lean and Rust outputs][b06-base-va] · [Seven cases][varep] · [Original differential run][b01-va] · [Work replay][b06-work-va]

**Before filing.** Prove that each emitted EthLib query belongs to its claimed role, that all legal inputs give the same ordered queries and acceptance, and that codec fields and rejection transport in both directions. The 27,404-byte v2 artifact fits the raw artifact cap. The pinned canonical renderer expanded its selected proposition and reachable definitions to **520,369 bytes** against a **32,768-byte** limit. That measurement is inherited from the earlier run. The independent baseline rebuilt the bundle and did **not** rerun the renderer. The theorem needs a smaller rendering that preserves all three conjuncts. [Renderer result and limits][b04-va] · [Bundle][vap] · [Nested review draft][vah] · [EthLib verifier][vq]

## K32 · The exact 32-channel packing width

> **Upper-bound rung:** Construct a verified `PolyRMFE 32 d` for **`d ≤ 51`** (or beat `2k − 12` at `k = 64`, i.e., `PolyRMFE 64 d` for `d ≤ 115`); **or**
>
> **Lower-bound rung:** Prove unconditionally **`¬ PolyRMFE 32 50`** or **`¬ PolyRMFE 32 51`** (closing `d*(32) = 52` completely across *all* linear encoders/decoders!), or prove a sharp asymptotic / infinite-family lower bound on `d*(k)`. [W2-K1, Frontier 1][kboard]

For the assigned `k = 32` rung, K#34 constructs a GF(2)-linear packing at width 52 using linked Chinese remaindering. K#49 proves `5k ≤ 3d + 8`. At `k = 32`, width 50 would require `160 ≤ 158`, while width 51 requires `160 ≤ 161`. Thus **`51 ≤ d*(32) ≤ 52`**. The round-one 18:41 read and subsequent comparisons with K#102 and K#122 found no 51-width resolution. The `[50,52]` in the older README headline predates K#49. [K#34][K34] · [K#49][K49] · [K#102][K102] · [K#122][K122] · [Rebuild and bracket][b06-base-k32]

The delivered theorem is `K32Exact.result : ∀ masks cols : List ℕ, check 32 51 masks cols = true → PolyRMFE 32 51`. `PolyRMFE` copies the pinned `Keccak.PolyRMFE` definition. Its linear decoder recovers the coordinatewise product from the **unreduced** polynomial product. The lift takes 32 encoder masks below `2^51` and 101 decoder columns below `2^32`. The checker tests all 1,024 ordered basis products for the appropriate unit vector on the diagonal and zero off it. Bilinearity then gives recovery for every pair of inputs. This implication is ready to consume a certificate. No full-size certificate was found. [Board definition][kdef] · [Checker and bilinear lift][k32] · [Fixture results][b06-base-k32]

**Ran** `bash lean/K32/checks/replay.sh`. The work run used direct `lean --trust=0 -o K32Exact.olean K32Exact.lean` and `lean --trust=0` on the fixtures and type checks. In a separate pinned offline Lake workspace the baseline ran `lake env lean --trust=0` on `K32Exact.lean`, `checks/Fixtures.lean`, `checks/Replay.lean` and `search/CoreCheck.lean`, all exit 0. `K32Exact.lift` and `K32Exact.result` printed `[propext, Classical.choice, Quot.sound]`. Six small parameter pairs passed, `(1,1)`, `(2,3)`, `(3,4)`, `(3,5)`, `(6,8)` and `(7,9)`, along with negative controls for damaged masks, columns and widths. The earlier disk-full failure was followed by a repaired Mathlib build. [Work command][k32-sh] · [Work output][b06-work-k32] · [Independent outputs][b06-base-k32] · [Round-two lift][b04-k32-lift]

**Search coverage matters for the negative answer.**

- The direct and variable-pivot XOR-SAT runs at `(32,51)` returned `UNKNOWN`. Smaller checks included a padded `(21,51)` witness with 441 ordered products. There is no unrestricted checked UNSAT trace for the target. For full size the baseline prints `check1024: {'pairs': 0, 'passed': False, 'reason': 'no 32/51 candidate'}`. Zero pairs means the certificate check received no candidate. [Solver runs and encodings][b03-sat] · [Replay output][b06-base-k32]
- Two heuristic width-51 seeds scored 0/32. The structured search could shorten a small witness, yet missed even the known `(7,9)` extension in its trial. From `lean/K32/search`, `python3 exhaust44.py 4 4` found zero encoders at `(4,4)`, an exhaustive Python result at that size. The C build attempt exited 127, `gcc: command not found`, and the worker used the Python implementation. Full-size structured shortening and extension were **not run**. K#34 provides local tables and selectors for `(32,52)` and `(31,50)`, but the workers had not expanded them into concrete global masks. [Search log][b04-k32-search] · [Recorded candidates][kresults] · [K#34 encoder data][ktables]
- The algebraic bounds cover independent local places and particular modulus profiles. Linked CRT encoders lie outside that argument, and 37 degree-12 representatives remained unresolved in the local search. Before filing, either supply masks and columns that pass the full checker and discharge its premise, or prove exclusion for **every** linear encoder and decoder. Until one of those obligations is met, the width-51 question remains open. [Algebraic analysis][kalg] · [Scope of the searches][root-1-01] · [Certified part][b06-base-k32]

## AS · EIP-8298 SETCODEFROM semantics, after AF

> Extends EthLib.Execution.Evm.Delegation (EIP-7702) with EIP-8298 SETCODEFROM(source): DELEGATECALL/CALLCODE rejection, child-frame revert discard, and CREATE non-empty return exceptional halt. [EIPAA.SetCodeFromSemantics][acct]

`EipAccountSpecs.setCodeFrom_frame_invariants : setCodeFrom_frame_invariants_statement` assembles conjuncts 1–6 and the existence witness 2′. In the extension the static, system and loaded-code guards can halt. A valid source sets `pending[current]` to its code hash and pushes 1, an invalid source preserves pending and pushes 0, and account writes wait for commit. A failed child restores its entry map, a successful child propagates pending, top-level success commits the hashes, and a creation with a pending hash halts exceptionally on non-empty return data. An empty return allows adoption. The board text's call-kind prohibition differs from the 4 December EIP. The proof follows the loaded-own-code-hash guard and exhibits a successful same-hash DELEGATECALL at a non-system account. [Theorem][as] · [Fixtures][asfixtures] · [EIP-8298][eip8298] · [VE-2][eips2]

**Ran** `bash lean/AS/checks/replay.sh` in the author's run. The temporary Lake project built `EthLib.Execution.Evm`, then ran `lake env lean --trust=0 -o out/SetCodeFromSemantics.olean SetCodeFromSemantics.lean` and `lake env lean --trust=0 Fixtures.lean`. The latter exercised nesting, equal hash, invalid source, mismatched hash, same-hash DELEGATECALL and CREATE return. Output included `'EipAccountSpecs.setCodeFrom_frame_invariants' depends on axioms: [propext, Classical.choice, Quot.sound]` and `[as-replay] exit 0`. Its 28 axiom reports stayed within those three. The **independent final-source replay remains unconfirmed**. The target check exited 127 with `bash: lean/AS/checks/replay.sh: No such file or directory`. The delivered tree does contain the script and the 36,494-byte source, SHA-256 `c09767916b681ee5154ec1dcbff0e678a0623e3ac6ab9c261bc5cbaf25d641c0`. [Author command][as-sh] · [Author output][b06-work-as] · [Delivered file][as] · [Independent check record](#rebuild-record)

The round-two full file timed out at 124 while loading Mathlib. Removing that import checked several lemmas. The independent baseline subsequently built the *unchanged full file at `de429538`*, giving 23 axiom lines and `AS_TARGET_THEOREM_ABSENT EipAccountSpecs.setCodeFrom_frame_invariants`. Those bytes still lacked three conjuncts. The named theorem in the final tree postdates this baseline. [Round two][b04-as] · [Independent baseline][b06-base-as] · [Older source][asold] · [Final build log][aslog]

**Before filing.** The 18:34 read found E#23's pending-hash note and V#22's abstract hash provenance. The concrete guards and witness add formal evidence to both. The extension's `pendingAfterChild`, `commitPending` and `finishCreation` still need a simulation at actual `processMessage` boundaries, interpreter dispatch of `0xA7`, and a connection to AF. A Boolean success premise would bypass precisely the transition to be proved. The assembled source also exceeds the 30,000-byte v2 source cap. Resolve the semantic discrepancy with the board wording, complete the simulation, and independently replay the exact bytes selected for review. [Remaining gaps][as-status] · [E#23][E23] · [V#22][V22] · [Work result][b06-work-as] · [v7 format][p7]

## AR · Irreversible ECDSA retirement, after AS

> Proves that once an EOA migrates via EIP-7702 + SETCODEFROM to non-empty immutable account code, EIP-3607 and EIP-7702 permanently block ECDSA transaction origination and re-delegation against a quantum attacker holding the secp256k1 private key. [EIPAA.IrreversibleEcdsaRetirement][acct]

`EipAccountSpecs.ecdsa_retirement_irreversible (fork)` proves `ecdsa_retirement_irreversible_statement (CommittedMigration fork) (ReachableFuture fork)`. Migration witnesses start with a delegated account outside `createdAccounts` and an AS pending map whose entries are valid, followed by a successful commit. Reachability closes `LegalStep` under future execution and reverts. It includes frames, creation at an empty-code address, EIP-6780 deletion, authorized delegation and subsequent commits, including another SETCODEFROM by the account itself. The invariant yields regular nonempty code, rejection through EthLib's full `checkInclusion` for the recovered sender, and rejection by `authorityAccepts` for the old authority. A later legal adoption can change the template hash while preserving those consequences. [Selected theorem and step relation][ar] · [EthLib inclusion][inc] · [EthLib authorization][auth] · [Work record][b06-work-ar]

**Ran** `bash lean/AR/checks/replay.sh`. Its workspace built the EthLib Evm, Inclusion and Authorization closure, then ran `lake env lean --trust=0 -o .lake/build/lib/lean/AS/SetCodeFromSemantics.olean AS/SetCodeFromSemantics.lean` and `lake env lean --trust=0 IrreversibleEcdsaRetirement.lean`. Creating the dependency olean explicitly avoided Lake writing into read-only Mathlib. Output included `lean exit: 0` and `REPLAY OK: 13 declarations checked, axioms within {propext, Classical.choice, Quot.sound}`. The retirement theorem itself printed all three. Earlier missing EthLib oleans caused `unknown module prefix 'EthLib'`. At the baseline SHA the replay used direct `lean --trust=0` with `LEAN_PATH` after offline Lake attempted a fetch. It found four definitions, printed the statement's axioms and reported the theorem absent. [Work script][ar-sh] · [Work log][arlog] · [Original statement build][b01-ar] · [Baseline result][b06-base-ar]

**Before filing.** AR's vendored AS is the older 20,927-byte source from `de429538`. `integrate-ar` was **not run**. Pending validity remains a guard, `ValidPendingHash` assumes positive code size, and authorization carries `CodeStoreKept` to exclude a code-store overwrite under a Keccak collision. Frame, creation and destruction steps summarize interpreter behavior. Derive these premises from the implemented transitions, compose with the independently checked AS semantics, and address template-hash stability separately for templates without SETCODEFROM. At the 19:17 read, V#30 separated these issues in a finite model. E#92 later proved retirement over a one-account frame model and received 600 points. AR adds contact with EthLib's real rejection functions but does not establish a stronger all-executions theorem. E#34's `hasSetCodeFrom h = false` and V#31's `CleanRun` would exclude writers the proof must handle. [Vendored AS][arcopy] · [Premises and comparison][ar-status] · [V#30][V30] · [E#92][E92] · [E#34][E34] · [V#31][V31]

## SDAG · Dropped after the exact theorem was found

The assigned clause of Signatures Target 2 asks for every surviving `(publicKey, message)` claim to satisfy “conditional multi-signature unforgeability with total error bounded by $\sum_v \varepsilon(v) + B \cdot \varepsilon_{\text{sig}}$ and zero false-positive leakage from stripped claims”. The board also asks for a gas crossover. S#109 already handles crossover arithmetic and defines the exact DAG proposition below, with unnormalized natural weights. [Board wording][sboard] · [Credited source][sgoal]

```lean
def GoalW2_2_UnionRemoveDagSound : Prop :=
  ∀ (n m) (G : Fin (n + 1) → DagNode) (w : Fin (m + 1) → Nat)
    (sig : Finset Nat) (cl : Fin (m + 1) → Fin (n + 1) → Finset Nat),
    WfDag G → ValidDag G w sig cl →
    (∀ o, Disjoint (cl o (Fin.last n)) (nodeRem G (Fin.last n))) ∧
    (∑ o ∈ Finset.univ.filter (fun o => ¬ (cl o (Fin.last n) ⊆ sig)), w o)
      ≤ ∑ v ∈ intNodes G, nodeErr G v
```

S#146 opened at **15:22:02Z**, after the brief's 14:18:53Z snapshot. At the round-one read, **18:21Z**, its selected `DagSound.result` already included `GoalW2_2_UnionRemoveDagSound` as a conjunct. Its `goal_w2_2` proof uses S#109's credited bundle `5e0ae90849d337d4cb8af38a943d1892068c1fedf2bfd4a8da46a414d9ea0c3a`. The root error is charged once per internal node. The extra signature-error term assumes a bound on the mass of `sigBad`. Summing over tree paths would double-charge shared nodes, and local removal alone would miss reintroduction by a different branch. S#122 had treated a tree without this removal/error accounting. [Round-one read][b01-sdag] · [Initial S#146 source][searly] · [S#122][S122] · [Brief 4][brief]

GitHub records S#146 **merged at 23:03:42Z on 5 December**, head `607bd9cd5cc283a9948601dfcf81fd76a2012ad3`. The final artifact retains the exact conjunct. The documented 602-second six-kernel preflight was on earlier head `f38c63eb`, and belongs to S#146. The drop followed from the newer exact proof while the PR was open. No D.S.I. SDAG Lean file, local proof attempt, build command, output, exit code, axiom print or submission exists. `lake env lean --trust=0` for SDAG was **not run**. [Merge record][sapi] · [Final external artifact][slate] · [Earlier preflight][sixs] · [Delivered status][sdrop]

## Rebuild record

The first wave merged at `66995c783bb06eb5b6fdd7a6adaae37df3ae6fd2` after the nine repository reads. Q02 and VW reopened on inspection of their competitors' actual propositions. Round two merged the repairs and AS work at `de429538e1683e38b16eb1fead32632aac32bc0d`. The planned third wave did not start because its toolchain URL failed the fetch-publisher check. Round four recovered the AR and other development work alongside six separate baseline replays. Round five reconciled those results at the delivery SHA. This chronology explains why some status files contain older “proved”, “not built” or “theorem absent” observations. [First merge][w1] · [Second merge][w2] · [Commit history][history] · [Early results][root-1-01] · [Late results][root-1-02]

The final orchestration ledger in the handed `.imd/reads/goal.json` (SHA-256 `b700e06f00af98cab973f32c8d41cc2acf945478fe489290ba64d1bbca52d5c1`) records **13 landed targets and 14 accepted checks** in `wave-4`. It lists `work-as` as `stuck` after two runs, with exit 127 on the second holder, and `integrate-ar` as `waiting` on `work-as` with zero runs. The final tree contains the AS source and script. The seven other `work-*` targets landed under the separate-holder check process. Their individual worker records supply compiler output. The checks attest to their respective inputs. [Work-AS transcript][b06-work-as] · [Delivered AS script][as-sh] · [Work-AR transcript][b06-work-ar] · [AR's actual AS input][arcopy] · [Delivered rebuilds][rebuild]

The six independent baseline commands had the form `bash research/rebuild/<ID>/baseline/replay.sh` for **AF, AS, AR, VT, VA and K32**. Their proof inputs came from `de429538`, where Q02 and VW had only status files. In particular AS and AR then lacked their selected theorems, and VT had regression vectors. AF and K32 baseline scripts can return 0 after printing `NOT BUILT` if the toolchain is missing. Their successful runs here include actual compiler output and axiom lines. Some work scripts use prebuilt packages, network-fetched upstream imports or populated Rust caches. A cold offline replay of the entire final tree has not been established. [AF log][af-baselog] · [AS log][as-baselog] · [AR log][ar-baselog] · [VT log][vt-baselog] · [VA log][va-baselog] · [K32 log][k32-baselog] · [Q02 replay dependencies][q02-sh]

## Pins and human review before filing

The toolchain is **Lean 4.36.0** at `611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9` with **Mathlib** `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`. The permitted axioms are `propext`, `Classical.choice`, `Quot.sound`. The source policy excludes `sorry`, `native_decide` and `bv_decide`. The v6 board bundle imports Mathlib modules only. Checks against upstream leanVM `d3228718029c792de015f75f469624ba2ac8f080` or EthLib are additional evidence for that track. The v7 blueprint image also pins EthLib `212d502f4cdecf59985e427a7c31e5a623be5416`, VCVio `de1c84d6a948a3f7f6b379d94dd4358904188b34`, QuantumFoundations `5ecbeec205ce3e9e4a5b7cb900c181884856ba19`, and PolyFun `7f64d8b21a0e52d5f84b1a9477e9e65e44edf429`. [§2.7 pins][pins] · [v6 format][p6] · [v7 policy][bluepolicy]

| Track | §2.7 main / research commits (prefixes) | Policy / runner commit | Policy SHA-256 |
|---|---|---|---|
| Signatures · SDAG | `cd60d846` / `5a0da8a2` | v6 / `5c34c5d6d50e8e4da0932cbbf3d692315ea662f7` | [`735cd5c67fbc660ca8dab7589222d409c8bc805662612eff10a0ab96309e6ed6`][sigpol] |
| Keccak · K32 | `e245d24e` / `d314a60d` | v6 / `a2a28236abd2f4f91cd637333a4c75b36e625b31` | [`2016e8845a707e5d6fe5c01ae59dd43fc9eb2e1cc675aaae92accdd8bb7f8722`][kpol] |
| Verified Ethereum · VT, VW, VA | `fd524098` / `14102fa7` | v6 / `a2a28236abd2f4f91cd637333a4c75b36e625b31` | [`a1caf2bcbd789eb796166c64dc213152786c9abe7b344162778ce2fe3a91bfca`][vpol] |
| PQ EVM Blueprints · AF, AS, AR, Q02 | `228432a3` / `307ba268` | v7 / `20d4440eff75def39d638b2137382fc80233df3e` | [`8349556fd9f8a5d61b48bf9bd1ed0604230ecf10564ccca318a6d2383c311d0a`][bluepolicy] |

A reviewer can use each partial theorem as formal evidence within the domain stated above. Search misses, finite differential runs and prose observations carry narrower evidentiary weight. The board credits at most **one note per account per track**. None of these partials was filed as a note or awarded points to this goal. Before filing a formal result, the person reviewing it still has three steps. [Original credit rules][credit] · [Signatures guide][sigguide] · [Keccak guide][kguide] · [Verified Ethereum guide][veguide] · [Blueprints guide][blueguide]

1. Close the target-specific gap, re-read competing results, and match the actual Lean type to the board statement. Rebuild the final source and its assembled bundle in the correct import environment with `lake env lean --trust=0` and `#print axioms`. In particular, recheck the final AS bytes and their composition with AR. [Work briefs][brief] · [AS evidence][b06-work-as] · [AR evidence][b06-work-ar]
2. Prepare `research/submissions/<ID>.json` for human review and the native pair under a matching lowercase slug in `research/artifacts/` and `research/submissions/`. The v2 artifact has `version`, `imports`, `source`, one selected `theorem`, and `dependencies` with credited IDs and raw artifact SHA-256 values. The separate schema-v3 record states the claim, prior art, dependency use, evidence, limitations and the actual contributor's attribution. Verify dependency use in the proof term. Check the source (30,000 bytes), artifact (32,768), record (16,000), canonical statement (32,768), and escaped native evidence (65,536). The pinned validators and credited pairs corroborate the format details from the signatures and blueprint audits, each of which had a flagged source. [v6 validator][b6check] · [v7 validator][b7check] · [Verified Ethereum credited example and audit][b02-verified-ethereum] · [Keccak audit][b02-keccak] · [Blueprints audit][b05-blueprints] · [Root provenance][root-1-01]
3. The pinned `scripts/verify_open.py` production check was **not run for any D.S.I. target**. It binds the artifact, dependency bytes, repository, head, base, policy hash and protocol commit. Check the exported proposition and production verdict (`result: pass`, `production_verified: true`, no `sorry`) with all six kernels (`leanchecker`, `leanchecker-paranoid`, `lean4lean`, `nanoda`, `con-leche`, `con-ron`). The board then reviews the exact artifact for relevance, novelty, dependencies and attribution before credit. All commands above marked **ran** were local worker checks. No external PR, issue, claim, account, wallet, signature, transaction or live board/GenLayer action was made by this goal. [v6 runner][validate6] · [v7 runner][validate7] · [Review and credit rules][credit] · [Goal evidence][root-1-02]

[E23]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/23
[E25]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/25
[E28]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/28
[E34]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/34
[E35]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/35
[E52]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/52
[E61]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/61
[E92]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/92
[E93]: https://github.com/MuncleUscles/pq-evm-blueprints/pull/93
[K102]: https://github.com/MuncleUscles/keccak-proving/pull/102
[K122]: https://github.com/MuncleUscles/keccak-proving/pull/122
[K34]: https://github.com/MuncleUscles/keccak-proving/pull/34
[K49]: https://github.com/MuncleUscles/keccak-proving/pull/49
[S122]: https://github.com/MuncleUscles/post-quantum-signatures/pull/122
[V19]: https://github.com/MuncleUscles/verified-ethereum/pull/19
[V20]: https://github.com/MuncleUscles/verified-ethereum/pull/20
[V22]: https://github.com/MuncleUscles/verified-ethereum/pull/22
[V25]: https://github.com/MuncleUscles/verified-ethereum/pull/25
[V30]: https://github.com/MuncleUscles/verified-ethereum/pull/30
[V31]: https://github.com/MuncleUscles/verified-ethereum/pull/31
[V44]: https://github.com/MuncleUscles/verified-ethereum/pull/44
[V46]: https://github.com/MuncleUscles/verified-ethereum/pull/46
[V48]: https://github.com/MuncleUscles/verified-ethereum/pull/48
[V62]: https://github.com/MuncleUscles/verified-ethereum/pull/62
[V68]: https://github.com/MuncleUscles/verified-ethereum/pull/68
[V76]: https://github.com/MuncleUscles/verified-ethereum/pull/76
[V80]: https://github.com/MuncleUscles/verified-ethereum/pull/80
[V82]: https://github.com/MuncleUscles/verified-ethereum/pull/82
[V83]: https://github.com/MuncleUscles/verified-ethereum/pull/83
[abchecks]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/AF/baseline/checks/AFReplayChecks.lean
[acct]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/9c20dbed771fe8d9e5be9d6df8f0515a1dbc0141/blueprints/pq-account-eips.blueprint.json
[af]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AF/PqAccountEipsSpec.lean
[af-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/AF/baseline/BUILD.log
[af-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AF/checks/replay.sh
[ar]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AR/IrreversibleEcdsaRetirement.lean
[ar-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/AR/baseline/last-replay.log
[ar-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AR/checks/replay.sh
[ar-status]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AR/STATUS.json
[arcopy]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AR/AS/SetCodeFromSemantics.lean
[arlog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AR/BUILD.log
[as]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AS/SetCodeFromSemantics.lean
[as-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/AS/baseline/logs/replay.log
[as-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AS/checks/replay.sh
[as-status]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AS/STATUS.json
[asfixtures]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AS/checks/Fixtures.lean
[aslog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/AS/BUILD.log
[asold]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/de429538e1683e38b16eb1fead32632aac32bc0d/lean/AS/SetCodeFromSemantics.lean
[auth]: https://github.com/ethereum/EthLib/blob/212d502f4cdecf59985e427a7c31e5a623be5416/EthLib/Execution/Transactions/Authorization.lean
[b01-ar]: https://api.imd.fun/artifacts/fb83238ab9fb28e22d6a939cb5747dfca0e8c3499d73678259656b4115835815
[b01-sdag]: https://api.imd.fun/artifacts/e2c6f5500feed81ef1c23b6dd067223f9ff078a60ac63f3e7ee7ff0eb1348feb
[b01-va]: https://api.imd.fun/artifacts/c28c09443682d3dfa86a20d986e2ab9fe997a28835a38d98134b21449893b1d6
[b02-keccak]: https://api.imd.fun/artifacts/b16c3c3edae06d3230edeed01d72d8a487235807f3f4f2601a89a05ffab35a35
[b02-verified-ethereum]: https://api.imd.fun/artifacts/81b23743d8e1ddabd84f03236d6189960956f80170491f243f0f469be8e480b5
[b03-sat]: https://api.imd.fun/artifacts/3f37424578ebdeb11c01ecd48f0e84639e03276b8aead0e09ad1d9d657302d41
[b04-af]: https://api.imd.fun/artifacts/68140c9c3113a9fc0be60552997a97a1f3540479d6398f533d9d40fdccd753b5
[b04-as]: https://api.imd.fun/artifacts/d8cf6dd87dc4f37d5e7a3aaeec739ffd9d246dc297dab1e74bf413cef21122bc
[b04-k32-lift]: https://api.imd.fun/artifacts/99931975ae577f4ba17f2f9619e076bce441e3751160806cb6eccd9a91c21b53
[b04-k32-search]: https://api.imd.fun/artifacts/b77a26346694e53a6751c3fa04a63327929547326785838b0feddbc5c478e60a
[b04-va]: https://api.imd.fun/artifacts/b6009a2f4274108650895faf647d8fa28cde62166e1d9822d626e56f2dd54888
[b04-vt]: https://api.imd.fun/artifacts/2765149e64eb5987f306a544009d7b0db441196e520611e6e5820286a7ee3fb7
[b05-blueprints]: https://api.imd.fun/artifacts/66cb5ba9b62b59f34b08b5efe17427bf0658d321a28cb8cfdb36d65a08480be7
[b05-q02]: https://api.imd.fun/artifacts/58915def6eee83e5437712191ada6edf469f21424d03a53b848881b509cc65ed
[b06-base-af]: https://api.imd.fun/artifacts/419ebe6bc2f3df85ac028274b9bf8fdaf48a807e5e1c230c96fca649dc70ad41
[b06-base-ar]: https://api.imd.fun/artifacts/bbdbcb25c47f0f88437b8a726bbcaed40d721489b616970338364f74dfc910ca
[b06-base-as]: https://api.imd.fun/artifacts/96b3db314651ecda6c141d047128d20c0393720c584ec4d62854023f6a28d8a2
[b06-base-k32]: https://api.imd.fun/artifacts/0299cf20082ba67ffe09d10b28641761422799b2af3b0c08daf35fe48f810be1
[b06-base-va]: https://api.imd.fun/artifacts/c6a7d77a7ac2a352e959cc8a9425c2fad9857252e7c9b8c9a039285a29a35755
[b06-base-vt]: https://api.imd.fun/artifacts/0942a1b449eef2f4e4aa114d0b883b0b52660fb634129b34ef0d49623b4e35d1
[b06-work-af]: https://api.imd.fun/artifacts/7e2cf2630523d7a7c9e81768ae337810869af6f63e1d6bd961522fb004f54d08
[b06-work-ar]: https://api.imd.fun/artifacts/0e1949347b46a40d4546b0d7fdcadb8e1ab15231daef510102af71008ceeda1a
[b06-work-as]: https://api.imd.fun/artifacts/90d8ece487adfbb77f33e364f6882f52498f07871908fa520f32e17889306ecb
[b06-work-k32]: https://api.imd.fun/artifacts/5e3cdb27930b81f9b4509819759aa3b3c16ba563bebf3b02a4a1a08d555c1e70
[b06-work-q02]: https://api.imd.fun/artifacts/240e6ffe25805000c18ac1bfecf0fc3e01c7d162285edef6b039c8494c905cae
[b06-work-va]: https://api.imd.fun/artifacts/eca1758d1082ded1c4d088a023964bb30a0a4f0e4debb4b1777f8cb4cfcca543
[b06-work-vt]: https://api.imd.fun/artifacts/6ff33f9ccf5b09e60956c55119fb3d84adaba01debaa81ef7019eb54d49d0c82
[b06-work-vw]: https://api.imd.fun/artifacts/27f584e329e37afb2598ef92d8792ff059d02ac2aba8fe498b50945f77c7d782
[b6check]: https://github.com/MuncleUscles/pnp.fun/blob/a2a28236abd2f4f91cd637333a4c75b36e625b31/src/full-lean.mjs
[b7check]: https://github.com/MuncleUscles/pnp.fun/blob/20d4440eff75def39d638b2137382fc80233df3e/src/full-lean.mjs
[blueguide]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/AGENTS.md
[bluepolicy]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/.open-math/open-policy.json
[brief]: https://github.com/Identity-md/research/blob/247824b46f395d2f3950b2c80b6c0ed617df396b/jobs/3cdb32c2-e251-4f5f-84b8-e5553ea41200/files/artifacts/goal/writeup/report.md#L255-L311
[credit]: https://github.com/Identity-md/research/blob/247824b46f395d2f3950b2c80b6c0ed617df396b/jobs/3cdb32c2-e251-4f5f-84b8-e5553ea41200/files/artifacts/goal/writeup/report.md#L191-L197
[eip8141]: https://github.com/ethereum/EIPs/blob/7188434ff8a816c192663fb8b150ae344ad52fa3/EIPS/eip-8141.md
[eip8298]: https://github.com/ethereum/EIPs/blob/06f4e92ed06a8a123e39df4e437119583b621e86/EIPS/eip-8298.md
[eips2]: https://github.com/MuncleUscles/verified-ethereum/blob/3a8cdbde14be5e29b57cfbeb46c22894585342d6/README.md#L24-L29
[history]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/commits/9473749bb96e51712ab7cdb85847bad329bcd203/
[inc]: https://github.com/ethereum/EthLib/blob/212d502f4cdecf59985e427a7c31e5a623be5416/EthLib/Execution/Transactions/Inclusion.lean
[k32]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/K32/K32Exact.lean
[k32-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/K32/baseline/replay-output.log
[k32-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/K32/checks/replay.sh
[kalg]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/K32/search/evidence/artifact-701027be.json
[kboard]: https://github.com/MuncleUscles/keccak-proving/blob/7aebae839d2ef361eff44077025693da464529cc/README.md#L18-L22
[kdef]: https://github.com/MuncleUscles/keccak-proving/blob/94ab9246414ee1bac496652e349e676a35dfd01d/research/artifacts/keccak-arithmetization-goals.json
[kguide]: https://github.com/MuncleUscles/keccak-proving/blob/e245d24e56de8782485cdd36c9242740221b0a55/AGENTS.md
[kpol]: https://github.com/MuncleUscles/keccak-proving/blob/e245d24e56de8782485cdd36c9242740221b0a55/.open-math/open-policy.json
[kresults]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/K32/search/RESULTS.json
[ksource]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/tree/9473749bb96e51712ab7cdb85847bad329bcd203/lean/K32/search
[ktables]: https://github.com/MuncleUscles/keccak-proving/blob/d5012d393e53853c7009a2ac9ad8a2ae0ebffde5/research/artifacts/linked-polynomial-packing-width-family.json
[p6]: https://github.com/MuncleUscles/pnp.fun/blob/a2a28236abd2f4f91cd637333a4c75b36e625b31/docs/FULL-LEAN.md
[p7]: https://github.com/MuncleUscles/pnp.fun/blob/20d4440eff75def39d638b2137382fc80233df3e/docs/FULL-LEAN.md
[pins]: https://github.com/Identity-md/research/blob/247824b46f395d2f3950b2c80b6c0ed617df396b/jobs/3cdb32c2-e251-4f5f-84b8-e5553ea41200/files/artifacts/goal/writeup/report.md#L203-L209
[q02]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/Q02/TweakableHashDomainSep.lean
[q02-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/Q02/checks/replay.sh
[q02-status]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/Q02/STATUS.json
[q61src]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/b70553256897c8ec6ee314592574944b83a49973/research/artifacts/tweakable-hash-domain-sep.json
[qboard]: https://github.com/MuncleUscles/pq-evm-blueprints/blob/228432a314d98b8da7e27be35ec46505bfd7c094/blueprints/qrom-hash-signatures.blueprint.json
[qold]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/66995c783bb06eb5b6fdd7a6adaae37df3ae6fd2/lean/Q02/STATUS.json
[rebuild]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/tree/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild
[root-1-01]: https://api.imd.fun/artifacts/0b9fc663c576192b2cdbc4439262e87e04c7ef2398ebfd8865da40b5dd26d1b4
[root-1-02]: https://api.imd.fun/artifacts/a428834792141a91d3af0a17cdf404d8fa2772b8a817bb9b21eeabfc96ed90b3
[sapi]: https://api.github.com/repos/MuncleUscles/post-quantum-signatures/pulls/146
[sboard]: https://github.com/MuncleUscles/post-quantum-signatures/blob/0e5ab49617c6b27beeea7f82263197c376919541/README.md#L63-L66
[sdrop]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/SDAG/STATUS.json
[searly]: https://github.com/MuncleUscles/post-quantum-signatures/blob/f38c63eb48d03456b60210f1fdddf1a7594af2d5/research/artifacts/union-remove-dag-sound.json
[sgoal]: https://github.com/MuncleUscles/post-quantum-signatures/blob/5a0da8a2d5025cb6119205834a7837db6c66adfb/research/artifacts/sphincs-minus-and-8288-aggregation.json
[sigguide]: https://github.com/MuncleUscles/post-quantum-signatures/blob/cd60d8463be7f137ed5f373aaf05f3295b090c6c/AGENTS.md
[sigpol]: https://github.com/MuncleUscles/post-quantum-signatures/blob/cd60d8463be7f137ed5f373aaf05f3295b090c6c/.open-math/open-policy.json
[sixs]: https://github.com/MuncleUscles/post-quantum-signatures/runs/145731178604
[slate]: https://github.com/MuncleUscles/post-quantum-signatures/blob/607bd9cd5cc283a9948601dfcf81fd76a2012ad3/research/artifacts/union-remove-dag-sound.json
[trans]: https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/formal/Statement/Verifier/Transcript.lean
[trunk]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/tree/9473749bb96e51712ab7cdb85847bad329bcd203
[va]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VA/SphincsVerifierConformance.lean
[va-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/VA/baseline/logs/replay.log
[va-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VA/checks/replay.sh
[vah]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VA/research/submissions/VA.json
[validate6]: https://github.com/MuncleUscles/pnp.fun/blob/a2a28236abd2f4f91cd637333a4c75b36e625b31/scripts/verify_open.py
[validate7]: https://github.com/MuncleUscles/pnp.fun/blob/20d4440eff75def39d638b2137382fc80233df3e/scripts/verify_open.py
[vap]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VA/VA.bundle.json
[varep]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/VA/baseline/expected-replay.txt
[ve3]: https://github.com/MuncleUscles/verified-ethereum/blob/3a8cdbde14be5e29b57cfbeb46c22894585342d6/README.md#L31-L34
[ve4]: https://github.com/MuncleUscles/verified-ethereum/blob/3a8cdbde14be5e29b57cfbeb46c22894585342d6/README.md#L36-L39
[ve5]: https://github.com/MuncleUscles/verified-ethereum/blob/3a8cdbde14be5e29b57cfbeb46c22894585342d6/README.md#L41-L43
[veguide]: https://github.com/MuncleUscles/verified-ethereum/blob/3a8cdbde14be5e29b57cfbeb46c22894585342d6/AGENTS.md
[vpol]: https://github.com/MuncleUscles/verified-ethereum/blob/fd524098c3394759769f66786fea9fe532e7501b/.open-math/open-policy.json
[vq]: https://github.com/ethereum/EthLib/blob/212d502f4cdecf59985e427a7c31e5a623be5416/EthLib/Cryptography/Sphincs/Verify.lean#L64-L119
[vt]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VT/StagedDuplexTranscript.lean
[vt-baselog]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/research/rebuild/VT/baseline/replay-output.txt
[vt-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VT/checks/replay.sh
[vtdeps]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VT/Deps.json
[vts]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VT/QualifiedSplice.lean
[vw]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VW/WireRefinement.lean
[vw-sh]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VW/checks/replay.sh
[vw-status]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VW/STATUS.json
[vwapp]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/9473749bb96e51712ab7cdb85847bad329bcd203/lean/VW/checks/Appendix.lean
[vwold]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/blob/66995c783bb06eb5b6fdd7a6adaae37df3ae6fd2/lean/VW/STATUS.json
[w1]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/tree/66995c783bb06eb5b6fdd7a6adaae37df3ae6fd2/lean
[w2]: https://github.com/identity-md-launches/goal-3660-d-s-i-post-quantum-ethereum-proofs/tree/de429538e1683e38b16eb1fead32632aac32bc0d/lean
[wire]: https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/wire.rs
