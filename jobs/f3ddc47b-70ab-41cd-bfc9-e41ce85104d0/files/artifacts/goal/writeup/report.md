# Audit of the swarm-built AuditKit

The swarm built and reviewed a first-pass code audit kit. **Nine repair targets landed and passed their independent component checks. Whole-kit verification remains open.** Its first run found that the standalone scanner can overwrite a source file while returning success. The requester's own product remains **unaudited**. The starting checkout had no tracked implementation, and the requester supplied no source location, immutable revision or intended behavior.

| What the revision identifies | Repository evidence |
|---|---|
| Repository and latest trunk recorded for this goal | [identity-md-launches/goal-3576-shave-swarm-build-just](https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just.git) at [7668881a425e2cf579f7d63858c18b0be49022f4](https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/tree/7668881a425e2cf579f7d63858c18b0be49022f4) |
| Scope before the kit existed | `audit-scope/inventory` found an empty tree at `0243d7da4a4337ae8b16bcdf15bb4ead736fd68f`. Its scope record landed at [f7e0304ea45cb8827571c0244be988b2d0e0a10d](https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/f7e0304ea45cb8827571c0244be988b2d0e0a10d/audit/SCOPE.md). |
| Revision reviewed and used as the repair baseline | All nine `kit-build` items merged at [c110997affec351959a950f41cb68ff7f0a59adf](https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/tree/c110997affec351959a950f41cb68ff7f0a59adf). Both `kit-check-03` items and all eight `kit-review-03` items examined this revision. |

With no product identified, the swarm chose to build a tool the owner could run on a project later and to audit the tool itself. Node.js 20+ and the standard library keep it runnable offline without installing packages. The choice of Solidity and JavaScript/TypeScript rules was the swarm's. The owner can specify a different project and its intended behavior in the [target intake form][target].

## What blocks sign-off

1. **Open data-loss defect (`verify-001`).** The first `kit-repair-04/verify` run reported that a standalone scan truncated project source and exited 0 when its existing output was a hard link to that source. The scanner rejects a final symbolic link, but opens a regular output in place. Two hard-linked names address the same file. Inventory and report publish by replacement, and the runner gives scan a fresh staging destination. The scoped repair is to publish scan output by same-directory replacement or safely refuse a multiply linked destination. The closing check must establish that the source bytes survive. The recorded trunk still contains the in-place write. [Scanner output writer at the recorded revision][writer]
2. **Open coverage discrepancy (`scan-006` and related records).** If the runner writes to a top-level `out` under the project, inventory skips that one directory. Scan can also skip an unrelated `packages/app/out`. A file can therefore appear in the inventory yet receive no findings because scan never visited its directory. An output directory outside the project avoids this particular omission. Closing it requires both walkers to preserve the root-relative meaning of `./out` and retain the nested namesake in a regression check. [Documented skip behavior][readme]
3. **Integrated result outstanding.** The supplied `kit-repair-04` board shows 9 of 10 targets landed, 9 accepted checks, one target working, and `settled: false`. The later board entry for `verify` supersedes the earlier episode note that it was on run one. Run one reported exit 1 on the required file-preservation check. Run two was working at the snapshot. Its result and an independent passing final check were absent. The first worker described a harness and draft audit documents. The pinned tree contains the historical `audit/SCOPE.md` and lacks the proposed `audit/AUDIT.md` and `auditkit/verification/` harness. Closure requires the full suite, component checks, real default-pack CLI checks and accepted integrated check on an identified revision containing the final audit record. [Recorded audit directory][audit-tree]

## Using the kit for a product review

The build items delivered four stages (`kit-build/inventory`, `scan`, `report` and `run`), three packs (`rules-solidity`, `rules-web` and `rules-secrets`), and the operator guide and review forms (`docs-readme` and `docs-forms`). Inventory lists files, roles, languages, byte and line counts, and SHA-256 hashes in `auditkit-inventory@1`. Scan emits `auditkit-findings@1` with rule ID, severity, relative path, line, excerpt and advice. The three built-in packs cover 16 Solidity rules, 14 web rules and six rules for possible secrets. Report combines the inventory and scan with optional manual findings in Markdown. [Operator guide][readme]

