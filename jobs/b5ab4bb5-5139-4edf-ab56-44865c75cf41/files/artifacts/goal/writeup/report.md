# changeme: goal write-up

## 1. Where the goal stands

**The goal is not delivered.** It asks for three things: one immutable contract on Ethereum mainnet, an independent security review before deployment, and a website at changeme.imd.site. None of the three is complete at the time of the last read below: there is no contract on chain, no finished review, and no site. The release that was meant to produce them was ordered, ran from 21:04 to 22:16 UTC on 2026-12-01, and **failed**: IMD's record reads `blocked`, reason `node build: clone_failed`, before anything was deployed. This report says what was built and learned, what the release did before it stopped, exactly where it stopped and why as far as the record says, and what the requester can do next. It does not claim a deployment, a review or a site.

**Last read: 2026-12-01 22:29:58 UTC.** The [release workflow][wf] reads `status` "blocked", `failure` "node build: clone_failed", `updatedAt` 2026-12-01T22:16:55.688Z, `contracts.state` "blocked", `contracts.commit` null, and `launch`, `frontend`, `handoff`, `site` and `validation` all null. Its [contracts job][job] reads `state` "blocked", `blockedReason` "node build: clone_failed", `project.running` null, and `project.head` the blocked job itself. `GET https://changeme.imd.site/` returns HTTP 404. I read these records from 21:24 UTC until the time above; the release stopped at 22:16 UTC and had not moved since.

What exists today:

| Asked for | State | Evidence |
| --- | --- | --- |
| Contract on Ethereum mainnet | **Missing.** No address, no deployment transaction. | [Release workflow][wf]: `launch` is null. [Contracts job result][jobres]: `launch.id` null. |
| Independent security review before deployment | **Started, never completed; findings not public.** Four specialist review steps of the release's build were accepted and the judging step returned the work once; then the release failed. No findings, fix or recheck are in the public record, and nothing was deployed. The reviews this goal planned for its own candidate never ran (section 6). | [Contracts job][job]: `audit_flow`, `audit_permissions`, `audit_economics` and `audit_math` "accepted" (21:46:32 to 22:01:11 UTC), with no verdict or text shown; `audit_judge` "waiting" with `revisions` 1. Section 7. |
| Website at changeme.imd.site | **Missing.** | `GET https://changeme.imd.site/` returns HTTP 404, and `GET https://made-by-chat.imd.site/` returns HTTP 404. [Release workflow][wf]: `site`, `frontend`, `handoff` and `validation` are null. |
| The release's own contract source | **Exists: a build the verifier accepted at 21:41 UTC and added tests it accepted at 22:02 UTC; 117 tests pass in my run. Its review was not completed and it was never deployed** (section 7). | [Build bundle][bundle]; I ran it. |
| The goal's contract source with tests | **Exists, as an unreviewed candidate that will not be deployed.** | [Trunk][trunk] at commit `21b69de93f40e8a5433a4a43772a82ff197498da`; 154 tests pass (section 3). |
| Evidence about the Intake, proofs, ENS and the site's look | **Exists.** | 18 accepted results (section 9). |

These are the three reads that would show a delivered release. None does, and this release can no longer change them (section 7). They are the reads to repeat, with the new ids, after any later release:

1. `GET https://api.imd.fun/workflows/767e3775-03e8-4b94-8d6d-72509bd693cc`: `status` completed, `launch` holding the chain 1 address and transaction, `contracts.commit` set, `site` named.
2. `GET https://api.imd.fun/jobs/a29b9d63-67bf-43fe-8773-b562a77cdfd9`: every review node accepted, with `updatedAt` earlier than the deployment.
3. `GET https://changeme.imd.site/`: HTTP 200.

The release built a **fresh implementation** from the written specification, not the candidate on the trunk (section 6 says why). So the candidate's 154 tests, size and gas figures describe code that is not the release. "Tests for every rule" and "reentrancy guard" are established for the candidate only; for whatever is deployed later they rest on that release's own tests and reviews. Its build and test-writing steps were accepted and I ran their 117 tests (section 7); its review was not completed, and nothing was deployed.

## 2. What the goal built

The goal's repository, its trunk, is <https://github.com/identity-md-launches/goal-3572-build-one-immutable-contract>. Its waves reached commit **`21b69de93f40e8a5433a4a43772a82ff197498da`** (committed 2026-12-01 20:21:08 UTC). Earlier waves: `bd964f4` (17:32 UTC) and `5d027cf` (17:59 UTC).

