# Tessera Job 1 · Toolchain and offline verifier

**Review the corrected branch `feature/tessera-job1-offline-v1-r1` at `29df6031d802b7e3e3a7e4cd2a479845e530a9b5`.** This report includes the branch and its predecessor in a Git bundle. A clean import passed offline install, type-check, build and **270 of 270 tests** on Node.js 24.21.0 and npm 11.19.0. The corrected verifier rejects a component or package claim even when both scope labels agree.

**Acceptance remains open.** AC-1 has clean-checkout evidence and no verified hosted CI run. Neither feature ref is on GitHub. There is no PR link. The [published goal repository][trunk] still contains the original defects. Use the bundle below for the fixes. No upstream push, merge, force update or change to Tessera's `main` was made.

## What to check out

| Revision | Repository or ref | Commit | Contents |
| --- | --- | --- | --- |
| U | [khaed1/Tessera][upstream] · `main` | `3fd6badd8508c5532fce4f53a2affab834890eda` | Upstream base, nine documents |
| T | [identity-md-launches/goal-3844-tessera-job-1][trunk] · `main` | `abb83f5297fb782e18591ae5f25ecf6ed58568d9` | Final goal trunk, 107 additive files in separate history |
| F | `feature/tessera-job1-offline-v1` | `8cec8c3ab0b9b94a68e83994c763216bcf73ab4e` | Original integration, sole parent U. Reproduces the reported failures |
| R | `feature/tessera-job1-offline-v1-r1` | `29df6031d802b7e3e3a7e4cd2a479845e530a9b5` | Corrected integration, sole parent F. Changes 11 files, adds nine tests |

The exact goal trunk URL is `https://github.com/identity-md-launches/goal-3844-tessera-job-1.git`. The two bundle refs are directly fetchable after loading their public prerequisites. The bundle is incremental to avoid copying the dependency archives. It contains actual commit and tree objects. **No local commit construction, patch application or author settings are needed.**

### Clean import and test

Start in a new directory containing the raw Markdown file named `report.md`. Use Git, a POSIX shell, [Node.js 24.21.0 LTS][node] and npm 11.19.0. The first block checks the embedded bytes and retrieves the two public prerequisite commits. It stops if the upstream default branch or tip has changed. Review intervening work separately if that happens.

```sh
set -eu
node --input-type=commonjs <<'JS'
const fs = require("node:fs");
const { createHash } = require("node:crypto");
const text = fs.readFileSync("report.md", "utf8").replace(/\r\n/g, "\n");
const block = text.match(/^```base64\n([A-Za-z0-9+/=\n]+)\n```$/m);
if (!block) throw Error("Missing Git bundle in report.md");
const data = Buffer.from(block[1], "base64");
const digest = createHash("sha256").update(data).digest("hex");
if (data.length !== 8093 || digest !== "dca7c9f5bd2d4f1a3154aa11b342c83d93a037dfd7bcd382ff60de346138ec98") {
  throw Error("Bundle integrity check failed");
}
fs.writeFileSync("tessera.bundle", data, {flag: "wx"});
JS
git clone https://github.com/khaed1/Tessera.git Tessera-review
cd Tessera-review
U=3fd6badd8508c5532fce4f53a2affab834890eda
T=abb83f5297fb782e18591ae5f25ecf6ed58568d9
test "$(git branch --show-current)" = main
test "$(git rev-parse main)" = "$U"
git fetch https://github.com/identity-md-launches/goal-3844-tessera-job-1.git "$T:refs/remotes/goal/job1"
test "$(git rev-parse refs/remotes/goal/job1)" = "$T"
```

Continue in `Tessera-review`. From this point the import and checks can run offline. The fetch reads the local bundle. Review `git diff HEAD^ HEAD` for the correction alone.

