# modelhub-cli: goal write-up

## Outcome

The goal built `modelhub-cli`, a Python 3.11+ command-line package for the model hub on Ethereum Sepolia (chainId 11155111). All seven command groups the objective lists are implemented, wired into one CLI and run from the merged code. It is not yet a clean release: 2 of 692 unit tests and 4 of 13 release checks fail on the merged commit, and no transaction or upload has ever been sent with it.

- **Repository:** https://github.com/identity-md-launches/goal-3795-build-python-3-11-cli.git
- **Commit the waves reached (trunk):** `48cec2e876c011aacd737fab315f1027898f7ea3` (branch `main`; the first wave merged as `98a5db0c121141b676761b66afbe85e05ece5012`)

What I checked on that commit after the merge (details in "Checks on the merged commit"):

- The three packaged ABI files are byte-identical to launch-3792 `abi/*.json` at `26d45bc689fe20edbc608eb0ce85fbf14816e75d`, and match the pinned SHA-256s.
- `manifest build`, `manifest verify`, `pin --provider dry-run`, `repo create`, direct `commit push`, `attest submit` and `benchmark submit` all work offline in preview mode. Their calldata starts with the selectors the independent reference computed.
- `staking status` reads the deployed SecurityStaking contract on Sepolia and prints the warning. Staking writes refuse without `--force-v1-staking`.
- The deployed ModelRegistry returns the same EIP-712 domain separator the offline reference predicted.

What is open:

- The failing tests and checks have four small causes: two broken test fixtures, a missing help string, and one key-name disagreement (`size` against `sizeBytes`). None is a wrong command result. They are listed under "Open defects".
- Every `--send` path (transactions, EIP-712 signing, IPFS and Arweave uploads) has been run only against mocks.
- The goal's three episodes were spent before the merged code could be tested, so these defects were found in this write-up and not repaired. 17 of the 30 items were used.

## What is in the repository

41 tracked files; no vendored dependencies or build output.

| Path | Content |
|---|---|
| `pyproject.toml` | setuptools project `modelhub-cli` 0.1.0, Python >=3.11, entry points `modelhub` and `modelhub-cli`, package data for `py.typed` and the ABI files |
| `src/modelhub_cli/cli.py` | argparse dispatcher `main(argv=None) -> int`; exit codes 0, 1 (error), 2 (usage), 130 |
| `src/modelhub_cli/manifest.py` | `modelhub.manifest/1` build and verify, offline |
| `src/modelhub_cli/pin.py`, `providers/__init__.py` | bundle of manifest + README; `Provider` protocol, `register_provider`, Kubo and Arweave transports |
| `src/modelhub_cli/chain.py` | address and RPC settings, guarded reads, previews, wallet sends, typed-data signing |
| `src/modelhub_cli/eip712.py` | `pushCommitBySig` typed data, digest check, signed push |
| `src/modelhub_cli/registry.py` | `repo create`, `commit push` |
| `src/modelhub_cli/adapter.py` | `attest submit`, `benchmark submit` |
| `src/modelhub_cli/staking.py` | `staking status` and the two gated writes |
| `src/modelhub_cli/abi.py`, `abis/*.json`, `abis/SHA256SUMS` | hash-checked loader and the three 26d45bc ABI files |
| `src/modelhub_cli/validation.py` | slug, manifestCID, changelog URI, bytes32 and address validators |
| `tests/test_*.py` (11 files) | 692 offline pytest cases with mocked RPC, wallet and uploads |
| `checks/test_release.py` | builds the wheel and sdist, installs them and runs the installed CLI with sockets blocked; not part of the default `pytest` run |
| `README.md`, `docs/*.md` (9 pages) | usage per component |

## Requirements against the merged commit

"Observed" means I ran it on commit `48cec2e`. "Mocked" means the only evidence is the unit tests with test doubles.

