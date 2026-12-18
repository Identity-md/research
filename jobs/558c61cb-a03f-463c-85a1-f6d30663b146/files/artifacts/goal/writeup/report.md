**The `modelhub-cli` 0.1.0 source deliverable is available at [the completed repository][repo], pinned to commit [`ee21e274fb7342761b360f009b503794c1528073`][release].** It declares Python 3.11+, targets Ethereum Sepolia (`11155111`), and implements the requested manifest, pinning, repository, commit, reputation, and staking-status commands. Both `modelhub` and `modelhub-cli` invoke `modelhub_cli.cli:main`; `python -m modelhub_cli` uses the same dispatcher.

The final landed acceptance result reports **576 passed, 0 failed on Python 3.12.3**, a successful wheel build and clean installation, and tests against the installed package. These are contributor-reported results, corroborated by the committed [acceptance record][acceptance]; they are not a live-service certification. No live Sepolia submission, IPFS upload, or Arweave upload was verified. The final full suite was not run on Python 3.11. The source and test inventory was independently inspected for this write-up. Evidence: `b03-acceptance`, `goal.json` trunk and batch state.

The goal record shows all three batches settled: `foundation` accepted 3/3 items, `build-targets` landed 11/11 targets, and `release-repairs` landed 4/4 targets. Both target batches have no stuck or unchecked targets. The 18 accepted items used 18 of the 30 available items. The final commit above supersedes the earlier 537-test baseline at `572f33fb40c2a264e318ec977b6c1f0b0311b3dc`.

The named application files exist in that repository, rather than being duplicated inside this report:

| Delivered path | Purpose and evidence |
| --- | --- |
| [pyproject.toml][packaging] | Setuptools/PEP 517 packaging, distribution metadata, Python floor, both console scripts, runtime dependencies, and test/build extra. `b01-package`. |
| [src/modelhub_cli/manifest.py][manifest] | Typed manifest construction, serialization, validation, and offline shard verification. `b02-manifest`, `b03-manifest`. |
| [src/modelhub_cli/chain.py][chain] | Shared Sepolia transport, effective-target checks, calldata preview, simulation, transaction submission, and staking write gate. `b02-chain`. |
| [src/modelhub_cli/eip712.py][eip712] | ModelRegistry v1 typed data, domain/struct/commit hashing, EOA signing and recovery. `b02-eip712`. |
| [src/modelhub_cli/cli.py][cli] and `__main__.py` | Command registration, JSON output, exit statuses, and redacted operational diagnostics. `b02-cli`. |
| [src/modelhub_cli/abi.py][abi] and `abis/26d45bc/{ModelRegistry,AgentReputationAdapter,SecurityStaking}.json` | Packaged published ABIs and strict loader with explicit directory overrides. `b01-contracts`. |
| `src/modelhub_cli/{options,pin,arweave,repo,commit,reputation,staking}.py` and `py.typed` | Configuration, provider clients, command handlers, and PEP 561 marker. Corresponding component results below. |
| [tests/][tests], [README.md][readme], [docs/contracts.md][contracts], [docs/acceptance.md][acceptance] | Fifteen test modules, operating instructions, ABI/protocol provenance, and acceptance evidence. |

The inspected release contains 14 Python source modules and 15 Python test modules. All parsed successfully with `ast.parse`; this confirms syntax and file presence, not runtime behavior or strict type-checker success.

The command coverage is as follows. Put options after the command leaf, as shown in the [user guide][readme].