```sh
set -eu
branch=feature/tessera-job1-offline-v1
git bundle verify ../tessera.bundle
git fetch ../tessera.bundle "refs/heads/$branch:refs/heads/$branch" "refs/heads/$branch-r1:refs/heads/$branch-r1"
git switch "$branch-r1"
test "$(git rev-parse HEAD)" = 29df6031d802b7e3e3a7e4cd2a479845e530a9b5
test "$(git rev-parse HEAD^)" = 8cec8c3ab0b9b94a68e83994c763216bcf73ab4e
test "$(git rev-parse "$branch")" = "$(git rev-parse HEAD^)"
test "$(git rev-parse HEAD^^)" = "$(git rev-parse main)"
test "$(git rev-parse HEAD^{tree})" = 2106db925821ca17695daab144f295e715d3aac9
git fsck --strict --no-dangling
git diff --check HEAD^ HEAD
git diff --stat HEAD^ HEAD
test -z "$(git status --porcelain --untracked-files=all)"
test "$(node --version)" = v24.21.0
test "$(npm --version)" = 11.19.0
TESSERA_STRICT_RUNTIME=1 npm run check
test -z "$(git status --porcelain --untracked-files=all)"
```

### First verification

Run these from the built checkout. The first prints the human report. The second prints one JSON object on stdout. Each returns 0 with `match`, `bytes-match` and a count of 3 for both measurements. Diagnostics go to stderr.

```sh
npm run verify -- --reference fixtures/files/sample.reference.json --file fixtures/files/sample.bin
node dist/cli/verify.js --reference fixtures/files/sample.reference.json --file fixtures/files/sample.bin --scope whole-file --json
```

For a library call, `verifyArtifact(reference, filePath, requestedScope, options?)` returns a promise of a v1 result. This example also tests the high-severity regression on the public function. It fails on F and passes on R.

```sh
node --input-type=module <<'JS'
import assert from "node:assert/strict";
import { readFileSync } from "node:fs";
import { verifyArtifact } from "./dist/verify/index.js";
const ref = JSON.parse(readFileSync("fixtures/files/scope-mismatch.reference.json", "utf8"));
for (const scope of ["component", "package"]) {
  const r = await verifyArtifact({ ...ref, scope }, "fixtures/files/sample.bin", scope);
  assert.deepEqual([r.outcome, r.reasonCode, r.exitCode, r.scope, r.observed],
    ["invalid", "scope-mismatch", 4, scope, {digest: null, byteLength: null}]);
}
JS
```

## Acceptance evidence

The verdicts below apply to **R**. The comparison column records what the original evidence established on **T** or **F** and where the revision probes overturned a pass. All three revisions were built and tested again for this report. The independent batch results predate R.

For each suite named below, use `TESSERA_STRICT_RUNTIME=1 npm run check -- test/NAME.test.mjs` with the indicated name in place of `NAME`. The complete command in the import block runs all seven files. `docs/verifier/acceptance.md` names individual tests.