| Requirement | State | Evidence |
|---|---|---|
| `manifest build <dir> --out` producing `modelhub.manifest/1` | Met | Observed. Output carries `name` (slug), `license`, `links`, `hardware`, `readme` hash and `builds`, each with `format`, optional `quantization`, optional `bittorrent.infoHash` (40 hex) and `infoHashV2` (64 hex), and indexed `shards` with `path`, `sizeBytes`, `sha256` and `sources`. Several builds and multi-shard builds come from `--spec`. |
| Slug rules and length bounds | Met | Observed: slug `Ab` is refused. Slug is 3-96 bytes of `a-z 0-9 - _ . /` with alphanumeric ends, as `ModelHubSpec.isValidSlug` at 26d45bc. Manifest and spec are capped at 1 MiB, with limits on builds (256), shards per build (4096) and sources per shard (16). |
| `manifest verify` offline | Met | Observed: a clean directory exits 0; an appended byte gives `size-mismatch` and `sha256-mismatch`; a deleted shard gives `missing`; both exit 1. |
| Shard `sources [{type, ref}]`, unknown types preserved and ignored by verify | Met | Observed: a `future-net` source survived the build unchanged and verify passed. An `ipns://` ref on an `ipfs` source is refused at build. The nine named types are in `KNOWN_SOURCE_TYPES`. |
| `pin --provider <ipfs\|arweave\|dry-run>` returning `manifestCID` | Partly | Observed for `dry-run`. The `ipfs` (Kubo HTTP API) and `arweave` (externally signed transaction) uploads are mocked only. |
| Provider plug-in interface | Met | `Provider` protocol and `register_provider` in `providers/__init__.py`; mocked tests replace a provider. |
| `repo create` with the five relations | Met in preview | Observed: calldata for `acme/base-model` / BASE equals the reference vector byte for byte, and the printed `repoId` is `keccak256(slug)`. BASE with a base id, and FINETUNE without one, are refused locally. |
| `commit push` direct | Met in preview | Observed: selector `0xf17cad3f`, arguments in contract order. |
| `commit push --via-eip712` (domain, nonce, deadline, epoch) | Implemented; not observed end to end | Both reference digests (role epoch 3 and 4) pass in `tests/test_eip712.py`. The live domain separator matches. The preview needs an existing repository on chain, and I had none to read (see "Not verified"). |
| `attest submit`, `benchmark submit` | Met in preview | Observed: selectors `0x56b450d2` and `0x2ca8017c`; the benchmark is one tuple in ABI order. |
| `staking status` with owner, treasury, resolver, tokens and warning | Met | Observed against Sepolia (values below). |
| Staking writes blocked unless `--force-v1-staking` | Met | Observed: both write commands exit 1 with "staking writes are frozen", with and without `--send`. Enforced twice: in `staking.py` and again in `chain.submit`. |
| Forced staking writes use only `stakeWithTerms` and `commitChallengeInRound` | Met | `chain.py` allows exactly these two for SecurityStaking and refuses any other write method. Observed: with the force flag set, the two encode to `0x3d043ac6` and `0xe481ab6e`. |
| `--dry-run` / `--send` gating | Met | Preview is the default; the two flags are mutually exclusive (observed, exit 2). |
| Pinned addresses with CLI and environment overrides | Met | `--registry`, `--adapter`, `--staking`, `--rpc-url`, `--from` override `MODELHUB_REGISTRY`, `MODELHUB_ADAPTER`, `MODELHUB_STAKING`, `MODELHUB_RPC_URL`, `MODELHUB_FROM`, which override the three pinned defaults. |
| Chain and code check before sending | Met, mocked for sends | `--send` requires chainId 11155111 and code at all three effective addresses, then simulates with `eth_call`. Observed on a read: overriding `--staking` to an address without code gives "No deployed code at effective SecurityStaking address." |
| manifestCID accepts only IPFS CIDs and Arweave tx ids | Met | Observed: `ipns://…` and `https://…` are refused before any RPC call; a bare CIDv1 and an `ar://` id are accepted. 193 validator tests pass. |
| ABI loader for the 26d45bc files, SHA-256s recorded | Met | `abi.load_abi` checks package bytes against pinned digests before parsing. Digests are in `abis/SHA256SUMS`, `abi.py` and `docs/abi.md`. |
| Typed modules | Partly | `py.typed` is shipped. Plain `mypy` is clean on all 13 source files; `mypy --strict` reports 4 errors (see defect 4). |
| pytest tests with mocked RPC and ABI fixtures; no keys or RPC URLs | Partly | 692 tests, 2 failing (defect 1). My scan of `src`, `tests`, `checks` and the docs found no RPC endpoint and no private key; the signature tests create throwaway accounts at run time. |

