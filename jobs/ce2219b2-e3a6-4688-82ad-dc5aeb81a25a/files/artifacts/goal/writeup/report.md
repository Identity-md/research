# changeme — goal write-up

## 1. Outcome

**The goal is not delivered.** There is no changeme contract on Ethereum mainnet and no site at changeme.imd.site. Nothing was deployed, no paid order was placed, and nothing was published. The one deployment and one website bought with the goal are both unspent, and no child job was opened.

What exists is source code, tests and review records in the goal's repository:

- **Repository:** https://github.com/identity-md-launches/goal-3579-build-changeme-website-nobody.git
- **Commit the waves reached:** `d8a04975949a167a5c50d9fff634ea528bf65ea0`

At that commit the repository holds:

- the contract `Changeme` (one immutable ERC-721, no constructor arguments), with 289 passing Solidity tests;
- a static outer site in `dist/` (shell, frame, chat, wallet and proof code), with 80 passing Node tests;
- every review's report and findings under `audit/`, with the ledger `audit/LEDGER.md`;
- a release gate, `tools/check-release.mjs`, which reports `releaseReady: false`.

**Why it stopped here.** The goal says "never deploy with an open finding". The independent reviews left findings open, two of them High on the contract side and two High on the site side. Some are defects or rule conflicts that need a decision from the requester (section 7). Others are evidence that can only exist after a deployment, which the goal's own rule forbids while they are open (GATE-ORDER-01, section 6). I found no release path that satisfies the rule, so I held the release and did not spend the purchases.

At the time of writing, four targets of the last wave had not landed (`shell-repair` was running; `integrated-verdict`, `gate-pin` and `gate-review` were waiting on it). Nothing they may land later is covered here.

## 2. What I checked myself

Most of this report rests on workers' results. To avoid passing on claims I had not seen, I took a clean copy of the repository at `d8a0497` and ran its own checks with no network and an empty environment, using the compiler the repository commits (`tools/solc/solc-linux-amd64-v0.8.28`, whose SHA-256 `9a0fb7e0…76636f25` matches the publisher's list).

| Check | Result of my run at `d8a0497` |
| --- | --- |
| `sh tools/forge-test.sh` after `forge clean` | exit 0: 289 passed, 0 failed, 0 skipped, across 20 test files |
| `forge fmt --check` | exit 0 |
| `forge build --sizes` | `Changeme` runtime 24,528 bytes (48 under the 24,576 limit), initcode 25,004 bytes |
| `node --test web-checks/*/*.test.mjs` | exit 0: 80 passed, 0 failed |
| `node test/release-gate/check.mjs` | exit 0: 48 checks passed |
| `node tools/check-release.mjs` | exit 0, `releaseReady: false`, 15 blockers |
| `node tools/check-release.mjs --strict` | exit 1, the same 15 blockers |
| `https://changeme.imd.site/` and `https://made-by-chat.imd.site/` (2 Dec 2026) | both HTTP 404 |

The gate's own output in my run also states: the contract source hash at `d8a0497` is `45455d73…f4b7b7`, equal to the hash the final independent review examined at `2483a92`; `docs/ABI.json` is identical to the compiled ABI; and the four `RULES.md` tables hold 51 rows citing 63 test names, all of which ran and passed.

I also read the contract source (`src/Changeme.sol`, `src/body/OrderBody.sol`), the ledger, each `findings.json` named below, the four `RULES.md` tables, `dist/index.html` and the browser review's report. Where a statement below comes from my reading or my run, it says so. I did not run a browser, read mainnet, or call `/requests/check`; those figures are the workers'.

## 3. The contract against the goal's rules

Source: `src/Changeme.sol` (inherits `ChangemeCards`, OpenZeppelin `ReentrancyGuard`, `VersionCids`), `src/body/OrderBody.sol`, `src/proof/ResultProof.sol`, `src/version/`, `src/intake/IIntake.sol`. OpenZeppelin 5.1.0 and forge-std 1.9.4 are vendored under `lib/`.

"Tested" below means a named test in the repository passes in my run. It does not mean the rule has been seen working on mainnet: no rule has.