| Command | Delivered behavior |
| --- | --- |
| `manifest build <dir> --out manifest.json` | Writes deterministic `modelhub.manifest/1` JSON with repository metadata, links, hardware fields, multiple builds or quantizations, and indexed shards with relative paths, byte sizes, and SHA-256 digests. Supply the slug through `--slug` or model metadata. Optional `infoHashV1`/`infoHashV2` fields are accepted. |
| `manifest verify <manifest.json> <dir>` | Works offline, validates manifest structure, and recomputes sizes and SHA-256. Reports `missing`, `unlisted`, `size_mismatches`, and `sha256_mismatches`; a mismatch sets `ok: false` and CLI exit status 1. |
| `pin <manifest.json> --provider <ipfs\|arweave\|dry-run>` | Selects the manifest and a regular sibling `README.md`, with `--readme` taking precedence. Reports when README is absent. Uploads require `--send`; model weights are excluded. Provider-specific identifier semantics are detailed below. |
| `repo create --slug <slug> --relation <relation> [--base-repo-id <id>]` | Supports `BASE`, `FINETUNE`, `QUANTIZED`, `ADAPTER`, and `MERGE`; validates slug and base rules, derives the repository ID, and encodes `createRepo`. Dry-run/send check repository existence and any required base. |
| `commit push --repo-id <id> --parent-hash <hash> --manifest-cid <cid> [--changelog-uri <uri>] [--via-eip712]` | Direct EOA `pushCommit`, or ModelRegistry v1 EIP-712 `pushCommitBySig`. Validates bytes32 inputs and UTF-8 string bounds; handles nonce, deadline, and role epoch. Only send signs. |
| `attest submit` and `benchmark submit` | Target AgentReputationAdapter using the published argument layouts. Validate addresses, IDs, hashes, numeric ranges and string limits; dry-run/send check commit existence and sender authority. Submission results decode attestation ID or benchmark ID plus feedback index from events. |
| `staking status` | Reads owner, treasury, dispute resolver, linked registry, and supported stablecoins with decimals and minimum stake at one block. Prints the freeze warning on stderr and includes it in JSON. |

Evidence for these rows is `b02-manifest`, `b02-pin`, `b02-repo`, `b02-commit`, `b02-reputation`, `b02-staking`, and their later repair results. The final [manifest][manifest], [pin][pin], and [commit][commit] implementations were also read during write-up verification.

Manifest metadata can come from `modelhub.json` inside the model directory or an explicit `--meta` file. CLI repository fields override metadata. Root files belong to the `default` build, and each immediate subdirectory forms a separate build, including nested files. A nonempty `default/` directory together with root files is rejected because both would have the same build name. Metadata and the selected output manifest are excluded from enumeration; other regular files in the model directory are included. Shard indexes start at zero within each build. Symlinks and escaping shard paths are rejected. Evidence: `b03-manifest`, [manifest implementation][manifest].

The slug must fully match `[a-z0-9][a-z0-9._/-]{1,94}[a-z0-9]`: 3–96 lowercase ASCII bytes, alphanumeric ends, and only the documented separators internally. Adjacent separators are allowed by this contract rule; a slug must not be interpreted as a filesystem path. The file-size limit is **16 MiB (16,777,216 bytes) of the actual serialized UTF-8 JSON, including indentation and the trailing newline**. Verification bounds input before parsing. Additional local policy caps are 256 builds, 100,000 shards, and 64 fields each for links and hardware. These are CLI policies. The registry separately limits `manifestCID` to 1–128 UTF-8 bytes and `changelogURI` to 0–256 bytes. Optional torrent hashes are syntax-checked as 40/64 hexadecimal characters; the CLI neither generates torrents nor proves that the supplied info hashes describe the shards. Evidence: `b03-manifest`, `b01-contracts`, [contract reference][contracts].

Pinning has three deliberately different outputs:

| Provider | Identifier and side effects |
| --- | --- |
| `dry-run` | Returns a local raw CIDv1 derived from the manifest bytes, with `preview: true`. It is not a directory CID, does not cover the README, and does not establish remote availability. This provider never uploads, even with `--send`. |
| `ipfs` | With `--send`, adds the selected files through the configured IPFS HTTP API, requests a pinned wrapping directory, and returns that directory's CID as `manifestCID`, with per-file receipt data. Without send, `manifestCID` and `receipt` are null. |
| `arweave` | With `--send`, signs and posts format-2 file transactions and then an Arweave paths manifest; returns the paths-manifest transaction ID as `manifestCID`. Requires a funded RSA JWK wallet supplied by the operator. Without send, it returns an unsigned bundle preview and null identifier/receipt. |

An explicit README path must exist and be a regular non-symlink file. Automatic selection examines only the manifest's sibling `README.md`; unsafe candidates fail before upload, and no parent directories are searched. A missing sibling is reported as a manifest-only bundle. Provider receipt checks require coverage of the submitted files. Run `manifest verify` before pinning: pinning checks the manifest schema and bundle inputs, but does not independently verify the model's shard contents. Evidence: `b02-arweave`, `b02-pin`, `b03-bundle`, [pin implementation][pin].

