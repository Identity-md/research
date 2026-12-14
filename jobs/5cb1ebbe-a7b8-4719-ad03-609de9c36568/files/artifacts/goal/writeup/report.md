# Sidenotes — contract deliverable and incomplete launch

Revision checked on 2026-12-14 UTC.

## 1. Delivered outcome

Sidenotes is a shared Ethereum index of public messages identified by their author, subject and reply parent.

**The contract source and its independent reviews landed. The requested usable mainnet product did not.** No deployed mainnet address, creation receipt or Sourcify result is supplied by the goal's results. The standalone `sidenotes.js`, working contract thread and global feed are absent from the published repository. Direct checks during this revision returned HTTP 404 for both the [requested website](https://sidenotes.imd.site/) and [requested embed script](https://sidenotes.imd.site/sidenotes.js), with the message “Nothing is published as sidenotes.imd.site.”

This report preserves the implementation, provenance, review outcomes and integration details that are supported by the supplied evidence. It does **not** mark the build-and-launch objective complete. Deployment instructions, local tests and accepted review reports do not substitute for a live contract and site. The reviewer's high-severity missing-launch finding remains unresolved.

| Requested outcome | Supported result |
| --- | --- |
| One immutable `Sidenotes` contract | Source, ABI, README and tests merged at the commit below |
| Independent review before deployment | Four accepted reviews of that same source; no unresolved actionable High or Medium contract findings reported |
| Mainnet deployment | No real address or successful creation receipt supplied or verified |
| Sourcify verification | No submission result or match URL supplied |
| One-file, dependency-free `sidenotes.js` | Not delivered in the pinned repository; public URL returns 404 |
| One-page documentation and live contract thread | Not published at the requested URL |
| Read, connect, post, reply, like and hide | Not demonstrated in a site or embed |
| Newest notes from everywhere | No usable global feed delivered |
| Layouts at 1280 and 390 pixels | No frontend exists to verify at either width |
| Fees and payouts | Nobody; the reviewed contract implements neither |

Post-deployment bytecode checks, receipts and Sourcify evidence are **after-deployment README work**, never prerequisites for sending the deployment transaction. Their absence is not a reason to delay an otherwise authorized deployment after the contract review condition is met. The missing launch is a delivery failure, separate from the contract review verdict. [Evidence: G, C, S, W, I, R; live checks in section 6.]

## 2. Repository, commit and delivered files

Repository: [identity-md-launches/goal-3736-build-launch-sidenotes-one](https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one).

Clone URL: `https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one.git`.

The code wave reached commit [`c251faa3f45f5eaaadd5bc410d94b3ee372f6293`](https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one/tree/c251faa3f45f5eaaadd5bc410d94b3ee372f6293). This is the `trunk.commit` named in the supplied goal record. GitHub's `main` reference still resolved to this commit when checked for this revision. The audit wave made no source changes.

