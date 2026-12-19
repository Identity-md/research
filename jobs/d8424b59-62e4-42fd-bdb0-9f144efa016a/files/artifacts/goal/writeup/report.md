# modelhub-archiver · Python 3.11 testnet handoff

[Service repository](https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11) at [`06918c0a85ea79275b861e4cdc385ddb663bb55f`][tree] · [Operator runbook][readme] · [Validation record][validation]

**Use a supervised first pass.** The service can discover Hugging Face revisions, mirror eligible files to Filecoin Calibration, pin a bundle and register it on Sepolia. All 563 offline tests passed. A funded two-model run remains unverified. The shipped timer invokes `run --send`, so enabling it authorizes spending.

Three limits matter before scheduling.

- **The planner can accept models that cannot be archived.** One selected shard below 127 bytes can leave the entire download on disk and charged to the daily budget. The check comes after torrent creation.
- **Exit 0 can conceal failed revisions.** A single transient import error can leave a revision waiting indefinitely for an operator to run `retry`. Monitor the JSON report after every pass.
- **The Sepolia balance check comes after upload and pinning.** An overfunded sender can stop registration even when it has enough ETH to cover the fee. Check the dedicated accounts and remaining budgets before using `--send`.

## 1. What was delivered

The service commit above uses [modelhub-cli][cli-docs] at `52fa7147737b82518e279953b16fff5dee46dcd4`. The [SmolLM2 manual run][manual] demonstrates the upstream CLI.

| In the service repository | Purpose | Landed evidence |
| --- | --- | --- |
| [`pyproject.toml`][package], [`src/modelhub_archiver/`][src] | Typed package, `py.typed`, `app.py` entry point, `__main__.py`, configuration, adapters and pipeline | `e03-build/layout`, `core`, `adapters`, `app`, `pipeline` |
| [`README.md`][readme], [`config/archiver.example.toml`][example], [`docs/validation.md`][validation] | Installation, configuration, commands, recovery, deployments and test record | `e03-build/docs`, superseded by `e04-harden/runbook` |
| [`tests/`][tests], [`tools/check.py`][checker] | Pytest-compatible suites, offline fakes and standard-library test driver | `e03-build/scenarios`, `e04-harden/integration`, `runbook` |
| [`deploy/systemd/modelhub-archiver.service`][unit], [`deploy/systemd/modelhub-archiver.timer`][timer], [`Dockerfile`][docker] | One-pass service, daily scheduling and non-root container | `e03-build/layout`, `e04-harden/runbook` |
| [`scripts/e2e_testnet.py`][e2e] | Two fixed revisions, explicit live consent, JSON lines and bounded receipt lookups | `e03-build/e2e`, `e04-harden/explicit-send`, `progress` |

The service invokes the unchanged `modelhub` executable with an argument list and parses its JSON stdout, including structured funding requests on nonzero exits. It uses HTTP for discovery, a Calibration reader for payment evidence, web3 with the CLI's packaged registry ABI for Sepolia reads, and an optional direct Pinata upload. The two wallet RPCs sign through the CLI's `--rpc-url` interface. No private key input, mainnet route, torrent client, frontend or contract change is included. See `e03-build/modelhub`, `adapters` and `e04-harden/calibration`, `sepolia`.

## 2. Start in plan mode

On a POSIX system with Python 3.11, Git, Node 20+ and npm, use a new checkout. The Python environment must contain both the archiver and the CLI so registry reads can load `modelhub_cli/abis`.

```sh
git clone https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11.git modelhub-archiver
cd modelhub-archiver
git checkout --detach 06918c0a85ea79275b861e4cdc385ddb663bb55f
python3.11 -m venv .venv
. .venv/bin/activate
python -m pip install . "web3==7.16.0"
python -m pip install "git+https://github.com/khaed1/claude@52fa7147737b82518e279953b16fff5dee46dcd4#subdirectory=modelhub-cli"
cp -n config/archiver.example.toml archiver.toml
mkdir -p data watch
touch denylist.txt
chmod 0600 archiver.toml denylist.txt
```

For this local checkout replace the copy's `[paths]` table with the following. Paths resolve from the working directory. Keep live settings private and use absolute paths for scheduled operation.