## Checks on the merged commit

I ran these on a fresh clone of `48cec2e`, with the declared dependency ranges installed (web3 7.16.0, eth-account 0.13.7, eth-abi 5.2.0, eth-utils 5.3.1, multiformats 0.3.1, pytest 9.2.0) on Python 3.12. The wave's items ran in parallel and each saw only the first wave's files, so their own reports cover components tested against stand-ins for their peers. The numbers below are for the assembled code.

### Unit tests: `python -m pytest` gives 690 passed, 2 failed

| File | Result |
|---|---|
| `tests/test_validation.py` | 193 passed |
| `tests/test_manifest.py` | 123 passed |
| `tests/test_chain.py` | 94 passed |
| `tests/test_registry.py` | 93 passed |
| `tests/test_pin.py` | 60 passed |
| `tests/test_adapter.py` | 35 passed |
| `tests/test_eip712.py` | 30 passed |
| `tests/test_abi.py` | 24 passed |
| `tests/test_cli.py` | 16 passed |
| `tests/test_package.py` | 16 passed |
| `tests/test_staking.py` | 6 passed, **2 failed** |

The staking item reported that it could not run pytest at all, and the CLI item reported its tests as never executed. The CLI tests pass; the two staking failures are defect 1.

### Release check: `python -m pytest checks/test_release.py` gives 9 passed, 4 failed

The wheel and sdist build, install and import correctly, and the installed ABI files match their pins. The 4 failures are defects 2 and 3. I ran the remaining steps of the failed flow by hand and they pass: `pin --provider dry-run` returns a `manifestCID`; the `commit push` preview has `sent: false` and data starting `0xf17cad3f`; `ipns://` and `https://` are refused with a message containing "mutable".

### ABI files

I fetched the three files again from `raw.githubusercontent.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/26d45bc689fe20edbc608eb0ce85fbf14816e75d/abi/` and compared them with the trunk's copies: identical.

| File | Bytes | SHA-256 |
|---|---:|---|
| `ModelRegistry.json` | 24033 | `abd4a4bc3fec791c6230877c01e99605e0ae51de211f05724279f2ec05e97481` |
| `AgentReputationAdapter.json` | 14614 | `a330c2e492b3289a882d3574c3e6111aad142b3e1bf75fefeccbe9fc8a81b162` |
| `SecurityStaking.json` | 43555 | `d2f0c7273f4802dfd99d1c5e55d3007b2a1be886f2c1035aa06a1e705e669be8` |

The goal-3791 ABIs were not used at any point.

### Read-only checks on Sepolia

Made on 2026-12-18 near block 12,365,190 through the public endpoint `https://ethereum-sepolia-rpc.publicnode.com`. Reads only; nothing was signed or sent.

| Check | Result |
|---|---|
| `eth_chainId` | `0xaa36a7` (11155111) |
| Code at ModelRegistry `0x733e096be00cd6c20ef0ee06258f4bf48ff3324b` | present, 10,176 bytes |
| Code at AgentReputationAdapter `0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026` | present, 8,093 bytes |
| Code at SecurityStaking `0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5` | present, 20,933 bytes |
| `modelRegistry()` on the adapter and on staking | both return the pinned registry |
| Registry `DOMAIN_SEPARATOR()` | `0x1c740f8f602b530a48aba7b53d89b56d2cfaeb612eef84802ba0cd622c3bafc4`, equal to the offline reference |
| Registry `eip712Domain()` | name `ModelRegistry`, version `1`, chainId 11155111, verifying contract the registry |

`modelhub staking status --rpc-url <that endpoint>` exited 0 and printed the warning on stderr and this on stdout:

| Field | Value |
|---|---|
| owner | `0xf8aD3F88B0E0d177aa8c5E6BE1E13410FD41CDc7` |
| treasury | `0xf8aD3F88B0E0d177aa8c5E6BE1E13410FD41CDc7` |
| resolver (`disputeResolver()`) | `0x0000000000000000000000000000000000000000` |
| supportedStablecoinCount | 0 |
| supportedTokens | empty |

With no resolver and no supported token, the deployed staking contract cannot take a stake at all today: `currentTermsHash()` itself reverts with `ResolverNotSet()` (`0xd0911750`). That agrees with treating it as frozen.

## Open defects

None of these was repaired; each is a small change.

1. **Two staking tests fail because of their own fixtures** (`tests/test_staking.py`).
   - `test_status_preserves_partial_reads` (line 71) builds its fake with `failures={"supportedStablecoinAt": "offline"}`, which fails every index, then expects only index 1 to fail. With a fake that fails only index 1, `_status` returns tokens 0 and 2, one error for index 1 and exit 1, as intended (I ran this).
   - `test_forced_sends_are_forwarded_in_contract_argument_order[commitChallengeInRound]` (line 106) reads `params[3]` from a three-item tuple before branching. With that fixed, the forced challenge reads `getPosition` and forwards `(positionId, commitment, round)` (I ran this).
   - Effect: `python -m pytest` exits non-zero on the trunk.
2. **`staking` is missing from the top-level `--help` list.** `staking.register` adds its parser without `help=`, so argparse omits it; `stake-with-terms` and `commit-challenge-in-round` are likewise unlisted under `staking --help`. The commands exist and run. This fails three release checks.
3. **Size key name.** The manifest writes `sizeBytes`; `checks/test_release.py:384` looks for `size`. The objective says "byte sizes" and "one sha256 and size" without naming the key. One of the two has to change; the requester should say which name consumers expect.
4. **`mypy --strict` reports 4 errors**, all "does not explicitly export attribute" for `eth_utils` imports at `validation.py:25` and `eip712.py:9`. Importing from the defining submodules clears them.
5. **Preflight reverts are not explained.** `chain.py` replaces every RPC error with one generic message so that provider text cannot leak. A forced `stake-with-terms` against today's Sepolia contract therefore ends with "Chain operation failed…" and never says `ResolverNotSet()`. Decoding known custom errors from the ABI would fix this.
6. **A forced staking preview needs an RPC endpoint.** It reads `currentTermsHash()` or `getPosition()` first, so unlike the other previews it cannot run offline.
7. **The staking warning goes to stderr only.** It is printed on every staking command and in the top-level help, but it is not in the stdout JSON, so a script that keeps only stdout loses it.
8. **Error wording.** A bad `ipfs` or `arweave` shard source ref is refused with a message that names `manifestCID`, because it reuses that validator.

## Using it

### Set up and test

```sh
git clone https://github.com/identity-md-launches/goal-3795-build-python-3-11-cli.git
cd goal-3795-build-python-3-11-cli && git checkout 48cec2e876c011aacd737fab315f1027898f7ea3
python3 -m venv .venv && . .venv/bin/activate
python -m pip install -e '.[test]'
python -m pytest                                   # 690 pass, 2 fail (defect 1)
python -m pip install 'setuptools>=69' wheel
python -m pytest checks/test_release.py            # 9 pass, 4 fail (defects 2, 3)
```

Entry points: `modelhub`, `modelhub-cli` and `python -m modelhub_cli`. Commands print JSON on stdout, and warnings and one-line errors on stderr.

### Offline commands