For the owner's product, first record the source location, exact revision and intended behavior in `auditkit/TARGET.md`, including the assets, trust boundaries and paths in scope. From the directory containing `auditkit/`, the following invocation uses the owner-selected checkout (`PROJECT_DIR`) and a dedicated output folder outside it (`REVIEW_DIR`).

```sh
node auditkit/run/run.mjs "$PROJECT_DIR" --out "$REVIEW_DIR" --fail-on high
```

The runner writes `inventory.json`, `findings.json`, `AUDIT-REPORT.md` and an ownership record, `.auditkit-run.json`. Omitting `--out` selects `audit-out` in the invocation directory. With the example threshold, status **1** means at least one emitted high finding and the report is still produced. **0** means the configured threshold did not trigger. **2** indicates a usage, input, output or stage error. Suppressed hits, coverage omissions and manual findings do not trigger this gate. Inspect `coverage.skipped` and the working-tree hashes alongside the report. [CLI and output contract][readme]

The product audit still requires a reviewer to trace authorization, asset movement and external calls against the intended behavior, examine upgrades, tests, dependencies and deployment, and record evidence for each disposition. The report CLI's `--manual` option accepts reviewer findings. A zero-finding scan provides no assurance about logic across lines or calls, economic incentives, or deployed configuration. [Review checklist][checklist]

## Checks and results

| Evidence | What the workers established |
|---|---|
| `kit-check-03/suite` and `kit-review-03/docs` | On the unmodified baseline, `cd auditkit && node --test` produced 62 passes and 18 failures when the temporary parent directory was missing. Fixture creation failed before the affected assertions. A separate reviewer ran the same revision with a writable temporary parent and obtained 108 passes and 0 failures. |
| `kit-check-03/pipeline` | Only 7 of 28 default end-to-end checks passed (21 failed). Importing adjacent test modules as production packs broke default scan and run. The standalone fallback passed 53/53 using a production-only rules folder. A runner with a wrapped scan stage passed 18/18. Both bypassed the discovery defect. |
| `kit-repair-04/inventory`, `scan-core`, `scan-safety` | Inventory passed 39/39, with nine regression failures reproduced against baseline. Scan-core passed its discovery, suppression, exclusion and classification regressions. Scan-safety passed eight groups and reran the scanner suite and core checks. |
| `kit-repair-04/run` and `report` | Runner passed 14 existing and 16 regression tests. Twelve regressions failed against the baseline. Report passed 12 existing tests and its regression groups, including producer JSON, suppression, caps, safe output, 60,000 scan and 60,000 manual findings, and 130,000 language/role buckets. |
| `kit-repair-04/rules-solidity`, `rules-web` and `rules-secrets` | Solidity passed 49/49 plus growth and failure-propagation checks, with runs on Node 20 and 24. Web passed 19/19 and 12 bounded long-input probes. Secrets passed 13/13 check groups and 8/8 pack tests. These counts overlap other checks. |
| `kit-repair-04/docs` | The executable examples compared the README with real CLI output, including artifact names and hashes, pack discovery, suppression, gates and omissions. Runner and report component checks also passed. |

The original two check results and eight review results contain 100 finding records. Several describe the same defect from different components. Others document test conditions, deliberate behavior or limits of pattern matching. The register below groups related records and keeps their original IDs. **Fixed** refers to the tested behavior in a landed component. The separate integrated check has the status recorded above.

## Finding register

### Scanner, inventory and coverage

Evidence comes from `kit-check-03/pipeline`, `kit-review-03/{scan,inventory,docs,run,rules-solidity,rules-web,rules-secrets}` and the inventory, scanner core and scanner safety repairs. [Inventory ledger][inventory] · [Scanner core ledger][core] · [Scanner safety ledger][safety]