```toml
[paths]
data_dir = "./data"
database = "./state.sqlite3"
denylist = "./denylist.txt"
watch_dir = "./watch"
```

```sh
modelhub-archiver --config archiver.toml run
modelhub-archiver --config archiver.toml status
modelhub-archiver --config archiver.toml report
python scripts/e2e_testnet.py --config archiver.toml
```

The service plan contacts HF, invokes import previews and can persist local rows and events. It stops before model downloads, publication and payment. The e2e plan only reads configuration and prints the fixed pair offline. Both programs require the literal `--send` to execute the live pipeline. Abbreviations such as `--sen` fail with exit 2.

Before live use, prepare the CLI's [Filecoin bridge][fc-docs] and make its path available to the process that runs the service.

```sh
npm install --prefix ./synapse @filoz/synapse-sdk@3 viem
export MODELHUB_SYNAPSE_DIR="$(pwd)/synapse"
```

Replace every chain placeholder with the requester's wallet and read RPC URLs, sender addresses and intended Sepolia registry. Use dedicated accounts. The Calibration payer also needs FIL for gas. Choose reachable Kubo or configure Pinata with its JWT supplied privately at runtime. Check the limits in sections 3–5 first. An ordinary service pass with spending enabled is `modelhub-archiver --config archiver.toml run --send`.

## 3. How a revision advances

SQLite stores one row for each `(repo, hf_commit)`. **Stage** is the last completed step. **Status** determines whether the next pass will advance it. The database uses WAL, full synchronization and a run lock. It retains sizes, `info_hash`, `piece_cids`, `bundle_cid`, Filecoin and registry transaction hashes, USDFC cost, gas in wei, timestamps and `last_error`. History, events, reservations and takedown records survive restarts. Keep the database and managed files together. See [state store][store] and `e03-build/state`.

| Checkpoint | What the service does |
| --- | --- |
| `discovered` | Reads HF `/api/models` by descending downloads, merging tag streams. Filters by limit, pipeline tags, minimum downloads and full repository size. The CLI preview resolves the actual HF commit. |
| `previewed` | Saves selected size, licence, builds and slug. A completed pair is skipped. A new SHA gets a separate row and, on successful publication, a new registry commit under the same archive slug. |
| `downloaded` | Rechecks policy, saved preview, disk and bytes. Calls `hf import OWNER/NAME@SHA --download` with output paths and a byte bound. The CLI verifies HF hashes. Recognized licence or hash refusals are logged as `refused` and skipped without override. |
| `torrent` | Calls `torrent create --write-manifest` with configured trackers. Records the first infoHash on the row and all build torrents in events. With seeding enabled, atomically copies each torrent to the watch directory. |
| `filecoin` | First checks the downloaded shards with `filecoin upload --dry-run`. After budget checks, uses `--network calibration --send --parallel 4 --https-mirrors --write-manifest`. Records copy evidence, PieceCIDs, exposed funding hashes and the manifest digest. |
| `pinned` | Rechecks the Filecoin manifest digest. Builds the bundle with `pin --provider dry-run --bundle-out`. Publishes with CLI `pin --provider ipfs` or Pinata `pinFileToIPFS` with `cidVersion` 1. After removing an optional `ipfs://` prefix, the CID must match exactly. A mismatch blocks registry work. |
| `registered` | Reads `repoIdOf(slug)` and checks existence with `repoExists` because an ID alone does not establish existence. Creates an absent repository with `repo create --relation BASE`, then reads `headOf` for the parent of `commit push`. Verifies receipt, chain, sender, registry and matching `RepoCreated` or `CommitPushed` fields, including parent and manifest CID for the push. |
| `done` status | Keeps managed files for seeding. With seeding disabled it deletes only the managed revision directory after verified registration, then marks the row done. There is no independent retrieval check. |

Implementation evidence comes from `e03-build/ingest`, `storage`, `publish`, `pipeline` and `e04-harden/revisions`, `calibration`, `integration`, `sepolia`. The hardening results describe the final checks where earlier implementations differ.

### Filecoin eligibility is checked too late