| Criterion | R verdict | Suite and concrete evidence | Original evidence and limits |
| --- | --- | --- | --- |
| AC-1 · Reproducible checkout and CI | **Partial** | `toolchain` and full check. Clean bundle import, all nine locked archives installed, type-check and clean build passed, 270 passed, 0 failed, 0 skipped. Clean tree after testing. | Both b04 runs each tested T twice. Both b05 runs tested F. All six checks passed 261/261 locally. No passing hosted run for R, F or T was verified. |
| AC-2 · Offline tests | **Pass** | `toolchain` and `acceptance`. Empty project cache, offline npm with unreachable registry, TCP/DNS guard and explicit parent and CLI child refusal tests. | b04-run-b also blocked `connect()` for the staged commands on T. See the separate skip counts below. |
| AC-3 · Validation | **Pass with the v1 helpers** | `contracts` and `acceptance`. Both schemas, 42 reference/result fixtures, malformed UTF-8 and JSON, required and extra fields, version, type, hex and count checks. R rejects rounded fractional lengths and inconsistent matches. | T and F passed the original shape tests but accepted both contradictory results and rounded lengths. Standalone schema validation still does not compare sibling values. |
| AC-4 · Exact bytes | **Pass** | `verifier` and `acceptance`. `sample.bin` contains `abc`. Length 3 and SHA-256 agree, `bytes-match`, exit 0. Empty and binary cases also match. | b04-run-b independently matched 300,001 bytes and a zero-length file. |
| AC-5 · Modified bytes | **Pass** | `verifier` and `acceptance`. `modified.bin` contains `abd`, exit 1 for digest mismatch. `appended.bin` contains `abcd`, exit 1 for excess length. | b04-run-b flipped one bit at byte 150,000 and separately appended a byte. Both returned mismatch. |
| AC-6 · Truncation | **Pass** | `verifier`, `acceptance` and `streaming`. `truncated.bin` contains `ab`. Even a matching prefix digest yields `partial/truncated`, exit 2. R also returned 2 for 512 MiB less one byte. | b04-run-b tested cuts to 300,000, 65,536, 1 and 0 bytes, and a matching 1,000-byte prefix digest. |
| AC-7 · No fallback | **Pass** | `verifier` and `acceptance`. Omitted or absent reference and unsupported method yield exit 3 with separate reasons. A valid SHA-256 digest under an unsupported name cannot match. | b04-run-b tried `sha-512`, `md5`, `sha-1` and the aliases `SHA-256` and `sha256`. No bytes observed. |
| AC-8 · Scope | **Pass on R** | `verifier` directly checks equal unsupported labels on present and absent paths. `acceptance` instruments artifact I/O for CLI rejection. Both paths reject before reading, exit 4, null observations. | **Failed on T and F in the library.** b04 tested the guarded CLI. b06 identified the library gap. See the executable check above. |
| AC-9 · Identity and byte equivalence | **Pass on R** | `verifier` and `acceptance`. Distinct IDs survive equal digests, changed bytes mismatch, and overlapping calls using one mutable object retain A and B. | Sequential fixtures and b04 passed. **Concurrent reuse failed on T and F**, returning B twice. |
| AC-10 · Human and JSON parity | **Pass** | `cli` and `acceptance`. Parse the 12 labelled fields and compare values and process status across modes, including quoted IDs and all outcomes. | b04-run-b compared 46 pairs covering all ten reasons. Display order and visible string quoting can differ. |
| AC-11 · Exit contract | **Pass** | `contracts`, `cli` and `acceptance`. The schema, enum, help, README and observed verification statuses agree. Only a match returns 0. | b04 and b06 corroborated the six mappings. The earlier library could misclassify a scope as a match despite the correct exit mapping. |
| AC-12 · Streaming | **Pass** | `streaming` and `acceptance`. Fixed-size stream, growing inputs and a measured RSS growth limit. The extra R CLI run reached 512 MiB. | b03-streaming and b04 measured RSS including native allocations. See the table below. |
| AC-13 · Technical choices and vocabulary | **Pass on R** | `docs` replays six examples and checks codes and test links. Source inspection confirmed the corrected guide names the actual runtime validator. | b03-guide and b04 replayed the examples. The original plugin attribution was wrong. b06 checked the mapping against U. |

### What changed after reproducing the findings

The original suites passed on T and F even with these defects. Before editing the implementation, the first eight new tests produced seven failures and one pass for valid decimal notation. All eight then passed. A ninth test compares the byte-count decoder with exact integer arithmetic over 3,822 signed decimal and exponent forms.