```sh
modelhub manifest build ./my-model --out manifest.json --slug acme/base-model [--spec spec.json]
modelhub manifest verify manifest.json ./my-model
modelhub pin manifest.json --provider dry-run --readme ./my-model/README.md
modelhub repo create --slug acme/base-model --relation BASE
modelhub repo create --slug acme/ft --relation FINETUNE --base-repo-id 0x<64 hex>
modelhub commit push --repo-id 0x<64 hex> --parent-hash 0x<64 hex> --manifest-cid <cid> [--changelog-uri <uri>]
modelhub attest submit --identity-registry 0x… --agent-id 7 --commit-hash 0x… --schema 0x… --claim-hash 0x… --claim-uri ''
modelhub benchmark submit --identity-registry 0x… --reputation-registry 0x… --agent-id 7 --subject-agent-id 42 \
  --commit-hash 0x… --value 950 --value-decimals 2 --result-hash 0x… --benchmark-tag mmlu-5shot --result-uri ''
```

Without `--send` each chain command prints `{"sent": false, "to", "method", "data"}` and opens no connection. Without `--spec`, `manifest build` makes one single-shard build per file; `docs/manifest.md` gives the spec format for quantizations, multi-shard builds, BitTorrent hashes and sources.

### Commands that need an RPC endpoint

```sh
export MODELHUB_RPC_URL=<your Sepolia endpoint>
modelhub staking status
modelhub commit push --via-eip712 --dry-run --signer 0x<author> --repo-id … --parent-hash … --manifest-cid …
modelhub commit push --via-eip712 --send --signer 0x<author> --from 0x<relayer> --deadline <unix seconds> …
modelhub repo create --slug acme/base-model --relation BASE --send --from 0x<account>
```

- **Wallet.** No key is ever read by the CLI. `--send` asks the RPC endpoint itself to act as the wallet: `eth_sendTransaction` for transactions and `eth_signTypedData_v4` for the EIP-712 push. The endpoint must therefore hold the `--from` (and `--signer`) account, as a local wallet or signing proxy does. A plain public endpoint serves reads and previews only.
- **Transactions.** The request carries `from`, `to`, `data` and `chainId`; the wallet chooses gas, fees and nonce. The CLI returns the transaction hash and does not wait for a receipt.
- **EIP-712.** Nonce (`nonces(repoId, signer)`) and role epoch (`roleEpoch(repoId)`) are read live; the local digest must equal the contract's `hashPushCommit` before signing and again before relaying. The deadline defaults to one hour ahead. Only externally owned accounts can sign; contract-wallet (ERC-1271) signers are not supported.
- **Staking.** `staking stake-with-terms` and `staking commit-challenge-in-round` need `--force-v1-staking` to preview and `--force-v1-staking --send` to broadcast. The CLI approves no tokens.

### Pinning for real

- **IPFS:** `modelhub pin manifest.json --provider ipfs --endpoint <Kubo API base URL> --send` posts the bundle to `/api/v0/add`. The CID Kubo returns can differ from the dry-run preview, which is a raw-codec CIDv1 of the bundle bytes.
- **Arweave:** export the bundle with `--bundle-out`, sign a data-only transaction over exactly those bytes with your own Arweave tool, then pass it with `--signed-tx signed.json --endpoint <gateway> --send`. The CLI does not sign, estimate fees or wait for mining.
- `pin` uploads the manifest and README only, never the model shards. A preview identifier (`published: false`) is not proof of storage.

## Contract facts the CLI relies on

From the four `contract-vectors` references, each computed from the 26d45bc ABI and sources after checking the file's SHA-256, and re-derived by me in episode 3.

| Call | Canonical signature | Selector |
|---|---|---|
| `repo create` | `createRepo(string,bytes32,uint8)` | `0x13a1dff0` |
| `commit push` | `pushCommit(bytes32,bytes32,string,string)` | `0xf17cad3f` |
| `commit push --via-eip712` | `pushCommitBySig(bytes32,bytes32,string,string,address,uint256,bytes)` | `0x173e7468` |
| `attest submit` | `attest(address,uint256,bytes32,bytes32,bytes32,string)` | `0x56b450d2` |
| `benchmark submit` | `submitBenchmark((address,address,uint256,uint256,bytes32,int128,uint8,bytes32,string,string))` | `0x2ca8017c` |
| forced stake | `stakeWithTerms(bytes32,address,uint256,bytes32)` | `0x3d043ac6` |
| forced challenge | `commitChallengeInRound(uint256,bytes32,uint32)` | `0xe481ab6e` |