| Goal rule | What the source does | Evidence | Status |
| --- | --- | --- | --- |
| ERC-721 "changeme", CHANGE; no cap; no royalties | `ChangemeCards`; token ids from 1; no ERC-2981 | `test/cards` (18 tests); `test_UncappedCardsAndNoAdministrativeOrRoyaltySurface`; 130 cards over 26 rounds in `test_UncappedIssuanceAcrossRoundsWithSequentialCardFields` | Tested |
| No ERC-20, pool, proxy, pause or owner-only function | No owner, no `delegatecall`, no `selfdestruct`, no pause; IMD, Intake and the ENS registry are constants (my reading and search of `src/`) | Same hostile test; money and protocol reviews | Tested |
| IMD and Intake addresses; `price = Intake.priceOf(action, IMD)` | Constants `0xD34a99Bc…63B7` and `0xa43e6F75…DE82`; actions `job.open@job-1`, `job.continue@job-1` | `test/intake` (78 tests, some against the real Intake runtime bytecode). A worker read `priceOf` = 0.5 IMD for both actions at block 26,539,294 | Tested locally |
| `add`: only while no build runs | Reverts `BuildRunning` while pending and `RoundFailed` after a failure | `test_AddLockedWhileBuildRuns`, `test_OnePerWalletPerRoundAndAddLockedDuringBuild` | Tested |
| Text is 1–80 bytes of a-z, 0-9, space, `. , ! ? -` | `OrderBody.validateMessage` | `test_All256SingleByteMessages` (42 bytes allowed, 214 refused), `test_LengthsZeroOneEightyAndEightyOne` | Tested |
| One per wallet per round | `submitted` mapping per round | `test_OnePerWalletPerRoundAndAddLockedDuringBuild` | Tested |
| Pulls `ceil(price / 5)` IMD, mints a card (round, slot, message) | `price / 5`, plus 1 when there is a remainder; `_mintCard` | `testFuzz_ExactCeilDue`, `test_MaxUint256QuoteDoesNotOverflowCeiling` | Tested |
| Fifth message, or any with push, pulls all missing and orders with `requestWithFailure` | The ordering wallet pays its own due, then `price − contributed` if the round is short | `test_FifthMessageCoversPriceIncrease`, `test_EarlyPushUsesPriorDuesAndCoversRemainder`, rollback tests | Tested |
| Before first success `job.open`, skill `build-website`, ipfs `"made-by-chat"`; after, `job.continue`, ipfs `true` | `OrderBody.encode` | `test/body` (16 tests); `/requests/check` receipts (section 5) | Tested locally; never ordered for real |
| Next order carries raw `result.json`; keccak-256 against stored `resultHash`; `jobId` found anywhere | `ResultProof.verifyAndExtract`: hash check, strict JSON parse, every `jobId` member must be the same 36-byte id; at most 32,768 bytes | `test/proof` (31 tests); a real 754-byte build-website result matches its onchain hash (`audit/e4/website-evidence`) | Tested; **LC-01, LC-10 open** |
| `onResult`, `onFailure`: Intake only, known requestId, store, emit | `NotIntake`, `UnknownRequestId`; duplicates and superseded requests ignored | `test_OnlyIntakeMayCallBack`, `test_UnknownRequestIdsRevert`, `test_DuplicateResultIsIgnored` and others in `test/rules-callbacks` (21 tests) | Tested; **LC-04 open** |
| Under 200,000 gas | Storage packed for one cold callback | `test_GasThroughIntakeCompleteDelivers` (delivered at the exact stipend on the real Intake path); reviews report about 135,000 as the least stipend that still delivers | Tested; **LC-02 open** |
| URI cut at 128 bytes | `_cut` then four storage words | `test_GasResultUriLengthsThroughStipendCold`, `testFuzz_ResultUriClippedWithinStipend` | Tested |
| Zero `resultHash` is a failure | `onResult` routes to `_fail` | `test_ZeroResultHashIsFailure` | Tested |
| No callback in 1 day: failed; a late one counts until retry or skip | Failed from `orderedAt + 1 day`; `answered` flag set only by a callback | `test_NoCallbackAtOneDayFails`, `test_LateResultBeforeRetryOrSkipCounts`, `test_LateCallbackAfterRetryIsIgnored`, `test_LateCallbackAfterSkipIsIgnored` | Tested |
| `retry(parent)`: full price from the caller | `_take(price)` from whoever calls | `test_EmptyRetryRepeatsOpenBodyAtFullCurrentPrice` | Tested |
| `skip` after 1 day | Allowed from `failedAt + 1 day` | `test_CallbackFailureSkipBoundaryAndSameWalletCanOrderNextRound`, `test_SilentSkipAtTwoDaysWithoutTimeoutTransaction` | Tested |
| Empty parent repeats the order | Uses the round's original parent | `test_EmptyRetryRepeatsOpenBodyAtFullCurrentPrice` | Tested |
| 36-byte job id orders `job.continue` from it; never stored; ipfs `"made-by-chat"` before first success | Override used for that attempt only | `test_OverrideBeforeSuccessUsesNamedIpfsAndDoesNotReplaceOpenDefault`, `test_RetryAfterSuccessRejectsInvalidLengthsAndKeepsProofDerivedDefault` | Tested; **LC-08 open** (the service refuses this body in one case) |
| Version CID: when ordering (in a try, never blocking) and in `save()`; ENS contenthash of `made-by-chat.identitymd.eth` for the last built round; 60,000 gas | `VersionCids`: one capped static read, never reverts, write-once per round | `test/version` (44 tests); cold read measured at 19,125 gas by the final review | Tested with a mock ENS; **E4P-01, CONFORMANCE-001 open** |
| Card image: onchain SVG until the round has a CID, then `ipfs://{CID}/cards/{ROUND}.png` | `tokenURI` in `ChangemeCards` | `test/cards`; `test_MetadataTracksOnlyLastBuiltRoundAndHistoricalCidIsImmutable` | Tested; no real card image exists |
| Body: compact JSON with the stated objective | The objective string in `OrderBody._objective` matches the goal's text word for word, with messages as `[a] [b]` in slot order (my reading) | `test/body` | Tested |
| Check every body at `/requests/check` | Done unpaid for 13 body variants | Section 5 | **12 of 13 clear** |
| Reentrancy guard | `nonReentrant` on `add`, `recoverProof`, `retry`, `skip`, `save`, `markTimedOut`; callbacks refuse to run while the guard is held | `test_TokenTransferAndApproveCannotReenterLifecycle`, `test_IntakeCannotCompleteOldRequestInsideTimeoutRetry` | Tested |
| A test per rule | Four tables map each rule to its tests | `test/rules-add`, `-callbacks`, `-recovery`, `-hostile` (`RULES.md` in each) | 51 rows, 63 tests, all passing |