| Finding | Reproduced on T and F | Correction delivered in R |
| --- | --- | --- |
| Unsupported scope accepted | Direct calls for `component` and `package` each returned `match/bytes-match/0`, 3 bytes. The CLI independently rejected the same `component` labels. | `src/verify/index.ts:227–233` requires both labels to equal `SUPPORTED_SCOPE`. The CLI passes the actual request through. The result schema restricts assessed findings to `whole-file` and `sha-256`. `test/verifier.test.mjs:203` exercises the public export. |
| Identity changed during I/O | Submit A, mutate the same reference to B, submit again, then await both. The two results carried `["B","B"]`. | The verifier copies the validated record and nested fingerprint synchronously. The same calls return `["A","B"]`. Another test mutates scope, count, method and digest after submission. See `test/verifier.test.mjs:214` onward. |
| Contradictory match | For `fixtures/references/results/valid/match.json`, changing just the observed count to 2 or just the observed digest to 64 zeroes passed both validation and parsing. | `src/contracts/index.ts:210` compares measurements after Ajv. The validator reports `consistency` on the offending observed field and the parser throws `ContractValidationError`. Tests also enforce direction for truncation and excess and distinct digests for digest mismatch. |
| Fractional count rounded | Substituting `9007199254740991.1` or `3.0000000000000001` in the reference text gave `io-error/5` on the absent file with rounded counts 9007199254740991 or 3. The latter even matched `sample.bin`. | `decodeContractJson` uses the original numeric token from the Node 24 JSON reviver. It checks the decimal point and exponent without expanding large powers. Both probes now give `invalid/malformed-reference/4` before artifact I/O. `30e-1` remains a valid 3. See `test/acceptance.test.mjs:443` and `test/contracts.test.mjs:388`. |
| Validator attribution | `git grep -n -e ajv-formats -e addFormats -- src` returned no uses. The compiler probe at `test/toolchain.test.mjs:172–175` registers the plugin. | `docs/verifier/README.md` now distinguishes runtime Ajv from the separately installed probe dependency. No plugin was added to the verifier. |

**Validation boundary.** Use `parseVerificationResult(decodeContractJson(text))` to import a result, or `validateVerificationResult` on an exactly decoded value. The portable Draft 2020-12 schema checks structure, supported assessed scope and method, and outcome/reason/exit combinations. Compiling it alone still accepts the two unequal measurement pairs. The helpers enforce their relationship. An already rounded JavaScript number cannot reveal its original spelling. No imported result by itself proves the file was read.

## Implementation and operational meaning

| Component | Files and choices |
| --- | --- |
| Toolchain | `.nvmrc`, `package.json`, `package-lock.json` and `tsconfig.json` pin Node.js 24.21.0 LTS, npm 11.19.0, TypeScript 6.0.3 and `@types/node` 24.19.5. Strict NodeNext compilation emits ESM and declarations under `dist/`. The JavaScript compiler permits a portable vendored lock. |
| Install and CI | `vendor/npm/manifest.json` lists origins, licenses and integrity for nine local archives. `scripts/check.mjs` runs `npm run install:offline`, `npm run typecheck`, a clean `npm run build` and the built-in `node:test` runner. `npm test` runs the files separately without the guard. `azure-pipelines.yml` defines the hosted checks. |
| Contracts | `schemas/artifact-reference.v1.schema.json` and `schemas/verification-result.v1.schema.json` use JSON Schema 2020-12. `src/contracts/index.ts` loads them locally with strict Ajv 8.20.0 (`Ajv2020`). `ajv-formats` 3.0.1 is installed for the compiler probe. Keep `schemas/` alongside `dist/`. |
| Execution | `src/verify/index.ts` exports the verification function. `src/cli/verify.ts` builds to `dist/cli/verify.js`, wired as `verify`. `src/version.ts` supplies `tessera/0.1.0`. Both implementations share this tool ID, so retain the Git SHA when attributing results. |
| Examples and tests | `fixtures/files/`, `fixtures/references/`, `fixtures/cli/` and `fixtures/acceptance/` hold byte, schema, CLI and edge cases. See `docs/verifier/README.md`, `compatibility.md` and `acceptance.md` in the same guide directory. Historical `check-report.md` files predate R. |

