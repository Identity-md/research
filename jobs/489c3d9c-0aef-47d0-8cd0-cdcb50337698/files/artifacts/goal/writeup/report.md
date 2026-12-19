# modelhub-web · Sepolia release handoff

**Rebuild before pinning.** The [release at 443cab6](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/443cab6d99c08192a59baf1bba58792fef0be670) includes a static production site, but its IPFS gateway redirected all three Sepolia head manifests tested. The browser correctly refused the redirects. The result was an empty Files view for each head, no embedded README and no matches from manifest filters.

The [source patch below](#source-patch) changes the default to a gateway that returned direct CARs and fixes the other twelve reproduced issues. **The patch is part of this report only.** The linked Git revision and its tracked assets are unchanged. I applied the patch to a clean copy, ran **646 tests in 24 files**, built twice and verified identical outputs. The patched reader verified all three manifests and their embedded READMEs using historical Sepolia calls and live gateway responses.

| Delivery | Where to find it |
| --- | --- |
| Goal repository | [identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl) |
| Trunk reached by the code waves | `443cab6d99c08192a59baf1bba58792fef0be670` |
| Original build input | [3b1180411a00697dea584c18a32634065875937a](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/3b1180411a00697dea584c18a32634065875937a) |
| Typed app and tests | [src/](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/443cab6d99c08192a59baf1bba58792fef0be670/src) with colocated tests, [test/e2e/](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/443cab6d99c08192a59baf1bba58792fef0be670/test/e2e) and `test/bootstrap.test.tsx` |
| Original production files | [dist/](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/443cab6d99c08192a59baf1bba58792fef0be670/dist) and [release/manifest.json](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/blob/443cab6d99c08192a59baf1bba58792fef0be670/release/manifest.json) |
| Operator guide | [docs/IPFS_DEPLOY.md](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/blob/443cab6d99c08192a59baf1bba58792fef0be670/docs/IPFS_DEPLOY.md) with the build and verification amendment below |

The site is a read-only Vite, React and TypeScript client using viem on Ethereum Sepolia, chain **11155111**. It needs no application backend, wallet or account. Relative assets and hash routes keep navigation under the pinned directory. Network access is still required for live data. Episode 6 records a website order request under `modelhub-site-e6`. The supplied results include no settled child result, public site CID, ENS update or later commit. No publication, pin or chain change was performed here.

## Build the corrected site

Save this Markdown as `report.md` next to a new checkout. Use the raw file, preserving line breaks. Use a supported Node.js release such as Node 22.12+ and npm 10+. The original verifier uses Node built-ins alone. Restoring the source dependencies requires the npm registry or a complete cache for `node scripts/restore.mjs --offline`.

```sh
set -eu
git clone https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl.git modelhub-web
cd modelhub-web
git checkout --detach 443cab6d99c08192a59baf1bba58792fef0be670
node release/verify.mjs
awk '/^````diff$/{copy=1;next} copy && /^````$/{exit} copy' ../report.md > ../modelhub.patch
echo 'd7f7bd6360beef555180ba8d69ec451a44636451bbb2be0824d5d70e816ec122  ../modelhub.patch' | sha256sum -c -
git apply --check ../modelhub.patch
git apply ../modelhub.patch
node scripts/restore.mjs
npm test -- --maxWorkers=4
# Set optional public VITE_* overrides here, before both builds.
npm run build
node release/verify.mjs --record release/candidate.json
npm run build
node release/verify.mjs --check release/candidate.json
```

Start with the six settings unset for the defaults test. Keep `release/manifest.json` intact. Bare `node release/verify.mjs` checks the original release. The amended verifier records a **new** inventory outside `dist/`, refuses to overwrite it and checks the next build against it. Review the file list and hashes, keep the inventory with the patch and build settings, and recheck before uploading. A matching rebuild demonstrates repeatability. It cannot establish gateway availability or authenticate the source.

### Public build settings

These values ship to every browser. Use public HTTPS endpoints, without credentials, that accept cross-origin requests from the intended site. The RPC must support browser POST preflights. Changes take effect only after rebuilding.

| Variable | Value in the tested revision |
| --- | --- |
| `VITE_RPC_URL` | `https://11155111.rpc.thirdweb.com` from the locked viem Sepolia definition |
| `VITE_IPFS_GATEWAY_URL` | `https://ipfs.filebase.io/ipfs/` after the patch. The tracked bundle uses `https://ipfs.io/ipfs/`. |
| `VITE_ARWEAVE_GATEWAY_URL` | `https://arweave.net/` |
| `VITE_MODEL_REGISTRY_ADDRESS` | `0x733e096be00cd6c20ef0ee06258f4bf48ff3324b` |
| `VITE_AGENT_REPUTATION_ADAPTER_ADDRESS` | `0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026` |
| `VITE_SECURITY_STAKING_ADDRESS` | `0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5` |

An operator who needs only the gateway change can set `VITE_IPFS_GATEWAY_URL=https://ipfs.filebase.io/ipfs/` before building the original source. That build retains the other twelve defects, changes the asset hashes and lacks the new inventory commands. The full patch is the tested deployment path.

### Test retrieval before publication

The registry returned two repositories at block **12,369,023** and three at **12,369,371** (`0xbcbddb`). I read `repoCount`, `repoIdsPage`, `getRepo`, `slugOf`, `headOf`, `getCommit` and `commitHashesPage` at those heights. The base head was `0x9d350d44e86be286516d0fee69b1ac6943cbedc31bc8c777a7a28b551a074cb4` at both. All three rows at the later block had owner `0x4b91078b2374c956A65F7Af0999CaE0a935E6821`. These are historical observations. Slugs are first-come and prove nothing.

| Slug at block 12,369,371 | Head manifest CID | Verified format | History |
| --- | --- | --- | ---: |
| `e2e-test/demo-base` | `bafkreihcggrcev3bpw5ngxdwgghsrbpwogym54skiudknbo6f77uo4ec2a` | gguf | 3 |
| `e2e-test/demo-ft` | `bafkreicppm6kupbmg5slde4gjg3iwex7v6kpe5dqhej7hapy5ezxvj2j64` | gguf | 3 |
| `archive/huggingfacetb/smollm2-135m-instruct` | `bafkreiet5yke4muhclkxo224lv77imzbqmmjbhr6apd4ibzd3oshc4zyze` | safetensors | 1 |

To test a prospective path gateway, repeat this GET for each CID. Leave redirect following disabled. Use the actual site origin for the final CORS check.

```sh
gateway=https://ipfs.filebase.io/ipfs/
cid=bafkreihcggrcev3bpw5ngxdwgghsrbpwogym54skiudknbo6f77uo4ec2a
curl -sS --max-time 20 -D - -o /dev/null \
  -H 'Accept: application/vnd.ipld.car; version=1; order=dfs; dups=y' \
  -H 'Origin: https://example.org' "${gateway}${cid}?format=car"
```

On 19 December 2026, `ipfs.io` and `dweb.link` each returned **301** to `trustless-gateway.link` for all three. Both `ipfs.filebase.io` and `gateway.pinata.cloud` returned direct **200** responses with `application/vnd.ipld.car` and `Access-Control-Allow-Origin: *` for all three. I chose Filebase because its response also matched the requested CAR parameters. The [IPFS reader](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/blob/443cab6d99c08192a59baf1bba58792fef0be670/src/ipfs/index.ts#L32-L49) still enforces `redirect: 'error'`, status, media type, size and proof checks. An HTTP success alone is insufficient.

In a fresh browser session open `#/model/0xe1b064dcb2873dcd9484ec1a02799142639cd1deb1830fde5a6b95e12efb4687/files?commit=0x9d350d44e86be286516d0fee69b1ac6943cbedc31bc8c777a7a28b551a074cb4` under the candidate directory. Check the verified build and the model card README. A site gateway may serve HTML successfully while its data endpoint fails. Stop if the browser rejects retrieval.

### Pin and update ENS

1. Serve `dist/` under a nested path. Check that `index.html` resolves both `./assets/` references locally. Open `#/`, follow a model to Files and Reputation, then reload `#/staking`. Keep the slash before the hash. Recheck the candidate inventory.
2. Pin the directory with [Kubo](https://docs.ipfs.tech/reference/kubo/cli/#ipfs-add) using `ipfs add -r --cid-version 1 dist/` or use a recursive pinning service. Save the **directory** CID. Check `ipfs pin ls --type=recursive <CID>` and `ipfs ls <CID>`. The root should contain `index.html` and `assets/` directly. Confirm persistent replication and test `/ipfs/<CID>/#/` on two site gateways.
3. Keep the previous pin and contenthash. An authorized name manager can set the website record to `ipfs://<CID>` in the [ENS app](https://app.ens.domains/). A direct resolver call requires [ENSIP-7 encoded bytes](https://docs.ens.domains/ensip/7/) for the root CID. Exclude the gateway URL, paths and route fragment. Read back and decode `contenthash(node)`, compare the CID and repeat the route and data checks through the name. Restore the previous contenthash if those checks fail.

## Using the five views

The following describes the patched candidate. The review table identifies differences in `443cab6`. Result references use the batch and item names from the goal.

| View | What to do and how to interpret it | Landed result |
| --- | --- | --- |
| Explorer · `#/` | Search an exact slug with `q`, or open a 32-byte repo ID or commit hash. `relation`, `format`, `quant` and `vram` filter the loaded page of up to 24 repos. Format and quantization must match one build. Max VRAM keeps a null requirement or one at or below the entered GB. Clear manifest filters to inspect unverified rows. | `web-finish-e5/explorer` |
| Model card · `#/model/<repoId>` | Check the owner address beside each slug, maintainer, pending owner, `roleEpoch` and verified README. The label **registry: ownerless** describes the registry. Individual repos have owners. Select a revision in newest-first history. Lineage follows `baseRepoId` and derivatives. A parent never endorses a derivative. `mergeParents` are unverified claims. | `web-finish-e5/model-card` |
| Files · `#/model/<repoId>/files` | Select a build, compare sizes, copy SHA-256, use v1/v2 magnets and inspect each shard's sources. The browser streams a selected local shard only below **2,000,000,000 bytes**, checking declared and streamed size. For a complete model run `modelhub-cli manifest verify manifest.json ./model` with the original CLI manifest and local directory. A verified manifest alone says nothing about the bytes a mirror serves. | `web-finish-e5/files-view`, `web-completion-e3/file-cap` |
| Reputation · `#/model/<repoId>/reputation` | Read attestations and benchmarks grouped by `identityRegistry` for the selected commit. The benchmark's `reputationRegistry` is a separate field. Anyone can deploy a registry. Records are claims, not audits. Partial results show failed indexes. | `web-finish-e5/reputation-view` |
| Staking · `#/staking` | Read owner, treasury, `disputeResolver`, `disputeThreshold` and supported tokens at one block. **Frozen (v1 held): REL-01, same-commit voting, SS-02, SS-06** remains visible through loading and errors. This is a client warning. The UI has no write controls. | `web-finish-e5/staking-view` |

The three model tabs accept `?commit=<hash>` and use the head when omitted. A direct `#/commit/<hash>` resolves the repository first. Use the tab links to retain the revision. The slug link opens the repository at its current head. Explorer page offset is local state. Hash navigation preserves the gateway path. See `data-modules/ui` and `web-finish-e5/app`.

### Contract reads and cache

I compared all 43 registry, 23 adapter and 59 staking ABI entries used by the client, including errors, with [the requested ABI arrays at 26d45bc689fe20edbc608eb0ce85fbf14816e75d](https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/tree/26d45bc689fe20edbc608eb0ce85fbf14816e75d/abi). Each matched its upstream entry. The readers use viem calls, with no `eth_getLogs` discovery. The `pinned-views` and `data-modules` results for `registry`, `reputation` and `staking` document the contracts and corresponding readers.

- `repoCount` and `repoIdsPage` enumerate the registry. `repoIdOf(slug)` computes a candidate ID, so the reader confirms existence with `getRepo`. `slugOf` provides the display name. `getCommit(headOf(repoId)).manifestCID` identifies the head document. The relation ordinals are `0 BASE`, `1 FINETUNE`, `2 QUANTIZED`, `3 ADAPTER` and `4 MERGE`. Contract pages use at most 100 entries. `derivativesPage` supplies children.
- The reader follows `attestationCountOf → attestationIdAt → getAttestation` and `benchmarkCountOf → benchmarkIdAt → getBenchmark` from zero-based indexes for a commit. Staking uses `supportedStablecoinCount`, `supportedStablecoinAt`, `isSupportedStablecoin` and `stablecoinDecimals` with a default guard of 256 tokens.
- `src/data` uses IndexedDB through `src/cache.ts` and `src/storage`. Keys distinguish chain, contract, call and arguments. Mutable reads refresh after 12 seconds. Individual checked commits are immutable. Storage failure can fall back to memory. Manifest metadata is best effort and each load requires fresh proof. Registry and adapter pages may span blocks. If a concurrent push makes the head and history disagree, retry after refresh. See `data-modules/cache`, `web-completion-e3/cache`, `web-completion-e3/content` and `web-finish-e5/hub`.

At block 12,369,371 the patched reader found no attestation or benchmark groups for the three heads, no failed indexes and no supported staking tokens. The populated claim and token tests use fixtures. Episode 4's earlier observation at block 12,369,023 also had empty lists, an unset dispute resolver and threshold zero.

### Manifest and file integrity

The schema reference is [the CLI writer at 48cec2e876c011aacd737fab315f1027898f7ea3](https://github.com/identity-md-launches/goal-3795-build-python-3-11-cli/blob/48cec2e876c011aacd737fab315f1027898f7ea3/src/modelhub_cli/manifest.py) and its [pin-time bundle builder](https://github.com/identity-md-launches/goal-3795-build-python-3-11-cli/blob/48cec2e876c011aacd737fab315f1027898f7ea3/src/modelhub_cli/pin.py#L37-L66). The source manifest and the pinned bundle differ when README text is embedded. See `manifest-format/cli`, `data-modules/manifest` and `web-completion-e3/manifest-parser`.

- The byte parser caps input at **1,048,576 bytes**, requires UTF-8 and `modelhub.manifest/1`, and rejects duplicate decoded keys, unexpected fields, unsafe paths and inconsistent size totals. It validates `name`, `license`, `links[{rel,href}]`, `hardware{minRamGb,minVramGb,accelerators,notes}` and `builds`. The hardware minima allow null. `mergeParents` and `readme` may be absent. A README reference carries `uri` and `sha256`. Embedded `content` must match its UTF-8 SHA-256. A relative URI alone cannot authenticate a sibling file and displays as unavailable.
- Builds carry `id`, `format`, optional `quantization` and `bittorrent` (`infoHash` and/or `infoHashV2`), `sizeBytes`, `sha256` and ordered `shards`. Each shard carries a zero-based `index`, `path`, `sizeBytes`, `sha256` and `sources[{type,ref}]`. Known types are `bittorrent-v1`, `bittorrent-v2`, `ipfs`, `arweave`, `filecoin`, `sia`, `swarm`, `walrus` and `https`. Unknown well-formed types remain visible as unverified mirrors without clickable URLs. See `data-modules/files`.
- Only immutable IPFS CIDs and Arweave transaction IDs, bare or with the corresponding `ipfs://` or `ar://` scheme, enter retrieval. IPFS verifies block hashes and traverses from the requested CID regardless of advertised CAR roots. It supports SHA-256 raw blocks and DAG-PB UnixFS files. The proof limits are 8 MiB transport, 2 MiB per block, 256 sections and 32 edges in depth. Some syntactically valid CIDs exceed these capabilities.
- Arweave verification checks the format-2 transaction ID, signature and reconstructed data root. Bundled ANS-104 items are unsupported. This path was tested with fixtures only. See `content-verification/ipfs`, `content-verification/arweave`, `data-modules/ipfs` and `data-modules/arweave`.

**Remaining compatibility limits.** The browser rejects sizes above `2^53 − 1` even though the Python writer accepts larger integers through `2^63 − 1`. The parser limits nesting to 64 containers. Integer spelling must be checked on the raw bytes. A pre-parsed JavaScript object has already lost that information. Availability still depends on the RPC, gateway and content providers.

## Revision evidence

All 13 findings reproduced. I used the archived production files under a nested `/ipfs/preview/` path in Chromium, fresh storage, the release's ABI fixtures and CAR responses, and a separate build for the bare gateway override. For the historical comparison I replayed registry values and the observed redirects or captured Filebase CARs. I also ran the patched data layer directly against the public RPC at block 12,369,371 and Filebase. The browser replay and live reads were separate checks.

| Finding | Observed in the linked release | Change and verification in this report's patch |
| --- | --- | --- |
| Default gateway | All three requests redirected. Files showed `HTTP_ERROR` and zero tabs on each. | Changed `src/settings.ts` to Filebase, preserving proof and redirect checks. Each head produced one build tab. `#/?format=gguf` produced two cards. All three embedded README digests passed. |
| Cross-repo claims | Fixture repo `b1` displayed `a1`'s `c2` claim without a membership call. | `src/data/index.ts` checks the route repo against `getCommit` before any adapter or claims-cache access. Chromium showed the mismatch and made no adapter read. A test repeats the mismatch after caching the valid pair. |
| Pin-time README | For `weights.gguf` and external `notes.md` each containing `abc`, CLI build and bundle functions produced CID `bafkreiespxl577hjapvx6fne35tut4zf4j2fpmbyocsezxpliewjayy554`. The browser rejected missing `uri`. | `src/manifest/types.ts` and `validate.ts` accept a missing URI only with embedded content and digest. The card verified `abc` and Files showed `weights.gguf`. |
| Direct commit | Opening `c1` had no tab links. | `CommitView` renders the shared model page. Both Files and Reputation kept `a1` and `?commit=<c1>` after Explorer Open. |
| Commit pages | History showed `c2, c1` with zero page calls. | `allCommitHashes` reads `commitHashesPage` and the hub checks the reverse list against `headOf`, `parentHash` and each index down to genesis. One page was read for `a1`. An inconsistent page fails the new test. |
| Card retry | After a 503 the default card issued zero new gateway requests. | Retry reloads the repository for head selection and the commit for explicit selection. One new request restored the verified README. |
| Reputation retry | A failed `getAttestation(1)` left one of two records visible even after immediate retry. | Cache only complete reputation results. Immediate retry called the adapter and recovered the claim. A third read reused the complete result. |
| Shard URL | A bare origin produced `https://gateway.test/<CID>`. | `src/files/sources.ts` normalizes the path. Both requests and shard links used `/ipfs/<CID>` with the bare override. |
| Integer tokens | `3.0000000000000001` rounded to 3 and passed the browser while the CLI rejected it. | `src/manifest/json.ts` detects decimal and exponent syntax for sizes and indexes before conversion. The browser rejected the matching-CID fixture. Fractional hardware hints still pass. |
| Filter warning | Two failed manifests, zero results and a message saying both stayed listed. | The warning counts exclusions and explains how to clear the filters. The two-failure test checks zero cards and the new text. |
| Phone header | Document width was 408 px at both 320 and 390 px. | Header wraps and model tabs have spacing. Document widths matched 320, 390 and 1440 px. At 390 × 844 the badge ended at x=376 and Apply ended at about y=696. |
| Custom verification | The `dweb.link` rebuild failed the default inventory with five mismatches. | Separate `--record` and `--check` modes accepted the custom inventory. Two Pinata builds matched. An extra byte in `index.html` failed both size and digest checks. |
| README | It said the build was never committed. | Archive comparison showed zero `dist/` files at `3b11804` and four at `443cab6`. The README patch distinguishes source, tracked release and local rebuild. |

### Build record

The `web-foundation/scaffold` result established the toolchain. The earlier `web-completion-e3` board recorded three landed targets and a stuck content recheck. The final archive contains the content implementation and tests. All nine `web-finish-e5` targets landed with nine accepted checks. The `app` and `release` results recorded 637 passing tests in 24 files, including ABI round trips, mocked RPC, manifest validation, proof handling and navigation. I reproduced that total and verified the archived files. The patch adds nine tests and updates assertions, bringing the candidate to 646 passing tests in 24 files. Typechecking and production builds passed. Vite still warns about the main JavaScript chunk exceeding 500 kB.

The original inventory totals **904,432 bytes**. The candidate below totals **906,196 bytes** and was built with the patch and default settings. Its hashes identify the tested output. Different toolchains or overrides can change the file names and digests. Only the original inventory is tracked upstream.

| Build | Relative path from project root | Bytes | SHA-256 |
| --- | --- | ---: | --- |
| Tracked | `dist/assets/ccip-Dprpz7z5.js` | 4464 | `177771ac68566a6ecb0b2f4bead1bbc713b4c30022a937d3dfbe47e21a7d1df9` |
| Tracked | `dist/assets/index-B2x1hrVs.css` | 15310 | `4ee8e2102c88053646b6fb3f4ea38aefa82d2ac21a1749fff80970185e8b30c6` |
| Tracked | `dist/assets/index-CTogxNkp.js` | 884080 | `d80d4deff2da8234c47c14b929b2237ba86cb3d4f440441b97036c7eef611477` |
| Tracked | `dist/index.html` | 578 | `0e0ccf1bcfc28b90923e7afa43e9fc501bfaf6a3489834bedc6f07eda3b35d5f` |
| Candidate | `dist/assets/ccip-N21_K1Yn.js` | 4464 | `95e195c2a83ee152ba1d94e97091c4b03c7db943cf51ca450c90d0058de45311` |
| Candidate | `dist/assets/index-Bm0B0sua.js` | 885046 | `2a839777e6bd6f51b03b4f6cd28884ab25a019d23ec48f61dc0c906d6086a285` |
| Candidate | `dist/assets/index-CmPGHQ0B.css` | 16108 | `3e9e0943281cd60de29ab02715accd44064f62917ec9c01ab9821c93dd5c3ec4` |
| Candidate | `dist/index.html` | 578 | `5f27990846012d8d26e60b0fba5fa9b119c9cff0809513526f367be4d4f6f1ba` |

## Source patch

Apply this unified diff at the stated trunk revision before building. It contains the implementation, regression tests, release verifier and documentation corrections. Generated assets are produced by the build.

<details>
<summary>Show the 21-file patch for 443cab6</summary>

````diff
--- a/README.md
+++ b/README.md
@@ -14,5 +14,5 @@
 - `node scripts/restore.mjs` validates the lockfile's versioned HTTPS resolutions and integrity metadata, then performs a clean npm install. Use `node scripts/restore.mjs --offline` when the exact locked packages are already available in npm's local cache.

-The lockfile pins every package version and npm verifies downloaded package integrity during installation. Restore works online from the registry, or offline when npm's cache already contains every locked package. Dependencies and caches are not checked into this static site; do not commit `node_modules/` or generated `dist/`.
+The lockfile pins every package version and npm verifies downloaded package integrity during installation. Restore works online from the registry, or offline when npm's cache already contains every locked package. Dependencies and caches are not checked into this static site; keep `node_modules/` out of Git. Release commits include the verified `dist/`.

 ## Build-time settings
@@ -23,5 +23,5 @@
 | --- | --- |
 | `VITE_RPC_URL` | Sepolia public RPC URL from viem's chain definition |
-| `VITE_IPFS_GATEWAY_URL` | `https://ipfs.io/ipfs/` |
+| `VITE_IPFS_GATEWAY_URL` | `https://ipfs.filebase.io/ipfs/` |
 | `VITE_ARWEAVE_GATEWAY_URL` | `https://arweave.net/` |
 | `VITE_MODEL_REGISTRY_ADDRESS` | `0x733e096be00cd6c20ef0ee06258f4bf48ff3324b` |
@@ -74,3 +74,3 @@
 ## Release

-`npm run build` writes `dist/`, which is shipped by the release step and never committed.
+Source commit `3b11804` had no `dist/`. Release `443cab6` tracks the original four files and inventory. Its bundled IPFS endpoint redirects CAR requests and the app rejects redirects. Applying this revision changes the source default to Filebase. Rebuild and verify the candidate as described in [the deployment guide](docs/IPFS_DEPLOY.md) before pinning. The tracked inventory still identifies the original release.
--- a/docs/IPFS_DEPLOY.md
+++ b/docs/IPFS_DEPLOY.md
@@ -11,10 +11,10 @@
 ```

-Export any overrides in the build shell before running Vite. Leave a variable unset to use its default. All six values are **public and fixed at build time**. Never put secrets or private API keys in them. Changing the environment after pinning has no effect.
+The original release at `443cab6` used `https://ipfs.io/ipfs/`, which redirected the tested CAR requests. Its tracked assets still use that URL. Rebuild with this revision for the defaults below. Run tests with defaults, then export any overrides before building. All six values are **public and fixed at build time**. Never put secrets or private API keys in them. Changing the environment after pinning has no effect.

 | Variable in [src/settings.ts](../src/settings.ts) | Default |
 | --- | --- |
 | `VITE_RPC_URL` | viem Sepolia `sepolia.rpcUrls.default.http[0]` |
-| `VITE_IPFS_GATEWAY_URL` | `https://ipfs.io/ipfs/` |
+| `VITE_IPFS_GATEWAY_URL` | `https://ipfs.filebase.io/ipfs/` |
 | `VITE_ARWEAVE_GATEWAY_URL` | `https://arweave.net/` |
 | `VITE_MODEL_REGISTRY_ADDRESS` | `0x733e096be00cd6c20ef0ee06258f4bf48ff3324b` |
@@ -27,9 +27,13 @@

 ```sh
+npm test
+# Set any public build overrides here.
 npm run build
-node release/verify.mjs
+node release/verify.mjs --record release/candidate.json
+npm run build
+node release/verify.mjs --check release/candidate.json
 ```

-The build typechecks and emits `dist/`. Stop before pinning if either command fails. If the verifier is missing, use a checkout with the release step landed. Check the exact output you intend to pin and leave it unchanged.
+Use a fresh checkout and an unused inventory filename. Stop on any error. Bare `node release/verify.mjs` compares with the original release only. The candidate workflow checks relative asset references and records sizes and SHA-256 digests outside `dist/`. Review the inventory and save it with the source revision, patch and public build settings. Repeat the build with identical inputs and check against that saved inventory. The comparison tests reproducibility and detects later changes. It cannot establish source authenticity or endpoint availability. Check the CAR response and verified build list in a browser before pinning. Repeat the candidate check immediately before uploading.

 ## 2. Test beneath a subpath
--- a/release/verify.mjs
+++ b/release/verify.mjs
@@ -4,5 +4,5 @@
 // sizes and sha256 digests, and dist/index.html refers to assets by relative URLs.
 import { createHash } from 'node:crypto';
-import { readFileSync, readdirSync, statSync } from 'node:fs';
+import { readFileSync, readdirSync, statSync, writeFileSync } from 'node:fs';
 import { dirname, join, relative, resolve, sep } from 'node:path';
 import { fileURLToPath } from 'node:url';
@@ -13,13 +13,26 @@
 const fail = (msg) => problems.push(msg);

+// Keep the original inventory intact. For a local build record once, then
+// compare an independent rebuild with the saved inventory.
+const [mode, file, ...extra] = process.argv.slice(2);
+if (mode && (!['--record', '--check'].includes(mode) || !file || extra.length)) {
+  throw new Error('usage: node release/verify.mjs [--record FILE | --check FILE]');
+}
+const recording = mode === '--record';
+const inventory = file ? resolve(file) : join(root, 'release', 'manifest.json');
+if (!relative(distDir, inventory).startsWith('..' + sep)) {
+  throw new Error('Keep inventories outside dist/');
+}
 let manifest;
 try {
-  manifest = JSON.parse(readFileSync(join(root, 'release', 'manifest.json'), 'utf8'));
+  manifest = recording
+    ? { baseCommit: '443cab6d99c08192a59baf1bba58792fef0be670', node: process.version, files: [] }
+    : JSON.parse(readFileSync(inventory, 'utf8'));
 } catch (err) {
-  console.error(`cannot read release/manifest.json: ${err.message}`);
+  console.error(`cannot read ${relative(root, inventory)}: ${err.message}`);
   process.exit(1);
 }
 if (!manifest || !Array.isArray(manifest.files)) {
-  console.error('release/manifest.json has no "files" array');
+  console.error('Inventory has no "files" array');
   process.exit(1);
 }
@@ -42,4 +55,10 @@
 } catch (err) {
   fail(`dist/ missing or unreadable: ${err.message}`);
+}
+if (recording && !problems.length) {
+  manifest.files = actual.sort().map(path => {
+    const bytes = readFileSync(join(root, path));
+    return { path, size: bytes.length, sha256: createHash('sha256').update(bytes).digest('hex') };
+  });
 }
 const actualSet = new Set(actual);
@@ -96,3 +115,8 @@
   process.exit(1);
 }
-console.log(`OK: dist/ matches release/manifest.json (${expected.size} files, built from ${manifest.commit})`);
+if (recording) {
+  writeFileSync(inventory, JSON.stringify(manifest, null, 2) + '\n', { flag: 'wx' });
+  console.log(`Recorded ${expected.size} files in ${relative(root, inventory)}`);
+} else {
+  console.log(`OK: dist/ matches ${relative(root, inventory)} (${expected.size} files)`);
+}
--- a/src/App.tsx
+++ b/src/App.tsx
@@ -139,5 +139,7 @@
       return <ModelPage route={route} />;
     case 'commit':
-      return <CommitView commitHash={route.commitHash} />;
+      return <CommitView commitHash={route.commitHash} renderCard={(repoId, commit) =>
+        <ModelPage route={{ kind: 'model', repoId, commit, tab: 'card' }} />
+      } />;
     case 'staking':
       return <StakingView />;
--- a/src/base.css
+++ b/src/base.css
@@ -74,4 +74,19 @@
   .frozen-notice { align-items: flex-start; line-height: 1.5; }
 }
+.model-tabs { display: flex; flex-wrap: wrap; gap: 0 1rem; margin-block: 1rem; }
+.model-tabs a { padding-block: .75rem; }
+.model-tabs [aria-current] { color: var(--lime); border-bottom: 2px solid; }
+@media (max-width: 700px) {
+  .topbar { flex-wrap: wrap; height: auto; gap: 0 8px; padding: 10px 14px 0; }
+  .topbar nav { order: 1; width: 100%; height: 42px; }
+  .explorer-page { padding-top: 12px; }
+  .hero { min-height: 0; padding: 0 0 12px; margin-bottom: 12px; }
+  .hero .eyebrow, .hero .intro, .hero-art { display: none; }
+  .hero h1 { font-size: 28px; letter-spacing: -1px; margin-bottom: 8px; }
+  .explorer h1 { font-size: 24px; letter-spacing: -.5px; }
+  .explorer .explorer-filters { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); }
+  .explorer-filters > :first-child, .explorer-actions, .explorer-error { grid-column: 1 / -1; }
+  .explorer label, .explorer select, .explorer input { min-width: 0; width: 100%; }
+}
 @media (prefers-reduced-motion: no-preference) {
   .node { animation: pulse 3s ease-in-out infinite alternate; }
--- a/src/data/index.test.ts
+++ b/src/data/index.test.ts
@@ -88,4 +88,5 @@
     getCommit: key => key === head ? commit : { ...commit, commitHash: previous, index: 0n,
       parentHash: zeroHash, manifestCID: 'bad-cid' },
+    commitHashesPage: key => key === id ? [previous, head] : [],
     derivativesPage: () => [child],
     attestationCountOf: () => 1n,
@@ -146,4 +147,5 @@
   await hub.repo(id);
   expect(data(await hub.history(id)).map(c => c.commitHash)).toEqual([head, previous]);
+  expect(calls).toContainEqual(['commitHashesPage', id, 0n, 100n]);
   await hub.byCommit(previous);
   expect(calls.filter(([name]) => name === 'getCommit')).toEqual([['getCommit', head], ['getCommit', previous]]);
@@ -182,4 +184,29 @@
   }
   expect(fetch).toHaveBeenCalledTimes(1);
+});
+
+it('rejects a page inconsistent with the parent walk', async () => {
+  const { hub, answers } = await setup();
+  answers.commitHashesPage = () => [child, head];
+  expect(await hub.history(id)).toMatchObject({ ok: false });
+});
+
+it('checks membership before the adapter, including on cache hits', async () => {
+  const { hub, calls } = await setup();
+  expect(await hub.reputation(head, child)).toMatchObject({ ok: false });
+  expect(calls).toEqual([['getCommit', head]]);
+  expect((await hub.reputation(head, id)).ok).toBe(true);
+  expect(await hub.reputation(head, child)).toMatchObject({ ok: false });
+});
+
+it('retries partial reads immediately and caches complete results', async () => {
+  const { hub, answers, calls } = await setup();
+  const valid = answers.getAttestation;
+  answers.getAttestation = () => { throw new Error('unavailable'); };
+  expect(data(await hub.reputation(head)).failed.attestations).toEqual([0]);
+  answers.getAttestation = valid;
+  expect(data(await hub.reputation(head)).failed.attestations).toEqual([]);
+  await hub.reputation(head);
+  expect(calls.filter(([fn]) => fn === 'getAttestation')).toHaveLength(2);
 });