### Choices the goal's text left open

These were fixed during the work. The requester should confirm or change them.

- **Rounds start at 1; slots are 1 to 5.**
- **Price is read at each add.** If the price rises during a round, the ordering wallet pays the difference. If it falls or does not divide by five, the round holds more than the order costs, and that surplus stays in the contract for good: there is no owner and no function that can move it. At 0.5 IMD and five messages there is no surplus.
- **Skip timing.** I read "skip after 1 day" as one day after the failure. A round with no callback fails at one day and can be skipped at two.
- **Two functions the goal does not name.**
  - `markTimedOut()` lets anyone record the one-day timeout. `retry` and `skip` also record it themselves.
  - `recoverProof(bytes)` lets a contributor of a collecting round order its build, with the same proof a normal order needs, one day after the round's latest message. It was added in answer to LC-01 and does not fully cure it.
  Neither is owner-only. Both are additions to the goal's interface.
- **Proof size limit 32,768 bytes.** The goal sets none. Intake's body limit is 16,384 bytes.

## 4. The site against the goal's rules

Source: `dist/` (30 files, plain ES modules, no build step), with ethers 6.13.5 and noble-hashes 1.3.2 vendored under `dist/vendor/` with their licences. Interface notes: `docs/SITE-API.md`, `docs/SITE-RUN.md`, `docs/FRONTEND.md`.

**The site is not published and has never run against a real contract.** With no verified deployment record it stays read-only by design. All evidence below is from fixtures: a fake chain, a recording wallet provider and locally served pages.