Artifact Reference v1 requires `schemaVersion` as the string `"1"`, an opaque `artifactId`, a byte `scope`, `fingerprint.algorithm`, `fingerprint.digest` and a known `byteLength` from 0 through 9007199254740991. V1 hashes the original complete file with incremental Node SHA-256. It uses exact `whole-file` and `sha-256` labels and 64 lowercase hex characters. There is no decoding, normalization, extraction, aliasing or method fallback. Unsupported labels can describe an input so that rejection preserves the assertion.

A Verification Result includes context, expected and observed counts and digests, `toolId`, `schemaVersion`, `outcome`, `reasonCode` and `exitCode`. A null observation means unknown or unobserved. Zero is a real count. The scope field retains the asserted label on rejection. The separate requested label is not stored.

| Exit | Outcome | Reasons | Reading against the canonical contracts |
| ---: | --- | --- | --- |
| 0 | `match` | `bytes-match` | Scoped agreement after a complete read with equal count and digest. |
| 1 | `mismatch` | `digest-mismatch`, `length-exceeded` | Different digest at equal length, or excess bytes. On overrun the stream stops at the first excess chunk. The count is a lower bound and the digest is null. |
| 2 | `partial` | `truncated` | Incomplete input at clean EOF. The digest covers only the observed prefix [0, n). The gap is [n, expected length). |
| 3 | `unverifiable` | `missing-reference`, `unsupported-algorithm` | Insufficient reference evidence or unsupported method. Preserve the reason. |
| 4 | `invalid` | `malformed-reference`, `scope-mismatch`, `bad-usage` | Structural, scope or invocation error. A present JSON null is malformed. |
| 5 | `error` | `io-error` | Read failed or input unavailable. A positive count may survive an interrupted read. There is no final digest. |

Standalone `--help` and `--version` exit 0 without performing verification. The verification exit rule applies to commands that evaluate a reference.

### Compatibility with Tessera

- [Architecture §16.2][architecture] leaves general algorithm selection open. [Requirements §13.2][requirements] recommends SHA-256 as the initial whole-artifact profile, subject to validation under OTD-005. This implementation adopts it provisionally. Exact byte scope matters because a component and its package represent different subjects. No algorithm migration or policy engine is implemented.
- [Canonical contracts §§5.3–5.6][identity] distinguish a logical record, an occurrence and a fingerprint. The local input is one caller-supplied assertion. A path locates the file. Neither a path nor a digest determines identity. The tool accepts opaque IDs and does not register or enforce UUIDs. Equal bytes never merge records, and a mismatch never updates the reference.
- [VerifyArtifactIntegrity §5.10][operation], [§18][outcomes] and the [D-03 lifecycle][lifecycle] use several levels of detail. The table above is a local mapping. The single outcome combines integrity findings and operation failures. It cannot separately encode unavailable versus failed, competing assertions, all unknown states or a general inconclusive assessment. Exit numbers, exact spelling, known length and wire version are local choices.
- [Reference integrity and partial data §§53.1–53.2][partial] require more context for preservation. V1 lacks source-copy provenance, producer, assertion history, artifact version, time, evidence links and retry history. A read error after progress or early overrun cannot certify full coverage. A match establishes no publisher identity, authorization, license, safety or manifest completeness. This tool implements only local comparison.

### Offline and memory evidence

The strict runs used `npm ci --offline --ignore-scripts --no-audit --no-fund` with a fresh cache and an unreachable registry. The runner loads a JavaScript TCP/DNS guard into test processes. This is application-level isolation. In a separate T experiment, b04-run-b intercepted `connect()` across the staged install, type-check, build and `npm test`. It observed zero connection attempts, 258 passes, three guard-specific skips and zero failures. The guarded toolchain suite then passed 16/16 under that interception. The other two guard probes passed in ordinary strict runs. That experiment did not separately block unconnected UDP.

The implementation uses `createReadStream` with a default 64 KiB high-water mark and one incremental hash. The reference JSON is read separately into memory. The bound applies to artifact streaming with fixed chunk size. `--max-old-space-size=32` limits V8 old space only. Peak resident set size (RSS) also includes native buffers and runtime overhead.