| Path | What it is | Result that describes it |
| --- | --- | --- |
| `src/Changeme.sol` | The one deployable contract: `contract Changeme is ChangemeCards`. No constructor arguments, no owner, proxy, pause, ERC-20 or ETH handling. | [contract-wave/changeme][r-changeme] |
| `src/cards/ChangemeCards.sol`, `src/cards/vendor/openzeppelin/` | ERC-721 "changeme" (CHANGE), `tokenURI` with round, slot and message, onchain SVG or `ipfs://<CID>/cards/<round>.png`. OpenZeppelin 5.4.0, copied in. | [contract-parts/cards][r-cards] |
| `src/orders/ChangemeObjective.sol` | The objective text, with messages written as `[first] [second]`. | [contract-parts/objective][r-objective] |
| `src/rounds/ChangemeQuote.sol` | `due(price, collected, slotsFilled, push)`: `ceil(price / 5)`, or all that is missing. | [contract-parts/quotes][r-quotes] |
| `src/orders/ChangemeBody.sol`, `ChangemeProof.sol` | The two compact JSON bodies; the reader of `jobId` from result.json. | [changeme-libs/wire][r-wire] |
| `src/versions/ChangemeVersion.sol` | The ENS contenthash lookup, bounded in gas and returned bytes, and the CID text. | [changeme-libs/version][r-version] |
| `test/` | 154 tests in 8 suites; mocks of IMD, the Intake and ENS. | [changeme-libs/mocks][r-mocks], [contract-wave/changeme][r-changeme] |

The trunk has no `foundry.toml`, no `launch.json` and no website source. The goal wrote no site code: a site reaches the public only through the release.

## 3. The candidate, checked again for this report

I cloned the trunk at `21b69de` (`git rev-parse HEAD` printed that hash) and ran it on 2026-12-01 with forge 1.9.0. The trunk pins no compiler; forge chose solc 0.8.37.

| Command | Result |
| --- | --- |
| `forge test --offline --optimize --via-ir` | 8 suites, **154 passed, 0 failed, 0 skipped** |
| `forge build --offline --optimize --via-ir --skip test --sizes` | Changeme runtime **23,533 bytes** (limit 24,576), initcode 24,361 bytes |
| `forge test --offline --optimize --via-ir -vvvv --match-test test_Callbacks_GasUnder200kWith128ByteUri` | `onResult`, fresh storage, 128-byte uri: **152,886 gas**. `onFailure`, 128-byte detail: **42,829 gas**. `onResult` rewrite: 36,284 gas. The mock Intake hands each callback exactly 200,000 gas. |

The implementer's own figures are 23,532 bytes, 152,883 gas and 42,826 gas ([contract-wave/changeme][r-changeme]). Mine differ by one byte and three gas; the implementer's compiler version is not recorded, and nothing in the trunk fixes one. Without the optimizer the runtime is 48,743 bytes, over the limit, by the same result.

**Both bodies, checked at `/requests/check`.** I added a scratch test outside the repository's history that fills round 1, completes it, and fills round 2 with the proof, and printed the two bodies the contract handed the mock Intake. I posted each to `POST https://api.imd.fun/requests/check` at 21:28 UTC on 2026-12-01:

- `job.open`, 569 bytes, ending `"skill":"build-website","ipfs":"made-by-chat"}`: `judged: true`, `blockers: []`, `suggestions: []`.
- `job.continue`, 588 bytes, beginning `{"parentJobId":"83037b2a-00ec-4f10-9019-d80d9ac76f6d",` and ending `"ipfs":true}`: `judged: true`, `blockers: []`, `suggestions: []`.

The parent in the second is the newest job of a public project that another address owns. The check is free and does not test payment, and IMD's rule that a continuation is paid by the project's own payer was not exercised. Earlier checks of the same shapes: [checked-bodies/open][r-open], [checked-bodies/continue][r-continue], [changeme-libs/wire][r-wire].

**Each rule of the goal against the candidate.** Test names are in `test/changeme/Changeme.t.sol` at the commit above; the mapping is the implementer's ([contract-wave/changeme][r-changeme]) and every named test passed in my run.