| Goal rule | What `dist/` does | Evidence | Status |
| --- | --- | --- | --- |
| Static | `dist/index.html`, `app.mjs`, modules, one stylesheet | `changeme-prerelease-e5/shell-view`, `/integrate-shell` | Built, not published |
| fivewords look, `#BFE3FF` for yellow | `dist/assets/shell.css` | Browser review: `#BFE3FF` bar and background, 2 px black outlines, monospace. Not compared pixel by pixel with fivewords.imd.site | Built |
| Built site fills the page in a frame | Persistent frame area above the bar | Browser review cases E and F | Built |
| Scripts, no pop-ups, leaves the tab only on a click | `sandbox="allow-scripts"` only, no referrer, all permissions off; a separate exit link | Browser review, Chromium 131: scripts ran; `window.open`, top navigation, `_blank` and `_top` links and form submit were blocked; a trusted click on the exit link left in the same tab | Built; Chromium only; **BROWSER-05** needs a decision |
| Loads only made-by-chat.imd.site or imd-ipfs.xyz | Page CSP `frame-src` lists exactly those two hosts (my reading of `dist/index.html`); URLs and CIDs validated before framing | `changeme-prerelease-e5/site-frame` (5 tests) | **BROWSER-01, BROWSER-02 open** |
| Bottom bar: "changeme", "page by strangers", `< version 6 of 6 >`, chat button | All four are in `dist/index.html`; the version count is computed from successful rounds | Browser review case E: a skipped round is not counted, arrows are bounded | Built; **BROWSER-03**: the tagline is hidden under 600 px |
| Chat: right panel, bubbles with senders, input | `dist/view/index.mjs` | Browser review case C: each bubble shows its author's address; no overflow at 320, 390, 1440 px | Built |
| "add · 0.1 IMD", "build now · 0.2 IMD" | Both labels are computed from the live price and what the round holds | `changeme-prerelease-e5/site-core` (29 tests) | Built. The amounts in the goal are examples: 0.1 is `ceil(0.5 / 5)`; 0.2 is what a push costs as the fourth message at that price (my arithmetic) |
| Connect wallet; approve exactly what is due | EIP-6963 and injected providers; `approve(due)`, receipt, recheck, simulate, send | `changeme-prerelease-e5/wallet-actions` (19 tests with a recording provider) | Built; no real wallet used |
| Attach the proof | `dist/proof/index.mjs` fetches the raw result, checks keccak and `jobId`, keeps the exact bytes | `changeme-prerelease-e5/raw-proof` (7 tests, including the real 754-byte result) | Built; hosting needs a proof relay (below) |
| During a build: locked, shows its state | Pending lock and state line | `changeme-prerelease-e5/integrate-shell` | Built |
| If failed: "retry" (job id field), "skip" after a day | Retry with optional job id; skip enabled at the boundary | `wallet-actions`, `integrate-shell` | Built |

Integration evidence from the implementer (`changeme-prerelease-e5/integrate-shell`): a Chromium 143 run over a local HTTPS page with 11 fixture transactions at 320, 390 and 1440 px, with no page errors and no unexpected outside requests. The independent browser reviewer could not rerun that script as written (BROWSER-04).

**Hosting needs the brief does not mention.** The integration result says the published site needs a read-only archive RPC and a same-origin relay that passes the proof bytes through unchanged, because the page's CSP allows connections only to its own origin. A static upload alone does not supply either.

## 5. Bodies checked at `/requests/check`

The final review of the remediation wave replayed 13 exact bodies, unpaid, against `https://api.imd.fun/requests/check` (`audit/e4/final/body-rechecks.json`; inputs and responses under `audit/e4/publication-repair/`).

- **12 returned no blockers:** open, continue, proof recovery, the four empty-retry variants, the two opens around a skip, both job-id overrides after a success, and the job-id override before a success whose parent has no hosted site.
- **1 was refused:** a job-id retry before the first success whose parent already has a hosted site. The goal requires ipfs `"made-by-chat"` there; the service answered `invalid_input` and asked for `ipfs: true`. The HTTP status was still 200, so only the `blockers` field shows the refusal. This is LC-08.

These are free checks of the body's shape. None shows that the service will accept a paid order from the changeme contract, or publish to `made-by-chat`.