**SecurityStaking v1 remains frozen by default pending v2 fixes for REL-01, same-commit voting, SS-02, and SS-06.** The CLI enforces this policy in both the staking handlers and the shared chain write path. `staking stake` and `staking challenge` are refused in every mode without explicit `--force-v1-staking`. Force alone enables a preview; it neither repairs v1 nor authorizes a broadcast. Broadcasting additionally requires `--send`. There is no environment variable that enables send or bypasses the staking acknowledgement. Evidence: `b01-options`, `b02-chain`, `b02-staking`, `b03-acceptance`, [staking source][staking].

The common modes preserve the following boundary:

| Mode | Behavior |
| --- | --- |
| Default preview | No signature, broadcast, or upload. Direct transaction commands encode calldata offline. EIP-712 preview needs RPC reads and a public sender; staking status also needs reads. A preview is not evidence that chain preconditions pass. |
| `--dry-run` | Direct transactions use simulation and gas estimation without broadcasting. EIP-712 commits return checked unsigned typed data; they do not simulate `pushCommitBySig` or return a gas estimate for it. Pinning performs no upload. |
| `--send` | Enables signing and broadcast, or provider upload. Ethereum signing uses the operator-supplied `MODELHUB_PRIVATE_KEY`; a configured sender must match it. Staking retains its separate force requirement. |

The flags are mutually exclusive. Direct dry-runs can use `--sender` without a private key. The EIP-712 repair also preserves this public-sender path. CLI option abbreviations are rejected. Results are JSON on stdout; warnings/errors use stderr. Exit statuses are 0 for successful results, 1 for a handled operational error or literal `ok: false`, and 2 for invalid command syntax. Evidence: `b01-options`, `b02-cli`, `b02-harden`, `b03-commit`.

For signed commits, the domain is `name=ModelRegistry`, `version=1`, `chainId=11155111`, with the effective registry as `verifyingContract`. The signed fields include repository ID, parent hash, manifest CID, changelog URI, signer, nonce, deadline, and `uint64 roleEpoch`. The final handler selects a block before reading domain, nonce, and epoch. Dry-run/send additionally compare `headOf`, check `isRepoWriter`, and compare the local digest with `hashPushCommit` at that snapshot. Only send creates the EOA signature and calls `pushCommitBySig`. The deadline is the snapshot timestamp plus an integer duration of 1–604800 seconds; omission defaults to 3600, while explicit zero is rejected before RPC use. These checks do not reserve chain state: the head, role or nonce can change before mining. Evidence: `b02-eip712`, `b03-commit`, [commit source][commit].

The deployment defaults are exactly those in the objective:

| Contract | Sepolia address | CLI / environment override |
| --- | --- | --- |
| ModelRegistry, ownerless and immutable | `0x733e096be00cd6c20ef0ee06258f4bf48ff3324b` | `--model-registry` / `MODELHUB_MODEL_REGISTRY` |
| AgentReputationAdapter, ownerless and append-only | `0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026` | `--agent-reputation-adapter` / `MODELHUB_AGENT_REPUTATION_ADAPTER` |
| SecurityStaking, frozen by CLI policy | `0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5` | `--security-staking` / `MODELHUB_SECURITY_STAKING` |

CLI values take precedence over environment values, then pinned defaults. Address environment aliases ending in `_ADDRESS` are also accepted, but simultaneous spellings must agree. Overrides must be distinct, nonzero valid addresses. The chain ID cannot be changed away from Sepolia. There is no built-in RPC URL: supply `--rpc-url` or `MODELHUB_RPC_URL`. `--sender`/`MODELHUB_SENDER` supplies a public sender, and `--abi-dir`/`MODELHUB_ABI_DIR` selects explicit ABI files. IPFS uses `--ipfs-api`/`MODELHUB_IPFS_API` and optional `MODELHUB_IPFS_TOKEN`; Arweave uses `--arweave-wallet`/`MODELHUB_ARWEAVE_WALLET` and `--arweave-gateway`/`MODELHUB_ARWEAVE_GATEWAY`. Full configuration is documented in the [README][readme].