| Review IDs | Disposition and effect |
|---|---|
| `scan-001`, `pipeline-001`, `pipeline-002`, `run-001`, `docs-default-pack-loading`, `rules-solidity-default-discovery-loads-tests`, `rules-web-default-rules-dir-loads-tests`, `rules-secrets-02` | **Fixed.** One high-impact discovery defect at baseline `auditkit/scan/scan.mjs:23` caused default execution to fail and test output to contaminate stdout. The loader excludes test modules before import. Real shipped packs now load in component and README checks. |
| `scan-002`, `scan-003`, `scan-004`, `docs-suppression-line-semantics` | **Fixed for supported comments.** Loose text matching could hide findings unintentionally. A directive now requires the exact marker and rule ID inside a recognized comment. An inline directive applies only on its line. A comment-only directive applies only to the next line. Multi-line lexical state remains outside the parser. |
| `scan-006`, `run-004`, `inventory-skip-scope-parity`, `docs-skip-path-divergence` | **Partial.** Nested relative paths now select a subtree in both stages. A single-component relative selector can still broaden the scan exclusion, as described above. |
| `scan-009`, `pipeline-003`, `docs-runner-output-inside-target` | **Fixed for generated-output rescanning.** The pipeline initially raised a hypothesis. The docs reviewer reproduced a finding originating in generated inventory text. Standalone scan excludes its own output path and the runner excludes its output subtree in both stages. The overbroad exclusion remains a separate problem. |
| `scan-010`, `scan-011`, `docs-custom-pack-contract` | **Fixed or documented.** An empty production rule set, uppercase pack extension or linked pack entry is rejected. Custom packs replace the defaults and execute JavaScript inside the scanner process. Use only packs trusted to run there. |
| `scan-005`, `scan-007`, `inventory-scan-eligibility-metadata`, `docs-walk-coverage` | **Bounded and disclosed.** Scan skips files above 2,097,152 bytes, binary or invalid UTF-8 input, and lines above 4,096 UTF-16 code units. These omissions set `coverage.complete=false` and produce a warning. A file with no applicable rules is listed without clearing `complete`. The walk excludes links, special entries and skipped directories. Inventory membership alone cannot establish that a rule evaluated a file. The growing-file read bound was checked by source review. |
| `scan-008`, `inventory-bare-cr-line-count`, `docs-line-number-disagreement` | **Fixed.** Inventory and scan now agree on CR, LF and CRLF line boundaries. Inventory hashes still describe the original bytes. |
| `inventory-output-path-alias`, `inventory-output-final-symlink` | **Fixed in inventory.** Repeated runs exclude the destination even through a linked parent. Inventory refuses a final symbolic link and replaces the output file by rename. Report uses replacement too. Standalone scan passes the final-symbolic-link test but retains the hard-link defect `verify-001`. |
| `inventory-non-utf8-path`, `inventory-option-as-value` | **Fixed.** Inventory diagnoses invalid filename encoding before path reconstruction and rejects a separate option flag in place of its value. |
| `inventory-posix-backslash-role`, `inventory-solidity-test-suffix-case`, `rules-web-language-ext-mts-cts` | **Fixed.** Role classification respects literal POSIX backslashes and case variants of the Solidity test suffix. Both inventory and scan recognize `.mts` and `.cts` as TypeScript. |
| `inventory-head-provenance`, `report-unverified-snapshot`, `docs-revision-provenance` | **Disclosure fixed, snapshot identity unverified.** HEAD is a reference. A tracked edit or untracked file can change inventory without changing HEAD. Inventory describes working-tree bytes and marks provenance unverified. Report distinguishes the roots and revisions supplied by each input. Neither the per-file hashes nor this label establishes that all stages read one immutable snapshot. |

### Runner, report, documentation and tests

