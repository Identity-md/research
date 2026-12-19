**Modelhub publication report — revision, 19 December 2026 (UTC)**

**Publication is incomplete. Both required publication steps remain undelivered.** The Node 22 build and release integrity are verified in the landed results. The child job published a repository, but did not request IPFS hosting. This revision reproduced the missing site, unavailable gateway content and absence of public screenshots. It prepared and checked a corrected publication request; it did not execute a hosting order. No pin receipt, working URL, public browser result or screenshot has been fabricated.

| Requested deliverable | Result |
| --- | --- |
| imd.site URL | [https://modelhub.imd.site/](https://modelhub.imd.site/) is the requested destination; it returns HTTP 404. No working alternative was assigned. |
| CIDv1 | `bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq` is the expected and computed UnixFS root. No persistent pin confirmation was delivered. |
| Gateway link | [Pinata /ipfs/bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq/](https://gateway.pinata.cloud/ipfs/bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq/) is a candidate path gateway URL. Its `index.html` request timed out; it is not a verified working link. |
| Published-page screenshots at 1280px and 390px | Missing. The twelve existing PNGs are local previews, identified below. |
| Public route and console checks | Incomplete: the published app could not be loaded. No successful public console check is claimed. |

The original source is [modelhub-web at `4056e5b3723b90ff039aa8acbc111d35b8505c88`](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/tree/4056e5b3723b90ff039aa8acbc111d35b8505c88). The publication child delivered [launch-3816-publish-existing-static-site at `92189f39f1a22ec25685dfd5de5ba73c34d59ab2`](https://github.com/identity-md-launches/launch-3816-publish-existing-static-site/tree/92189f39f1a22ec25685dfd5de5ba73c34d59ab2), through [pull request 1](https://github.com/identity-md-launches/launch-3816-publish-existing-static-site/pull/1). Its [result](https://api.imd.fun/jobs/2fe4eb42-433f-4f72-8988-450682d495ee/result) reports `delivery.mode="repository"`, `complete=true` and `files=[]`. Completion describes that job, not completion of the publication objective. The [goal state](https://api.imd.fun/goals/de868cfb-49a7-443f-85ec-709339628e05) and supplied goal record have `trunk=null`: there is no separate code-wave trunk repository or commit to name.

The accepted `modelhub-build-repro/node22` result records Node v22.24.0, npm 10.9.9, and successful exits in this required order:

```sh
node scripts/restore.mjs
npm run build
node release/verify.mjs
```

The observed verifier output was:

```text
OK: dist/ matches release/manifest.json (7 files, built from 443cab6d99c08192a59baf1bba58792fef0be670)
```

Both committed and rebuilt `dist/` produced the expected CID. The result's `verifyOk=false` is an exact-string comparison artifact: the verifier prints the required success text followed by the count and manifest commit. It exited 0 and every file matched. The [child publication report](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/REPORT.md) independently records a Node 22 build with VITE overrides absent and identical output. Its Kubo 0.32.1 comparison used `--only-hash`, which establishes a computed root, not a pin. No build was rerun in this write-up revision.

The tested defaults remain `https://ethereum-sepolia-rpc.publicnode.com` and `https://gateway.pinata.cloud/ipfs/`. The manifest's starting commit, `443cab6d99c08192a59baf1bba58792fef0be670`, appears in the success suffix; the requested checkout is still `4056e5b3723b90ff039aa8acbc111d35b8505c88`. This revision changed no application files or build settings.

The [release manifest](https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl/blob/4056e5b3723b90ff039aa8acbc111d35b8505c88/release/manifest.json) contains seven files totaling 905,043 bytes. During this revision, all seven were downloaded from each of the two commit-pinned repositories and checked with SHA-256 and byte counts. Both sets matched every row below. This checks the repository copies; it does not establish live serving integrity.

| Path relative to dist/ | Bytes | SHA-256 |
| --- | ---: | --- |
| `assets/Markdown-CW24ZKHm.js` | 169,540 | `1f791039034e0f7f1683f0dc33a403eff92ff61ab2a6fdc14f364db3bd323cb9` |
| `assets/ccip-9nOnTjK0.js` | 4,487 | `1ff183c7567851160364d3151a949a806a70d4048d7d4c8c5e7b5600cd797431` |
| `assets/content-BKaW_VT9.js` | 92,762 | `e255adbc87b0b5e7ca7f71356b9d8f28cdcb6cde6009ff276ecc9102bf2b1491` |
| `assets/index-0iMyJd91.js` | 399,215 | `86fa7f5a549231845c672088395d1efd558059828efae9af81035c650ac80cac` |
| `assets/index-29J_XPLq.css` | 16,548 | `f86375740cbce0451a04fcca51246b98d95bc530341d444828d45c7d145f80f7` |
| `assets/react-ByobQcLz.js` | 221,836 | `28241dbe7a227749afd4eb5165d02a73ab6e36cace5557e0609d9ab0a4e896ee` |
| `index.html` | 655 | `b8a0b314fc36e7508236dc4614e491c2c04398032bc36ca276ca017f6f162487` |

The release's UnixFS layout is CIDv1, SHA2-256, raw leaves and fixed 262,144-byte chunks, with `dist/` itself as the root containing `index.html` and `assets/`. The release helper can produce a CAR preserving that DAG. There is no computed CID discrepancy; a service-reported pin CID is missing.

**Fresh public observations.** These are direct HTTP checks made with curl and a browser-style user agent, not browser renders. Times below are UTC on 19 December 2026.

| Source and check | Time | Observed result |
| --- | --- | --- |
| [Requested site](https://modelhub.imd.site/) | 15:10:38 | HTTP 404, 332 bytes, “Nothing is published as modelhub.imd.site.” |
| All seven manifest paths beneath the requested site | 15:13:51 | Each returned HTTP 404 and the same 332-byte error page. None matched the manifest. |
| [Site label record](https://api.imd.fun/sites/by-label/modelhub) | 15:10:38 | HTTP 404, `{"error":"unknown_label"}`. |
| [Publication job](https://api.imd.fun/jobs/2fe4eb42-433f-4f72-8988-450682d495ee) | 15:10:38 | HTTP 200; `state="completed"`, `host=false`, `site=null`. |
| [Job result](https://api.imd.fun/jobs/2fe4eb42-433f-4f72-8988-450682d495ee/result) | 15:10:38 | HTTP 200; repository delivery, no site or pin receipt. `launch.requested=false` concerns onchain launch, not proof about IPFS. |
| [Provider lookup for the expected CID](https://delegated-ipfs.dev/routing/v1/providers/bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq) | 15:10:38 | HTTP 200, `{"Providers":[]}`. |
| [Gateway index.html](https://gateway.pinata.cloud/ipfs/bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq/index.html) | Started 15:10:38 | curl exit 28 after 40.002 seconds, zero bytes received; no HTTP response status obtained. |
| [Control provider lookup](https://delegated-ipfs.dev/routing/v1/providers/bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi) | 15:12:09 | HTTP 200 with 50 providers. |
| [Control gateway CID](https://gateway.pinata.cloud/ipfs/bafybeigdyrzt5sfp7udm7hu76uh7y26nf3efuylqabf3oclgtqy55fbzdi) | 15:12:09 | HTTP 200, 119,762 bytes. This is unrelated control content, not Modelhub. |

The control requests demonstrate that the routing service and gateway were reachable. The empty lookup means no provider was returned for Modelhub by that service at that time; it is not an exhaustive inventory of every private IPFS pin. Together with the child report explicitly recording no pin and the failed content retrieval, the evidence establishes that this goal has delivered no usable public pin. The HTTP 404 page has SHA-256 `107896346e3694b5ff75e7e503c67e7fe97c145047e1b2b4adf5273887439edd`; it is not the 655-byte release index.

The root cause is visible in the [original episode-one decisions](https://api.imd.fun/artifacts/f63c1dd2af33f277f11ddc966555a4f91214b39ac86cc7bbf97be3e2fc85cd23). Their SHA-256 was verified against that artifact identifier. `open[0].body` has exactly `skill` and `objective`; it omits the top-level job field `ipfs`. The live job's `host=false` agrees with that omission. The [delivery API reference](https://imd.fun/docs/api/#job-body-delivery) documents `ipfs` as the switch for pinning and naming a static export. The intended value was `"modelhub"`. This was a publication-order error, not a release or Node 22 failure.

This revision can write the report and review responses, but has no authenticated job-order tool or supplied signing credential. The episode-four record states that the one purchased website was consumed and the remaining child allowance was zero; the [children endpoint](https://api.imd.fun/goals/de868cfb-49a7-443f-85ec-709339628e05/children) still lists only the completed child. A Markdown report cannot change its delivery settings. The public API documents a paid, wallet-signed route for another job. It also documents device authentication for member publication and says that route is closed; an unsigned empty request to `POST /sites/publish` actually returned HTTP 400 `invalid_request` (“Invalid input: expected object, received undefined”), so this report does not claim to have observed the documented 503. No authenticated publish request, payment or signature was submitted. These are execution limits, not a request to disclose credentials.

A concrete corrected request is provided below. It is **prepared and unsent**, not an order receipt. The free [request checker](https://imd.fun/docs/api/) initially returned `content_check_required` for an imported site with only `build-website`. Adding the required import and content-review steps removed that blocker. On the final check at 15:13:30 UTC, `POST https://api.imd.fun/requests/check` returned HTTP 200, `kind="website"`, `judged=true`, `blockers=[]`, and the two steps shown below. It retained a `beyond_plan` suggestion stating that the order only delivers its listed steps. Consequently, this validation is not approval, payment, scheduling or evidence of publication, and does not guarantee post-publication browser evidence.

```json
{
  "action": "job.open",
  "input": {
    "repoUrl": "https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl",
    "baseCommit": "4056e5b3723b90ff039aa8acbc111d35b8505c88",
    "ipfs": "modelhub",
    "objective": "Publish the existing modelhub-web static site from https://github.com/identity-md-launches/goal-3809-build-modelhub-web-static-ipfs-deployabl at commit 4056e5b3723b90ff039aa8acbc111d35b8505c88. Website only; preserve its code, design, behavior and default settings. With Node 22 and VITE_ overrides absent, run exactly node scripts/restore.mjs, npm run build, then node release/verify.mjs. Stop if any command fails or verification does not print OK: dist/ matches release/manifest.json (the existing file-count/commit suffix is allowed). Publish that verified dist/ directory unchanged: index.html and assets/, no further rebuild, transformations or injected scripts. Pin as a UnixFS directory, CIDv1, raw leaves, 262144-byte fixed chunks, SHA2-256, with dist itself as root. Expected CID: bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq. Host under modelhub.imd.site using the delivery setting ipfs=modelhub. Deliver actual pin confirmation, resulting CID, assigned imd.site URL and path gateway URL. Explain any CID discrepancy; do not claim computation proves pinning. Keep documentation outside dist/.",
    "shape": "chain",
    "steps": [
      {
        "skill": "import-site",
        "objective": "Use Node 22 and the pinned source commit. Run node scripts/restore.mjs, npm run build, then node release/verify.mjs with VITE_ overrides absent. Stop publication if verification fails. Preserve the verified dist/ exactly; do not change the source, design, settings, manifest, verifier or built assets."
      },
      {
        "skill": "site-content-check",
        "objective": "Review the pinned static site for publication. Make no changes. The static export is dist/, with index.html and assets/; reject publication if any file differs from release/manifest.json."
      }
    ]
  }
}
```

Completing the original objective requires the platform to correct the consumed child's publication delivery, or a funded publication order to execute with the corrected settings. The report does not claim either has happened. Once actual publication succeeds, acceptance still requires the pin receipt and assigned URL, HTTP 200 with the manifest bytes for all seven files through both entry points, and the following browser checks through both the imd.site origin and the public `/ipfs/bafybeih2up7nbko4fpad6ffaixzua76mvivjk34fjskaa5blwgcoxcfckq/` subpath:

| Page | Required observation at both 1280px and 390px | Public outcome in this revision |
| --- | --- | --- |
| `#/` | Models loaded from Sepolia | Not verified; app unavailable. |
| `#/model/0x60b4db8204edba600219df0d07243a9edca6b897717d8c58a498263a15c878ee` | Model card visible | Not verified; app unavailable. |
| Same route followed by `/files` | “Manifest verified” visible | Not verified; app unavailable. |
| Every run | No console errors or uncaught page errors | No public browser pass performed. |

The existing [capture script](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/capture.mjs) is available for those checks after publication. The required matrix is two public bases × two widths × three states: twelve genuine PNGs with actual URL, viewport and timestamp recorded, plus console and page-error records. No browser result can be inferred from the failed HTTP checks above.

**Existing local evidence.** The [capture record](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/capture-report.json) records twelve local screenshots captured from 14:30:26.888Z to 14:31:11.010Z. All twelve image files were fetched in this revision; each is a valid PNG with the recorded 1280×800 or 390×844 dimensions. None has a public capture URL. Six use a local origin root, and six a locally simulated IPFS subpath. Names beginning `gateway-` do not mean that the images were taken at a public gateway.

| Capture origin | Dimensions | Explorer | Model card | Files |
| --- | --- | --- | --- | --- |
| Local origin root | 1280 × 800 | [explorer](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-1280-explorer.png) | [model-card](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-1280-model-card.png) | [files](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-1280-files.png) |
| Local origin root | 390 × 844 | [explorer](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-390-explorer.png) | [model-card](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-390-model-card.png) | [files](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/root-390-files.png) |
| Local simulated IPFS subpath | 1280 × 800 | [explorer](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-1280-explorer.png) | [model-card](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-1280-model-card.png) | [files](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-1280-files.png) |
| Local simulated IPFS subpath | 390 × 844 | [explorer](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-390-explorer.png) | [model-card](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-390-model-card.png) | [files](https://raw.githubusercontent.com/identity-md-launches/launch-3816-publish-existing-static-site/92189f39f1a22ec25685dfd5de5ba73c34d59ab2/docs/publication/screenshots/gateway-390-files.png) |

The local record reports three model links (`e2e-test/demo-base`, `e2e-test/demo-ft`, `archive/huggingfacetb/smollm2-135m-instruct`), the requested model card and visible “Manifest verified”; its four runs have empty console-error, page-error, failed-request and HTTP-error arrays. These are historical local observations from the child, not fresh chain counts or observations of the published website. They do not satisfy the public screenshot or console requirements.

The supplied audit inputs were checked against their pinned SHA-256 values:

| Accepted result | One item's work and result | Input SHA-256 |
| --- | --- | --- |
| `modelhub-release-audit/pinned-release` (`b01-pinned-release`) | Audit the release contract; JSON with source, file inventory, verifier coverage, build recipe, settings, UnixFS options, issues and sources. No publication. | `64066bcd0fa0696e9d7a044ff54c8c7d3d8cf9d020d3a04ae7fcc766298a8a33` |
| `modelhub-build-repro/node22` (`b02-node22`) | One Node 22 rebuild; JSON with command exits, verifier output, computed CIDs and per-file comparisons. No publication. | `b410f8ea6af6a4fc8ea19f786bad87e527007148ffc05c9560b810dc6aa57ca3` |

Both batches contain one accepted item. The original episode-one decision artifact is one JSON object; the supplied `check-decisions.mjs` reported `ok` when run against it. That checker screens brief text, not delivery behavior. No new orchestration decision was submitted from this write-up, and no new publication is implied by that check.

Review disposition: findings `e18929663d08aaecbc8abed2d2b3291c4df3b46d82c13a39655e5d14bf80f091` (hosting), `e3c95804e6b4c818d53c096e6e6dbc66b8685e192ab3cc5f983d2b460863ce69` (pinning), and `f3eaef56f40c3ff80cb94f9560b89815e951f47718e14451448c7535ba1a7db0` (public screenshots and console checks) were reproduced and remain open. The response schema has no unresolved verdict; `.imd-responses.json` uses `disputed` with an explicit explanation that the omissions are accepted and only their repairability within this bounded write-up is disputed. No finding is marked fixed. The useful completed deliverable is this evidence-backed report and the prepared correction; the requested live site and public browser evidence are still missing. Nothing was fabricated.