## 6. Security review and findings

### Who reviewed what

Every review was done by a worker session that wrote none of the code under review. Independence is at session level: I cannot vouch for who was behind each session, and the reviews say the same.

| Review | Commit reviewed | Result |
| --- | --- | --- |
| Money (`audit/money`) | `4ebe7bd` | 0 findings |
| Conformance (`audit/conformance`) | `4ebe7bd` | CONFORMANCE-001 |
| Lifecycle (`audit/lifecycle`) | `4ebe7bd` | LC-01 to LC-10 |
| Recheck (`audit/recheck`) | `acb3989` | several closed; RC-01 new |
| Final, recovery wave (`audit/final`) | `e6a77cf` | 8 open, including FINAL-SITE-01 new |
| Protocol (`audit/e4/protocol`) | `10dba94` | RC-01 closed; E4P-01, E4P-02 new |
| Money (`audit/e4/money`) | `10dba94` | RC-01 repair confirmed |
| Final, remediation wave (`audit/e4/final`) | `2483a92` | 9 open; `releaseReady: false` |
| Gate review (`audit/e4/gate-review`) | `5d30655` | adds HANDOFF-RULES-01, GATE-ORDER-01; no deployment recommended |
| Browser (`audit/e5/browser`) | `1568f61` | BROWSER-01 to -06 |
| Wallet (`audit/e5/wallet`) | `1568f61` | E5-WALLET-01, -02 (evidence gaps, no defect seen) |

The contract source has not changed since `2483a92` (same source hash at `d8a0497`, section 2). The site in `dist/` has had the browser and wallet reviews only, and neither covered the whole of it.

### Open findings

Statuses are from the latest `findings.json` that names each id, checked against the repository at `d8a0497`.

| ID | Severity | What is wrong | What would close it |
| --- | --- | --- | --- |
| **LC-01** | High | After a first success, ordering needs the exact raw `result.json`. If those bytes are unavailable, over 32,768 bytes, carry no `jobId` or two different ones, the round can never be ordered. With no request there is nothing to time out, retry or skip, so the contract stops for good with up to four paid messages held. | A requester decision (section 7). Every fix found changes a goal rule. |
| **GATE-ORDER-01** | High | The gate needs a live site and a first paid round before deployment; both need the deployed contract first. | A requester decision on which findings may be closed after deployment, or a rehearsal route the service does not document. |
| **FINAL-SITE-01** | High | The shell now exists and passes local cases, but there is no publication, no real wallet run, no card image, and no Firefox or WebKit run. All 18 site acceptance cases in `audit/e4/site/acceptance.json` are still marked pending. | Publication and a full acceptance run. |
| **BROWSER-01** | High | The reviewer found the imd.site host sends `frame-ancestors 'none'` (also on the live fivewords site). If `made-by-chat.imd.site` is served that way, the shell cannot frame it. | A hosting change by IMD, or evidence that built sites are served without that header. |
| **LC-10** | Medium | A real build-website result has the right shape, and other contracts have paid for opens. No `job.continue` paid by the same contract that opened the project has been seen, and no browser has attached a real proof. | A first paid round and continuation by the deployed contract. |
| **CONFORMANCE-001** | Medium | `made-by-chat.identitymd.eth` had no owner and no resolver at each block the reviews read (latest 26,540,749). No version CID or card image can exist until IMD publishes there. | IMD setting the name; then a live round. |
| **E4P-01** | Medium | The ENS record is one mutable value. If any order is placed before ENS shows the CID of the last success, the contract can no longer tell which build a CID belongs to. It then stops saving CIDs for ever, and every later card keeps its SVG. In the service records for other sites, naming landed after the callback in four of six cases, so an order placed soon after a success can trigger it. | A way to bind a round to its CID from the service, or a requester decision. |
| **BROWSER-02** | Medium | The shell's CSP limits the shell's own frame. A built page's own nested frames and fetches are not limited by the shell. | A CSP on the built site or gateway, or a constraint in the build objective. |
| **LC-02** | Low | Intake's owner can lower the callback gas. Below about 135,000 a paid success is recorded but not delivered, cannot be replayed, and a retry costs a full price. At 200,000 it fits. | Acceptance as a property of the Intake the goal names, or a change in Intake. |
| **LC-04** | Low | Intake does not bind success arguments to the request. In one sequence (a live request completed but undelivered) the Intake writer could install a result hash from another attempt. | The same. |
| **E4P-02** | Low | `docs/ABI.json` once listed an old `recoverProof(bytes,uint256)`. **The files are corrected** (ABI identical to the compiled one in my run; `docs/DEPLOY.md` uses `recoverProof(bytes)`). The pinned verdict still lists it open. | A new verdict. |
| **HANDOFF-RULES-01** | Low | Two rows of the hostile rule table cited tests that no longer existed. **The table is corrected** and one test added (`changeme-prerelease-e5/rule-evidence`). | Independent review of the changed tests: the gate now blocks on "unreviewed change to contract tests or rule evidence". |
| **BROWSER-03** | Low | "page by strangers" is hidden under 600 px. | A one-line style change. |
| **BROWSER-04** | Low | `web-checks/integration/browser.mjs` uses a call the page's CSP refuses, so the reviewer could not rerun it. | A harness change. |
| **BROWSER-06** | Low | No browser evidence for card images, card transfer, or two distinct publications. The shell shows no card images. | More cases; a decision on whether the site should show cards. |
| **CHAIN-01** | not rated | `ACTION_OPEN` and `ACTION_CONTINUE` in `dist/core/constants.mjs` are 33 and 34 bytes, not 32 (I measured them). The chain reader exports correct values and uses them for prices, but the core model and wallet still import the wrong ones as keys. | Correct the two constants. |
| **LC-08** | Informational | The refused body of section 5. | A requester decision. |
| **BROWSER-05** | Informational | The exit link opens the built page at top level, outside the sandbox. This follows "leaves the tab only on a click", but the page then runs unrestricted. | A requester decision. |
| **E5-WALLET-01, -02** | Informational | The wallet reviewer did not run the browser, host, payer or paid cases. | Those runs. |