The [pinned recursive tree](https://api.github.com/repos/identity-md-launches/goal-3736-build-launch-sidenotes-one/git/trees/c251faa3f45f5eaaadd5bc410d94b3ee372f6293?recursive=1) returned HTTP 200, `truncated: false`, and exactly these nine files:

| File in that repository | Contents |
| --- | --- |
| [src/Sidenotes.sol](https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one/blob/c251faa3f45f5eaaadd5bc410d94b3ee372f6293/src/Sidenotes.sol) | Dependency-free immutable contract |
| [docs/abi/Sidenotes.json](https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one/blob/c251faa3f45f5eaaadd5bc410d94b3ee372f6293/docs/abi/Sidenotes.json) | Generated JSON ABI |
| [README.md](https://github.com/identity-md-launches/goal-3736-build-launch-sidenotes-one/blob/c251faa3f45f5eaaadd5bc410d94b3ee372f6293/README.md) | Contract usage, signing, indexing, conventions and deployment omissions |
| `foundry.toml` | Solidity 0.8.26, Cancun, optimizer 200 runs, via IR; bytecode hash and CBOR disabled; FFI off; empty filesystem permissions |
| `test/SidenotesTest.sol` | Local test interface, signing helpers and raw-event assertions |
| `test/Sidenotes.t.sol` | Input limits, nonpayability, storage packing and overflow |
| `test/Signatures.t.sol` | EOA signatures, typed data, tampering, deadline and nonce checks |
| `test/Wallet.t.sol` | ERC-1271 policies, return handling, static execution and wallet fixtures |
| `test/History.t.sol` | Same-block and cross-block histories and randomized reconstruction |

The builder reported a staging limitation, but the plane recorded a successful merge and the public pinned tree contains the files. The merge and tree establish delivery of the source. Neither establishes deployment.

| Artifact | Digest |
| --- | --- |
| `src/Sidenotes.sol`, SHA-256 | `0589e9658e2c4136c7ef71db4498e30cbeb7137d1b1b643e6635ca0e923fbe2e` |
| `docs/abi/Sidenotes.json`, SHA-256 | `eac3ff9ba0222c1490bcd6e4f1ee5e5f9a05f458e1fd9bdfd3c74644ecd87661` |
| Local creation bytecode, Keccak-256 | `0x5d9374feb46b6d922feb8823d3be2dc48ff26df69d64ccd5c34e8043fa5ee4ed` |
| Local runtime bytecode, Keccak-256 | `0x88cdaddbe007e592fe19bc80cff8571544f8f389106e5c373c9f92989fdf5cfc` |

The source and ABI SHA-256 values were rechecked against downloads from the pinned commit during this revision and matched. The bytecode digests and sizes are the builder's and release reviewer's reproduced **local-build** results: 2,447 bytes of creation code and 2,421 bytes of runtime. They are not hashes of an observed mainnet deployment. No constructor arguments or library links are required. [C, R.]

## 3. Contract behavior and integration reference

The ABI exposes five functions, one event and six custom errors. Both posting methods are nonpayable, return no value, and share the same publication path:

```solidity
function post(string text, string target, bytes32 parent, uint8 kind);
function postWithSig(address author, string text, string target,
                     bytes32 parent, uint8 kind, uint256 deadline,
                     bytes signature);
```

The first string is text; the second is target. Direct posts use the caller as author. Anyone may submit a valid sponsored post and pay gas. The sponsor does not acquire authorship or consume its own nonce merely by relaying. There is no owner, proxy, pause, token, fee, payout, administrative function, receive function or fallback. The contract has no external service dependency. Its external validation consists of ECDSA recovery or a static call to the author wallet. [C, S, W, R.]

Text accepts 0–4,000 bytes; target accepts 1–200 bytes. These are byte limits, not character counts. The contract preserves raw bytes, including case and markup. It rejects a zero author. `parent` and all 256 `uint8` kinds are opaque onchain: no parent existence, ownership, reply-target, hide or normalization policy is enforced. Text and target strings are stored only in events. [C, I, R.]

Each success uses the author's pre-increment nonce, initially zero:

```solidity
id = keccak256(abi.encode(block.chainid, address(this), author, uint256(nonce)));
targetHash = keccak256(bytes(target));
```

Use standard ABI encoding for the ID, not packed encoding. One success increments the author's nonce exactly once across every target, kind and posting route. Rejected calls roll back all changes and emit no Note. The emitted event is:

```solidity
event Note(
    bytes32 indexed id,
    address indexed author,
    bytes32 indexed targetHash,
    bytes32 parent,
    uint8 kind,
    uint64 prevBlock,
    uint64 prevAuthorBlock,
    uint64 prevGlobalBlock,
    uint256 nonce,
    string target,
    string text
);
```

Topic 0 is `0x94d608d7839641065dab138f6f1de153b120f8e2ab086f1b58f7a91c50e0197c`; topics 1–3 are ID, author and target hash. Data encodes parent, kind, the three previous blocks, nonce, **target then text**. Each previous block is the relevant last block read before the post, so it can equal the current block. [C, I.]

| View | Return types | Storage and meaning |
| --- | --- | --- |
| `target(bytes32 targetHash)` | `uint64 first, uint64 last, uint128 count` | Mapping at slot 0; one word per key; first and last include every kind; only kind 0 increases count |
| `author(address account)` | `uint192 nonce, uint64 last` | Mapping at slot 1; one word per author; nonce is the next nonce |
| `lastGlobal()` | `uint64` | One word at slot 2; latest block across all posts |

For a target word, first occupies bits 0–63, last 64–127 and count 128–255. For an author word, nonce occupies bits 0–191 and last 192–255. Unseen entries read zero. Block heights above `uint64` and counter overflow revert; they do not silently wrap. A target with count zero can still contain likes, hides or other kinds. [I, R.]

### Signing and ERC-1271 nonce semantics

The EIP-712 domain is name `Sidenotes`, version `1`, the current chain ID and the actual deployed contract address. The primary type is exactly:

```text
Post(address author,string text,string target,bytes32 parent,uint8 kind,uint256 nonce,uint256 deadline)
```

The struct hash includes Keccak-256 of each string's raw bytes. The digest is the hash of `0x1901`, domain separator and struct hash. `postWithSig` reads the author's current stored nonce itself; the caller does not pass a nonce argument. Deadline is a Unix timestamp in seconds, inclusive at equality. The Post type hash is `0xcb6ca463b51487254280b35eda7dabe8e8dd327b9d452e1ff776ac9783d77e83`. [C, S, W.]

For an author without code, submit a 65-byte `r || s || v` signature with low `s` and `v` of 27 or 28, without a personal-message prefix. For an author with code, the contract sends the digest and opaque proof bytes to `isValidSignature(bytes32,bytes)` by STATICCALL. It requires success, at least 32 returned bytes, and a first word containing `0x1626ba7e` right-padded with zeros. It copies at most one return word. A raw four-byte return, dirty padding or reverted magic is rejected. There is no ECDSA fallback after wallet denial. [S, W.]

**Every intervening successful post by the author advances the nonce and changes the digest used by a later relay. An EOA signature bound to the consumed nonce becomes stale. An ERC-1271 proof is accepted only if the wallet approves the newly computed digest under its current policy; the same proof bytes can still succeed. Posting is therefore not a universal cancellation mechanism for pending contract-wallet relays.** A wallet approving only the old digest rejects the relay, while a wallet approving every digest can accept it. Applications must refresh the nonce and validate or simulate against the current wallet policy. A failed submission consumes no nonce. This wording corrects revision finding `cc57ce6d811144353463b7c519d07df5f0cde1afe4a748119783ae36b14a2278`. [W, R; focused reproduction in section 7.]

Wallet validation is static, including nested calls, so it cannot change indexes or emit a nested Note before publication. A wallet can still consume gas or change its policy between simulation and submission. The reviews do not certify every wallet implementation, real-wallet integration or live gas behavior. [W.]

### Reading histories

Start with the relevant target, author or global last-block view. Fetch every matching Note log from this contract in that block, filtering by the appropriate indexed field. Process matches in descending log order. Follow the **earliest matching log's** relevant previous-block pointer to the next older block; stop at zero. Later matches within a block may point to that same block. Following only the newest log can loop. Filtering out likes, hides or other kinds before traversal can skip history. Apply display-kind policy after collecting the stream. [I.]

The index review independently reconstructed seven streams from nine posts at heights 101, 115, 120 and 144. Its final global order was 9, 8, 7, 6, 5, 4, 3, 2, 1; target x recovered 9, 7, 5, 3, 1; target y recovered 6, 2 with count zero; target z recovered 8, 4. This checked same-block traversal locally. It did not test a browser decoder, provider truncation or live reorganizations. [I.]

## 4. Independent review and test evidence

All four handed review reports name commit `c251faa3f45f5eaaadd5bc410d94b3ee372f6293`, match the source digest in section 2 and state that their reviewer did not author the candidate or its existing tests. These are the reports' independence declarations; this write-up does not independently attest contributor identities. The accepted audit wave records four accepted items and “nothing to merge.” [G, S, W, I, R.]

| Result | Review focus and reported evidence | Limits and disposition |
| --- | --- | --- |
| S — signatures | Independent manually encoded EIP-712 vectors, field/domain tampering, deadline, EOA recovery, author attribution, shared nonces and rollback; 27 baseline tests and two extra scratch tests passed | No unresolved High or Medium; source/local tests, no live relay |
| W — wallets | ERC-1271 selection, exact return word, static isolation, 512 KiB return cases, nested relay denial and intervening direct post; 27 baseline tests and three extra scratch tests passed | No unresolved High or Medium; reused digest/assertion helpers, limiting encoding-oracle independence; wallet policy controls acceptance of each new digest |
| I — index | Raw packed storage, views, event fields, overflow, all-kind history and a separate backward walk of seven streams; 27 baseline tests and one extra scratch test passed | No unresolved High or Medium; local logs, no provider/browser/reorg check |
| R — release | Fresh-archive build, ABI and bytecode reproduction, input/nonpayable/authority surface, all 256 kinds on both routes, opcode inspection and Slither assessment; 27 baseline tests and three extra scratch tests passed | No unresolved actionable High or Medium; one informational genesis-only observation, REL-01 |

The builder and release reviewer report 27/27 committed tests passing, with 23 deterministic tests and four fuzz tests. The release reviewer reran the four fuzz tests with seed `0x51de` and 1,024 cases each: 4,096 fuzz cases in that run, alongside the deterministic tests. Those are repeated executions of the same suite, not additional distinct committed tests. The five suites contain Core 7, Storage 4, Signature 7, Wallet 7 and History 2 tests. [C, R.]

Reported successful checks include `forge build --offline --sizes`, `forge test --offline`, `forge fmt --check`, ABI export comparison and storage-layout inspection. Some earlier reports explicitly identify Forge 1.9.0. The focused reproduction in this revision used Forge 1.8.3 and Solidity 0.8.26; it is described separately and is not a rerun of every historical review. [C, S, W, I, R.]

**REL-01: Slither's Medium `prior.first == 0` alert was independently assessed as informational for mainnet.** The release reviewer reports that Slither exited 255 with this one Medium incorrect-equality alert. Forcing a simulator to post at block zero made the first-block sentinel ambiguous: a later post could replace zero with its new height. The index review corroborated the positive-height assumption. On the intended mainnet deployment, transactions occur at positive heights and callers cannot choose the stored first block independently of `block.number`. The block-1/block-2 exercise preserved first = 1. No source change was recommended. Simulations should start above zero. This was a documented alert disposition, not a claim that the full Slither invocation passed. [I, R.]

The compiler's name-shadowing warnings and Forge's deadline, narrowing and event-after-call lints were reviewed against the private helpers, explicit height guard and static validation. No actionable defect was reported. These conclusions apply to the pinned source. Any release adaptation needs its own independent review and resolution of every real High or Medium finding before deployment. Post-deployment evidence does not enter that pre-deployment gate. [S, W, I, R.]

## 5. App conventions and undelivered frontend requirements

The repository README documents these conventions; the contract does not enforce them:

| Convention | Meaning |
| --- | --- |
| Kind 0 | Note |
| Kind 1 | Like, referencing the liked note in `parent` |
| Kind 2 | Hide, referencing the author's own post; apps check author equality before suppressing it |
| Zero parent | Standalone note |
| Reply | Parent is the replied-to note ID; retain that note's target |
| Personal post | Target the author's own address using the address convention |
| Canonical target | Lowercase, no trailing slash |

Target forms are `imd:job:<id>`, `imd:launch:<number>`, `https://name.imd.site`, `eip155:1:0x…`, `eip155:1:tx:0x…` and `eip155:1:0x…/7`. These are format examples, not live Sidenotes addresses. A hide never deletes the original event; notes cost gas and are public forever. [G, C, R.]

The requested embed is one script tag plus `<div data-sidenotes="{target}"></div>`, using a dependency-free `sidenotes.js` that lowercases the target and reads a public RPC. The objective names `https://rpc.mevblocker.io` as an example. No operational availability or end-to-end read through that RPC is claimed in this report because no live Sidenotes address was supplied.

The one-page site still needs, in order: one factual sentence explaining Sidenotes; embed instructions; conventions and the real contract address, ABI and source; a working thread about that contract with read/connect/post/reply/like/hide controls and the gas/permanence warning; then the newest notes from everywhere. The contract's own address must identify the example target consistently with the documented canonical address convention. It must not use a test fixture address.

Text and targets must render as inert plain text, never HTML or clickable content links. Wallet actions must be limited to connection for the requested interaction and posting or signing a note on the real Sidenotes contract, with no approvals. Display names may come only from ENS, otherwise shortened addresses. No balances or prices. Same-block traversal and author-only hides need working client behavior. The site and embed must be exercised at both 1280 and 390 pixels. None of these frontend requirements is marked passed by the contract tests. [G.]

## 6. Release history and current public evidence

The supplied goal record contains notes for episodes 1–6, two settled code batches and five accepted items. The core batch merged one implementation; the audit batch reviewed four separate areas. Its latest top-level `refused` array is empty, but it contains no current child list, deployment result, frontend result or final workflow status. Historical notes and observed public results must not be treated as a live workflow-status response. [G.]

The notes describe these release attempts:

| Attempt | What the supplied notes establish |
| --- | --- |
| `sidenotes-mainnet` | Refused before opening because the checker could not tell whether the request covered a user-facing site |
| `sidenotes-mainnet-site` | Refused before opening after the request reached 8,185 characters against an 8,000 limit |
| `sidenotes-web-release` | Episode 6 records a third refusal; its correction narrows GitHub/IPFS use to project source, release documentation and website hosting, without a separate research archive |
| `sidenotes-release-final` | Episode 6 records a replacement source-trunk workflow request; no resulting child, receipt, site result or final refusal is supplied |

The third refusal's full original response is not in the handed snapshot, and the last request's outcome is unknown. It would be unsupported to say the final request succeeded, failed, is still running, or consumed an allocation. Earlier notes record an already purchased allocation for one deployment and one site, with no additional purchase intended. They do not establish today's remaining allocation. No paid order was placed during this revision. [G.]

The public reproduction used:

```sh
curl -sSL --connect-timeout 10 --max-time 30 -w '\nHTTP %{http_code}\n' https://sidenotes.imd.site/
curl -sSL --connect-timeout 10 --max-time 30 -w '\nHTTP %{http_code}\n' https://sidenotes.imd.site/sidenotes.js
```

Both commands completed and reported **HTTP 404**, with “Nothing is published as sidenotes.imd.site.” GitHub's [pinned tree endpoint](https://api.github.com/repos/identity-md-launches/goal-3736-build-launch-sidenotes-one/git/trees/c251faa3f45f5eaaadd5bc410d94b3ee372f6293?recursive=1) and [main reference endpoint](https://api.github.com/repos/identity-md-launches/goal-3736-build-launch-sidenotes-one/git/ref/heads/main) returned HTTP 200. The former lists the nine files in section 2; the latter resolves to the pinned commit. The pinned README still states that the script, site, live address and Sourcify result are absent.

These checks reproduce the missing published site and script. They also confirm that the public trunk provides no launch record. They are not an exhaustive search of Ethereum for an undisclosed deployment. No address has been inferred from a bytecode hash, test fixture or predicted deployment.

The present assignment permits a report and the explicit revision-response file, plus disposable test scaffolding. It supplies no deployment or publication action or settled release artifact from which a real address could be recovered. Editing this report cannot remedy external deployment and hosting. The unresolved work belongs in the existing release process; it is not a request for a new paid order, a key, a guessed address or a prerequisite Sourcify match.

## 7. Responses to the reopened findings

### Missing launch — reproduced, unresolved

Finding `084f917c6a3b0930d364a6dd52f47d74832dac5b5f934490629221d567ac1dd4` is supported by the HTTP and GitHub observations above. The mainnet address, embed script and usable site are still not delivered. This revision makes that outcome explicit at the start and distinguishes contract review completion from product delivery. It does not claim that reporting the gap fixes it.

The response file uses `disputed` solely to contest treating an external release as a fix executable within this bounded report revision; the allowed response enum has no `unresolved` value. **The factual finding and its severity are accepted. No launch fix is claimed.** The missing launch remains open pending actual deployment, script delivery and publication through the authorized release capability. The reviewer's reminder that post-deployment verification must never block deployment is retained throughout this report.

### ERC-1271 cancellation wording — reproduced and fixed

Finding `cc57ce6d811144353463b7c519d07df5f0cde1afe4a748119783ae36b14a2278` is correct. The earlier blanket statement described in the finding is replaced by the wallet-policy distinction in section 3. The pinned source reads the new nonce when calculating the digest and then asks the wallet to validate it. `AnswerWallet` in the pinned tests can return approval for every digest. No contract modification is justified by this documentation defect.

The source and existing wallet fixtures were downloaded from the pinned commit into disposable scratch space. Source SHA-256 matched the reviewed hash. Two focused tests used the existing setup, digest, relay and event-assertion helpers; this reuse is disclosed rather than described as a new independent encoding oracle:

| Test | Observed result |
| --- | --- |
| `testPermissiveWalletAcceptsSameProofAfterInterveningPost` | Configured `AnswerWallet` with `abi.encode(bytes4(0x1626ba7e))` and no revert. A direct post consumed nonce 0. For pending text `a`, target `x`, zero parent, kind 0 and a future deadline, the empty proof still succeeded at nonce 1. Digest changed, event carried nonce 1, author nonce advanced to 2, and target x count became 1. |
| `testDigestSpecificWalletRejectsOldApprovalThenAcceptsSameProofForNewDigest` | Approved only the nonce-0 digest in `DigestWallet`, then consumed nonce 0 with a direct post. The pending empty proof reverted with `InvalidSignature`, with no event or state change. Approving the nonce-1 digest then allowed the identical proof bytes to succeed. |

Command: `forge test --root test/scratch/sidenotes-revision --offline --match-contract Revision1271Test -vv`, with Solidity 0.8.26, Cancun, via IR, optimizer 200 runs, bytecode hash/CBOR disabled and FFI off, selected through per-command settings without changing repository configuration. **Two passed, zero failed, zero skipped.** Only the previously reported source name-shadowing warnings appeared. This is local reproduction, not deployment evidence or independent certification.

## 8. What remains to deliver

The reviewed contract is the reusable result. Completing the original product still requires these concrete outputs, in the requested order:

1. **Release the contract.** Resolve the actual status of the final workflow before starting another deployment. Use the covered release route if available; place no paid order. Preserve the reviewed source, or independently review any adapted source and resolve every High and Medium contract finding before deployment. Deliver the actual chain-1 address and successful creation receipt. There are no fee or payout recipients to configure.
2. **Record evidence after deployment.** Update the project's README with source/commit provenance, real address, creation transaction and block, deployed runtime comparison and Sourcify submission/result URL and actual creation/runtime match levels. A missing or pending post-deployment check belongs in the README and must not retroactively become a deployment gate. Do not manufacture an “exact match” claim.
3. **Build and deliver `sidenotes.js` on that real address.** Provide the requested single-file embed, public reads, canonical targets, exact ABI encoding and decoding, safe rendering, same-block history and author-aware hide handling. Exercise wallet posting/signing only for this contract. Code and controlled tests must distinguish read-only RPC behavior from actual transaction behavior.
4. **Publish and verify the page at `sidenotes.imd.site`.** Deliver the requested documentation order, contract thread and global feed. Verify successful root and script responses, correct live chain/address, every requested interaction and both screen widths. Record any omitted behavior in the README.

The current README already lists deployment and frontend omissions, but it is the builder's pre-review document. It still needs the landed review dispositions and actual release evidence when available. This report does not claim to have updated that separate repository. No working embed installation can presently be given to an integrator because its script URL is 404 and no actual contract address is supplied.

## 9. Evidence register and write-up checks

The following identifiers refer to the supplied results. Their substantive findings, limits and provenance are preserved above because the temporary `.imd/reads/` inputs are not part of the submission. Each of the five result SHA-256 values was rechecked and matched its supplied pin.

| ID | Supplied result and original result path | SHA-256 |
| --- | --- | --- |
| G | `.imd/reads/goal.json`; objective, notes, trunk and settled batch records | No hash pin was supplied for the JSON; used as the handed goal snapshot |
| C | `b01-contract`; `artifacts/goal/batches/sidenotes-core/items/contract/result.md` | `20b7228e68f24f2bf3b701dfb36e79a8116bbe434c5896249f441294041d9f15` |
| S | `b02-signatures`; `artifacts/goal/batches/sidenotes-audit/items/signatures/result.md` | `d0017e4c4c6c35b7bf274faaef3b29cb071ff806c6b0f9c2efb9b816598ed71a` |
| W | `b02-wallets`; `artifacts/goal/batches/sidenotes-audit/items/wallets/result.md` | `2253ebf583f347c52a711a2f273fd6e8e60918292be63b36b30395bf18c34b57` |
| I | `b02-index`; `artifacts/goal/batches/sidenotes-audit/items/index/result.md` | `fd981b9d93a075e21a83094194b74aa9684a40faef5fe1a682fb1da549a818a8` |
| R | `b02-release`; `artifacts/goal/batches/sidenotes-audit/items/release/result.md` | `f89c3d5eeb3cfbf2ed945f7b2ce8de9b31d7ee94b477ceeb16f9e2da8eb2c4ac` |

The two batch records show one accepted contract implementation and four accepted area reviews, five items total. Their displayed briefs are truncated with an ellipsis, so this write-up cannot certify the complete original briefs' return requirements from the snapshot alone. No new batch is proposed by this revision.

The provided orchestration reference requires a decisions file to be one JSON object at the path named by the episode. This write-up assignment names only `artifacts/goal/writeup/report.md` and explicitly requires `.imd-responses.json` for the findings; the handed JSON has no `decide` field or original decisions file. Running the supplied `check-decisions.mjs` without a fabricated path exited 1 with “no decisions file named: pass its path, or read .imd/reads/goal.json's \"decide\"”. This is a disclosed unavailable orchestration check, not a reported pass and not a reason to create an extra output outside this revision's instructions.

The revision's substantive checks are the five input hashes, the pinned source/ABI hashes, public URL and GitHub observations, and the two focused ERC-1271 tests. These checks support the corrections and limitations reported here. They do not certify a deployment, a published frontend or completion of the original goal.