| Rule in the goal | Candidate | Tests |
| --- | --- | --- |
| ERC-721 "changeme", CHANGE; fixed IMD and Intake; no token, pool, proxy, pause, owner | Met | `test_Identity_NameSymbolConstantsNoArgs`, `test_Constructor_CallsNothing`, `test_NoEth` |
| `price = Intake.priceOf(action, IMD)` | Met; read at each call, zero refused | `test_Add_PriceReadAtEachCall`, `test_Add_PriceZeroReverts` |
| `add` only while no build runs | Met | `test_Add_OnlyWhileCollecting` |
| Text 1 to 80 bytes of a-z, 0-9, space and `. , ! ? -` | Met; all 256 byte values tried | `test_Text_*` (4 tests) |
| One message per wallet per round | Met | `test_Add_OneMessagePerWalletPerRound` |
| Pulls `ceil(price / 5)` and mints a card with round, slot, message | Met | `test_Add_PullsCeilFifthAndMintsCard`, `test_Add_CardMetadataRoundSlotMessage` |
| Fifth message or push pulls all that is missing and orders with `requestWithFailure` | Met; approves exactly the price | `test_Add_FifthOrdersOpenWithExactApproval`, `test_Add_PushOrdersAndPullsAllMissing` |
| Round 1 `job.open`, later `job.continue` | Met after a success. Before any success every order is `job.open` (section 5, risk 1) | `test_Action_ContinueAfterSuccess` |
| Proof: keccak-256 of result.json against `resultHash`, then `jobId` | Met | `test_Proof_RequiredForOrderingAdd`, `test_Proof_StoredParentReusedWithoutNewResult` |
| Version CID from ENS when ordering, in a try, and in `save()` | Met | `test_Version_*` (5 tests) |
| Card image: SVG until the round has a CID, then `ipfs://<CID>/cards/<round>.png` | Met | `test_Card_SvgUntilCidThenIpfs` |
| Callbacks: Intake only, known id, store and emit, under 200,000 gas | Met against a mock; figures above | `test_Callbacks_*` (4 tests), `test_OnResult_*`, `test_OnFailure_StoresAndEmits` |
| Failed round: retry at full price, or skip after 1 day; no callback in 3 days is failed | Met | `test_Retry_*` (6 tests), `test_Skip_*` (3 tests), `test_Timeout_*` (3 tests) |
| Body: compact JSON built onchain, with the objective | Met; messages are bracketed (section 4) | `test_Views_NextBody*`, `test_Add_FifthOrdersOpenWithExactApproval` |
| Views | Met: `round`, `state`, `messages`, `senders`, `wrote`, `action`, `price`, `due`, `collected`, `requestId`, `orderedAt`, `failedAt`, `failure`, `resultHash`, `uri`, `parent`, `proofNeeded`, `nextBody`, `cidOf`, `lastBuiltRound` | `test_InitialState`, `test_Views_*` |
| Reentrancy guard | Met: transient-storage guard on `add`, `retry`, `skip`, `save` and both callbacks; needs the Cancun EVM | `test_Add_MintsLastAndBlocksReentry`, `test_Order_IntakeReentryBlocked` |
| Independent security review before deployment | **Not met** | none |
| Deployed on Ethereum mainnet | **Not met** | none |

All of this was run against mocks, offline. Nothing was run against the live Intake, IMD token or ENS. There are no invariant tests with a handler, and no reviewer other than the implementer and me has read the contract.

## 4. Where the candidate goes beyond the requester's words

These were my decisions as orchestrator. The requester did not ask for them and should accept or refuse them.

1. **`retry(bytes parent)` instead of `retry()`.** A `job.continue` must name the project's newest completed-or-blocked job, and a blocked job becomes the newest while leaving no result.json to prove its id ([release-evidence/head-rule][r-head]). The contract's verified parent can therefore go stale. `retry("")` repeats the last regular order. `retry(<36-byte job id>)` orders `job.continue` from that id for that attempt only; it is checked for shape, never stored, and paid in full by the caller. A wrong hint costs only its caller. The same extension is in the release's brief.
2. **Messages are bracketed.** The goal's objective says `<MESSAGES>`; the candidate writes `[first] [second]` so that a message cannot be mistaken for the fixed text around it ([contract-parts/objective][r-objective]). The rest of the objective is the requester's, byte for byte.
3. **The proof is the raw result.json.** `add` takes the document's bytes, hashes them, and finds the top-level `jobId` wherever it sits, because IMD's two sources order the keys differently ([changeme-libs/wire][r-wire]).
4. **`uri` is cut at 128 bytes** in `onResult`, to bound callback gas. Every delivered uri observed was 78 bytes ([live-facts/result-hash][r-hash]).
5. **A callback that arrives after the 3-day line but before a retry or skip still counts.**
6. **An ENS lookup gets 60,000 gas per call and reads at most 160 bytes.**

## 5. Risks an immutable contract carries

There is no owner, so none of these can be mended after deployment. Each applies to the candidate, and, because the release's brief carried the same design, to the release's build as it stood when the release failed (section 7 says where that build differs).

**1. A failed first build: untested, and it may leave the site without its name.** Until one build has succeeded, the candidate has no job id and its regular orders are all `job.open` with `"ipfs":"made-by-chat"`. I reproduced the three ways out of a first round that got no callback for 3 days, with a scratch test on commit `21b69de` (all three pass):

- `retry("")` sends a **second `job.open`** asking for the same label.
- `skip()` and five messages in round 2 send a **second `job.open`** asking for the same label, with "version 2" and `cards/2.png` in its objective.
- `retry(<the blocked job's id>)` sends `job.continue` with `"ipfs":true` and **no label**.

What IMD does with each is not known. The head-rule study says a blocked `job.open` leaves a project behind and "a second `job.open` would start a second project", and lists as unresolved "whether a second `job.open` with `ipfs:"made-by-chat"` is accepted after a first one blocked" ([release-evidence/head-rule][r-head], section 6 and Unresolved 3). Whether a continuation of a blocked open inherits the label it asked for was not observed either. The contract hard-codes the ENS node of made-by-chat.identitymd.eth, and the site frames made-by-chat.imd.site. If no route ends with that name on the contract's project, no version CID is ever saved, every card keeps its SVG image, and the frame stays empty, for good. If IMD refuses the repeated label, each try also costs a full price. This is not a rare path: 324 of 7,647 jobs read (4.2%) ended blocked, and none of the 9 Intake orders read whose job ended blocked got any callback, so the contract learns of it only after 3 days (same study, sections 2 and 5). **The requester should have this path tried on the live plane, or settled with IMD, before real money goes into an immutable contract.**