**Unmet for unattended discovery.** The [HF adapter][hf-adapter] sums metadata sizes. The service uses the CLI's default selection without `--include` or `--exclude`. Its import preview exposes build totals. Neither discovery nor preview screens individual selected files for Filecoin eligibility. The [pinned CLI][fc-check] enforces **127 through 68,182,605,824 bytes per manifest shard**, including support files. The root README is separate. The [storage step][storage] reaches this check only after downloading the selection, charging `bytes_per_day` and creating torrents.

For [EleutherAI/pythia-14m at cf967c0][pythia], the main build totals 30,264,046 bytes, yet `generation_config.json` is 111 bytes. With synthetic data matching the recorded sizes, the service charged **30,274,606 bytes** including the README. The CLI's Filecoin dry run rejected the file before a paid upload. The service exited 0 with `stage=torrent`, `status=failed` and the filename and range in `last_error`. The files remained under `data_dir` with seeding off. A second pinned pass made no CLI call. After `retry`, only the same failing Filecoin preview ran again. This revision cannot progress with the current selection.

The example considers up to 20 text-generation models with at least 10,000 downloads and a 50 GiB repository cap. The independent review found three affected revisions among 17 planned on 2026-12-19. I verified the potential download sizes below by applying the pinned CLI's file selection and build grouping to HF metadata. Rankings can change.

| HF snapshot | Selected bytes including README | Smallest selected shard | Bytes |
| --- | ---: | --- | ---: |
| [openai-community/gpt2 · 607a30d][gpt2] | 4,088,601,005 | `tokenizer_config.json` | 26 |
| [openai/gpt-oss-20b · 6cee5e8][oss] | 41,301,463,946 | `special_tokens_map.json` | 98 |
| [nvidia/Qwen3.6-35B-A3B-NVFP4 · 1355db6][qwen] | 23,462,476,222 | `configuration.json` | 58 |

Together these selections total **68,852,541,173 bytes**, more than the example's **53,687,091,200 bytes per day**. The budget can defer later downloads, while failed revisions continue to occupy disk. Use `--only` with checked snapshots or denylist known incompatible repositories before a broad pass. The service lacks a per-shard pre-download skip and automatic cleanup for these failures.

### Slugs and source spelling

The CLI's lowercase `archive/<owner>/<name>` slug is preserved. The [engine][target] also lowercases the HF ID before calling `hf import`. SQLite, `status`, `report` and revision paths therefore show `eleutherai/pythia-14m` for `EleutherAI/pythia-14m`. The [importer][import] copies that spelling into the manifest's source link. The [lowercase HF metadata request][lowercase] returned a 307 redirect. In the offline comparison, changing only the source link's case changed the [CLI bundle][bundle] CID. The HF SHA and registry slug remained the same.

## 4. Two-model Calibration and Sepolia exercise

Both pins are Apache-2.0 image classifiers. The script's explicit `--only` targets bypass popularity, tag and full-listing-size filters. The selected-size limit, denylist, takedowns and spending checks still apply.

| HF model | Pinned commit | Selected bytes | Smallest shard |
| --- | --- | ---: | ---: |
| [timm/mobilenetv3_small_100.lamb_in1k][mobile] | `76b303ec28c466e9df37f4745dfb7aef20ab87ae` | 10,246,897 | 586 bytes |
| [timm/resnet18.a1_in1k][resnet] | `491b427b45c94c7fb0e78b5474cc919aff584bbf` | 46,846,617 | 755 bytes |

The pair selects **57,093,514 bytes** including both READMEs, below 1 GB combined. The per-shard minima come from `e02-viability/model-pair` and the pinned HF metadata. Both [SmolLM2-135M at 93efa2f][smol] and Pythia above include a 111-byte `generation_config.json` by default. The [upstream manual][manual] used a different, filtered SmolLM2-135M-Instruct revision.

**Before spending**, check the actual payer and sender balances against section 5. The [script][preflight] rejects unresolved placeholders, a discovery limit below 2, a per-repo cap below 46,846,617 or byte and disk caps below 57,093,514. It checks both wallet chain IDs (Calibration 314159 and Sepolia 11155111), then both CLI previews for identity, commit, licence, gating, slug and size. It compares **each build total** to 127 bytes. It cannot detect a 111-byte shard inside a larger build. It reads **no Sepolia balance** during preflight.