When accessing the chain, the client checks the node's chain ID, code at the effective target, the pinned runtime SHA-256 where the address is known, and the target's registry link or signing domain as applicable. Offline previews do not perform these deployment checks. For an arbitrary override address, nonempty code and interface/link/domain checks do not authenticate the deployment's implementation; independent verification remains necessary. Staking roles and supported tokens are read from current state, not inferred from constructor arguments. Evidence: `b02-chain`, `b02-staking`, [chain implementation][chain].

ABI provenance is anchored to [`26d45bc689fe20edbc608eb0ce85fbf14816e75d` in the contract repository][abi-release]. The packaged files are the original JSON arrays. The loader accepts either a raw array or an artifact containing an `abi` array, checks the complete published interface and any supplied name/revision metadata, and does not fetch replacements. Missing override files fail rather than silently falling back. The following raw SHA-256 fingerprints were recomputed from the delivered package during this write-up and match `docs/contracts.md`:

| ABI file under `src/modelhub_cli/abis/26d45bc/` | Raw SHA-256 |
| --- | --- |
| `ModelRegistry.json` | `abd4a4bc3fec791c6230877c01e99605e0ae51de211f05724279f2ec05e97481` |
| `AgentReputationAdapter.json` | `a330c2e492b3289a882d3574c3e6111aad142b3e1bf75fefeccbe9fc8a81b162` |
| `SecurityStaking.json` | `d2f0c7273f4802dfd99d1c5e55d3007b2a1be886f2c1035aa06a1e705e669be8` |

The contracts contributor reports an independent solc **0.8.30** rebuild matching explorer creation code and runtime code after accounting for constructor arguments and compiler-declared immutables. Its record associates all three deployments with Sepolia block **12364805**. This is a reported bytecode comparison, not explorer certification or a fresh chain observation in this report. The source commit was unsigned; Blockscout marked the contracts unverified, Sourcify had no match, and the release manifest's stated solc **0.8.38** did not reproduce all deployed lengths. These qualifications remain part of the provenance record. Evidence: `b01-contracts`, [committed contract evidence][contracts].

The final repair wave addressed concrete defects found after the earlier acceptance pass:

| Repair | Final behavior and evidence |
| --- | --- |
| Root shards lost when a `default/` subdirectory existed | Build rejects the name collision; verification scans all files independently of grouping, so omitted root files are reported as unlisted. `b03-manifest`. |
| Manifest bound checked compact JSON rather than bytes written | One serializer produces and checks the actual pretty-printed UTF-8 output. Verification reads at most the cap plus one byte before rejecting oversized input. `b03-manifest`. |
| Loaded manifests skipped build-time validation | Verification checks slug/repository metadata, links/hardware, build names/counts, torrent hash format, shard caps, and finite numbers; shard indexes must be integers rather than booleans or floats. Directory traversal errors are no longer silently ignored. `b03-manifest`. |
| EIP-712 dry-run previously produced a signature | The hardening result removed signing without send; later repair tests preserve unsigned preview/dry-run and public-sender use. `b02-harden`, `b03-commit`. |
| Explicit zero deadline reset to the default; reads preceded snapshot selection | Zero is rejected, the snapshot comes first, and dry-run/send check parent and writer before signing. `b03-commit`. |
| Bare `pin` omitted a sibling README | A safe sibling is now selected automatically, explicit override wins, omission is reported, and incomplete provider receipts fail. `b03-bundle`. |
| Documentation lagged behind repaired behavior | README and integration assertions now describe unsigned dry-run, automatic README selection, build-name collision rejection and the exact size cap. `b03-acceptance`. |

The final acceptance evidence distinguishes whole-suite checks from subsets; the following counts must not be added together:

| Reported check | Result |
| --- | --- |
| Full source suite: `python -B -m pytest -p no:cacheprovider -q` | **576 passed, 0 failed**, Python 3.12.3. |
| Focused integration, manifest integrity, manifest, commit, and pin modules | **94 passed**; a subset of the full suite. |
| Wheel build using `python -B -m build --wheel --no-isolation` with the disposable source copy and output directory | Built `modelhub_cli-0.1.0-py3-none-any.whl`. |
| Clean wheel installation and external console smoke script | **14 console checks passed** across both scripts; all **3 packaged ABIs** loaded successfully. |
| Integration tests outside the source tree, with pytest `pythonpath` disabled | **7 passed**, importing the installed wheel. |
| Acceptance target assertion and `git diff --check` | Exit 0. |