Evidence comes from `kit-check-03/suite`, `kit-review-03/{run,report,docs}` and the corresponding repairs. [Runner ledger][run] · [Report ledger][report] · [Documentation ledger][docs]

| Review IDs | Disposition and effect |
|---|---|
| `run-002`, `run-003` | **Fixed in the tested cases.** The runner previously removed unowned reserved filenames and could write through linked output directories. It now stages a run, checks ownership hashes before replacement and preserves previous outputs if a stage fails. It refuses output equal to the project root and disallowed linked destinations. Publication uses individual renames. Concurrent writers, path changes between checks and writes, and abrupt kills remain concerns. A hard kill can leave staging behind. |
| `run-006`, `run-007`, `run-008`, `run-009` | **Fixed.** The runner forwards interrupt/termination signals and waits for the child, rejects missing option values, accepts the end-of-options marker for dash-prefixed directories and names a blocking output path in diagnostics. |
| `report-inventory-shape`, `report-finding-shape`, `report-invalid-line`, `report-uncaught-field-coercion`, `report-empty-file-option` | **Fixed.** Invalid rows, unsafe coordinates, malformed field types and empty file options now produce input errors. Tests cover duplicate paths, real producer data and sparse manual records. |
| `report-aggregate-disagreement`, `report-inventory-scope`, `report-empty-scan-coverage`, `docs-empty-scan-wording` | **Fixed in rendering.** Counts are recomputed, inconsistent summaries and findings outside inventory are flagged, and inventory scope is distinguished from scan coverage. Zero emitted findings can follow suppression or incomplete scanning. Legacy input without coverage is labeled accordingly. |
| `report-control-characters`, `report-renderer-size`, `report-sort-ties` | **Fixed** for unsafe display controls and the reproduced large-list failure. **Intentional** for equal sort keys. Such rows preserve their input order, so reordering tied records may change the rendered order. |
| `run-005`, `docs-run-default-output`, `docs-inventory-example-shape`, `docs-report-validation-contract`, `docs-ci-exit-contract` | **Documentation fixed.** Executed examples cover the runner's default output directory, actual inventory JSON, distinct scan/manual validation and stage-specific exit behavior. |
| `docs-suppression-example-id`, `rules-solidity-readme-wrong-rule-id` | **Fixed.** The README now uses the shipped `solidity/tx-origin-auth` ID and checks that suppression affects the threshold. |
| `docs-scope-snapshot` | **Open for the final audit record.** The original scope document describes the empty starting tree. Updating it to cover the kit was assigned to integrated verification. |
| `suite-inventory-tempdir`, `suite-scan-tempdir`, `suite-report-tempdir`, `suite-run-tempdir` | **Fixture setup failures.** A writable temporary parent allowed the unchanged baseline suite to pass. Repair harnesses use writable temporary directories. The two observed baseline outcomes are preserved above. |
| `suite-node20-unverified` | **Partially checked.** The Solidity pack ran on Node 20. The handed results do not establish whole-kit execution on Node 20 or Windows. |

### Rule packs

These are findings about the accuracy and operation of the kit's rules. A pack-assigned severity ranks a match for human investigation. It cannot establish a vulnerability in the project being scanned. Evidence comes from the three `kit-review-03/rules-*` items and their `kit-repair-04` counterparts, plus scanner safety and report. [Solidity ledger][solidity] · [Web ledger][web] · [Secrets ledger][secrets]