Once configured, the requester can run the exercise with their own wallet RPCs.

```sh
python scripts/e2e_testnet.py --config archiver.toml --send
modelhub-archiver --config archiver.toml report
```

The script emits JSON lines for stages, receipt lookups, per-model results and a final summary. Each model reports timings, infoHash, PieceCIDs, bundle CID, available funding and registry hashes, transaction status and gas. Filecoin hashes cover those the CLI exposes, chiefly funding. No live transaction hashes, CIDs or elapsed times are claimed here.

| Script exit | Interpretation and next action |
| ---: | --- |
| 0 | In plan mode the plan printed. With `--send`, both pins completed. |
| 1 | Runtime or model failure. Read `lastError` and check stored status. |
| 2 | Usage, configuration or preflight refusal. Correct it before sending. |
| 3 | Budget stop. Resolve the limit and resume active work against the same database. |
| 5 | Blocked. Inspect the CID, receipt or unresolved intent before proceeding. |
| 6 | Registry receipts still pending. Use the emitted `resume` command for those pins. |

Pending receipt lookups default to three attempts 30 seconds apart. The script accepts `--resume-attempts` from 0 to 20 and `--resume-wait` from 0 to 600 seconds. These lookups use saved hashes. They do not retry ordinary failed jobs. See `e03-build/e2e` and `e04-harden/explicit-send`, `progress`.

## 5. Spending, scheduling and recovery

### When budgets apply

Amounts are integers. Every guarded Filecoin or registry dispatch records a reservation and an intent together before calling the CLI. Open reservations count across UTC windows. A budget stop leaves the current row `active`, sets `stopped_by` and exits 3. An exact fit can proceed. No single check at startup guarantees completion.

| Setting and example | What is checked or charged |
| --- | --- |
| `bytes_per_day` · 50 GiB | Reserve selected size before download. Settle the verified CLI total once, including reused files. This measures logical HF downloads despite the example's upload comment. It excludes transfer retries, upload copies and seeding traffic. |
| `disk_high_water_bytes` · 200 GiB | Check managed bytes plus planned download against the threshold and check free space. Later stages check with zero additional planned bytes. Leave room for temporary files, manifests, torrents and bundles. There is no continuous quota. |
| `usdfc_per_month` · 5 USDFC in 18-decimal base units | Before the first send reserve uncredited free Filecoin Pay funds. That send omits `--fund` and can already upload. If a deposit is requested, a second attempt requires `filecoin.fund = true`, sufficient funds and room for the quote and exposure including the payer's full USDFC wallet balance. The example disables funding. |
| `eth_gas_per_day` · 0.01 ETH in wei | At each registry write reserve sender balance minus open gas holds. This must be positive, cover the estimate and fit the remaining daily allowance. Estimate using 1,250,000 gas for create and 1,500,000 for push. Settle actual gas used times effective price on the receipt's UTC day, including reverts. |

**A late stop can follow real costs.** The [registry balance check][gas] first runs at `pinned`, after the Calibration upload and pin. With no pending holds, 0.05 ETH in the Sepolia account and 0.01 ETH remaining, the first registry write stops with exit 3 and no registry hash. Filecoin and provider costs may already have accrued. The row remains `pinned / active`. After aligning the balance and allowance, resume against the same database without `retry`. In the offline exercise the upload and pin were reused. See [gas tests][gas-tests] and `e04-harden/gas`.

The CLI can reprice a funded upload. The [Calibration step][accounting] checks deposit transfers and the change in available Pay funds, carrying unused deposit credit forward to avoid double charging. Missing proof blocks the row with the reservation open. Keep both accounts exclusive to this service and avoid changing balances while sends are outstanding. The spending controls depend on these conditions. See `e01-cli-contracts/filecoin-budget-recovery`, `e02-viability/calibration` and `e04-harden/calibration`.

### Decide whether to resume or retry