These results come from `release-repairs/acceptance` (`b03-acceptance`; SHA-256 `7b662d03b5ffe2478dced8cb74721f60e7178379097a0f41b6b2aa939d215e24`) and the [pinned acceptance document][acceptance], which retains exact commands. Tests use mocked RPC/HTTP and generated accounts. The earlier staking contributor did run Python 3.11: 85 focused tests passed, and the then-current 155-test suite passed twice. That is evidence for an earlier subset, not the final 576-test release on Python 3.11. The reported third-party `websockets.legacy` warning did not fail the suites. The manifest repair's temporary pytest shim was superseded by the final real-pytest run.

For this write-up, all 18 supplied result files were read and their SHA-256 values checked against the assignment. All 15 JSON results parsed as objects reporting `status: done` and check exit code 0. The final source archive was fetched by its exact commit and inspected in memory; required files, package metadata, ABI JSON, fingerprints, and Python syntax were checked. The final application suite was **not rerun during the write-up**. The report itself was checked for UTF-8 encoding, the 64,000-byte bound, cited source paths, and its embedded decision object's JSON shape. The supplied decision checker was applied to that object. These checks supply evidence of their stated scope only.

To obtain and exercise the delivered source in an ordinary Python development environment:

```sh
git clone https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli.git modelhub-cli
cd modelhub-cli
git checkout --detach ee21e274fb7342761b360f009b503794c1528073
python3 -m venv .venv
. .venv/bin/activate
python -m pip install '.[test]'
modelhub --version
PYTHONDONTWRITEBYTECODE=1 python -B -m pytest -p no:cacheprovider -q
```

The declared runtime dependencies are Web3 7, eth-account 0.13, eth-abi 5, eth-utils 5, requests 2, and cryptography 42 or later, within the ranges in [pyproject.toml][packaging]. Installing those dependencies may need network access or an existing local package cache. A built wheel was tested by the contributor; this handoff delivers the pinned source and report, not a separately attached wheel or an offline dependency bundle.

A local manifest workflow, using the operator's real model directory, is:

```sh
modelhub manifest build "$MODEL_DIR" --slug "$MODEL_SLUG" --out manifest.json
modelhub manifest verify manifest.json "$MODEL_DIR"
modelhub pin manifest.json --provider dry-run --readme "$README_PATH"
modelhub repo create --slug "$MODEL_SLUG" --relation BASE
```

For RPC-backed checks, configure the operator's own Sepolia endpoint and use actual IDs and hashes from the selected registry:

```sh
modelhub repo create --slug "$MODEL_SLUG" --relation QUANTIZED \
  --base-repo-id "$BASE_REPO_ID" --sender "$SENDER" --dry-run
modelhub commit push --repo-id "$REPO_ID" --parent-hash "$PARENT_HASH" \
  --manifest-cid "$MANIFEST_CID" --via-eip712 --sender "$SENDER" \
  --deadline-seconds 3600 --dry-run
modelhub staking status
```

The shell variables above stand for operator-provided values, not generated accounts, sample private keys, or invented on-chain IDs. A preview repository ID does not establish that the repository exists, and a dry-run pin CID does not establish that files are hosted. The [README][readme] gives full attestation/benchmark arguments and explicit send examples.

Remaining validation limits are material: live deployment state, funded signing, transaction mining, provider acceptance/propagation and subsequent retrieval were not exercised. Arweave uses inline transaction data and remains subject to gateway body limits. Full strict typing has not been demonstrated; the repository component reported an `eth_utils.keccak` export typing diagnostic. The EOA signing path is implemented; the supplied evidence does not establish an ERC-1271 wallet workflow or a separate relayer-account interface. None of these limits changes the default staking freeze.

The orchestration acceptance criteria also have an evidence gap. This write-up assignment authorizes **only `artifacts/goal/writeup/report.md`** and names no decisions-file output. The supplied `goal.json` has no `decide` path or prior decisions object; no decisions-named file was found in the pinned source archive. Its batch briefs are truncated and omit the per-item variables, scopes and complete output specifications. Their visible openings each assign one component, piece, or repair, and the landed results identify the individual outputs, but the complete historical briefs cannot be revalidated from this handoff. Accordingly, this report does not claim that a separate decisions JSON file exists or that every original expanded brief was independently checked.