| Run | Input sizes in MiB | Peak RSS in KiB in the same order | Result |
| --- | --- | --- | --- |
| R, imported checkout, `test/streaming.test.mjs` | 1 / 16 / 128 | 79,336 / 87,000 / 97,176 | All matched. Growth 17,840 KiB, below the 24,576 KiB limit. |
| R, separate built CLI checks | 16 / 128 / 512 | 87,236 / 97,336 / 96,876 | All matched. One byte short at 512 MiB gave partial, exit 2, 98,000 KiB. |
| T, b04-run-b, maximum of five runs per size | 16 / 128 / 512 | 87,544 / 98,284 / 98,252 | All matched. A separate one-byte truncation gave partial, 97,812 KiB. |
| T, b04-run-a | 16 / 128 / 512 | 88,624 / 98,272 / 104,000 | All matched. This source check was flagged, as noted below. |

For the additional R run, each 65,536-byte chunk contained `0x42` with its starting byte offset written into its first four bytes as an unsigned little-endian integer. The generator updated a separate SHA-256 reference while writing. Each CLI process ran with the same 32 MiB old-space limit. A preload recorded `process.resourceUsage().maxRSS` at exit. The truncation retained the original 536,870,912-byte reference. These measurements demonstrate the tested scaling behavior, without setting a universal RSS ceiling.

## Repository and review record

**Preflight.** On 2026-12-23, public Git access and a fresh [Tessera checkout][upstream] confirmed default `main` at U, tree `a13c53b14d4c5c8e7ff35bb38a0fbdaf8714ca61`. U recorded the first-release technology recommendation. Its preceding commits were `4699e468cbd164b53219edabd3675bf4a8196cac` (operations) and `233eaf8cc9242af35f4990fa1af9ab3e466504f8` (compatibility). U contained only architecture and strategy documents. No separate numbered assessment, standalone schemas, toolchain or CI existed there. The assignment supplies the AC numbering.

**Provenance.** The independent b05 replays and this revision reproduced F with tree `0888e8c1fbe21f22dbc4c47cc0c7407c211b85bd`. A new local feature branch started at U. The 107 paths of T were added without collisions. The original commit used T's author identity for both roles, timestamp `1797994590 +0000` for both dates and message `feat: add Node.js toolchain and offline artifact verifier (Tessera Job 1)`. R then changed the verifier, CLI, result contract, tests and documentation on its own branch. Its tree is `2106db925821ca17695daab144f295e715d3aac9`. Both F and R have 116 files, 107 additions relative to U, zero modifications or deletions of upstream files. U and T are the bundle prerequisites. Only U is in the feature ancestry.

**Run record.** T and reconstructed F each passed 261/261 again on the pinned versions. Two clean imports of R each passed 270/270 with no failures, cancellations, skips or todos. The second replay used the four shell blocks extracted from this report, including the bundle integrity check, both CLI modes and the direct scope regression. Both imports passed `git bundle verify`, `git fsck --strict --no-dangling`, tree and parent checks and clean status. These R runs were local.

The runner counts seven files, while Node reports 13 suites. On R the files contribute 16 toolchain, 63 contract, 21 verifier, 22 CLI, one streaming, 144 acceptance and three guide tests. The memory table reports the first R import. On the second import, the 1 / 16 / 128 MiB tests peaked at 79,408 / 86,372 / 96,612 KiB respectively.

**Batch sources.** The 13 supplied results matched their declared SHA-256 values. These short names identify the original result records, with the corresponding batch and item names for traceability.