Resolved by independent retest: RC-01, LC-03, LC-05, LC-06, LC-07, LC-09, REPAIR-SIZE, E4P-03.

### The gate today

In my run at `d8a0497` the strict gate fails with 15 blockers: the final review's three readiness flags are false; nine findings are open in its verdict (LC-01, LC-02, LC-04, LC-08, LC-10, CONFORMANCE-001, FINAL-SITE-01, E4P-01, E4P-02); site acceptance is incomplete; the hosted-parent body lacks acceptance; and the tests changed after the review. The gate review at `5d30655` recorded 21. The five that have gone are the missing `dist/index.html` and the four stale-citation entries. The gate does not read the browser and wallet findings, so it understates what is open.

## 7. What the requester needs to decide

No address, key or account of the requester's is missing. What is missing is a decision on each of these, because each fix would change a rule the goal states.

1. **LC-01, stuck proof.** Choose one: allow an order without proof after a long delay (weakens the proof rule); add a refund of held contributions (adds a rule and a payout path); or accept in writing that the site can stop for good if a result's bytes are lost or malformed.
2. **E4P-01 and CONFORMANCE-001, version CIDs.** The rule "store the ENS contenthash for the last built round" cannot say which build a contenthash belongs to when publication lags. Choose: accept that CIDs and card images may stop for ever after one badly timed order; let a later `save()` attribute a late CID (risks a wrong CID on a card); or ask IMD for a result field that names the published CID.
3. **LC-08, job-id retry before the first success.** Keep `"made-by-chat"` and accept that the service refuses it when the parent has a hosted site, or send `ipfs: true` in that case.
4. **LC-02 and LC-04.** Accept these as properties of the Intake the goal fixes, or ask IMD to change Intake.
5. **GATE-ORDER-01.** Say whether findings that are only missing live evidence (LC-10, CONFORMANCE-001, the live parts of FINAL-SITE-01) may be closed after deployment. As written, "never deploy with an open finding" cannot be met for them.
6. **The additions and choices in section 3**, and BROWSER-05.

Things only IMD can supply: an owner and resolver for `made-by-chat.identitymd.eth`; built sites served so that changeme.imd.site may frame them; and hosting for the outer site with an archive RPC and a proof relay.