The following closeout record is one JSON object using the reference's `notes`, `spawn`, and `finish` fields. It is embedded in the sole authorized Markdown output, **not a substitute assertion that a separate decisions file was delivered**. No additional batches are requested. The decision checker can validate this closeout object's brief-screen scope, but it cannot recover the missing historical decisions or certify application behavior.

```json
{
  "notes": "Close out the application source at ee21e274fb7342761b360f009b503794c1528073 in https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli.git. All 18 items are accepted. Final contributor acceptance reports 576 passing tests on Python 3.12.3 and successful installed-wheel checks. Preserve the staking freeze and disclose live-service, final Python 3.11, strict-typing, and historical decisions/brief evidence limits in the report. This closeout object is embedded because the write-up assignment permits only report.md.",
  "spawn": [],
  "finish": true
}
```

For traceability, the cited input identifiers refer to the supplied contributor results below. Their original logical paths follow `artifacts/goal/batches/<batch>/items/<item>/result.md` for foundation and `result.json` for the two target batches; the temporary `.imd/reads/artifacts/` copies are not deliverables. The report incorporates the conclusions needed from them.

| Input | Batch/item | One piece delivered |
| --- | --- | --- |
| `b01-package` | `foundation/package` | Package metadata, initializer, typing marker, and packaging tests. |
| `b01-contracts` | `foundation/contracts` | Published ABI resources, loader, contract evidence and loader tests. |
| `b01-options` | `foundation/options` | Typed settings, override precedence, mode and staking acknowledgement parsing. |
| `b02-manifest` | `build-targets/manifest` | Initial manifest builder/verifier and focused tests. |
| `b02-chain` | `build-targets/chain` | Guarded chain client and mocked transport tests. |
| `b02-eip712` | `build-targets/eip712` | Typed-data/hash/sign/recover implementation and compatibility tests. |
| `b02-arweave` | `build-targets/arweave` | Arweave transaction and paths-manifest client with mocked tests. |
| `b02-pin` | `build-targets/pin` | Provider selection, bundling, upload gates and receipt tests. |
| `b02-repo` | `build-targets/repo` | Repository creation, relation/base validation and tests. |
| `b02-commit` | `build-targets/commit` | Initial direct and signed commit handler; later signing/snapshot repairs supersede its original behavior. |
| `b02-reputation` | `build-targets/reputation` | Attestation/benchmark submission, ABI encoding, validation and event decoding. |
| `b02-staking` | `build-targets/staking` | Read-only status, explicit write acknowledgement and Python 3.11 subset tests. |
| `b02-cli` | `build-targets/cli` | Dispatcher, module entry point, initial README and CLI tests. |
| `b02-harden` | `build-targets/harden` | Unsigned EIP-712 dry-run repair, integration tests and historical 537-test acceptance. |
| `b03-manifest` | `release-repairs/manifest` | Enumeration, serialization-limit and loaded-manifest integrity repairs. |
| `b03-commit` | `release-repairs/commit` | Deadline validation, snapshot order, parent/writer checks and unsigned-path regressions. |
| `b03-bundle` | `release-repairs/bundle` | Automatic safe README selection and receipt coverage checks. |
| `b03-acceptance` | `release-repairs/acceptance` | Final documentation reconciliation, 576-test acceptance, wheel and external integration checks. |

[repo]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli
[release]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/tree/ee21e274fb7342761b360f009b503794c1528073
[packaging]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/pyproject.toml
[manifest]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/manifest.py
[chain]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/chain.py
[eip712]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/eip712.py
[cli]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/cli.py
[abi]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/abi.py
[pin]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/pin.py
[commit]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/commit.py
[staking]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/src/modelhub_cli/staking.py
[tests]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/tree/ee21e274fb7342761b360f009b503794c1528073/tests
[readme]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/README.md
[contracts]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/docs/contracts.md
[acceptance]: https://github.com/identity-md-launches/goal-3798-build-python-3-11-cli/blob/ee21e274fb7342761b360f009b503794c1528073/docs/acceptance.md
[abi-release]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/commit/26d45bc689fe20edbc608eb0ce85fbf14816e75d