**2. A success with a zero hash stops everything.** If the Intake ever calls `onResult` with `resultHash` zero, the candidate needs no proof, has no parent, and every ordering `add` reverts; the round is not failed, so `retry` and `skip` are closed ([contract-wave/changeme][r-changeme], Unresolved). Observed: all 532 successful completions in the window read had a non-zero hash ([live-facts/result-hash][r-hash]).

**3. A lost or changed result.json stops everything.** After a success the next order needs the exact bytes. If they cannot be fetched, or no longer hash to the stored value, no round can be ordered and nothing can be retried or skipped. Observed: 22 of 22 documents fetched through `https://imd-ipfs.xyz/ipfs/` hashed to the onchain value; job documents were 741 to 1,134 bytes ([live-facts/result-hash][r-hash]). Reading `jobId` costs about 310,000 gas for a 1 KiB document and 2.2 million for 8 KiB under default compiler settings ([changeme-libs/wire][r-wire]). The hash and uri are whatever the Intake's writer sends; the Intake does not check them, and its owner can replace the writer.

**4. A stale parent wastes one price.** After a continuation ends blocked, the stored parent is no longer the newest job. A regular order naming it is refused after payment (status 1, observed onchain at block 26,242,474, 0.5 IMD spent). A hinted retry mends it; the site must read `project.head` at `GET https://api.imd.fun/jobs/<id>` and offer it. Whether a browser may read that route cross-origin is unresolved ([release-evidence/head-rule][r-head]).

**5. The Intake's settings can change.** Its callback gas, 200,000 when read on 2026-12-01, is owner-settable; below what `onResult` needs, the callback fails and the Intake keeps no copy of the hash. Prices can change, and an unsold action prices at zero, which the candidate refuses. An amount above the price is taken whole, so the candidate approves and sends exactly the price ([release-evidence/intake-source][r-intake2], [live-facts/result-hash][r-hash]). There are no refunds.

**6. ENS.** At mainnet block 26,536,722, made-by-chat.identitymd.eth had no record at all; the parent identitymd.eth resolves through the ENS Public Resolver. Who will write the record is not confirmed by any public source. The contract cannot prove which build a CID belongs to: a record written late is credited to the newer round. It hard-codes the ENS v1 registry ([protocol-evidence/version-cid][r-cid]).

**7. A blocked build with a failure hook.** No observed order whose job blocked had registered one. The docs list a status 2 reason `blocked`, so `onFailure` may arrive, or nothing may ([release-evidence/head-rule][r-head], Unresolved 1).

## 6. Why the goal's own review never ran, and why the release was a fresh build

The goal had five episodes and a sixth to spend what it had bought. I planned outside reviews of the candidate three times, and none ran. The reasons below are from my own notes as orchestrator, which are in the decision record of the last episode ([episode 6 decisions][dec6]) and in the goal record handed to this step; the public [goal record][goal] shows only how many decisions each episode had refused (0, 9, 8, 7, 1, 0) and the eight batches that ran.

- Episode 2 planned a review wave (money, rounds, data, build, bodies) behind the contract wave. Neither ran: code waves run one at a time, and the episode's wake named a batch that did not exist.
- Episode 3 planned contract, three reviews, a fix and a recheck as one chained batch. It was refused because one target's text was over 8,000 characters. Its fallback, the plain contract wave, ran and merged `21b69de`.
- Episode 4 planned a wave adding `foundry.toml` together with three outside reviews and a body check. The whole batch was refused because `foundry.toml` is a protected configuration file once a trunk has files. In the decision record's words: "Episodes 4/5 observed requests/import fail not_foundry for missing foundry.toml; trunk-ready was refused for protected configuration, including its proposed reviews/body checks. Those never ran."

That is my failure of planning, and it is why the goal's own review requirement is unmet for the candidate.

The same missing file is why the release did not set out to deploy the candidate. IMD's import of a contract repository refuses the trunk. I repeated the call at 21:26 UTC on 2026-12-01: `POST https://api.imd.fun/requests/import` with the trunk's commit URL and `"kind":"contracts"` answered `{"ok":false,"problems":[{"code":"not_foundry","detail":"a contract import is a Foundry project: foundry.toml at the repository root"}]}`. The file cannot be added to the trunk. So episodes 5 and 6 ordered a release that builds Changeme anew from a complete written specification, with its own tests and its own independent review before deployment. The first order was refused for a field of the wrong type (`draft.ipfs` must be `true`); the second, key `changeme-release-006`, was accepted ([episode 6 decisions][dec6]) and became the release of section 7, which then failed.

## 7. The release, and how it failed

| | |
| --- | --- |
| Workflow | [`767e3775-03e8-4b94-8d6d-72509bd693cc`][wf], created 2026-12-01 21:04:10 UTC |
| Contracts job | [`a29b9d63-67bf-43fe-8773-b562a77cdfd9`][job] |
| Repository it was to publish to | <https://github.com/identity-md-launches/launch-3574-changeme> (nothing was delivered; `main` holds only an empty first commit) |
| Launch asked for | `evm_contracts`, chain 1, one contract, no token and no pool |
| Steps planned | `build`, then `write_foundry_tests`, `manifest`, `audit_math`, `audit_permissions`, `audit_economics`, `audit_flow`, then `audit_judge`; then deployment; then the site (`frontend-for-contract`) against the live address |