| Review IDs | Disposition and remaining scope |
|---|---|
| `rules-solidity-quadratic-regex-long-lines` | **Mitigated.** Seven patterns showed excessive growth on long near misses. The pack changed those patterns and tested the reported cases. The scanner also caps line length before matching and reports the omission. Worst-case growth on other inputs remains unverified. |
| `rules-solidity-unchecked-call-nested-receiver`, `rules-solidity-unchecked-call-false-positives` | **Fixed for tested forms.** The rule recognizes additional receivers and conditional calls and excludes multi-argument sends. Split assignments still lose context across lines. |
| `rules-solidity-public-initializer-name-prefix`, `rules-solidity-public-initializer-ignores-guard` | **Fixed for reported names and advice.** The rule narrows candidate names. A guarded initializer can still appear so a reviewer can check the guard. |
| `rules-solidity-arbitrary-call-target-misses`, `rules-solidity-assembly-delegatecall-missed`, `rules-solidity-approve-assembly-contract-check-gaps` | **Open limits.** Call target spelling, assembly forms, approvals and contract checks exceed the patterns' coverage. |
| `rules-solidity-comment-guard-scope`, `rules-solidity-tx-origin-intentional-eoa-check`, `rules-solidity-weak-randomness-inconsistent` | **Open limits.** Comments and strings affect matching. The rules cannot reliably infer authorization intent or recognize equivalent uses of block data. |
| `rules-solidity-transfer-send-arg-shape`, `rules-solidity-encodepacked-comma-anywhere`, `rules-solidity-pragma-ranges` | **Partial or open.** Some nested arguments are handled. Receiver types, packed arguments and compound compiler ranges still yield misses or false positives. |
| `rules-web-shell-regex-exec-fp`, `rules-web-postmessage-nested-payload`, `rules-web-cors-nested-braces` | **Fixed for tested forms.** Shell-call matching no longer mistakes a regular-expression method for a shell receiver in the tested cases. Messaging and CORS now handle two levels of nested delimiters. Deeper structures and aliases remain limited. |
| `rules-web-approve-call-in-spender`, `rules-web-math-random-token-names`, `rules-web-insert-adjacent-bracket-and-eval-forms` | **Open limits.** Complex approval arguments, identifier naming and indirect HTML or execution APIs can escape detection. |
| `rules-web-comments-and-strings-match`, `rules-web-plain-http-scope` | **Open limits.** Comments, example strings and namespace URIs can raise alerts without corresponding runtime behavior. |
| `rules-secrets-01`, `rules-secrets-09` | **Recognized excerpts fixed, disclosure risk remains.** When a loaded secrets rule recognizes a line, scan masks every emitted excerpt from it, even if the secrets finding itself is suppressed. Report also masks `secrets/*` excerpts from legacy or manual inputs. Filenames, unmatched text and other manual fields can still disclose values. Handle JSON and Markdown as sensitive. The README documents this boundary. |
| `rules-secrets-06`, `rules-secrets-06a` | **Fixed for reproduced cases.** URL credential matching now handles additional closing delimiters. A new performance defect found during repair was corrected and checked on long input. Template interpolation can still produce misses or false alarms. |
| `rules-secrets-03`, `rules-secrets-04`, `rules-secrets-05`, `rules-secrets-07`, `rules-secrets-08` | **Open limits.** Generic key names raise noise. Naming variants, typed or unquoted assignments, PGP material and provider-specific tokens can be missed. These limits have positive and near-miss fixtures. |

The owner can use the runner to gather evidence for a named revision. The outstanding source-preservation defect prevents sign-off on the kit, and the product itself still needs its own scoped review.

[target]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/TARGET.md
[writer]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/scan/scan.mjs#L134-L148
[readme]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/README.md
[audit-tree]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/tree/7668881a425e2cf579f7d63858c18b0be49022f4/audit
[checklist]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/CHECKLIST.md
[inventory]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/inventory/REVIEW-04.md
[core]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/scan/REVIEW-CORE-04.md
[safety]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/scan/REVIEW-SAFETY-04.md
[run]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/run/REVIEW-04.md
[report]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/report/REVIEW-04.md
[docs]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/docs/REVIEW-04.md
[solidity]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/rules/solidity-REVIEW-04.md
[web]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/rules/web-REVIEW-04.md
[secrets]: https://github.com/identity-md-launches/goal-3576-shave-swarm-build-just/blob/7668881a425e2cf579f7d63858c18b0be49022f4/auditkit/rules/secrets-REVIEW-04.md