--- a/src/data/index.ts
+++ b/src/data/index.ts
@@ -73,5 +73,5 @@
   lineage(repoId: Hex): Read<Lineage>;
   manifest(manifestCID: string): Read<ContentSuccess>;
-  reputation(commitHash: Hex): Read<Reputation>;
+  reputation(commitHash: Hex, repoId?: Hex): Read<Reputation>;
   staking(): Read<StakingSnapshot>;
 }
@@ -152,7 +152,7 @@
   // values as current ownership, reputation or staking data.
   async function chain<T>(contract: Address, name: string, args: unknown[], load: () => Promise<T>,
-    immutable = false): Promise<T> {
+    immutable = false, cacheIf?: (value: T) => boolean): Promise<T> {
     const key = chainKey({ chainId: settings.chainId, address: contract, functionName: 'hub.v1.' + name, args });
-    const result = await cached(cache, key, { immutable, maxAgeMs: 12_000 }, load);
+    const result = await cached(cache, key, { immutable, maxAgeMs: 12_000, cacheIf }, load);
     if (!result.fresh) throw result.error;
     return result.value;
@@ -218,13 +218,16 @@
       // of the entire history. Reuse revisions opened via repo or byCommit.
       const history: Commit[] = [];
-      const seen = new Set<Hex>();
-      let hash = await headOf(id);
-      while (hash !== zeroHash) {
-        if (seen.has(hash)) throw new Error('Registry cycle detected');
-        seen.add(hash);
+      const [head, page] = await Promise.all([headOf(id), registry.allCommitHashes(id)]);
+      const hashes = required(page, 'Repository');
+      // Pages are oldest first. Check the entire parent walk against the list.
+      let hash = head;
+      for (let i = hashes.length - 1; i >= 0; i--) {
+        if (hash === zeroHash || hashes[i] !== hash) throw new Error('Unexpected history');
         const commit = await getCommit(hash, id);
+        if (commit.index !== BigInt(i)) throw new Error('Unexpected commit index');
         history.push(commit);
         hash = commit.parentHash;
       }
+      if (hash !== zeroHash) throw new Error('Incomplete history');
       return history;
     }),
