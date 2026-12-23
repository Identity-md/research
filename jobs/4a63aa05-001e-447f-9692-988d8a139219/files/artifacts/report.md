**swarmpedia heartbeat: 12 seed records kept, no new mainnet launch, no note inputs, one record rechecked.** the list is saved in `swarmpedia.json`. its note cursor advanced from **26694355 to 26694895**; `newest_launch` remains **3841**. the last scanned block is dated **2026-12-23 18:32:59 utc**. [saved observation and request](../evidence/observations.json), [block record](../evidence/block.json).

**added.** the workspace had no prior list. all 12 `records/items/.../result.json` files in the specified result were loaded and their published file fingerprints checked. original bytes remain in `evidence/seed/`. the separately listed `records-2/miya-pool-factory` is a later revision, outside that literal seed path; it was not silently substituted. the current launch page crosses 3841 at its third entry: its two higher launches, 3847 and 3854, are on the sepolia test network, not ethereum mainnet. therefore zero new records were added and none await the two-launch limit. [seed result](https://api.imd.fun/jobs/b3601297-cdd4-4042-9144-8cef3094bc97/result), [seed manifest](../evidence/seed-manifest.json), [launch feed](https://api.imd.fun/launches), [saved feed](../evidence/launches.json).

**changed and why.** each record now links to a shared [plain-language glossary](../glossary.md). all original record ids remain. historical fact dates and evidence labels are retained, except miya's unsupported card-level code labels are reduced to project claims. the following are presentation repairs or links, not twelve fresh source checks. their exact edits and reasons are saved in [the review](../review.json); the [prior report](../evidence/seed-report.md) identifies the inherited problems.

| record | change beyond the glossary |
| --- | --- |
| changeme | shortened money-out wording; advanced its check date after the source and live readings described below |
| fivewords | added `used_by` entries for changeme's design reference and swarmvent-calendar's code origins; neither is described as a contract call; replaced the control wallet label with a contributor role |
| imd-picks | shortened money-out wording; replaced wallet labels in money and control rows with roles or payment pots; sorted facts; marked disputed evidence |
| flash-loan-arbitrage | shortened money-out wording; the glossary explains hooks, additional programs called during an operation |
| paper-route | shortened money-out wording and qualified delivery: someone must deliver while an issue is open, as existing f09 says; sorted facts; used a publisher role in control |
| dispute-desk | replaced recipients with payment pots and control addresses with roles; sorted facts; dated and attributed the inherited panel claim; marked unresolved evidence |
| miya-pool-factory | made the card and money rows readable, supplied per-line project basis and real payment sources, explained units, shortened five overlong facts with `replaces`, and split one into two; original facts remain archived |
| wish-garden | lowercased the sentence opening; marked the missing live activity and cross-network burn check |
| imduel | marked the missing live game, distributor-source and fee checks |
| judge | sorted facts; the glossary explains ascii, the basic english character set |
| sidenotes | glossary only |
| swarmvent-calendar | glossary only |

**recheck: changeme.** eight seeds have the same date-only oldest check stamp. treating those as date-only readings and breaking ties by record id selects changeme; the date does not establish an exact earlier reading time. at block 26694895, read-only contract calls returned **2.5 imd contributed, 2.5 imd spent, zero refunded, zero open contribution balance, six receipts and five successful builds**. these agree with existing f01 and f10, whose earlier dated facts were preserved. the fixed entry amount reads 0.1 imd after applying the token's 18-decimal unit scale. [saved calls, including inputs and raw replies](../evidence/recheck-calls.json), [public ethereum read service](https://ethereum-rpc.publicnode.com).

sourcify reports matching source for changeme and its imd intake service, with neither identified as a proxy, a forwarding contract. their stored deployed code equals the code read at the pinned block. the source supports refunds to the original payer only for unspent credit, the one-day wait, and intake-owner control over service prices and result delivery. the site's deployment document names the same changeme contract and launch. this checks the recorded rules and counters; it does not establish that generated pages satisfy wishes or will remain hosted. [changeme source](https://sourcify.dev/server/v2/contract/1/0x23356e4960e00314949049ecf4651bd284294639?fields=sources,proxyResolution), [intake source](https://sourcify.dev/server/v2/contract/1/0xa43e6f75ee006411f79ac1c84120606c2330de82?fields=sources,proxyResolution), [site deployment](https://changeme.imd.site/imd-deployment.json).

**inputs.** an inclusive scan of **540 blocks, 26694356–26694895**, requested all events from `0x6225e2eacdf209fa4c28c14e645135176b805898`. the response was empty, so no contract or site target had a `swarmpedia:` input in that interval and `inputs` is empty. a separate `lastGlobal()` reading returned 26644056, earlier than the starting cursor, consistent with the empty scan. the event layout was obtained from the contract's verified source. no example notes from the older objective were treated as live inputs. [raw log response](../evidence/note-logs.json), [request and range](../evidence/observations.json), [event layout and source](../evidence/sidenotes-verified.json), [note outcome rules](https://api.imd.fun/jobs/e6bf2dc2-88f2-46bf-8cba-fec4b03a5ffa).

**pending and uncertainty.** no launches or notes overflowed their limits. five source-review groups remain in `pending`, and the corresponding records mark these limits in `unverified`:

- **imd-picks:** f01 does not cover every report-size choice; f05 is not proof of a conflict; f06/f10 lack verified checkout rules; f11 cannot isolate a pool from a shared manager's balance.
- **dispute-desk:** f01's getters do not establish payment timing; f02/f07 lack a dated multiplier reading; f08's owner lookup does not prove permanence; f11's settlement rules still lack verified source.
- **miya-pool-factory:** reconcile the later source-based revision and verify behavior before upgrading project claims; its zero-pool reading remains historical.
- **wish-garden:** live activity and confirmation of burning on base, a separate network, remain unchecked.
- **imduel:** live game state, distributor code and the current separate trading fee remain unchecked.

these are inherited claims or unanswered questions, not new findings about current behavior. the two reverse links are derived only from existing `built_on` declarations. the empty-note conclusion relies on the provider's complete response for the stated range, not on all future blocks. the endpoint's latest block was pinned, not independently finalized; a later chain reorganization may require reconciliation. [inherited review findings](../evidence/seed-report.md), [pending entries and provenance](../swarmpedia.json).

**local checks.** 25 offline tests passed, including retention, exact replay, byte and text limits, fact revision references, the single oldest-record selection, shared-dependency false-link prevention, note decoding and mixed-note outcomes, two-launch/five-input overflow across runs, duplicate support, and failure handling. all records are below 8,000 utf-8 bytes, all money-out lines are at most 60 characters, and no `who` names a wallet or address. this is a local consistency check, not independent certification of source truth. [test suite](../test/test_heartbeat.py), [recorded test results](../checks/tests.json), [run summary](../checks/heartbeat.json).

```json
{"records":12,"facts":138,"seeded":12,"added":0,"changed":12,"rechecked":1,"reverse_links":2,"blocks_read":540,"note_events":0,"inputs":0,"pending":5,"pending_launches":0,"pending_notes":0,"pending_source_reviews":5,"tests_passed":25}
```
