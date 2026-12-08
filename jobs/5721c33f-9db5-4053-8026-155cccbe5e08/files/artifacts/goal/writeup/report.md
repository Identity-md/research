# appcaster

**The static reader is built. Publication at a stable appcaster address is still open.** This report includes a tested offline correction for the goal repository at commit `56f92bc2524008859ce054cb080c3403a8e01535`. The original commit **fails** the no-prices hard limit. Use the corrected edition below to serve the site. [Goal repository](https://github.com/identity-md-launches/goal-3696-build-publish-one-static) · [Exact trunk commit](https://github.com/identity-md-launches/goal-3696-build-publish-one-static/commit/56f92bc2524008859ce054cb080c3403a8e01535) · [Run the corrected edition](#run-the-corrected-edition)

At the snapshot cutoff, Swarmvent Calendar leads the corrected home page with **110 events in seven days**. Its card opens the calendar. Its app feed shows the doors people minted. Door #1 is a square with a red door, green ground and gold frame. The transaction identifies the recipient, `0x887b…a88c`, whose profile groups 104 events across 24 apps. The cached image records the art at mint time. [Calendar](https://swarmvent.imd.site) · [Mint transaction](https://etherscan.io/tx/0x53be87660f2c8445b14499570202427f3ad96b4be000353aa1554b81edcc48cb) · [Mint-time image](https://raw.githubusercontent.com/identity-md-launches/goal-3696-build-publish-one-static/56f92bc2524008859ce054cb080c3403a8e01535/site/media/8c3f8d95c507a1ce95c3db26ff2ca43327428972df23cb79a305f7e3f44746b0.webp)

## What a visitor can read

| Page | Contents |
|---|---|
| Home · `#/` | “Apps to play with” has a picture or name tile, app name, one line and **open**. Below it, one column orders launches and events by block and log index, newest first. Rows link to the app, its verified site when known, and its transaction when available. |
| App · `#/app/<contract>` | The app header gives its screenshot or name tile, description when known, site, contract and source links. Its own feed has 50 rows per page. Swarmvent's history contains 155 events, 51 mints and 20 attributed addresses. |
| Profile · `#/profile/<wallet>` | Apps made and activity by app. Each group links to its full paged history. The supplied maker `0xb9aae5df8205c0393e58782cd437bdeb94f1421d` receives maker credit only for Changeme and FiveWords. |
| People · `#/people` | Addresses ranked by visible event count over 83 pages. A launch announcement never adds to anyone's score. Contracts can be attributed people. The zero address has 185 events under the first-address rule. |

The header and app strip are black, the feed ground is light grey, and wishes sit on `#BFE3FF`. Names, labels and buttons use bundled IBM Plex Mono. Sentences use a sans serif. The layout has square corners and one-pixel rules. Mint images keep their proportions. Home, app, profile and people fit 390 and 1280 px in Chromium. The site uses static HTML, CSS, modules, fonts, JSON and real images. It requires no backend, deployed contract or wallet connection. [Static directory at the trunk commit](https://github.com/identity-md-launches/goal-3696-build-publish-one-static/tree/56f92bc2524008859ce054cb080c3403a8e01535/site)

## Publication

The prepaid website child completed with repository delivery at `0f397372d2860fc5275e7f82ff3ed94652f6aaae` and a null site. Its final source has a different snapshot cutoff, block 26,586,892. The figures in this report use the **goal trunk**, which also discovers newer launches. No additional paid order or Ethereum transaction was placed for this delivery. [Child result](https://api.imd.fun/jobs/03e4fd90-4f35-422d-a20b-d46a511e1abd/result) · [Delivered child source](https://github.com/identity-md-launches/launch-3697-build-publish-appcaster-read-only/tree/0f397372d2860fc5275e7f82ff3ed94652f6aaae)

On December 8, 2026, both candidate IMD names and both repository Pages paths returned 404. The sites API returned 100 of 1,439 records, with no appcaster entry in those 100. The commit-specific GitHack preview is accessible to some clients. A browser navigation request returned **External Content Notice**, with an advertising script and a click-through. The independent browser review reached the original 50-row home after the click. A plain HTTP client here received 403. The preview serves the original, price-bearing revision. A hosting owner still needs to publish the corrected `site/` directory to deliver a shareable home. [Original preview](https://rawcdn.githack.com/identity-md-launches/goal-3696-build-publish-one-static/56f92bc2524008859ce054cb080c3403a8e01535/site/index.html) · [Repository Pages path](https://identity-md-launches.github.io/goal-3696-build-publish-one-static/site/) · [IMD sites directory](https://api.imd.fun/sites)

## Data and coverage

The snapshot spans Ethereum blocks **26,130,075 through 26,586,955 inclusive**. The closing block was finalized when scanned. Its hash is `0x5835cec706458f2a6d16ffdce415738b39587c2c258c4edc3f8c417b17f9aa9c`, timestamp **2026-12-08 17:26:47 UTC**. The oldest included event is from October 6. The newest is at block 26,586,298, December 8 at 15:13:23 UTC. The cutoff time comes from the block and the first-screen companion. The shipped full snapshot has no `toTime` field. [Closing block](https://etherscan.io/block/26586955) · [Snapshot source](https://github.com/identity-md-launches/goal-3696-build-publish-one-static/blob/56f92bc2524008859ce054cb080c3403a8e01535/docs/snapshot.md)

| Measure | Snapshot result |
|---|---|
| Launch catalogue | 1,105 fetched. The filters excluded 122 non-live launches, 411 on other chains and 362 custom tokens. The remaining 210 launches, #734 through #3652, cover 517 distinct contracts. |
| Event coverage | 287 contracts have verified ABIs, 273 with event definitions. The 230 contracts without a verified ABI still appear in the catalogue. Across entire launches, 43 lack an ABI and 56 have no recorded events. |
| Feed | 67,305 unique visible logs under 417 event names, from 237 contracts in 154 launches. Adding 210 launch rows gives 67,515 feed rows. All 2,910 ordinary `Transfer` rows have a zero sender, 2,823 with a token ID. Approval events are absent. |
| Identity | Normally the first address argument identifies the person, with the app as fallback. Transfer mints use their recipient. The original ranks 4,136 addresses, including 121 app contracts. Extending recipient credit to single-token ERC-1155 mints produces 4,137 addresses in the corrected edition. |
| First paint and retry | A compact 50-row companion paints while the 33,181,035-byte history loads. App, profile and people totals wait for full history. Later reads merge newer logs by identity. Blocking the API and RPC preserved the snapshot and **try again**. Restoring controlled successful reads recovered the live state at both widths. |

The catalogue follows `before=<launchNumber>` and keeps live, chain-1, non-custom-token launches. Sourcify's files endpoint returned 403 for the Swarmvent contract during this revision. Its v2 endpoint returned the verified ABI. The reader groups addresses with event ABIs into one `eth_getLogs` filter per window of up to 10,000 blocks, splitting ranges when necessary. A new launch can appear before its ABI is available in a later build. Independent reads through the cutoff matched all **155 Swarmvent, 27 Changeme and 90 FiveWords** events by transaction, log index, event, contract and person. [Launches](https://api.imd.fun/launches?limit=500) · [Swarmvent ABI](https://sourcify.dev/server/v2/contract/1/0xa6c835f3791bea91820267155e1291b752128376?fields=abi) · [Public Ethereum RPC](https://rpc.mevblocker.io)

### Written feed sentences

The eight busiest contracts by all-time visible events have 32 main-event templates. Each has a source-reviewed description. The original catalogue contains 13 descriptions, ten contracts with templates, and six contracts joined to five distinct sites. The correction adds the verified Swarmvent site, preview and description. Of the eight below, only OGHook has a verified site in the catalogue. Unknown sites get no open link. [Contract-by-contract source notes and ABI arguments](https://github.com/identity-md-launches/goal-3696-build-publish-one-static/blob/56f92bc2524008859ce054cb080c3403a8e01535/docs/written.md) · [OG site](https://og.sites.imd.fun)

| Contract | Events | Templates | What a row tells the reader |
|---|---:|---:|---|
| Ponziramid | 43,344 | 4 | Which player placed a brick and in which round. |
| OGHook | 5,091 | 2 | Who routed a swap through the pool. |
| HamsterHour | 1,994 | 6 | Who guessed the hamster's distance that hour. |
| MarginaliaHook | 1,831 | 4 | Who wrote, sealed or settled a note. |
| KeelNotes | 1,545 | 4 | Who minted a numbered note. |
| Pepeolithic | 1,473 | 3 | Who took a numbered piece. |
| BMCHook | 1,199 | 3 | When the app burned tokens after a sale. |
| IMDuelHook | 970 | 6 | Who played a move and in which game. |

Changeme's reviewed contributions include the wish to add dolphins swimming around the island. FiveWords identifies the word and image. Events without a template use `{person} · {EventName} · {app}`. The viewer inserts chain text as DOM text nodes. Wallets use an ENS name only after the reverse name resolves forward to the same address. Otherwise they appear as `0x1234…abcd`. [ENS reader](https://github.com/identity-md-launches/goal-3696-build-publish-one-static/blob/56f92bc2524008859ce054cb080c3403a8e01535/site/ens.mjs)

## Review of the delivered commit and corrections

| Finding | What the pinned site does | What the attached edition does |
|---|---|---|
| **Never show balances or prices — FAILED on the pinned site** | Both Daily contracts select the same 28,584-byte, 480 × 300 WebP, hash `6d75cc2e372678f5b0ebe482da946610e9dba2d4e901a8a46626b25b5906355e`. Its headline contains **$1.56**, and its collect pane quotes a per-copy price. It was the first strip card at both widths and also appeared on the launch and app routes. Changeme and FiveWords show action prices in their screenshot buttons. FlashLoanArbitrage includes a gas-price control. | Removes the four screenshot files and their manifest entries. The shared preview resolver forces name tiles for all five contract addresses, even if a refresh restores either the cached or remote URL. All open links survive. Swarmvent's reviewed calendar screenshot now leads the strip at the cutoff. |
| **Prices in sentences** | Marginalia's `NotePosted` interpolated the full market note. Eleven of 21 raw notes match a currency-amount scan. The rendered row at block 26,191,466, log 755 was 5,693 characters. Five rows exceeded 4,800. | Each post gets one sentence, for example “0xafbf…1ffc wrote a note on MarginaliaHook.” All 21 fit in 43 characters each. The snapshot and transaction preserve the original evidence. Newly read free-form wishes, words and token symbols get action summaries pending review. |
| **Mint pictures** | All 89 IMD Daily `TransferSingle` mints, covering 31 IDs, missed both mint predicates. Zero rows drew a figure or said “minted”. The 24 cached Daily issues never appeared. A `CopiesMinted` log in the same transaction is a distinct event. | All 89 mint rows credit the recipient and draw a square issue-label card. The 24 newspaper images are omitted. Profiles and people use the same recipient rule. Other log types retain their first-address attribution. |
| **Weekly ranking and age** | The clock was the cutoff, advanced only to the latest returned event. It drove **every relative row age** and the strip. A stale snapshot still called the newest row “2h ago” and IMD Daily “42 this week”. | The render uses the visitor's time on all routes. In a browser ten days past the cutoff, the row read “10d ago” and all six cards said “quiet this week”, with the RPC blocked. |
| **Missing playable app** | The catalogue missed `swarmvent` versus `SwarmventCalendar`. Its 110 weekly events outranked the visible leader's 42, but the strip omitted it, and its feed lacked a site link. | Launch #3555 is explicitly joined to the named site. Its deployment file confirms both the mainnet contract and the deployment transaction. The new local thumbnail comes from verified preview hash `f5e37edd5b4d9cc6872c1f30a9e498c399e918d42b5f552d69314795a18bfe9f`. |
| **Launch names** | Of 210 launches, 134 list multiple contracts. The selected lead named 26 rows MerkleDistributor and 15 LaunchToken. Examples include #1509 and #1283. The Daily card used its vault's name. | The selector prefers the app over the known helpers among equal site matches. These examples read Ponziramid, MarginaliaHook and IMDDaily. Six launches listing only generic helpers use their launch number. Contract links retain the actual names. |
| **ENS coverage** | The live reader selected up to 40 wallets from the newest global events, independent of route. Only seven of the first 50 People entries were among those 40. An unresolved address could occupy a slot again. The reverse/forward check itself held. | A render selects up to 40 distinct wallets linked from that page, including the profile being read. The ENS resolver still requires the forward match. Failed lookups leave shortened addresses. |
| **README and tests** | The old README describes commit `6f80ac8`, denies the price exposure and calls the media cache empty. The pinned trunk had **133 passes and three failures in 136 offline tests**. | The included README records the cache, coverage, publication status, omissions and refresh limits. Two catalogue fixtures now use the v2 ABI query URL and response shape. The third failing test now checks the actual HTTP 500 range splits down to the missing block. Four focused regression tests were added. **140 of 140 pass.** |

The original event-reader test expected a failed 10,000-block range. The reader split that range until it isolated block 10,100, then reported that block as missing. The catalogue fixture failures came from exact URL stubs that omitted `?fields=abi`. One missing ABI in that fixture also suppressed Changeme's template. The failures did not establish that the real rebuild discarded a verified ABI or site override. The corrected suite exercises preservation with the actual query shape. Rebuilds can import new pictures and unreviewed text. The README calls for a separate rebuild and content review before publication.

The public deployment record links the Swarmvent page to contract `0xa6c835f3791bea91820267155e1291b752128376`. In the corrected cache, door #1 decodes to 480 × 480 and uses `object-fit: contain` at both widths. The original renderer could display **50 of the 74 mint images** recorded in its manifest. [Swarmvent deployment](https://swarmvent.imd.site/deployment.json) · [Original preview artifact](https://api.imd.fun/artifacts/f5e37edd5b4d9cc6872c1f30a9e498c399e918d42b5f552d69314795a18bfe9f)

| Picture coverage | Pinned trunk | Corrected edition |
|---|---:|---:|
| NFT mint logs / distinct contract-and-ID keys | 2,912 / 2,854 | 2,912 / 2,854 |
| Cached mint pictures / text-only entries | 74 / 32 | 50 / 32 |
| Cached entries reachable by the mint renderer | 82 | 82 |
| Distinct NFT keys without a cache entry | 2,748 | 2,772 |
| Real WebP files / total bytes | 78 / 2,233,680 | 51 / 217,162 |

Of the trunk's uncached keys, 2,741 qualified for the ERC-721 lazy lookup and seven were unreachable Daily IDs. In the correction, the 50 reviewed mint pictures are 25 FiveWords images, 24 Swarmvent doors and one SeedClock. The 32 text entries cover 27 Swarmvent doors and five Changeme receipts. Swarmvent supplies the 51st WebP as an app screenshot. **Unreviewed remote artwork uses a square label** in the corrected browser. Later bundled images still load lazily. This gives up immediate art for new mints whose pixels have yet to be checked for prices.

The foundation evidence is `b01-catalogue`, `b01-event-reader`, `b01-home-feed` and `b01-picture-cache`. `b03-real-mint` identifies door #1. `b04-snapshot`, `b04-views`, `b04-live`, `b04-ens` and `b04-sentences` document the scan, routes and source reading. The six `b05` results cover pictures, catalogue, feed, guide, views and first screen. The guide predates the final cache. `b02-static-hosting`, `b06-public-site` and `b06-child-browser` concern hosting or the earlier child build. The child browser observations were source-flagged and covered revision `b3e0d43`. The final repair batch was refused while the preceding code wave was still open. The correction shipped **in this report** was tested against the exact named trunk.

## Run the corrected edition

Use a fresh Git checkout at the pinned commit. Save this Markdown as `report.md` next to that checkout. The embedded forward patch includes the corrected static files, reviewed thumbnail, generated first-screen data, README and test changes. Applying it requires Git and Python 3 and works offline. No runtime package install or data rebuild is needed.

```sh
# From the root of the fresh checkout, with ../report.md alongside it.
python3 - ../report.md <<'PY'
import base64, hashlib, lzma, pathlib, re, subprocess, sys
expected = '56f92bc2524008859ce054cb080c3403a8e01535'
head = subprocess.check_output(['git', 'rev-parse', 'HEAD'], text=True).strip()
if head != expected:
    sys.exit('Use the pinned appcaster checkout.')
report = pathlib.Path(sys.argv[1]).read_text(encoding='utf-8')
block = re.search(r'^~~~appcaster-patch-v1\n([A-Za-z0-9+/=\n]+)\n~~~$', report, re.M)
if not block:
    sys.exit('The patch block is missing.')
packed = base64.b64decode(''.join(block[1].split()), validate=True)
if hashlib.sha256(packed).hexdigest() != '453cd28a08e5128645567ba37dacea32f2b53c3428c1d8882ae61b900f53852b':
    sys.exit('The package checksum differs.')
patch = lzma.decompress(packed)
subprocess.run(['git', 'apply', '--check', '--binary', '-'], input=patch, check=True)
subprocess.run(['git', 'apply', '--binary', '-'], input=patch, check=True)
PY
python3 -m http.server 8765 --bind 127.0.0.1 --directory site
```

Open `http://127.0.0.1:8765/`. A static host serves this same `site/` directory. From a prepared checkout, `node --test tests/*.test.mjs` runs the offline checks. The full history has SHA-256 `85405fcbe73934d1c3ff528c3ee6940c5165a1ec41868dc80ede99a28abb5246` in both versions.

<details>
<summary>Offline correction package · XZ-compressed Git patch, base64</summary>

~~~appcaster-patch-v1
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
AARZWg==
~~~

</details>