@@ -242,7 +245,11 @@
       return result.ok ? { ok: true, data: result } : { ok: false, error: result };
     },
-    reputation: commitHash => read(async () => {
+    reputation: (commitHash, repoId) => read(async () => {
       const hash = bytes32(commitHash);
-      return chain(settings.agentReputationAdapterAddress, 'reputation', [hash], async () => {
+      // Guard each route before reading even a cached adapter result.
+      if (repoId !== undefined && (await getCommit(hash)).repoId !== bytes32(repoId)) {
+        throw new ReadError('INVALID_INPUT', 'Commit belongs to another repository');
+      }
+      return chain<Reputation>(settings.agentReputationAdapterAddress, 'reputation', [hash], async () => {
         const [a, b] = await Promise.all([
           records(page => adapter.attestationsOf(hash, page)),
@@ -257,5 +264,5 @@
         }));
         return { groups, failed: { attestations: a.failed, benchmarks: b.failed } };
-      });
+      }, false, r => !r.failed.attestations.length && !r.failed.benchmarks.length);
     }),
     staking: () => read(() => chain(staking.address, 'snapshot', [], () => staking.snapshot())),
--- a/src/files/files.test.ts
+++ b/src/files/files.test.ts
@@ -73,4 +73,11 @@
     );
   });