- Relations encode as BASE 0, FINETUNE 1, QUANTIZED 2, ADAPTER 3, MERGE 4. BASE requires a zero base id; the others a non-zero, existing one. `repoId = keccak256(slug)`.
- The registry checks only length on-chain: manifestCID 1-128 bytes, changelog URI 0-256 bytes. The immutable-identifier rule is CLI policy. The CLI accepts a bare CID or Arweave tx id and also the `ipfs://<cid>` and `ar://<txid>` forms, which the 26d45bc spec allows; the exact string given is what is sent and signed.
- EIP-712 domain: name `ModelRegistry`, version `1`, chainId 11155111, verifying contract the registry. Type: `PushCommit(bytes32 repoId,bytes32 parentHash,string manifestCID,string changelogURI,address signer,uint256 nonce,uint256 deadline,uint64 roleEpoch)`, type hash `0x8be64f1916f497dc9a6ff4ba381dc5f9b43f0f256dd018692a76fa65894b69ae`. Nonce and epoch are signed but are not call arguments.
- SecurityStaking has no single token-list getter; tokens are enumerated with `supportedStablecoinCount()` and `supportedStablecoinAt(i)`. The resolver is `disputeResolver()`.
- The hold on staking (REL-01, same-commit voting, SS-02, SS-06) is the requester's policy. The staking reference found that `docs/audit/staking.md` at 26d45bc records SS-02 as fixed and SS-06 as open, and does not mention REL-01 or same-commit voting; the contract has no on-chain pause for the two write functions.

## How the goal ran

Three episodes, three batches, 17 of 30 items, all 17 accepted. No child jobs, deployments or publications were called for or made.

| Batch | Kind | Items | Results this report rests on |
|---|---|---:|---|
| `foundation` | code wave, merged as `98a5db0` | 3 | `foundation/package` (project, entry points, 16 tests), `foundation/validation` (validators, 193 tests), `foundation/abis` (accepted, but it reported a failed download and delivered no files) |
| `contract-vectors` | research | 4 | `contract-vectors/registry`, `/signature`, `/adapter`, `/staking`: selectors, argument order, EIP-712 digests, staking reads |
| `sepolia-cli` | code wave, merged as `48cec2e` | 10 | `sepolia-cli/abi`, `/chain`, `/manifest`, `/pin`, `/registry`, `/signature`, `/adapter`, `/staking`, `/cli`, `/release` |

- Episode 1 planned five code waves; the plane admits one wave at a time and refused four of them.
- Episode 2 kept the first wave running and added the research batch.
- Episode 3 found the ABI files missing from the trunk and spent the last planning decision on one ten-item wave covering everything else, the ABI files included. `sepolia-cli/abi` delivered them; I confirmed the bytes above.
- Because that wave was the last, the parallel items could not see each other, and no later wave could build the assembled tree. The checks in this report are the only run of the merged code.

## Not verified

- **No on-chain write.** No repository was created, no commit pushed, no attestation or benchmark submitted, no stake or challenge sent. All send paths are covered by mocked transports only.
- **No wallet.** `eth_sendTransaction` and `eth_signTypedData_v4` were never exercised against a real wallet.
- **EIP-712 against the contract's own hash.** I did not compare the CLI's digest with the deployed `hashPushCommit`: that call reverts with `RepoNotFound` for an unknown repository, and I could not list existing repositories because the free public endpoints I tried either refuse wide `eth_getLogs` ranges or have pruned the history. The evidence is the matching live domain separator plus the two offline digest vectors in the tests.
- **No upload.** Neither the Kubo nor the Arweave path has touched a real endpoint.
- **Deployed bytecode identity.** I confirmed code exists at the three addresses and that their cross-references agree, not that the bytecode was compiled from 26d45bc.
- **Python 3.11.** The package declares it, but every run was on Python 3.12 or newer.
- **BitTorrent info hashes** are format-checked only; they cannot be recomputed from the shard bytes. `manifest verify` does not report files that are in the directory but not in the manifest.