| Results | Batch and scope of evidence |
| --- | --- |
| `b01-live-baseline` | `tessera-repository-readiness/live-baseline`, upstream tree and contract inventory. |
| `b02-toolchain` | `tessera-offline-v1/toolchain`, dependency graph, lock, CI and 16 tests. An early separate rerun exited 254 with a missing package manifest. Later clean runs on T and F contained the manifest and passed. |
| `b03-contracts`, `b03-verifier`, `b03-cli` | `tessera-verifier-v2` items `contracts`, `verifier` and `cli`, original 59, 18 and 22 tests respectively. |
| `b03-streaming`, `b03-vectors`, `b03-guide` | Same batch, items `streaming`, `vectors` and `guide`. One memory test, 142 acceptance tests with 48 CLI vectors, three guide tests. Some contracts and vector checks used Node 24.22.0/npm 11.19.1. The guide and final acceptance runs used the exact pins. No Node 22 result is claimed. |
| `b04-run-a`, `b04-run-b` | `tessera-trunk-acceptance-v3/run-a` and `run-b`, independent clean T checks and generated cases. Their local AC-1 passes exclude hosted CI. |
| `b05-run-a`, `b05-run-b` | `tessera-branch-replay-v3/run-a` and `run-b`, independent F parent, tree, file diff, strict checks and publication survey. |
| `b06-review` | `tessera-compat-review-v3/review`, canonical mapping, unsupported equal scopes, partial coverage and response vocabulary. |

The source checker flagged b01-live-baseline, b04-run-a and b05-run-a without an explanation. The live checkout, both run-b records and this revision's reruns independently support the central claims. The original handoff target was refused for length, so T has no `handoff/` script or bundle. This revision supplies the two refs directly in this report.

### Publication and remaining checks

- `git ls-remote --exit-code --heads` for each feature ref returned 2 against both repositories. Both advertised only `main`. The [upstream pull request list][pulls] had no entries. No remote write was attempted.
- GitHub returned HTTP 422 for the [F check query][f-checks] and [R check query][r-checks] because the commits were absent. The [T checks][t-checks] and [T statuses][t-status] each reported zero. The public [upstream Actions runs][actions] were also empty. These observations cannot exclude a private Azure run. There is **no verified successful run ID or URL** for the delivered revision.
- The GitHub workflows directory was protected during implementation. [The root Azure pipeline][pipeline] targets branch pushes and PRs into `main`, provisions the pinned runtime on Ubuntu 24.04, runs the strict offline check and checks clean status. Provisioning may require network access. The YAML alone cannot establish hosted execution.
- To close AC-1, an authorized repository maintainer can publish the imported R branch under its unused name with `git push origin feature/tessera-job1-offline-v1-r1`, open a review PR into `main`, connect Azure Pipelines to the repository's `azure-pipelines.yml` and queue the branch. Retain the successful run URL and confirm its source version is exactly `29df6031d802b7e3e3a7e4cd2a479845e530a9b5`. Keep the PR unmerged.

[upstream]: https://github.com/khaed1/Tessera/tree/3fd6badd8508c5532fce4f53a2affab834890eda
[trunk]: https://github.com/identity-md-launches/goal-3844-tessera-job-1/tree/abb83f5297fb782e18591ae5f25ecf6ed58568d9
[node]: https://nodejs.org/dist/v24.21.0/
[architecture]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/architecture-baseline.md#L1013-L1024
[requirements]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/requirements-taxonomy-and-traceability.md#L357-L365
[identity]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L194-L263
[operation]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L348-L357
[outcomes]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L858
[lifecycle]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/logical-data-model-and-lifecycle-state-machines.md#L508-L527
[partial]: https://github.com/khaed1/Tessera/blob/3fd6badd8508c5532fce4f53a2affab834890eda/docs/architecture/canonical-data-contracts-and-domain-interface-specifications.md#L1779-L1800
[pulls]: https://github.com/khaed1/Tessera/pulls?q=is%3Apr
[f-checks]: https://api.github.com/repos/khaed1/Tessera/commits/8cec8c3ab0b9b94a68e83994c763216bcf73ab4e/check-runs
[r-checks]: https://api.github.com/repos/khaed1/Tessera/commits/29df6031d802b7e3e3a7e4cd2a479845e530a9b5/check-runs
[t-checks]: https://api.github.com/repos/identity-md-launches/goal-3844-tessera-job-1/commits/abb83f5297fb782e18591ae5f25ecf6ed58568d9/check-runs
[t-status]: https://api.github.com/repos/identity-md-launches/goal-3844-tessera-job-1/commits/abb83f5297fb782e18591ae5f25ecf6ed58568d9/status
[actions]: https://api.github.com/repos/khaed1/Tessera/actions/runs
[pipeline]: https://github.com/identity-md-launches/goal-3844-tessera-job-1/blob/abb83f5297fb782e18591ae5f25ecf6ed58568d9/azure-pipelines.yml