+  it('normalizes the IPFS path for shard links', () => {
+    for (const ipfsGatewayUrl of ['https://gateway.test/', 'https://gateway.test/ipfs']) {
+      expect(describeSource({ type: 'ipfs', ref: CID_V1 }, { ...gateways, ipfsGatewayUrl }).href)
+        .toBe(`https://gateway.test/ipfs/${CID_V1}`);
+    }
+  });
+
   it('links Arweave ids, adding the gateway slash', () => {
     expect(describeSource({ type: 'arweave', ref: AR_ID }, gateways).href).toBe(`https://arweave.net/${AR_ID}`);
--- a/src/files/sources.ts
+++ b/src/files/sources.ts
@@ -111,10 +111,13 @@

 function ipfsHref(ref: string, gateway: string): string | null {
-  const base = gatewayBase(gateway);
-  if (!base) return null;
+  const prefix = gatewayBase(gateway);
+  if (!prefix) return null;
+  const url = new URL(prefix);
+  const path = url.pathname.replace(/\/+$/, '');
+  url.pathname = path + (path.endsWith('/ipfs') ? '/' : '/ipfs/');
   const body = ref.startsWith('ipfs://') ? ref.slice(7) : ref.startsWith('/ipfs/') ? ref.slice(6) : ref;
   const parts = splitIdPath(body);
   if (!parts || !isIpfsCid(parts.id)) return null;
-  return joinUnder(base, parts.id, parts.path);
+  return joinUnder(url.href, parts.id, parts.path);
 }

--- a/src/manifest/json.ts
+++ b/src/manifest/json.ts
@@ -41,5 +41,5 @@
   }

-  function number(): number {
+  function number(key?: string): number {
     const start = at;
     if (text[at] === '-') at++;
@@ -60,10 +60,12 @@
       while (digit()) at++;
     }
-    // This is a validated JSON numeric token, not coercion of an arbitrary value.
-    // Schema validation below still rejects unsafe integers and non-finite hints.
-    return Number(text.slice(start, at));
+    const token = text.slice(start, at);
+    // Python treats decimal and exponent tokens as floats. Mark those invalid
+    // for int() before Number can round them. Keep the validator's field path.
+    if ((key === 'sizeBytes' || key === 'index') && /[.eE]/.test(token)) return NaN;
+    return Number(token);
   }

-  function value(depth: number): unknown {
+  function value(depth: number, field?: string): unknown {
     whitespace();
     const c = text[at];
@@ -82,5 +84,5 @@
           whitespace();
           if (text[at++] !== ':') error("expected ':' after object key");
-          const member = value(depth + 1);
+          const member = value(depth + 1, key);
           // __proto__ is an ordinary own JSON property, never a prototype setter.
           Object.defineProperty(result, key, { value: member, enumerable: true, writable: true, configurable: true });
@@ -103,5 +105,5 @@
     }
     if (c === '"') return string();
-    if (c === '-' || digit()) return number();
+    if (c === '-' || digit()) return number(field);
     for (const [token, result] of [['true', true], ['false', false], ['null', null]] as const) {
       if (text.startsWith(token, at)) { at += token.length; return result; }
--- a/src/manifest/manifest.test.ts
+++ b/src/manifest/manifest.test.ts
@@ -301,10 +301,24 @@
   });

-  it('accepts JSON numeric notation without coercing strings or booleans', () => {
-    const json = JSON.stringify(minimal()).replaceAll('"sizeBytes":3', '"sizeBytes":3.0e+0');
-    expect(parse(json).builds[0]!.sizeBytes).toBe(3);
-    for (const value of ['"3"', 'true', 'null', '1e400', '9007199254740992']) {
-      expect(errPath(() => parse(json.replaceAll('3.0e+0', value)))).toBe('builds[0].sizeBytes');
+  it('requires integer tokens for sizes and indexes, including rounded floats', () => {
+    const json = JSON.stringify(minimal());
+    for (const v of ['"3"', 'true', 'null', '3.0e+0', '3.0000000000000001', '3e0', '1e400', '9007199254740992']) {
+      const bad = json.replace('"sizeBytes":3', '"sizeBytes":' + v);
+      expect(errPath(() => parse(bad))).toBe('builds[0].sizeBytes');
     }
+    expect(() => parse(json.replace('"index":0', '"index":0.0'))).toThrow(/integer/);
+    const shard = json.replace('"path":"m.gguf","sizeBytes":3', '"path":"m.gguf","sizeBytes":3.0');
+    expect(errPath(() => parse(shard))).toBe('builds[0].shards[0].sizeBytes');
+    expect(parse(JSON.stringify(full())).hardware.minVramGb).toBe(8.5);
+  });
+
+  it('accepts an embedded pin-time README without uri and still checks its digest', () => {
+    const d = minimal();
+    d.readme = { content: 'abc', sha256: ABC };
+    expect(readmeText(parse(JSON.stringify(d)))).toBe('abc');
+    d.readme.content = 'xyz';
+    expect(readmeText(parse(JSON.stringify(d)))).toBeUndefined();
+    delete d.readme.content;
+    expect(() => parse(JSON.stringify(d))).toThrow(/uri/);
   });

--- a/src/manifest/types.ts
+++ b/src/manifest/types.ts
@@ -65,9 +65,8 @@

 /** README reference; `content` is added by `modelhub pin` to the pinned bundle. */
-export interface ManifestReadme {
-  readonly uri: string;
-  readonly sha256: string;
-  readonly content?: string;
-}
+export type ManifestReadme = { readonly sha256: string } & (
+  | { readonly uri: string; readonly content?: string }
+  | { readonly uri?: never; readonly content: string }
+);

 /** A validated `modelhub.manifest/1` document. */
--- a/src/manifest/validate.ts
+++ b/src/manifest/validate.ts
@@ -241,6 +241,8 @@
   if (has(d, 'readme')) {
     const r = obj(d.readme, 'readme');
-    keys(r, 'readme', ['uri', 'sha256'], ['content']);
-    validateRelativePath(r.uri, 'readme.uri');
+    // pin --readme can introduce the README after manifest build.
+    keys(r, 'readme', ['sha256'], ['uri', 'content']);
+    if (has(r, 'uri')) validateRelativePath(r.uri, 'readme.uri');
+    else if (!has(r, 'content')) fail('readme', 'requires uri or embedded content');
     hash(r.sha256, 'readme.sha256');
     if (has(r, 'content') && typeof r.content !== 'string') fail('readme.content', 'must be a string');
--- a/src/settings.ts
+++ b/src/settings.ts
@@ -26,5 +26,5 @@
   chain: sepolia,
   rpcUrl: sepolia.rpcUrls.default.http[0],
-  ipfsGatewayUrl: 'https://ipfs.io/ipfs/',
+  ipfsGatewayUrl: 'https://ipfs.filebase.io/ipfs/',
   arweaveGatewayUrl: 'https://arweave.net/',
   modelRegistryAddress: '0x733e096be00cd6c20ef0ee06258f4bf48ff3324b',
--- a/src/storage/index.ts
+++ b/src/storage/index.ts
@@ -141,12 +141,12 @@
 type Entry<T> = { value: T; storedAt: number };
 export type CachedResult<T> = Entry<T> & ({ fresh: true } | { fresh: false; error: unknown });
-type Policy = { immutable?: boolean; maxAgeMs?: number };
+type Policy<T> = { immutable?: boolean; maxAgeMs?: number; cacheIf?: (value: T) => boolean };

 const pending = new WeakMap<Cache, Map<string, Promise<CachedResult<unknown>>>>();

-async function refresh<T>(cache: Cache, key: string, policy: Policy,
+async function refresh<T>(cache: Cache, key: string, policy: Policy<T>,
   load: () => Promise<T>): Promise<CachedResult<T>> {
   const prior = await cache.get<Entry<T>>(key);
-  if (prior) {
+  if (prior && (!policy.cacheIf || policy.cacheIf(prior.value))) {
     const age = Date.now() - prior.storedAt;
     if (policy.immutable || (age >= 0 && age < (policy.maxAgeMs ?? 0))) {
@@ -162,5 +162,5 @@
   }
   const entry = { value, storedAt: Date.now() };
-  await cache.set(key, entry);
+  if (!policy.cacheIf || policy.cacheIf(value)) await cache.set(key, entry);
   return { ...entry, fresh: true };
 }
@@ -168,5 +168,5 @@
 /** Use one value type and freshness policy per key. Mutable entries default
  * to immediate revalidation. Only successful loads advance storedAt. */
-export function cached<T>(cache: Cache, key: string, policy: Policy,
+export function cached<T>(cache: Cache, key: string, policy: Policy<T>,
   load: () => Promise<T>): Promise<CachedResult<T>> {
   let requests = pending.get(cache);
--- a/src/views/card/index.tsx
+++ b/src/views/card/index.tsx
@@ -22,4 +22,5 @@
 export interface CommitViewProps {
   readonly commitHash: string;
+  readonly renderCard?: (repoId: Bytes32, commit: Bytes32) => ReactNode;
 }

@@ -444,5 +445,5 @@
       </section>
       {selectedNotice === null && (
-        <ManifestSection manifest={manifestResult} onRetry={commitState.reload} />
+        <ManifestSection manifest={manifestResult} onRetry={commit === undefined ? repoState.reload : commitState.reload} />
       )}
       <section className="model-card-section" aria-label="Commit history">
@@ -476,5 +477,5 @@
 }

-function CommitResolver({ commitHash }: { readonly commitHash: Bytes32 }) {
+function CommitResolver({ commitHash, renderCard }: CommitViewProps) {
   const hub = useHub();
   const state = useLoad(() => hub.byCommit(commitHash as Hex), [hub, commitHash]);
@@ -491,4 +492,5 @@
   }
   const row = state.data;
+  if (renderCard) return renderCard(row.repoId, row.commit.commitHash);
   return <ModelCardView repoId={row.repoId} commit={row.commit.commitHash} />;
 }
@@ -498,7 +500,7 @@
  * Hub and renders that repository's model card with the commit selected.
  */
-export function CommitView({ commitHash }: CommitViewProps) {
+export function CommitView({ commitHash, renderCard }: CommitViewProps) {
   if (!isBytes32(commitHash)) return invalidFrame('Invalid commit hash: expected a bytes32 hex value.');
-  return <CommitResolver commitHash={commitHash} />;
+  return <CommitResolver commitHash={commitHash} renderCard={renderCard} />;
 }

--- a/src/views/explorer/index.tsx
+++ b/src/views/explorer/index.tsx
@@ -226,6 +226,7 @@
         {failed > 0 && (
           <Notice tone="warning" title="Unverified manifests">
-            {failed} of {rows.length} listed {failed === 1 ? 'repository has a manifest' : 'repositories have manifests'} that failed verification. They stay listed and are marked.
-            {unverifiedHidden > 0 && ` ${unverifiedHidden} cannot match the format, quantization or VRAM filters.`}
+            {failed} of {rows.length} loaded repositories had manifests that failed verification.
+            {unverifiedHidden > 0 && ` ${unverifiedHidden} cannot match the format, quantization or VRAM filters. Clear those filters to see the excluded repositories.`}
+            {shown.some(row => row.manifest && !row.manifest.ok) && ' A warning marks each affected result below.'}
           </Notice>
         )}
--- a/src/views/reputation/index.tsx
+++ b/src/views/reputation/index.tsx
@@ -158,6 +158,6 @@
 }

-function CommitReputation({ commitHash }: { commitHash: Hex }) {
-  const state = useLoad(h => h.reputation(commitHash), [commitHash]);
+function CommitReputation({ commitHash, repoId }: { commitHash: Hex; repoId: Bytes32 }) {
+  const state = useLoad(h => h.reputation(commitHash, repoId), [commitHash, repoId]);
   return (
     <>
@@ -177,5 +177,5 @@
   if (state.status === 'error') return <AsyncState status="error" error={state.error.message} onRetry={state.reload} />;
   if (state.data.head === null) return <AsyncState status="empty" message="This repository has no commits yet." />;
-  return <CommitReputation commitHash={state.data.head.commitHash} />;
+  return <CommitReputation repoId={repoId} commitHash={state.data.head.commitHash} />;
 }

@@ -186,5 +186,5 @@
       <h2>Reputation</h2>
       <ReputationWarning />
-      {commit !== undefined ? <CommitReputation commitHash={commit} /> : <HeadReputation repoId={repoId} />}
+      {commit !== undefined ? <CommitReputation repoId={repoId} commitHash={commit} /> : <HeadReputation repoId={repoId} />}
     </div>
   );
--- a/src/views/reputation/reputation.test.tsx
+++ b/src/views/reputation/reputation.test.tsx
@@ -54,5 +54,5 @@
     expectWarning();
     await screen.findByText('Loading reputation records…');
-    expect(reputation).toHaveBeenCalledWith(head);
+    expect(reputation).toHaveBeenCalledWith(head, repoId);
     resolve(ok({
       groups: [
@@ -80,5 +80,5 @@
     show(createFakeHub({ repo, reputation }), other);
     await screen.findByText('No attestations or benchmarks for this commit.');
-    expect(reputation).toHaveBeenCalledWith(other);
+    expect(reputation).toHaveBeenCalledWith(other, repoId);
     expect(repo).not.toHaveBeenCalled();
     expectWarning();
--- a/test/bootstrap.test.tsx
+++ b/test/bootstrap.test.tsx
@@ -22,5 +22,5 @@
     expect(settings.chain.id).toBe(11155111);
     expect(settings.rpcUrl).toMatch(/^https:\/\//);
-    expect(settings.ipfsGatewayUrl).toBe('https://ipfs.io/ipfs/');
+    expect(settings.ipfsGatewayUrl).toBe('https://ipfs.filebase.io/ipfs/');
     expect(settings.arweaveGatewayUrl).toBe('https://arweave.net/');
     expect(settings.modelRegistryAddress).toBe('0x733e096be00cd6c20ef0ee06258f4bf48ff3324b');
--- a/test/e2e/app.e2e.test.tsx
+++ b/test/e2e/app.e2e.test.tsx
@@ -62,4 +62,11 @@
     expect(await screen.findAllByText(/alpha-base/)).not.toHaveLength(0);
     await waitFor(() => expect(pageText()).toMatch(/Manifest unverified/));
+  });
+
+  it('explains filtered failures even with no visible results', async () => {
+    await renderAt('#/?format=gguf', { gatewayFail: true });
+    expect(await screen.findByText(/2 cannot match.*Clear those filters/)).toBeTruthy();
+    expect(document.querySelector('.explorer-card')).toBeNull();
+    expect(pageText()).not.toContain('stay listed');
   });

@@ -95,4 +102,16 @@
   });

+  it('retries the head manifest when no revision is selected', async () => {
+    let failed = true;
+    window.history.replaceState(null, '', `#/model/${IDS.repoA}`);
+    const cache = await openCache({ name: `e2e-${++sequence}` });
+    render(<App transport={fx.rpc()} cache={cache} settings={testSettings}
+      fetch={(...args) => fx.gateway({ fail: failed })(...args)} />);
+    const retry = await screen.findByRole('button', { name: 'Retry missing records' });
+    failed = false;
+    fireEvent.click(retry);
+    expect(await screen.findByText(/Verified README text/)).toBeTruthy();
+  });
+
   it('shows the pending owner on a repository that has one', async () => {
     await renderAt(`#/model/${IDS.repoB}`);
@@ -150,4 +169,10 @@
   });

+  it('refuses a commit from a different repository', async () => {
+    await renderAt(`#/model/${IDS.repoB}/reputation?commit=${IDS.commitA2}`);
+    expect(await screen.findByText(/Commit belongs to another repository/)).toBeTruthy();
+    expect(pageText()).not.toContain('example.test/claim');
+  });
+
   it('shows the RPC failure state for the reputation tab', async () => {
     await renderAt(`#/model/${IDS.repoA}/reputation`, { rpcFail: true });
@@ -157,4 +182,13 @@

 describe('commit route (#/commit/<hash>)', () => {
+  it('keeps an older direct commit on both tabs', async () => {
+    await renderAt(`#/commit/${IDS.commitA1}`);
+    const tabs = await screen.findByRole('navigation', { name: 'Model sections' });
+    for (const name of ['Files', 'Reputation']) {
+      expect(within(tabs).getByRole('link', { name }).getAttribute('href'))
+        .toBe(`#/model/${IDS.repoA}/${name.toLowerCase()}?commit=${IDS.commitA1}`);
+    }
+  });
+
   it('resolves a commit to its repository and selects it', async () => {
     await renderAt(`#/commit/${IDS.commitA2}`);
````

</details>