## 8. How the goal ran

Six episodes, 48 of 50 items used.

| Batch | Result |
| --- | --- |
| `changeme-build` (episode 1, 10 targets) | Only `cards` landed. Its check failed on another machine because the pinned compiler could not be installed offline, and everything else waited on it. Cancelled. |
| `changeme-core` (episode 2) | Never ran: the plane refused it because one filled brief was over the size limit. An episode was lost. |
| `changeme-recovery-e3` (18 targets) | All landed: committed compiler, Intake interface and mocks, bodies, proof, versions, engine, four rule suites, three audits, repair, recheck, final review, handoff. |
| `changeme-remediation-e4` (13 targets) | All landed: service and Intake evidence, proof and publication repairs, site handoff, protocol and money reviews, final review, release gate, gate review. |
| `changeme-prerelease-e5` (16 targets) | 12 landed: the site modules, integration, rule-evidence and format repairs, service evidence, browser and wallet reviews. Four had not landed when this was written. |

No release was opened in any episode. In episode 3 I tried the words of a release against the free checker and it returned blockers, so I kept the purchase for a reviewed trunk. From episode 4 on, open findings forbade it.

## 9. Caveats on the evidence

- **Counts come from different commits.** Workers reported 272 to 289 passing Solidity tests as the code changed. The only figure I vouch for is 289 at `d8a0497`.
- **Gas figures are the reviews', from earlier commits of the same source:** cold callback delivered at the 200,000 stipend; ENS read 19,125 gas. The tests that assert them pass in my run; I did not re-measure.
- **Mainnet reads are the workers'**, each at a stated block: the 0.5 IMD price, the Intake stipend and limits, the empty ENS name.
- **`docs/DESIGN.md` may be stale.** A worker noted it predates the final retry and skip semantics. `docs/DEPLOY.md` and the `RULES.md` tables are the current description.
- **The wallet review records a source hash (`559cb818…`) that differs from the gate's (`45455d73…`).** It appears to use a different hashing rule; I did not reconcile them.
- **Service evidence is partial.** Its log scan failed on 741 of 925 windows, so "no same-contract continuation found" is not proof that none exists. It also corrects an earlier report: the sample website order was paid by a contract account, not an EOA.
- **The browser review's result file was not among those handed to me.** I read its report in the repository (`audit/e5/browser/`), which the last commit added.
- **One finding id, E4P-03, is listed as open in the `wallet-actions` result but is resolved in `audit/e4/final/findings.json`.** I treat it as resolved.

## 10. What is left to do

In order:

1. The requester's decisions of section 7.
2. Contract changes that follow from them, within the 48 bytes of size margin, then a fresh independent review of the changed source and of the changed tests.
3. Site fixes: CHAIN-01, BROWSER-03, BROWSER-04, and cards if wanted; then an independent review of the whole of `dist/`.
4. IMD's part: the ENS name, the framing header, hosting with RPC and proof relay.
5. One release from the reviewed repository: the contract on Ethereum mainnet and the site built on its real address, as changeme.imd.site. Then a first paid round, a continuation with a real proof, a saved CID and a real card image, each checked before anything is called live.

## 11. Results this rests on

- Root merges 1-01 (recovery and remediation waves, 25 results) and 1-02 (remediation and prerelease waves, 19 results).
- `changeme-remediation-e4/final-review`, `changeme-remediation-e4/gate-review`.
- `changeme-prerelease-e5/site-core`, `/chain-reads`, `/site-frame`, `/shell-view`, `/raw-proof`, `/wallet-actions`, `/integrate-shell`, `/rule-evidence`, `/test-format`, `/service-evidence`, `/review-wallet`.
- In the repository at `d8a0497`: `audit/LEDGER.md`; `audit/e4/final/findings.json`; `audit/e4/gate-review/findings.json`; `audit/e4/protocol/findings.json`; `audit/e4/site/acceptance.json`; `audit/e5/browser/REPORT.md` and `findings.json`; `audit/e5/wallet/findings.json`; `audit/e5/service/REPORT.md`; `test/rules-*/RULES.md`; `docs/DEPLOY.md`; `docs/ABI.json`.