Its brief, readable in the workflow record, restates the goal's rules and adds: the Intake's ABI; tests for every rule; "an independent adversarial security review by reviewers other than implementers BEFORE deployment", with blocking findings fixed and rechecked on the exact release commit; runtime under 24,576 bytes and each callback under 200,000 gas; both bodies checked at `/requests/check`; the `retry(bytes parent)` extension and the liveness risks of section 5 for the reviewers to judge with "no privileged bypass". It asks the release to deliver "chainId/address/deployment transaction/runtime verification; source commit/ABI, tests with commands/results, callback gas; independent review findings/fixes/recheck chronology; both body checks; published website URL/CID, browser/wallet-flow evidence and limitations".

**The release's build, as its verifier accepted it.** The `build` step was accepted at 2026-12-01 21:41:54 UTC ("all checks passed", `verifiedTreeHash` `75c4388f7179fb6f670ac5a2235939652524afa6`, in the [job record][job]). Its source is a git bundle at [`/bundles/e6dc28bd…`][bundle]. The [job's result][jobres] listed that address under `source` while the job ran; since the job blocked it lists none, but the address still answers. The SHA-256 of the 462,691 bytes I downloaded is `e6dc28bd7fcd64e6759e831cd80252b32220598a78e9aafa7b1aa36d4ba390dd`, the hash in its address. Fetched onto the launch repository's empty first commit it gives commit `7343bcd231f78f2f4d6a105e70c3196202bf6cd9`, whose tree is `75c4388f7179fb6f670ac5a2235939652524afa6`: the tree the verifier names. I ran it with forge 1.9.0 under its own `foundry.toml` (solc 0.8.26, Cancun, optimizer with 1 run, via-IR, `bytecode_hash = "none"`):

| Command | Result |
| --- | --- |
| `forge test --offline` | 8 suites, **79 passed, 0 failed, 0 skipped**, among them an invariant suite (`test/ChangemeInvariant.t.sol`) and `test_callbackGasColdMaximumURIAndFailure`, which asserts both callbacks under 200,000 gas against a mock |
| `forge build --offline --skip test --sizes` | Changeme runtime **24,483 bytes**, 93 under the limit; initcode 25,297 bytes |

Two more steps were accepted on top of that commit, and I checked each the same way:

- `write_foundry_tests`, accepted 22:02:30 UTC: bundle [`92b81b8b…`](https://api.imd.fun/bundles/92b81b8bd0f9b7cf7a3d9d7e937087e492dc3a541bc4c2d822dd60430395d47c) (SHA-256 as in its address), commit `a52327d759d68cb3a064cd6589980b6b67002113`, tree `947641193418cd09579ae7793b7ce5686097261f`, the tree its verdict names. It adds seven files of tests, 1,355 lines (adversarial cases, codec properties, a model invariant with a handler, wallet gas), and changes no source. `forge test --offline`: 12 suites, **117 passed, 0 failed, 0 skipped**. The runtime is still 24,483 bytes.
- `manifest`, accepted 21:49:44 UTC: bundle [`1fe8d275…`](https://api.imd.fun/bundles/1fe8d275fd73ec15e9135e74613537ec1d45e47e28f8131c111bfee6f404e649), commit `cf106acc3e80340744c3886db57a3931a633a8f3`, tree `6852e14211133523dd2b9971c037d06d3b600718`. It adds `launch.json`: kind `evm_contracts`, one contract `Changeme`, no constructor arguments.

This is the build as it stood when the release failed: read by four specialist reviewers whose findings are not public, returned once by the judging step, never revised, never deployed. Read against the goal and against the candidate, it differs in ways the requester should know:

- **`claimCredit()`.** IMD a round's wallets paid beyond the price of its order is credited to them and can be withdrawn. The goal does not ask for this; it is not a fee and has no owner. The candidate instead carries a surplus into the next round.
- **`expire()`.** Anyone may write the 3-day timeout into storage. A callback at or after the 3-day line is refused; the candidate accepts a late one until a retry or skip.
- **A success with a zero hash, an empty uri or a uri over 128 bytes is refused in `onResult`.** The round then times out as failed and can be retried. That turns risk 2 of section 5 from a permanent stop into three lost days and a second price.
- **Risk 1 of section 5 stands.** `retry("")` "repeat[s] the failed attempt's action and parent" (its README), so after a failed first open it sends `job.open` again; a hinted retry sends `job.continue`. Its README says of this only that the hint "works even after an initial open is blocked", and lists "genuine-parent admission, payer identity, and host continuity" as "to be checked after a real first build". I did not run the skip-then-round-2 path on this build.
- **Risk 3 of section 5 stands**, in its README's words: a success whose document is "unavailable, mismatched, malformed" "can make future continuation impossible", with "intentionally no owner override".
- **Only 93 bytes of room.** A fix that adds code has to make space for it.
- It also states that a round with fewer than five wallets and no push "has no time-based close/refund".

**How the release ended (read at 2026-12-01 22:29:58 UTC).**

| Step | Role | State | Attempt | Revisions | Failure | Updated (UTC) |
| --- | --- | --- | --- | --- | --- | --- |
| `build` | implement | failed | 3 | 1 | `clone_failed` | 2026-12-01 22:16:47 |
| `write_foundry_tests` | tests | waiting | 0 | 1 | none | 2026-12-01 22:16:32 |
| `manifest` | integrate | waiting | 0 | 1 | none | 2026-12-01 22:16:32 |
| `audit_math` | review | accepted | 1 | 0 | none | 2026-12-01 22:01:11 |
| `audit_permissions` | review | accepted | 1 | 0 | none | 2026-12-01 21:50:56 |
| `audit_economics` | review | accepted | 1 | 0 | none | 2026-12-01 21:52:35 |
| `audit_flow` | review | accepted | 1 | 0 | none | 2026-12-01 21:46:32 |
| `audit_judge` | review | waiting | 0 | 1 | none | 2026-12-01 22:16:32 |

The order of events on 2026-12-01 (UTC), from the step records and my reads of them:

- 21:04:10. Workflow created; `build` starts.
- 21:41:54. `build` accepted by the verifier, "all checks passed".
- 21:46:32 `audit_flow`, 21:50:56 `audit_permissions`, 21:52:35 `audit_economics`, 22:01:11 `audit_math`: the four specialist review steps accepted. 21:49:44 `manifest` and 22:02:30 `write_foundry_tests` accepted by the verifier.
- 22:04. `audit_judge` running: my reads at 22:04:08 and 22:14:48 showed it "working", attempt 1.
- 22:16:32. `audit_judge`, `manifest` and `write_foundry_tests` are set back to "waiting", each now with `revisions` 1 and `judgeRevisions` 1. The judging step returned the work once.
- 22:16:47. `build`, reopened for that revision, reads "failed", attempt 3, `failureReason` "clone_failed". The job reads "blocked" from the same instant, and the workflow from 22:16:55.
- 22:17:11. A `recordWork` transaction on chain 1, `0xfcb3e685f1b7b378e07dc55bd38b5627007595f4c87e5542d6f6b53304be1998`, block 26,538,194, records the eight steps' work: five entries `review:submission` and three `verification:checks` (`reviews` in the [job record][job]; status "success" at <https://eth.blockscout.com/api/v2/transactions/0xfcb3e685f1b7b378e07dc55bd38b5627007595f4c87e5542d6f6b53304be1998>). It is a record of work done. It is not a deployment and carries no findings.

**Why it failed, as far as the record says.** The code is `clone_failed`, on the third attempt of `build`, fifteen seconds after the judging step returned the work. The record says no more: the step's `dispatchNote` is null and that attempt has no verdict. [IMD's documentation](https://imd.fun/docs/llms.txt) does not contain the code (I searched its 174,855 bytes). My reading, which the record does not state: the revision could not start because a checkout could not be cloned, so this is a failure of the plane's or a worker's machinery and not a judgment on the contract. Nothing was ever delivered to the launch repository: `delivery` is null, and `git ls-remote` at the last read showed only `0243d7d`, its empty first commit.

**What the reviewers found is not public.** The job record shows no verdict and no text for any review step, and `/result` lists no files (`files` has 0 entries, `source` 0). That the judging step returned the work means it asked for changes; I cannot say which. The only trace I have is a progress line the record showed while `audit_economics` ran, at 21:49:03: "All three leads reproduced with failing scratch tests." Such lines are replaced as a run goes on and cannot be read again.

**What can happen now.** Nothing happens by itself: no job of the project is running. The three accepted bundles still returned HTTP 200 at the last read, so the work is not lost. IMD's documentation says a blocked job, the newest of its project, can be continued with `job.continue` by the wallet that paid for it, and also that in a continuation `onchain` and `launch` "are refused, and nothing is deployed again". Whether a continuation may deploy when its parent never did is not stated; if it may not, the contract needs a new release order. This goal can place neither: its episodes are spent and this write-up is its last step, so the choice is the requester's. Whether the deployment and the website the goal bought count as spent by a release that blocked before deploying is not shown in any record I could read. Whoever orders next should start from the accepted bundles, ask for the reviewers' findings to be published, and settle risk 1 of section 5 first.

## 8. The site the release was asked to build

No site exists. This is the specification, from the goal's words and two results ([site-spec/shell][r-shell], [release-evidence/site-look][r-look]):

- Static, no backend, at changeme.imd.site. A separate name from made-by-chat.imd.site, which is the page the paid rounds build and change.
- **Look.** fivewords.imd.site has no yellow anywhere in its own interface: its stylesheet's colours are greys, black, white and one dark red, and the yellow a visitor sees is inside the generated pictures. So "light blue in place of yellow" has nothing to replace. I put `#BFE3FF` on the bottom bar and the chat header, and kept the rest of fivewords: canvas `#E4E4E4`, white panels, 2 px black outlines, muted `#4D4D4D`, errors `#9E0000`, system monospace at 15 px, 44 px controls. This placement is my reading; the requester may want another.
- **Frame.** `sandbox="allow-scripts allow-top-navigation-by-user-activation"` and nothing more, `referrerpolicy="no-referrer"`, and a content security policy of `frame-src https://made-by-chat.imd.site https://imd-ipfs.xyz`. The newest version loads from made-by-chat.imd.site; an older one from `https://imd-ipfs.xyz/ipfs/<CID>/` by the CID the contract stored.
- **Bar.** "changeme", small grey "page by strangers", previous and next around "version N of M", a chat button. "version 6 of 6" in the goal is an example; the site shows real versions and an honest empty state before the first build.
- **Chat.** Full height on the right, over the site, open by default: the shown version's messages as rounded bubbles with senders, then the next round's; an input, connect wallet, and the two buttons with live amounts. "add · 0.1 IMD" and "build now · 0.2 IMD" are what a price of 0.5 IMD gives after three messages. The site approves exactly what is due.
- **Proof.** When an ordering `add` needs it, the site fetches the stored uri, checks keccak-256 of the untouched bytes against the stored hash, and attaches those bytes.
- **While a build runs** the chat is locked and shows the job's state from `https://api.imd.fun/intake/1/<transaction>` and `/jobs/<id>`. After a failure it offers a retry at the whole price with `project.head` as the parent, and a skip once a day has passed.

None of this has been built or tested in a browser.

## 9. What the evidence established

- **Intake.** Action ids are the right-padded `bytes32` of `job.open@job-1` and `job.continue@job-1`; each priced 0.5 IMD (18 decimals) at mainnet block 26,536,728. Callback selectors `0x4374622e` and `0x5a0df71e`; 200,000 gas, once, in a try. The request id is `keccak256(abi.encode(chainid, intake, ++nonce))`; completion is one-shot ([protocol-evidence/intake][r-intake], [release-evidence/intake-source][r-intake2]).
- **Result proof.** In 22 of 22 successful orders read, the onchain `resultHash` equals keccak-256 of the bytes at the delivered uri; all 14 job documents carry a top-level 36-byte lowercase `jobId`; a zero hash appears only on refusals and failures. Only 14 of the 123 successful job completions in the window were fetched ([live-facts/result-hash][r-hash], [protocol-evidence/result-proof][r-proof]).
- **Parent rule.** A continuation must name the project's newest completed-or-blocked job; an older one is refused at the check and onchain. A blocked job moves that head, leaves no result, and sent no callback in any of 9 orders read ([release-evidence/head-rule][r-head]).
- **ENS.** IMD named the fivewords site `fivewords.identitymd.eth` (`site.ensName` in [its workflow record](https://api.imd.fun/workflows/7c1baf52-c412-4eff-9dc7-612016bac5d8), `site.status` "named"). An IPFS contenthash is 38 bytes, `e3 01 01 70 12 20` and a 32-byte digest, and the candidate accepts exactly that shape, with `55` allowed in place of `70` ([protocol-evidence/version-cid][r-cid], [changeme-libs/version][r-version]). That made-by-chat will be named the same way is expected, not observed.
- **Release route.** A contracts-only launch is kind `evm_contracts`; `evm_project` would add a token and a pool, which the goal forbids ([release-evidence/trunk-release][r-trunk]).

The plane's check of cited sources flagged four of these results: protocol-evidence/intake, site-spec/shell, release-evidence/intake-source and release-evidence/trunk-release. The goal record handed to this step names them and does not say why; the public [goal record][goal] gives the count, 4 flagged of 11 checked. I rely on them only where another result or my own read agrees: the callback gas is repeated in live-facts/result-hash, the palette in release-evidence/site-look, the body shapes in my own check in section 3, and the import rule in my own call in section 6.

## 10. What is missing or unverified

1. The mainnet contract: address, deployment transaction, verified runtime. **Missing.**
2. A completed independent review. Four specialist review steps of the release's build were accepted and the judging step returned the work once; their findings are not public, and no fix or recheck happened. **Not completed.**
3. The site at changeme.imd.site, its CID, and any browser or wallet check. **Missing.** The release failed before its site step began.
4. Tests for every rule of the code that is actually deployed. The release's accepted build and added tests pass, 117 tests in my run (section 7), and `test/CONTRIBUTOR-TESTS.md` in that bundle describes the added ones. I did not check them rule by rule against the goal, the review was not completed, and nothing was deployed.
5. The failed-first-build path (section 5, risk 1). Untested on the live plane.
6. The first paid build: that a contract-paid `job.open` makes the contract the project's payer, that a later `job.continue` from it is accepted, and that made-by-chat.identitymd.eth then gets a record. Never run.
7. Card pictures at `cards/<round>.png` with a real screenshot. Never produced.
8. `onFailure` after a blocked job; cancelled jobs; a continuation ordered while a timed-out job still runs. Not observed.
9. Callback gas against the live Intake. Measured only against a mock.
10. What the release's reviewers found, and why the judging step returned the work. Not public.
11. What `clone_failed` was caused by. The record gives only the code.

## 11. Sources

All reads are from 2026-12-01 (UTC). Results are linked by the SHA-256 of their bytes.

- Trunk: <https://github.com/identity-md-launches/goal-3572-build-one-immutable-contract/tree/21b69de93f40e8a5433a4a43772a82ff197498da>
- Release workflow: <https://api.imd.fun/workflows/767e3775-03e8-4b94-8d6d-72509bd693cc>
- Contracts job and its result: <https://api.imd.fun/jobs/a29b9d63-67bf-43fe-8773-b562a77cdfd9>, <https://api.imd.fun/jobs/a29b9d63-67bf-43fe-8773-b562a77cdfd9/result>
- The release's accepted build: <https://api.imd.fun/bundles/e6dc28bd7fcd64e6759e831cd80252b32220598a78e9aafa7b1aa36d4ba390dd>
- Goal record: <https://api.imd.fun/goals/b5ab4bb5-5139-4edf-ab56-44865c75cf41>
- Episode 6 decisions: <https://api.imd.fun/artifacts/d3e7a86776315509c10bc6c86e2d52e0ca2e38dc7c0e2d2df80b25b29d1ae61d>
- IMD documentation: <https://imd.fun/docs/llms.txt>

[trunk]: https://github.com/identity-md-launches/goal-3572-build-one-immutable-contract/tree/21b69de93f40e8a5433a4a43772a82ff197498da
[wf]: https://api.imd.fun/workflows/767e3775-03e8-4b94-8d6d-72509bd693cc
[job]: https://api.imd.fun/jobs/a29b9d63-67bf-43fe-8773-b562a77cdfd9
[jobres]: https://api.imd.fun/jobs/a29b9d63-67bf-43fe-8773-b562a77cdfd9/result
[goal]: https://api.imd.fun/goals/b5ab4bb5-5139-4edf-ab56-44865c75cf41
[bundle]: https://api.imd.fun/bundles/e6dc28bd7fcd64e6759e831cd80252b32220598a78e9aafa7b1aa36d4ba390dd
[dec6]: https://api.imd.fun/artifacts/d3e7a86776315509c10bc6c86e2d52e0ca2e38dc7c0e2d2df80b25b29d1ae61d
[r-cards]: https://api.imd.fun/artifacts/beead718c552c634f43c86ae3a6228a1f0391bea8e2ac3b81ec8f6841becd1ac
[r-objective]: https://api.imd.fun/artifacts/305b0c5fb2e58b94cea71f0448305491f315143642c13ae8db36df4b0e48fca1
[r-quotes]: https://api.imd.fun/artifacts/3f3dce6fcf9a4346e784a3865caebc79185d97883bf1c7fb27eca39f5eb2aff7
[r-intake]: https://api.imd.fun/artifacts/cad54f071aced71e6c41648ae0d2a3bbe323945a2309eb9f4f00fb2cdc98efcb
[r-proof]: https://api.imd.fun/artifacts/1971aaea3988fb42668b05f8a667c637bb798794fe32715aa6f1500ffdcef9f8
[r-cid]: https://api.imd.fun/artifacts/fb81f50deb48843aad31f19aacdec37dcbf4a758e5841b89a9692ab14f792263
[r-open]: https://api.imd.fun/artifacts/662be889c048cdc666a9cc219439c1805da2e53ed3d215f5a96df82ca03202fb
[r-continue]: https://api.imd.fun/artifacts/134ac8b924c0f327ebe25729a451528bb5edaace685cba70763a56cb3b92bc5e
[r-shell]: https://api.imd.fun/artifacts/96900b854e845dd03897a26e7c074e76968a7b69570dcc580ff574359340e906
[r-wire]: https://api.imd.fun/artifacts/1ea29d3a11bec165fb19348615c38cf1e0160cfda013b117b26662c8c730cda4
[r-version]: https://api.imd.fun/artifacts/78858f8edc2671ccf2d0735613faa0e18e159ccf6d06907fd2d875f85c7e09bf
[r-mocks]: https://api.imd.fun/artifacts/7c8e166daedece5343ddbe830a03f79c70fc804240bb994e199242525cc7e0e5
[r-head]: https://api.imd.fun/artifacts/5e68235fc93729cd83a0e536c21037840602ac2ec1fd4c56eed186dba3326e3a
[r-intake2]: https://api.imd.fun/artifacts/966c8749188d600eae6b82af7017214432b3d43da508e147878d25fc79ae0745
[r-look]: https://api.imd.fun/artifacts/45a2f8f0e066cd847ca4865438b13a667475d6dc1fde78c92a126e8c5ed1ca64
[r-trunk]: https://api.imd.fun/artifacts/46609383f008643fc93f19db9867fb8594f05923638e53cf496af11ef007b707
[r-changeme]: https://api.imd.fun/artifacts/1e85a8f8b5b263347acf9386530ae6d6d780bbfde9d550a9982eaa4ae93c4aa6
[r-hash]: https://api.imd.fun/artifacts/de8d9ea4cf87aa2c688ff3aea09927d86e2b88ea5ee1c09968daaa57b756042e