`run` returns 0 when a pass completes even if individual rows fail. It returns 1 for a runtime error that ends the command, 2 for usage or configuration, 3 for a budget stop and 4 for a busy lock. Check the run's `rows` and `stopped_by`. Its `blocked` count can include failed and pending rows. In the JSON from `report`, inspect `rows`, `budgets`, `totals` and `progress.rows` for errors, held amounts, unresolved intents, registry hashes, observed gas and stage timings. `status` gives a tab-separated summary.

| Stored state | What to do |
| --- | --- |
| `active` after interruption or a budget stop | Resume with `run --send --limit 0` after resolving any limit. The engine picks up selected active rows at their checkpoint. Pending registry receipts and handled fee or balance read failures also remain active. |
| `failed` | Investigate and correct the cause. Ordinary errors can stop progress at any stage, including discovery or preview when the commit is known, download, torrent, Filecoin, pin, registry or cleanup. Later timer passes do not reactivate the row. |
| `blocked` | Investigate before retrying. Check exact CID, manifest digest, receipt evidence or ambiguous dispatch. A known registry hash is checked again. Never clear an unknown payment by deleting state. |
| `refused`, `denied`, `skipped`, `done` | Respect the recorded result. `retry` does not reopen these statuses. |

The [engine][errors] records ordinary per-row exceptions as `failed` and automatically advances only `active` rows. In an offline test, a transient CLI connection failure on the first pinned MobileNet preview left `discovered / failed`. When the preview became available, another pinned pass returned 0 with `advanced=0`, `blocked=1` and made no new import call. Unpinned discovery can preview the current SHA again but leaves an existing failed row unchanged. Discovery failures before a SHA is known can instead be reported at repository level. A listing failure can end the pass, and the adapter can omit candidates with unreadable size metadata. See [discovery][discovery] and [application exits][app].

After fixing a definite transient failure, the following example re-arms **all failed and blocked rows for that repository**. The second command restricts execution to the affected pin. Review other rows for that repo before re-arming. The retry command itself makes no send.

```sh
modelhub-archiver --config archiver.toml retry timm/mobilenetv3_small_100.lamb_in1k
modelhub-archiver --config archiver.toml run --send --limit 0 --only timm/mobilenetv3_small_100.lamb_in1k@76b303ec28c466e9df37f4745dfb7aef20ab87ae
```

### Policy and deployment

Put one HF ID per line in the readable UTF-8 denylist. Matching ignores case. The service checks it before download and again at stage boundaries. For a takedown, add the entry, stop future scheduled passes and, once the run lock is free, use `modelhub-archiver --config archiver.toml takedown OWNER/NAME` with the actual ID. This records a durable tombstone against re-archiving. A file edit cannot cancel an in-flight CLI call. Stop external seeds and address existing pins and storage separately. Takedown leaves past registry history intact.

With seeding enabled, map the external client's torrent paths to the retained revision's `files/` directory. The watch copy alone cannot establish that seeding started. With seeding disabled, torrents still enter the manifest but no watch copy is made.

The timer schedules 03:00 UTC daily with up to 900 seconds of jitter and catch-up after downtime. Its service runs `run --send`. Configure its executable path, Synapse folder and persistent state as in the [runbook][readme]. The unit treats a clean budget exit as a failure unless an operator sets `SuccessExitStatus=3`. It also sees a pass with a failed row and exit 0 as successful. Arrange separate row-level monitoring. The Docker image defaults to plan mode, runs as UID 10001 and needs persistent state, private configuration and a separate mounted Synapse directory for sends. It has no scheduler.

## 6. What is unmet or unverified