## Git bundle

The clean-import commands read the following block from the raw Markdown. The decoded Git v2 bundle is 8,093 bytes. Its SHA-256 is `dca7c9f5bd2d4f1a3154aa11b342c83d93a037dfd7bcd382ff60de346138ec98`.

<details>
<summary>Incremental Git bundle for F and R in Base64</summary>

```base64
IyB2MiBnaXQgYnVuZGxlCi0zZmQ2YmFkZDg1MDhjNTUzMmZjZTRmNTNhMmFmZmFiODM0ODkwZWRh
IFRlc3NlcmEgYmFzZQotYWJiODNmNTI5N2ZiNzgyZTE4NTkxYWU1ZjI1ZWNmNmVkNTg1NjhkOSBw
dWJsaXNoZWQgYWRkaXRpb25zCjhjZWM4YzNhYjBiOWI5NGE2OGU4Mzk5NGM3NjMyMTZiY2Y3M2Fi
NGUgcmVmcy9oZWFkcy9mZWF0dXJlL3Rlc3NlcmEtam9iMS1vZmZsaW5lLXYxCjI5ZGY2MDMxZDgw
MmI3ZTNlM2E3ZTRjZDJhNDc5ODQ1ZTUzMGE5YjUgcmVmcy9oZWFkcy9mZWF0dXJlL3Rlc3NlcmEt
am9iMS1vZmZsaW5lLXYxLXIxCgpQQUNLAAAAAgAAABqfHXiclZBNTsMwEEb3OcXsEVXz0yRGiE3Z
gARI9ARje9IYajuyx6W9PZNyAryyPvvze2NORNDU295q1ezGpjZYD73aWURdd93UqB0N9c62iEZV
CyYKDKMhM5oW9VYrrTrsRxpbpToz9G1T99pMgxx2VGHhOSZ4sdJyfH17BhMDJ6cLS/z4BPWgBqXG
rRrhbiurMtF7x0z/KlWTuzyAdsHCzxxPdD+5E4GZyXxn4AgYwHlfGLXEuWjvcnYxSG7hjCdnkQno
7IRoqKo+6YsMQwm5LEtMTBayiQtlQAaeCU5OJ0xX0LEEK5sNHAIueY4MhGYGzJkSrwRNU0zC5ETo
XThuYL9aAV1QCK+Hj3fQV4EbeYnzTcgT5pLIrx8tg2eXWbSEsY8prV6rQZLrzhMci0jfamgtJDom
+huNKXPeVL9e+qIsnBJ4nKWOMU7EMBBF+5xiShDSynZs4qDVioIGJKi4wHg8o/WS2MgZFnF7UnAD
fvml99/XzgwmxsiRrCR2VpzLiTz5icjQ5M1EztoUQ8rDJ3auCqPk+4Q5x2AihTA6IfYSRnQogimO
Ps6GMw74pefW4TnvVNGf1yc4Vtbv1j8ey1+35kOpV1xKPoGd5mmefZgN3Jk9A7V1Lar8j4lBGPUB
9rfw1jIfLhtoawudsVTAmqGJLKUyYNciSApX7kXK7rx5523jjvDSEtjb4Rf0AWD68gkDJj5bT0/R
QDddKmQ4hMcaVw+Bgnicu8l8k3lCk/mjRA//FKa+/vu3JMQ0Ms8m2f18z2liAAQKaZkVJaVFqcUM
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
```

</details>