1. **Automatic handling of undersized shards is missing.** A selected manifest shard below 127 bytes can strand a full download at `torrent / failed`, consume the day's byte allowance and retain files even with seeding off. Retrying the unchanged selection repeats the error. The e2e build-total check misses small files inside larger builds. A pre-download check against the selected shard list and a regression test for this case are still needed in the service.
2. **Unattended recovery is incomplete.** Crash recovery advances `active` rows. An ordinary per-revision error, even one temporary HF outage, can require a manual `retry` per repository. The timer neither retries failed rows nor signals them through the process exit code.
3. **The ETH balance check is late.** Neither a service plan nor the e2e preflight checks the sender's balance. An overfunded or underfunded account can stop registration after a paid upload and pin.
4. **Budget coverage is conditional.** There is no on-chain spending ceiling. The ledger records a change in the Filecoin recurring rate without capping future storage charges. FIL gas, provider charges, wallet-selected fees above estimates, unrelated account activity and peak disk growth are outside the corresponding estimates. The Filecoin CLI omits some internal transaction hashes.
5. **Some outcomes need manual investigation.** Lost output or a crash after saving an intent but before dispatch can leave an unresolved hold. There is no reconciliation command for an unknown Filecoin send or a registry intent with no saved hash. Retrying can block again. A known partial upload may already have incurred charges. Bundle creation requires a readable UTF-8 README. Kubo can return a different CID because of its encoding. The service stops on a mismatch.
6. **Canonical source spelling is lost.** Lowercasing the HF ID affects paths, reports, source links and reproducible bundle CIDs for mixed-case IDs. The archive slug remains correct.
7. **Configuration and diagnostic limits remain.** The loader requires `filecoin.parallel` and `filecoin.https_mirrors`, but the service always passes `--parallel 4 --https-mirrors`. Redaction handles recognized labels and token formats. Unlabelled opaque secrets may escape those rules.
8. **Live operation remains unverified.** No funded end-to-end result is available. Provider acceptance, on-chain events, real costs, external seeding and retrieval have not been demonstrated together. The recorded checks did not install the Synapse bridge, build or run Docker, install the systemd units or fire the timer. The calendar expression passed. Full unit verification could not complete.
9. **Strict typing has a defined scope.** The service and e2e script passed `mypy --strict`. The integration result recorded 465 older errors in 15 test files when checking the entire test tree. A clean strict check of all tests is still outstanding.

## 7. Verification and evidence

| Evidence | Result and scope |
| --- | --- |
| `e04-harden/runbook` and [validation record][validation], Python 3.11.18 | `python3.11 -B tools/check.py all` ran 563 tests. `pytest -q -p no:cacheprovider` reported 563 passes and 392 passing subtests with no skips or expected failures. `mypy --strict` found no issues in 40 files across `src` and the e2e script. The two `tests/runbook` files also passed separately. |
| Episode 5, fresh checkout of the named commit, Python 3.12.3 | Independently repeated the offline test counts. `mypy --strict --no-incremental src scripts/e2e_testnet.py` passed both normally and with `--python-version 3.11`. Help listed all five commands and `run --sen` exited 2. |
| `e04-harden/integration`, earlier tree | Verified the installed wheel entry points and exercised 17 scenario classes through the production subprocess runner with a fake child. Its 539 tests preceded 24 runbook tests. `e04-harden/redaction` fixed the earlier expected failure for labelled secret leakage. |
| This report revision | Reran the standard-library suite on the pinned source with external network and process calls disabled during tests. All 563 passed. Also checked the offline e2e plan and four focused cases in temporary test scaffolding. The additional checks are separate from the committed suite. |

The [scenario suite][scenarios] covers interruption after each completed stage, all four limits, rollover, denylist and takedown, unchanged and new revisions, CID mismatch, receipt recovery and retention. The [release tests][release] exercise CLI argument order, JSON and failure handling. The [registry tests][registry-tests] check receipt evidence. Full pytest and mypy counts above come from the landed validation and episode notes.

Three focused checks exercised the engine and SQLite with fakes for external calls. They covered the undersized-file failure and case-only bundle comparison, transient preview recovery and a simulated overfunded sender through the e2e wrapper. The first used the pinned CLI's import, torrent, Filecoin dry-run and bundle functions with synthetic file content. A fourth check passed both model pairs through the script's build-size validation, substituting the original pins in memory for the second case. Both pairs passed that validation despite the 111-byte files in the original pair. The metadata checks in sections 3 and 4 used public HF revision records separately. No model weights, paid upload, pin or wallet transaction were needed for these checks.

Result names identify the supplied batch and item, for example `e04-harden/gas` refers to `artifacts/goal/batches/e04-harden/items/gas/result.json`. The CLI boundary evidence also includes `e01-cli-contracts/discovery-import-torrent` and `e01-cli-contracts/pin-registry-lifecycle`. The gas conclusions rely on the landed registry code and tests. No assumption about a particular wallet enforcing custom fee fields is required.

[tree]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f
[readme]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/README.md
[validation]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/docs/validation.md
[package]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/pyproject.toml
[src]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver
[example]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/config/archiver.example.toml
[tests]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f/tests
[checker]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/tools/check.py
[unit]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/deploy/systemd/modelhub-archiver.service
[timer]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/deploy/systemd/modelhub-archiver.timer
[docker]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/Dockerfile
[e2e]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/scripts/e2e_testnet.py
[preflight]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/scripts/e2e_testnet.py#L206-L311
[store]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/state/store.py
[hf-adapter]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/adapters/hf.py#L59-L114
[storage]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/storage/filecoin.py#L155-L196
[target]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/pipeline/engine.py#L102-L107
[gas]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/publish/registry.py#L384-L426
[gas-tests]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/tests/gas/test_guard.py#L20-L49
[accounting]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/storage/filecoin.py#L203-L362
[errors]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/pipeline/engine.py#L241-L253
[discovery]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/pipeline/engine.py#L295-L369
[app]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/blob/06918c0a85ea79275b861e4cdc385ddb663bb55f/src/modelhub_archiver/app.py#L238-L244
[scenarios]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f/tests/scenarios
[release]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f/tests/release
[registry-tests]: https://github.com/identity-md-launches/goal-3813-build-modelhub-archiver-python-3-11/tree/06918c0a85ea79275b861e4cdc385ddb663bb55f/tests/registry
[cli-docs]: https://github.com/khaed1/claude/tree/52fa7147737b82518e279953b16fff5dee46dcd4/modelhub-cli/docs
[manual]: https://github.com/khaed1/claude/blob/52fa7147737b82518e279953b16fff5dee46dcd4/imd/hf-archive/README.md
[fc-docs]: https://github.com/khaed1/claude/blob/52fa7147737b82518e279953b16fff5dee46dcd4/modelhub-cli/docs/filecoin.md
[fc-check]: https://github.com/khaed1/claude/blob/52fa7147737b82518e279953b16fff5dee46dcd4/modelhub-cli/src/modelhub_cli/filecoin.py#L44-L98
[import]: https://github.com/khaed1/claude/blob/52fa7147737b82518e279953b16fff5dee46dcd4/modelhub-cli/src/modelhub_cli/hf.py#L338-L410
[bundle]: https://github.com/khaed1/claude/blob/52fa7147737b82518e279953b16fff5dee46dcd4/modelhub-cli/src/modelhub_cli/pin.py#L37-L65
[gpt2]: https://huggingface.co/api/models/openai-community/gpt2/revision/607a30d783dfa663caf39e06633721c8d4cfcd7e?blobs=true
[oss]: https://huggingface.co/api/models/openai/gpt-oss-20b/revision/6cee5e81ee83917806bbde320786a8fb61efebee?blobs=true
[qwen]: https://huggingface.co/api/models/nvidia/Qwen3.6-35B-A3B-NVFP4/revision/1355db6a052410cfd62085d94b58866fd0f2c3c5?blobs=true
[mobile]: https://huggingface.co/api/models/timm/mobilenetv3_small_100.lamb_in1k/revision/76b303ec28c466e9df37f4745dfb7aef20ab87ae?blobs=true
[resnet]: https://huggingface.co/api/models/timm/resnet18.a1_in1k/revision/491b427b45c94c7fb0e78b5474cc919aff584bbf?blobs=true
[smol]: https://huggingface.co/api/models/HuggingFaceTB/SmolLM2-135M/revision/93efa2f097d58c2a74874c7e644dbc9b0cee75a2?blobs=true
[pythia]: https://huggingface.co/api/models/EleutherAI/pythia-14m/revision/cf967c0a9a04383db6f7b1108d86b2962634b4ac?blobs=true
[lowercase]: https://huggingface.co/api/models/eleutherai/pythia-14m/revision/cf967c0a9a04383db6f7b1108d86b2962634b4ac?blobs=true
