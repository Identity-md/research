# Non-KYC AI model hub on Ethereum Sepolia

## 1. Deployment and release decision

**All three contracts are deployed on Ethereum Sepolia, chain ID 11155111. Keep staking closed.** [imd.fun Contracts Launcher 3792][live] deployed them in [one transaction][tx] on 18 December 2026 at 19:39:12 UTC. IMD reports all three sources verified. I reproduced all three deployed runtimes from the published source and ran the initial-state checks successfully.

| Contract and source | Sepolia address and explorer source | ABI JSON | IMD verification time (UTC) |
|---|---|---|---|
| [ModelRegistry][msreg] | [`0x733e096be00cd6c20ef0ee06258f4bf48ff3324b`][regpage] | [Download][mrabi] | 19:40:18 |
| [SecurityStaking][msstaking] | [`0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5`][stakepage] | [Download][msabi] | 19:40:30 |
| [AgentReputationAdapter][msagent] | [`0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026`][adapterpage] | [Download][maabi] | 19:40:36 |

**SecurityStaking is deployed but cannot accept stakes.** There is no configured token or resolver. The order includes no production implementation of the dispute directory. No compatible IMD deployment was confirmed (§3). Even if configured, the treasury can keep a position locked by recycling challenge bonds. Another auditor on the same commit can vote on a slash and profit from it. Quorum and bounty eligibility also remain unresolved (§6).

| Release evidence | Result |
|---|---|
| [Goal repository][root] | [Trunk][tree] at `8009d55ec1e6adabc7a97d844adb32211113db09`. |
| [Launcher repository][launchrepo] | [Deployed commit][mscommit] `26d45bc689fe20edbc608eb0ce85fbf14816e75d`. Use its staking ABI. The revision added a method and two errors (§7). |
| Build and tests | Built with solc **0.8.30**. **493/493** optimized tests passed across 30 suites. Production coverage reached **100%** (686/686 lines and 147/147 branches), with one size check failing under unoptimized instrumentation (§5). Trunk passed 431/431 in 23 suites. |
| Gas | **65,885,447 gas** in the [actual launcher receipt][tx2]. [Published launcher report][msgas] and [trunk report][gas] use 0.8.38. See §8 for the 0.8.30 rerun. |

## 2. Contracts Launcher and verification

The [child order][children] `modelhub-sepolia` opened on 18 December at 17:10:27 UTC. The [job][job] `9a4d1c3c-bd04-4354-a160-32a49807e212` completed and its [result][childresult] reports launch `f38defb0-34b1-4a3d-b8ce-79b76f3aa56d` **live**. The [launch API][live] lists seven passing admission checks and three artifacts sharing the same receipt. Its Git tree hash `73b0bad3e803bd31419a424ce3d97efda794526a` matches the published commit. The [original][manifestbundle] and [revised][r2man] manifests agree on all constructor arguments.

| Order | Contract | Constructor arguments recorded in [launch.json][msman] |
|---:|---|---|
| 1 | ModelRegistry | None |
| 2 | SecurityStaking | `$owner`, `$owner`, `$contract:ModelRegistry` |
| 3 | AgentReputationAdapter | `$contract:ModelRegistry` |

### Transaction and state checks

- **Transaction for all three** [`0x473672516380b8604433312a77e1cdf95fefef8fab65e6ee9e7f0ec69335bf5d`][tx] succeeded with receipt status `0x1`. The launcher contract at `0x84cf2bc1dc2af577dba5d62e26f90d041ca38f7a` emitted launch number 3792 and the three addresses in the order above. The receipt includes the source commit, `OwnershipTransferred` and `TreasurySet`.
- **Block** [12,364,805][deplblock] has hash `0xed1baa692af2c421bf7fc1e227ff263eb7fefb7e2237be29519b01c2975a4b78`. I checked chain ID `0xaa36a7`, the receipt, transaction input, logs, code and getters on [Ethereum Sepolia](https://sepolia.drpc.org). The deployment is 291 blocks after the earlier review's cutoff at 12,364,514. I rechecked the receipt and all three runtimes at block 12,364,834, with 30 confirmations.
- **Source verification.** The [IMD job page][jobui] labels each address “source verified”. Its [artifact records][live] have populated `verifiedAt` fields and no verification failures. Times in §1 are from those records. The explorer links point to the Sepolia code tabs. Direct Etherscan reads returned HTTP 403 and its API required a key, so I could not independently inspect the explorer badges. My independent verification matched creation code including the encoded arguments in the transaction and every runtime byte at all three addresses (§7).
- **Wiring.** I ran the following [read-only check][mscheck] in the published checkout at the deployment block. It exited **0** with `Script ran successfully.` The function has no return values. Set `SEPOLIA_RPC_URL` to a Sepolia endpoint with historical state to repeat it.

```sh
forge script script/deploy/Deploy.s.sol --offline --use 0.8.30 \
  --rpc-url "$SEPOLIA_RPC_URL" --fork-block-number 12364805 --no-storage-caching \
  --sig "check(address,address,address,address,address)" \
  0x733e096be00cd6c20ef0ee06258f4bf48ff3324b \
  0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5 \
  0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026 \
  0xf8ad3f88b0e0d177aa8c5e6be1e13410fd41cdc7 \
  0xf8ad3f88b0e0d177aa8c5e6be1e13410fd41cdc7
```

This checks Sepolia, three distinct contracts with code, both registry bindings, both EIP-712 domains, the ownerless contracts' ownership selectors, staking owner and treasury, empty pending owner, economics, unset resolver, zero threshold, empty token list and zero positions. Reproduce at the specified block because configuration changes can invalidate these initial-state assertions.

### Source history

The [launcher audit judge][childsubs] returned two blocking Medium findings at 18:58:50 UTC. IMD accepted revised source, manifest and tests. The judge cleared its seven findings at 19:37:14 UTC and the [job result][childresult] records repository delivery at 19:37:48 UTC.

| Evidence | Revision | Material change |
|---|---|---|
| [Trunk][tree] | `8009d55ec1e6adabc7a97d844adb32211113db09` | Solidity sources, six internal reports, deployment script, tests, ABI and gas evidence. |
| [Adaptation bundle][adapt] | `0330cc4ff4a6c035d54783f3cad3ccc7e05b9784` | Removed staking and adapter constructor checks for registry code to permit launcher rehearsal on an empty chain. Reformatted files, updated documentation, adapted tests and regenerated evidence with 0.8.28. |
| [Manifest bundle][manifestbundle] | `f1dd86f5d5eccc765f9b123c2de95bf0c6a21a38` | Adds `launch.json` only. |
| [Test bundle][testbundle] | `3c56cdbb3932c643aafca64f28d85cf7b9bced27` | Additional test suites. Same production sources as the adaptation. |
| [Revised adaptation][revised] | `e41172bfd9b43268509933199fb2e36f4e961e00` | Changes challenge handling, funding, payees and benchmark authorization. Adds tests, updates ABI and regenerates evidence with 0.8.38. |
| [Revised manifest][r2man] | `8678e0460a0eb498d2b3e8c40ebb4f33c0354e1e` | Only `launch.json` differs from `e41172b`. Constructor arguments are unchanged. |
| [Revised test bundle][r2test] | `3122da77377cbd96a7fea615da6f26a8bd6b07c0` | Six additional suites relative to `e41172b`. Only test files differ. |
| [Published source][mscommit] | `26d45bc689fe20edbc608eb0ce85fbf14816e75d` | The revised test tree plus the exact [launch.json][msman] from `8678e04`. |

I checked the bundle SHA-256 values against the [launcher submissions][childsubs] and compared their Git trees. The first manifest, first test and revised adaptation commits each descend directly from `0330cc4`. Trunk constructors 2 and 3 require code at the registry. The adapted constructors accept the supplied address without that check. The first call relying on `commitExists` fails if the registry has no code. Wiring is immutable, so the exact registry address matters. The trunk fails `forge fmt --check` on 17 files. The first adapted test tree and published checkout both pass.

The [job brief][job] allowed formatting and removal of the constructor checks while asking for other behavior to stay unchanged. `e41172b` goes further in response to the audit judge. The one-day floor, funding restriction, payee checks, new method and shared-owner exclusion change behavior (§§4 and 6). These changes are included in the published source. `ModelRegistry.sol` is unchanged from the trunk.

## 3. Live ownership and the missing resolver

**Confirmed staking owner and treasury** are both `0xf8ad3f88b0e0d177aa8c5e6be1e13410fd41cdc7`. The [goal job][parent] and [child job][job] list this same `paidBy` wallet. [IMD's ownership rules][imd] assign goal purchases to the paying wallet, and the [revised launch manifest][r2man] uses `$owner` twice. The [launch record][live] names this requester. The constructor events and live `owner()` and `treasury()` calls confirm it.

At [block 12,364,815](https://sepolia.etherscan.io/block/12364815), the pending owner and resolver were unset, threshold, supported-token count and position count were zero, and `minStake`, `challengePeriod` and `bountyFeeBps` returned 100,000,000, 604,800 and 500 respectively. The same values held at 12,364,834. The initial treasury receives 20% of slashes, the bounty fee, expired bonds and the treasury share of rejected bonds. The owner alone can choose the resolver, list tokens or change future economics and treasury.

**SecurityStaking cannot open using only the three contracts.** The constructor leaves the resolver and stablecoin list unset. The only implementation of [IDisputeResolver][directory] in the repository is [MockDisputeResolver][mock] under `test/`. No production resolver, operator commitment to sign verdicts, threshold or selected stablecoin came with the launch. A matching external service is required. If there is no compatible deployment, a separate resolver must be built, reviewed and deployed outside this three-contract order.

I checked the [IMD oracle specification][imdapi] and the [published attester][attester]. IMD documents an `OracleAttestation` under `IdentityMD Oracle` v2 with a signer and agreement counts. SecurityStaking expects individually verifiable seat signatures under a different domain and typed data (§4.2). The returned attester `0x5598aa9146215bc13eb26f2c692ad1461fd32982` had **zero code bytes** on Sepolia at block [12,364,523][forkblock]. It cannot provide this directory. The goal and launcher results identify no other compatible IMD resolver. I could not verify one on Sepolia. This check does not rule out an unpublished service.

### External dependencies checked on Ethereum Sepolia

These are third-party addresses. **None is a model hub deployment or an owner selection.** At [block 12,364,523][forkblock] (18 December 2026, 18:39:00 UTC), I read their code and public getters.

| External dependency | Address | Check |
|---|---|---|
| [Circle test USDC][circle] | [`0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238`](https://sepolia.etherscan.io/address/0x1c7D4B196Cb0C7B01d743Fbc6116a902379C7238) | `symbol() = USDC`, `decimals() = 6`. Candidate for testing only. |
| [ERC-8004 identity][ercdeploy] | [`0x8004A818BFB912233c491871b3d84c89A494BD9e`](https://sepolia.etherscan.io/address/0x8004A818BFB912233c491871b3d84c89A494BD9e) | `name() = AgentIdentity`. |
| [ERC-8004 reputation][ercdeploy] | [`0x8004B663056A597Dffe9eCcC1965A193B7388713`](https://sepolia.etherscan.io/address/0x8004B663056A597Dffe9eCcC1965A193B7388713) | `getIdentityRegistry()` returned the preceding address. |

**Local Sepolia fork tests.** At block 12,364,523 I exercised local instances of the trunk and both launcher adaptations against these dependencies. Attestation and benchmarking worked, `Deploy.check` passed and listing the token locally made `minStakeFor` return 100,000,000.

I repeated integration checks on a fork of **12,364,815 using the actual addresses in §1**. I created a base and a fine-tune, checked the parent link, pushed a commit and registered two agents. The adapter recorded the attestation and benchmark, and the reputation index advanced by one. A 100-token stake on that commit with the Circle test token above reverted `UnsupportedToken` as expected. None of these simulated changes was broadcast. The tests do not establish resolver liveness or token transfer behavior.

### Activation sequence if the issues in §6 are resolved

1. Recheck the current roles against §2. Review the treasury choice before any position opens. Rotation cannot change old snapshots.
2. **Validate the resolver before listing tokens.** `_readResolver` calls `identityRegistry()`, `feeRecipient()` and `getPanel()`. Both resolver and identity registry must have code. The recipient must be nonzero, separate from staking and able to receive funds. Check equal-length signer and agent arrays, uniqueness, live `ownerOf` and `getAgentWallet` values, independent controllers, conflicts, availability and strict-majority threshold. The interface also defines `panelSize` and `isPanelMember`. Preserve the exact arrays for later verdicts. Verify actual signatures for both verdict types before trusting a panel. Only then can the owner use `setDisputeResolver(resolver, threshold)`.
3. Review exact transfers in both directions, token controls, decimals and rebase risk before permanent `addSupportedStablecoin(token)`. The contract checks decimals at listing and exact received amounts on deposits. It cannot remove a token that later changes behavior. On the trunk and first adaptation, listing alone allows funding before a resolver is set. The revised adaptation checks the resolver before funding an empty pool (§6).
4. Read back `disputeResolver`, `disputeThreshold`, `isSupportedStablecoin`, `minStakeFor` and `currentTermsHash` and rehearse a complete dispute and withdrawal. Avoid renunciation before configuration. Renouncing with no resolver or no supported token can permanently disable new stakes. Even afterward it removes the ability to replace a failing resolver.

I replicated the closed state on a valid commit with a six-decimal test token. With only the token listed, a 100-token stake reverted `ResolverNotSet()` (`0xd0911750`). Setting a code-free address at threshold 3 reverted `ResolverInvalid()` (`0xfd73349d`). A wallet without the directory methods cannot fill this role.


## 4. Contract behavior and limits

The linked sources describe the goal trunk. Changes in the [deployed revision][mscommit] are identified below.

### 4.1 ModelRegistry

[ModelRegistry.sol][registry] has no global owner, proxy, upgrade, pause, deletion, blacklist, fee or privileged recovery path. No KYC check gates repository creation. Authority is local to each repository.

- **Lineage.** `createRepo(slug, baseRepoId, relation)` derives `repoId = keccak256(bytes(slug))`. The first valid registration wins. Slugs contain 3–96 bytes of lowercase ASCII letters, digits or `- _ . /`, with alphanumeric ends. `BASE` takes no parent. `FINETUNE`, `QUANTIZED`, `ADAPTER` and `MERGE` require one previously registered base. Edges are immutable, so the tree cannot cycle. A merge's additional parents belong in `mergeParents` off chain. The base owner does not endorse a derivative by default. Names can be claimed or front-run.
- **History.** Each push must extend the current head. The contract computes the commit hash from chain ID, registry, repository, parent, index and both content references. Each record stores `commitHash`, `parentHash`, `manifestCID`, timestamp, `changelogURI`, repo ID, index and author. There is no overwrite. Repository, derivative and history pages are capped at 100 entries.
- **Content.** [SPEC §3.7][spec] describes `modelhub.manifest/1` JSON on IPFS or Arweave. It requires a name, README reference and at least one build with format, ID, size, SHA-256 and indexed shards carrying URI, size and SHA-256. Links, hardware requirements, license, additional merge parents and BitTorrent v1/v2 hashes are supported optional fields. Only the length bounds of the manifest reference (1–128 bytes) and changelog URI (0–256 bytes) are enforced. Clients must retrieve the JSON, check the hashes and arrange persistence.
- **Cold and hot roles.** The cold `REPO_OWNER` can push, name a `REPO_MAINTAINER` and initiate two-step handover. The hot role can push but cannot administer the repository. Accepting ownership clears the hot role. Acceptance and setting the maintainer both advance the role epoch.
- **Relaying.** `pushCommitBySig` uses OpenZeppelin `SignatureChecker` for ECDSA or ERC-1271. The EIP-712 domain is `ModelRegistry` version `1`, bound to chain and contract. The signer, repository, parent, content, signer-specific repo nonce, deadline and epoch are signed. Authority is checked at execution, and a signer can use `invalidateNonce` to revoke a pending push. An ERC-1271 wallet may implement a future signature scheme. The registry itself implements no post-quantum algorithm. A copied relay can land the same signed commit ahead of the original.

### 4.2 SecurityStaking

[SecurityStaking.sol][staking] uses OpenZeppelin `Ownable2Step` with renunciation, `ReentrancyGuard`, `SafeERC20`, `SignatureChecker` and EIP-712. **Staking starts closed.** The project implements the verification side of an N-of-M oracle. It needs an external panel directory, independent signers, an ERC-8004 identity registry and a supported token. See §3 for the missing resolver and §6 for the voting and exit limits.

| Owner operation beyond ownership transfer and renunciation | Rule |
|---|---|
| `setTreasury` | Nonzero payee for future stakes. Existing positions retain the old treasury. The revision rejects staking itself as payee. |
| `addSupportedStablecoin` | Append-only, unique, up to 32 tokens, each with 6–18 decimals. |
| `setDisputeResolver(resolver, threshold)` | Reads the directory and validates a nonempty panel of at most 16 seats with `N ≤ M` and `2N > M`. |
| `tuneEconomicParams` | Minimum stake from `10e6` through `1_000_000e6` in six-decimal units, challenge period 1–14 days, bounty fee 0–1,500 bps. |

There is no administrative freeze, pause, delist, ban, sweep or rescue function. That restriction on the ABI does **not** guarantee timely exits. The treasury can obstruct release through the challenge mechanism (REL-01). A bad resolver or prohibitive minimum can also stop new staking.

**Stake and bounty.** An auditor stakes one supported token against an existing registry commit, in token base units. The initial minimum is `100e6` scaled by `10^(decimals − 6)`. Inbound transfers must increase the actual balance by the exact amount. Each position snapshots its amount, bond, deadline, treasury, resolver, identity registry, fee recipient, threshold, bounty fee and panel hash. For SS-01, `stakeWithTerms` compares a reviewed `currentTermsHash()` with the terms at inclusion. This pins the payees, resolver, identity registry, panel, threshold, fee and period. The minimum is checked independently. Plain `stake` accepts the terms in force at execution.

Anyone can call `fundBounty`. The revision requires a configured and readable resolver if the pool has no stake. [BountyPool.sol][pool] allocates per `(commitHash, token)` in proportion to live stake. This includes positions under challenge **and positions whose challenge period has already ended**. Only the auditor can release an active position at or after its deadline. Release credits principal plus accrued bounty less the snapshotted fee, initially 5% of the bounty. The fee goes to the treasury. A slash or timeout removes the position and redistributes its gross bounty to remaining stakes, parking it if the pool becomes empty. The first subsequent stake takes parked rewards. See SS-06 for the timing consequences.

**Challenge and settlement.** One challenge can occupy a position at a time. Before the deadline, someone other than that auditor commits a hash bound to the chain, staking address, position, next round, challenger, evidence hash and salt, posting 10% of the stake. In the revision, use `commitChallengeInRound(positionId, commitment, round)` to reject a stale round before paying the bond. Read `getPosition(positionId).challengeRound + 1` alongside `computeCommitment` at the same block. The original `commitChallenge` still accepts a stale hash. Reveal requires a later timestamp and is allowed through one day after commitment. A reveal opens a 14-day verdict window. A rejected or expired challenge restores the remaining challenge time by adding the time occupied to the prior deadline. The revision guarantees at least one full day on reopening, with no limit on repeated extensions.

| Outcome | Credits and effect |
|---|---|
| Upheld | `SLASHED`. From principal, 70% to whistleblower, 20% to treasury and the remainder (10% plus integer rounding) to the dispute fee recipient. The challenger also recovers the bond. |
| Rejected | 10% of the bond to the fee recipient, remainder to treasury. Position reopens. |
| No reveal | After the reveal deadline anyone can expire it. The entire bond goes to the treasury. Position reopens. |
| No timely verdict | After the oracle deadline anyone can call `exitOracleTimeout`. `TIMED_OUT` returns principal and bond to their respective payers. The auditor loses the bounty. |

Payouts accrue in `claimable`. A withdrawal via `withdraw` or `withdrawFor` pays only the credited account. Example with 1,000 tokens staked and a 100-token bond, an ordinary upheld verdict credits the challenger 800 including its bond, treasury 200 and fee recipient 100. Accrued bounties are accounted separately.

**Verdicts and conflicts.** The supplied signer and agent-ID arrays must reproduce the panel hash. EIP-712 `SecurityStaking` version `1` binds chain and contract. `DisputeVerdict` also binds position, commit, auditor, challenger, evidence hash, round, outcome and panel hash. `DisputeAward` names a beneficiary for an upheld dispute. Each submission needs at least N valid signatures. Duplicate signer addresses or agent IDs invalidate the panel. Submitted seat indices must strictly increase. Each signer must be its agent's current owner or wallet. Repeated visible owner or wallet control across counted seats invalidates the verdict.

The conflict test is **per position**. It excludes that position's auditor and challenger as signers or live agent owners/wallets. A different auditor staked on the same commit can vote. Admission subtracts only seats *signed* by the parties. It can admit a position or challenge for which too few eligible controllers remain at verdict time. These two limits leave the requested commit-wide exclusion and reliable quorum only partially met.

### 4.3 AgentReputationAdapter

[AgentReputationAdapter.sol][adapter] is ownerless, has an immutable registry binding and exposes two non-reentrant record functions. Neither permits editing or deleting a record.

- `attest` checks the commit exists and the caller is the ERC-8004 agent's owner, approved address, operator or agent wallet. It records provenance, schema, claim hash, URI and timestamp.
- `submitBenchmark` checks that the reputation registry points to the supplied identity registry, checks the evaluator's authority, and rejects equal agent IDs or a caller authorized over the subject. The revision also rejects a shared ERC-721 owner of the two agents, even if a delegate submits. It accepts a 1–64 byte tag, up to 18 value decimals and a URI up to 256 bytes. It calls `giveFeedback` with the commit endpoint and requires the adapter's feedback index for that subject to advance by exactly one. The local record preserves the attester, both IDs, namespace, score, precision, timestamp and evidence.

Filter by trusted registry addresses as well as by agent and commit. Callers choose the namespace, and the adapter is the client seen by the reputation registry. Authorship within a namespace does not establish benchmark accuracy, evaluator independence or completeness. The interfaces follow the [ERC-8004 draft revision cited by the spec][ercdraft].

### 4.4 Policy choices

The goal set the slash split, lower stake bound, period range and fee cap. The implementation chose the initial 100-token minimum, seven-day period, 5% bounty fee, 10% bond, one-day reveal, 14-day timeout, majority rule, 16-seat cap, single active challenge and time of bounty allocation. The tunable fee applies to bounties only. The launch uses the owner as initial treasury. The most consequential choices to revisit before activation are the unbounded deadline extensions, auditor-only release with continued accrual, and position-level voting conflicts.


## 5. Tests and coverage

### Trunk at `8009d55`

A clean checkout with Forge 1.9.0 and solc 0.8.38 passed **431 tests in 23 suites, zero failed and zero skipped**. I reran the normal suite, gas report and coverage. This [suite ledger][suites] counts each Forge result once.

| Area | Suites and passing tests | Suites | Passed |
|---|---|---:|---:|
| Foundation | LayoutTest 5, SpecTest 38 | 2 | 43 |
| Registry | ModelRegistryRepoTest 20, ModelRegistryRoleTest 13, ModelRegistryCommitTest 14, ModelRegistrySigTest 24, ModelRegistryERC1271Test 11 | 5 | 82 |
| Registry review | ModelRegistryAuditTest 19, ModelRegistryRemediationTest 4 | 2 | 23 |
| Staking and pool | SecurityStakingTest 71, SecurityStakingFuzzTest 7, BountyPoolTest 4 | 3 | 82 |
| Staking review | SecurityStakingAuditTest 24, SecurityStakingRemediationTest 17 | 2 | 41 |
| Adapter | AgentReputationAdapterTest 45, AgentReputationAdapterSecurityTest 7 | 2 | 52 |
| Integration | ModelHubEconomicsTest 18, ModelHubIntegrationTest 11, ModelHubAntiCollusionTest 28 | 3 | 57 |
| Invariant suites | ModelHubInvariantTest 3, SecurityStakingInvariantTest 2, ModelRegistryInvariantTest 1 | 3 | 6 |
| Deployment | DeployTest 45 | 1 | 45 |
| **Total** | | **23** | **431** |

The 52 fuzz tests are included, with 256 runs each and seed `0x4d6f64656c487562`. The 13 invariant functions group into three campaigns (7 hub, 3 staking, 3 registry). Each campaign counts once, with 32 runs at depth 64, or 2,048 calls. Two scripted hub tests and one scripted staking test bring those suites to six results. With `fail_on_revert=false`, the hub harness also checks expected outcomes against independent bookkeeping and counts successful transitions.

[Integration tests][integration] cover all five relations, the cold and hot ERC-1271 roles, replay boundaries, ERC-1271 dispute seats, duplicate and conflicted votes, threshold and parameter edges, administrative changes and exits. [Invariant tests][invariants] cover append-only history, acyclic lineage, roles, solvency, one-time settlement, conservation, fixed wiring and authenticated records. The items reported catching 9/9 seeded invariant defects and 19/20 integration mutations, with the remaining mutation deemed equivalent. Remediation reported a wider 96 × 128 campaign. These are additional checks, outside the suite totals.

| Executable production file | Lines hit | Branches hit | Functions hit |
|---|---:|---:|---:|
| `src/ModelRegistry.sol` | 168/168 | 21/21 | 43/43 |
| `src/SecurityStaking.sol` | 343/343 | 81/81 | 48/48 |
| `src/AgentReputationAdapter.sol` | 73/73 | 24/24 | 14/14 |
| `src/interfaces/ModelHubSpec.sol` | 66/66 | 10/10 | 24/24 |
| `src/staking/BountyPool.sol` | 18/18 | 6/6 | 4/4 |
| **Combined** | **668/668** | **142/142** | **133/133** |

[Coverage report][coverage] · [Raw production LCOV][lcov]. All five files and the combined scope clear **strictly greater than 95%** for both lines and branches. The unfiltered run passed all 431 tests with no `--ir-minimum` or exclusions. Including scripts and test support, Forge reports 91.66% lines and 71.93% branches. Remediation fixed the earlier coverage compilation failure by changing string data locations in two test doubles. Coverage measures executed paths, so the passing tests below can demonstrate an unwanted outcome.

### Launcher builds and additional checks

The two adaptations are separate test trees. Counts below are per revision, not cumulative.

| Source and compiler | Reproduction |
|---|---|
| Adaptation `0330cc4`, 0.8.28 | Full instrumented suite passed 435/435 across 23 suites. The two removed checks change combined production coverage to 667/667 lines and 140/140 branches. |
| Added launch tests `3c56cdb`, 0.8.28 and 0.8.38 | Optimized suites passed 471/471 across 28 suites on both. The five added suites cover wallet gas, feedback indexing, panel edge cases, launch rehearsal and award invariants. They add 36 tests to 435. The expanded run includes 56 fuzz tests and 16 invariant functions. |
| First expanded suite under plain `forge coverage` | **470 passed, 1 failed** on each compiler. `test_Launch_runtimeIsBoundedAndHasNoForbiddenOpcode` measured 35,620 bytes against the 24,576-byte limit with optimization disabled. It passed in the optimized suite, where staking runtime is 20,491 bytes. A diagnostic 0.8.28 coverage run excluding just that size test passed the other 470 and retained 667/667 lines and 140/140 branches. |
| Revised adaptation `e41172b`, 0.8.38 | The gas and plain coverage runs each passed **450/450 in 24 suites**, including 53 fuzz tests and three invariant campaigns. Coverage was 686/686 lines, 147/147 branches and 136/136 functions across the same five production files. This is the revised source before adding second-round launcher tests. |
| [Revised launch tests][r2test] `3122da7` and [published tree][mscommit] `26d45bc`, 0.8.38. Published tree also tested with **0.8.30** | **493/493 in 30 suites** with optimization. The six additional suites contribute 43 results. The complete run includes 58 fuzz tests and 16 invariant functions in four campaigns. |
| Revised expanded suite under plain `forge coverage` | **492 passed, 1 failed.** The same runtime test measured 36,460 bytes without optimization on both 0.8.30 and 0.8.38. Optimized staking runtime is 20,933 bytes. With `--no-match-test test_Launch_runtimeIsBoundedAndHasNoForbiddenOpcode`, all 492 remaining tests passed and the five files retained 686/686 lines and 147/147 branches. |

The 493 results reconcile to the trunk ledger as follows.

| Change from trunk to deployed tree | Added suites | Change in test count |
|---|---:|---:|
| `AgentReputationAdapterSecurityTest` 7 → 10, `SecurityStakingAuditTest` 24 → 25, `DeployTest` 45 → 46 | 0 | +5 |
| `SecurityStakingReviewTest` 14 | 1 | +14 |
| `AgentReputationAdapterFeedbackIndexTest` 3, `HubWalletGasTest` 10, `SecurityStakingPanelEdgesTest` 10 | 3 | +23 |
| `LaunchRehearsalTest` 11, `LaunchAdaptationEdgesTest` 7, `LaunchAwardInvariantTest` 2 | 3 | +20 |
| **Total** | **23 + 7 = 30** | **431 + 62 = 493** |

The launcher added stateful coverage of `resolveDisputeWithAward`, `claimPriority` and `withdrawFor` absent from the trunk handlers. On the trunk those paths have unit and fuzz coverage. Each adaptation's manifest predates the corresponding extra tests. The [revised test submission][childsubs] reports 505 passes on Forge 1.5.1. Counting 16 invariant functions separately in place of four campaigns accounts for the 12-result difference with my Forge 1.9.0 run. The added award campaign ran 48 × 80 calls with no reverts.

For this revision I also ran six focused local checks on the trunk and both adaptations, plus two Sepolia fork checks on each and two on the deployed contracts (§3). I reran all six focused checks and the treasury-lock regression against the published checkout with 0.8.30. All reproduced the behaviors described. These checks are outside the repository totals. No test used a live IMD dispute panel.


## 6. Audit and release decision

**Hold staking activation.** The [component audits][audits] and [remediation record][remediation] document the team's earlier conclusions. Later results change the release decision. A passing build or accepted review artifact does not clear a finding.

- [implement-v2/release-review][rr] returned `status: stuck`, check exit 1 and `ready: false` for REL-01. The evidence script still printed PASS. The review files were not merged at `8009d55`.
- [release-check/review-staking][rs] independently returned **NOT READY** for the same issue. [reproduce][rp] reproduced the build, [review-registry-adapter][ra] cleared those two components within its scope, and [objective-map][om] judged the code and tests ready for testnet while noting deployment was outstanding. Those narrower positive assessments do not resolve the staking issue.
- The [launcher reviews][childsubs] also reported the treasury issue and benchmark suppression. The [first adaptation][adapt] added tests that demonstrate them. The [revision][revised] retains both behaviors. The work includes separate contributor reviews. It carries no external audit certification or formal proof.

### Open risks demonstrated in the reviewed code

**REL-01 / staking review F-1 · Medium, release blocker.** The treasury fixed at stake entry receives the full bond on expiry of an unrevealed challenge. Expiry extends the challenge deadline by at least the occupied interval. Repetition can keep the position locked for gas cost while excluding other challengers. The staking reviewer reported 40 rounds with the treasury's token balance unchanged and the initial seven days still remaining. The release reviewer reported more than 400 days of delay. I reran the launcher's regression `test_Residual_SnapshottedTreasuryCanHoldAPositionOpenForGasOnly`. Principal remains accounted for, but timely withdrawal cannot be guaranteed. Changing treasury or renouncing ownership leaves the earlier snapshot intact. A limit on cumulative extensions and a meaningful opportunity for independent challenges need design and regression testing. Merely excluding the treasury address leaves its funded affiliates.

**Same-commit voting · Medium in the revision review, open.** [The integration test][seatcase] explicitly allows one auditor to vote on another position on the same commit. In my six-decimal test, seat 0 and another auditor each staked 1,000 tokens on one commit. A sponsor funded 1,000. Seats 0, 1 and 2 successfully upheld the dispute on the other position, which became `SLASHED`. Seat 0's pending bounty rose from **500 to 1,000**. This came from redistribution of the forfeited bounty, separate from the 70/20/10 division of principal. A surviving stake can also collect later funding. Blocking the disputed position's own auditor leaves this financial conflict. A commit-wide policy needs to track affected auditors and controllers across positions, including what happens when exclusions leave too few judges.

**SS-02 · Partially fixed, residual risk open.** The [original staking audit][ss] describes a Medium defect and explicitly narrows its fix to signer addresses. Both independent checks [F-01][rp] and [F-2][rs] rate the remaining issue Low. The revision review rates it Medium. At entry, `_requireQuorumReachable` only subtracts matches in `record.isSigner`. At resolution, `_checkSeat` also tests live agent ownership, wallets and shared controllers. For a 3-of-5 panel I assigned one operator the agents behind seats 2, 3 and 4, with distinct authorized signer wallets. Both cases reproduced on the trunk and both launcher adaptations.

| Operator's role | What passed | What happened at resolution and timeout |
|---|---|---|
| Auditor | Stake of 1,000 | Seats 0 and 1 plus any of 2–4 reverted `ConflictedSigner`. Only two eligible seats remained. After 14 days plus one second, principal of 1,000 and bond of 100 were credited back. |
| Challenger | Challenge and reveal on another auditor's 1,000 stake with a 400 bounty | The same three combinations failed to reject. Timeout returned the 100 bond and 1,000 principal, put the position in `TIMED_OUT` and left the 400 unallocated in the empty pool. |

The position cannot be slashed while this control pattern persists. Check that the controllers are independent of each other and both parties at admission and verdict time, and specify how authority changes are handled during a dispute. A panel hash fixes addresses and IDs, while identity ownership remains live.

**SS-06 · Open economic behavior.** [Staking audit §SS-06][ss6] rates it Low and open by specification. Remediation accepted the risk without changing the code. The revision review rates sponsor dilution Medium. Once the deadline passes, a new challenge reverts `ChallengeWindowClosed`, yet `pendingBounty` continues to grow until the auditor releases. With the default seven days, I left A's 1,000 tokens in place until day 37. A 500 bounty then accrued entirely to A when alone. In a separate run, B added 1,000 just before funding. A and B accrued 250 each. A released for **1,237.5** including principal, after 12.5 in fees. Sponsors can therefore pay auditors who no longer face slashing and dilute new audits. A just-in-time stake also shares a funding transaction, and the first stake in an empty pool receives earlier parked funding. To align new rewards with slashable stake, change accrual eligibility at expiry or keep earning positions challengeable. Simply permitting third-party release would still depend on someone calling it.

### Other findings and mitigations

| Finding | Disposition and remaining exposure |
|---|---|
| SS-01 · Medium | Mitigated for callers using pinned terms. Ordinary `stake` leaves the choice of live terms open until inclusion. |
| SS-03 · Medium | Duplicate visible agent controllers are rejected within a verdict. Different wallets can share an undisclosed controller or signing key. An ERC-1271 wallet's internal authorization is opaque. |
| SS-04 · Medium | Mitigated. `claimPriority` emits evidence of priority without opening a second slot. With `resolveDisputeWithAward`, the panel can assign 70% to another whistleblower while returning only the bond to the challenger. Plain resolution can still pay an auditor's alternate account 70%. The award check excludes the auditor and listed signers but can admit a signer’s distinct agent owner. Attribution depends on the panel. |
| SS-05 · Low, open | Silence or unusable signatures allow a refunded challenge to remove an auditor without its accrued bounty. A majority can also direct slashes, and the dispute fee is larger on an upheld challenge. |
| SS-07 / SS-08 | `withdrawFor` lets any caller pay the credited account. A ceiling on entry reward debt, floor on accrual and zero lower bound on pending fix the earlier checkpoint example of 8 paid from 7 funded. Residual dust stays accounted for. |
| REG-01, REG-04/05, REG-08/09 | Nonce cancellation is implemented. Delegated wallet code, relay ordering, unendorsed lineage and slug squatting remain trust or ordering risks. |
| Adapter F-2/F-5 and launcher audit | Namespaces and evidence require independent validation. In the launcher's mock tests a subject can suppress feedback by granting approvals to the adapter or an attester. The new shared-owner check still cannot detect common control of distinct owners. Counts and scores can be selective. |

### Launcher findings and changes in `e41172b`

The [audit judge's submission][childsubs] `9d86bf3f506b12873378a248d93fc66a24a457d330425a9ce01a55761dca2ec7` covered 29 entry points. Two Medium findings blocked the first build.

1. **Bounty lock.** `fundBounty` accepts nonrefundable funds after token listing even if no usable resolver permits a stake. I reproduced 500 tokens parked with no resolver. Renouncing in this state can leave them there permanently. This contradicts the broader startup claim in [SPEC §4.1][spec]. The deployed revision requires the same resolver read as `stake` for an empty pool. I confirmed the preconfiguration deposit reverts before moving tokens. There is still no refund or guarantee that a staker will arrive.
2. **Challenge exclusion.** A self-challenge through another address that occupies the only slot near expiry can leave about one second for a real challenger after it expires. Forfeiting the bond can let the auditor avoid a much larger slash. The revision imposes a minimum one-day window on reopening after expiry or rejection. That fixes the one-second case but leaves REL-01 open.

The revision also addresses four Low findings and one informational item. It adds an opt-in round check to prevent bond loss (§4.2), rejects staking itself as treasury, award beneficiary or dispute fee recipient, blocks same-owner benchmarking, refreshes the gas evidence and filters methods absent from the ABI. It corrects the stale constructor comments. The [second judgment][childsubs] at `26c1742f4643a0ab46b75a6b00daa87b7043d3abdc8a3332d715e2c0df3b1401` marked all seven fixed across 30 entry points and three additional checks. That clearance covers the judge's own findings. In particular, the second judgment still recorded five consecutive challenges blocking release. The other reviews' objections remain.

The judge treated shared-key voting and award-recipient control as trust assumptions. A common key can validate the same verdict through an EOA and an ERC-1271 seat because the digest does not include a seat identifier. Distinct listed signers alone do not prove independent votes.


## 7. Repository, ABIs and verification material

[Goal repository][root] · [Pinned source][tree] · [Release manifest][trunkmanifest] · [Compiler metadata][metadata] · [Deploy and check script][deployscript]

```sh
git clone https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via.git
cd goal-3791-build-audit-deploy-via
git checkout --detach 8009d55ec1e6adabc7a97d844adb32211113db09
forge build --offline --use 0.8.38
forge test --offline --use 0.8.38 --gas-report
forge coverage --offline --use 0.8.38 --report summary
```

All dependencies are vendored as ordinary files, including OpenZeppelin Contracts v5.7.0 and forge-std v1.18.0. The offline commands require the indicated compiler installed. Solidity pragmas are `^0.8.24`. All compared builds use Cancun, optimizer enabled with 200 runs, `via_ir = false` and `bytecode_hash = "none"`. The [Foundry configuration][foundry] does not pin solc. Use **0.8.30+commit.73712a01** for the deployment. The trunk and revised manifests used **0.8.38+commit.1835d247**, while the first adaptation used **0.8.28+commit.7893614a**. The earlier 0.8.37 notes and the stale staking row in the trunk's [deployment guide §2][deployguide] are superseded by the matching release artifacts.

I parsed the three concrete ABI arrays and compared them to fresh compiler output on each revision. Each matched its own tree. The trunk and first adaptation have identical ABIs. The revised adaptation adds `commitChallengeInRound(uint256,bytes32,uint32)`, `ChallengeRoundChanged(uint32,uint32)` and `PayeeIsThisContract()` to staking. Its other two ABIs are unchanged. All individual JSON links are pinned. I downloaded the launcher files from the published commit and compared their hashes again. Hashes below cover the files as stored, including whitespace. The manifest uses a separate compact-JSON digest.

| ABI JSON | Functions / events / errors | SHA-256 |
|---|---:|---|
| [ModelRegistry.json][regabi] · [launcher][mrabi] | 32 / 8 / 18 | `abd4a4bc3fec791c6230877c01e99605e0ae51de211f05724279f2ec05e97481` |
| [SecurityStaking.json][stakeabi] · trunk | 48 / 21 / 49 | `f2a12fdcfde6b423aa4993d891d6096d1d71a402202884942683c811ab920fc9` |
| [AgentReputationAdapter.json][agentabi] · [launcher][maabi] | 12 / 2 / 13 | `a330c2e492b3289a882d3574c3e6111aad142b3e1bf75fefeccbe9fc8a81b162` |
| [SecurityStaking.json][msabi] · launcher | 49 / 21 / 51 | `d2f0c7273f4802dfd99d1c5e55d3007b2a1be886f2c1035aa06a1e705e669be8` |

### Published launcher revision

[Repository][mscommit] · [Release manifest][msrelease] · [Compiler metadata][msmetadata] · [Gas report][msgas] · [Deployment script][mscheck]

```sh
git clone https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts.git
cd launch-3792-deploy-goal-s-three-contracts
git checkout --detach 26d45bc689fe20edbc608eb0ce85fbf14816e75d
forge test --offline --use 0.8.30 --gas-report
forge coverage --offline --use 0.8.30 --report summary \
  --no-match-test test_Launch_runtimeIsBoundedAndHasNoForbiddenOpcode
```

The published [release manifest][msrelease] describes the [revised adaptation][revised] before the extra tests. Its production source hashes and ABI files match the published checkout. Its test digest describes 36 Solidity test and support files. The final tree has 44. The coverage command isolates the instrumentation issue in §5. The preceding optimized run includes the size check.

### Bytecode comparison

The [launch attestation][live] gives the compiler settings but leaves `solc` null. All three Sepolia runtimes end in `a164736f6c634300081e000a`, encoding 0.8.30. I compiled the [published tree][mscommit] with that release. Each creation hash matches the launch artifact, and each sequence plus its constructor arguments appears in the transaction input. For the runtime check I substituted compiler-declared immutables including the registry, chain ID, verifying address, domain separator, name and version. All three results matched `eth_getCode` at 12,364,805 byte for byte.

| Deployed contract | Creation / runtime bytes | Creation Keccak-256, excluding arguments | Live runtime Keccak-256 |
|---|---:|---|---|
| ModelRegistry | 10,681 / 10,176 | `0x9cf557267fdcaee9d71324239b810f98f4000dbf59e9d220d9f3eabf9a6f5b39` | `0x4e442ad78286ac44a222f05f5e311316fe45abc8109904402fa851d0c7353879` |
| SecurityStaking | 21,951 / 20,933 | `0x86b917408103ad635188b450d7d0032067e55724d13dd8b4cadbc2aed2f8f6d4` | `0x9d022c806e04dabc04fa40ddc41cedd91560c872b0ee3b9bf02e00a8e8125171` |
| AgentReputationAdapter | 8,274 / 8,093 | `0x581e01b6bbf0bc9d0e32e92281526deeb3122d2a40fae406151b23ca759d58d8` | `0x962cdf5b9f2c18b7380d8ba0fd97c2a6cf0a934963c15035c26cc31afa39a020` |

I also matched the creation data including arguments and deployed bytes returned by Blockscout for [ModelRegistry][regdata], [SecurityStaking][stakedata] and [AgentReputationAdapter][agentdata]. These endpoints provide an independent bytecode comparison. The source-verification times come from IMD (§1).

The [trunk][trunkmanifest], [first adaptation][adapt] and [revised adaptation][msrelease] manifests each matched the creation and runtime templates built with their respective compilers. None is a substitute for the 0.8.30 comparison above. The [reports item][reports] warns that `script/release/check.sh` can exit successfully with compiler-dependent checks marked `UNVERIFIED` if the exact compiler is missing.

## 8. Gas report

The [Sepolia transaction][tx] consumed **65,885,447 gas** at an effective price of 50,000,056 wei per gas, or **0.003294276039585032 Sepolia ETH**. [Blockscout][tx2] independently reports the same receipt cost. It covers the entire atomic launch. The receipt gives no per-contract breakdown.

The table shows local Forge creation measurements, including constructor arguments in the deployment sizes. The deployed-source column uses the full published test suite with **0.8.30**. The other columns reproduce the [published report][msgas] and [trunk report][gas], both compiled with 0.8.38. [Raw trunk tables][rawgas] · [Trunk deployment samples][deploygas]. Do not use the local totals as a quote for a launcher transaction.

| Contract | Deployed source gas | Bytes | Published gas | Bytes | Trunk gas | Bytes |
|---|---:|---:|---:|---:|---:|---:|
| ModelRegistry | 2,259,792 | 10,681 | 2,262,393 | 10,693 | 2,262,393 | 10,693 |
| SecurityStaking | 4,733,139 | 22,047 | 4,733,139 | 22,047 | 4,640,186 | 21,606 |
| AgentReputationAdapter | 1,827,216 | 8,306 | 1,830,465 | 8,321 | 1,775,354 | 8,093 |
| **Total gas** | **8,820,147** | | **8,825,997** | | **8,677,933** | |

Selected **0.8.30** method measurements come from the 493-test run in §7. The samples mix successful and reverting calls, including fuzz and invariant activity. Median values can reflect failures, particularly signed pushes. Panel size, wallet validation, external registries and content length affect costs. Owner-like calls to ownerless contracts in raw Forge output are negative selector probes.

| Method | Median gas | Maximum gas | Calls |
|---|---:|---:|---:|
| `createRepo` | 197,304 | 822,358 | 6,245 |
| `pushCommit` | 271,109 | 516,365 | 9,738 |
| `pushCommitBySig` | 47,559 | 683,295 | 4,875 |
| `stake` | 540,926 | 936,766 | 8,280 |
| `stakeWithTerms` | 422,877 | 603,578 | 568 |
| `fundBounty` | 87,947 | 177,130 | 3,728 |
| `commitChallenge` | 143,668 | 161,411 | 5,274 |
| `commitChallengeInRound` | 44,831 | 147,374 | 1,187 |
| `revealChallenge` | 69,552 | 72,103 | 4,032 |
| `resolveDispute` | 187,547 | 996,415 | 2,854 |
| `resolveDisputeWithAward` | 212,807 | 2,187,928 | 696 |
| `expireChallenge` | 81,356 | 81,364 | 1,643 |
| `exitOracleTimeout` | 120,244 | 142,656 | 693 |
| `release` | 78,215 | 100,649 | 4,791 |
| `withdraw` | 72,318 | 169,575 | 4,815 |
| `withdrawFor` | 72,878 | 72,890 | 387 |
| `attest` | 208,536 | 412,233 | 673 |
| `submitBenchmark` | 491,520 | 622,587 | 1,197 |

## 9. What remains before staking opens

The [launch][live] delivered all three addresses, the transaction, source, ABI files and verification records on Ethereum Sepolia. It includes no mainnet deployment, site or fourth contract.

**Do not fund or activate staking on the strength of the deployment or coverage figures.** The owner still needs a compatible resolver, independent signer operations and a vetted token (§3). Configuration cannot repair the withdrawal lock, same-commit voting, incomplete quorum checks or bounty accrual after expiry (§6). Resolve those policy and code issues and retest them before accepting stake. These contracts expose no upgrade path. Code changes would require a separately reviewed deployment, with new addresses, verification and release evidence.

## 10. Result index

The [goal record][goal] and [item list][items] identify the repository and work units. I matched the 13 supplied artifacts to their stated SHA-256 digests and checked the five later result files against the hashes in IMD's public item list. Their check outcomes matter separately from the service accepting the files.

| Batch | Result and contribution |
|---|---|
| `layout` | [scaffold][scaff] established Foundry settings, vendored libraries and layout tests at `6f0c408`. |
| `implement-v2` | [spec][ispec] defined the interfaces and rules. [registry][ireg], [staking][istake] and [adapter][iagent] supplied the three implementations and component tests. |
| `implement-v2` | [audit-registry][areg], [audit-staking][astake] and [audit-adapter][aagent] documented the first findings and regressions. [invariants][inv] and [integration][integ] exercised state and cross-contract behavior. |
| `implement-v2` | [deployment][depl] provided the script and local rehearsal. [remediation][remed] changed the award, withdrawal and signature interfaces and repaired coverage compilation. [reports][reports] regenerated the pinned evidence. [release-review][rr] withheld readiness. |
| `release-check` | [reproduce][rp], [review-staking][rs], [review-registry-adapter][ra] and [objective-map][om] supplied independent checks on the trunk, including the contrary release assessments in §6. |
| `modelhub-sepolia` | [Order][children], [job][job], [accepted source and delivery state][childresult] and [review submissions][childsubs] establish launcher progress independently of the trunk README. |


[root]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via
[tree]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/tree/8009d55ec1e6adabc7a97d844adb32211113db09
[goal]: https://api.imd.fun/goals/5f20d95b-49a6-4632-86c8-63d7abfdf6cc
[parent]: https://api.imd.fun/jobs/5f20d95b-49a6-4632-86c8-63d7abfdf6cc
[children]: https://api.imd.fun/goals/5f20d95b-49a6-4632-86c8-63d7abfdf6cc/children
[items]: https://api.imd.fun/goals/5f20d95b-49a6-4632-86c8-63d7abfdf6cc/items
[job]: https://api.imd.fun/jobs/9a4d1c3c-bd04-4354-a160-32a49807e212
[jobui]: https://explorer.imd.fun/jobs/9a4d1c3c-bd04-4354-a160-32a49807e212
[childresult]: https://api.imd.fun/jobs/9a4d1c3c-bd04-4354-a160-32a49807e212/result
[childsubs]: https://api.imd.fun/jobs/9a4d1c3c-bd04-4354-a160-32a49807e212/submissions
[imd]: https://imd.fun/skill.md
[imdapi]: https://imd.fun/docs/api/
[attester]: https://api.imd.fun/oracle/requests?limit=1
[forkblock]: https://sepolia.etherscan.io/block/12364523
[circle]: https://developers.circle.com/stablecoins/usdc-contract-addresses
[ercdeploy]: https://github.com/erc-8004/erc-8004-contracts/blob/master/README.md#ethereum-sepolia
[ercdraft]: https://github.com/ethereum/ERCs/blob/503591a6e80e6e1affdd6403341e25269141f046/ERCS/erc-8004.md
[launchrepo]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts
[adapt]: https://api.imd.fun/bundles/09cfdacc836808865c899a238aece0cb1caa1f5d5d3596d00e82925731dc746b
[manifestbundle]: https://api.imd.fun/bundles/2adfb004e652973197b45b577bb225b5be00216c311d5a8c2764a95c8427dc79
[testbundle]: https://api.imd.fun/bundles/c17194c5ca4277b0bd18b25db140d445423afea6d633a40b51f08606161e33bd
[regabi]: https://raw.githubusercontent.com/identity-md-launches/goal-3791-build-audit-deploy-via/8009d55ec1e6adabc7a97d844adb32211113db09/abi/ModelRegistry.json
[stakeabi]: https://raw.githubusercontent.com/identity-md-launches/goal-3791-build-audit-deploy-via/8009d55ec1e6adabc7a97d844adb32211113db09/abi/SecurityStaking.json
[agentabi]: https://raw.githubusercontent.com/identity-md-launches/goal-3791-build-audit-deploy-via/8009d55ec1e6adabc7a97d844adb32211113db09/abi/AgentReputationAdapter.json
[metadata]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/tree/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/metadata
[audits]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/tree/8009d55ec1e6adabc7a97d844adb32211113db09/docs/audit
[integration]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/tree/8009d55ec1e6adabc7a97d844adb32211113db09/test/integration
[registry]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/src/ModelRegistry.sol
[staking]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/src/SecurityStaking.sol
[adapter]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/src/AgentReputationAdapter.sol
[pool]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/src/staking/BountyPool.sol
[directory]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/src/interfaces/IDisputeResolver.sol
[mock]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/test/mocks/MockDisputeResolver.sol
[spec]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/SPEC.md
[deployscript]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/script/deploy/Deploy.s.sol
[deployguide]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/DEPLOY.md
[suites]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/tests/suites.tsv
[invariants]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/audit/invariants.md
[coverage]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/coverage.md
[lcov]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/coverage/production.lcov
[remediation]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/audit/remediation.md
[seatcase]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/test/integration/ModelHubAntiCollusion.t.sol#L570-L584
[ss]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/audit/staking.md#L58-L83
[ss6]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/audit/staking.md#L126-L134
[foundry]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/foundry.toml
[trunkmanifest]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/manifest.json
[gas]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/gas-report.md
[rawgas]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/gas/gas-report.txt
[deploygas]: https://github.com/identity-md-launches/goal-3791-build-audit-deploy-via/blob/8009d55ec1e6adabc7a97d844adb32211113db09/docs/release/gas/deployment-gas.tsv
[scaff]: https://api.imd.fun/artifacts/499bd8b2741576925530a859a8cd28710ce5e2cf05cb7dd1611a373ea0ef4a06
[ispec]: https://api.imd.fun/artifacts/596f00f8be01b3ab41e71d151139b4d1aeebcb16ec248ed7128a1e1d14e45a87
[ireg]: https://api.imd.fun/artifacts/e078257bdc746f2e2566c50800d9f54fabfa1885b2bca99e3aa4d979ace54ffb
[istake]: https://api.imd.fun/artifacts/27f4b96d55b25ce6b3cb3bc7e5d7b02492efc29f9b8fb7446705317f34637bfd
[iagent]: https://api.imd.fun/artifacts/06c685c807f21c68cf9e45db6c9c6940ee4d5b4fd61180066dcfa3ca17e08ed9
[areg]: https://api.imd.fun/artifacts/2f40f3611204495652ce7c49b88aa210e9f5dfcece8db0b0771176d541e636e8
[astake]: https://api.imd.fun/artifacts/02eb854c8d3383810444c0fef7edad5bd081924a4a559a119b7ed68b3252d738
[aagent]: https://api.imd.fun/artifacts/b13b450e71e51c935e5e5241409fc9e307a9971ba9e13538f3ac4c6ae3dd71af
[inv]: https://api.imd.fun/artifacts/190b70567f932b87293ef64648733ba587ee0899baf4d310ff55ee20c52a381b
[integ]: https://api.imd.fun/artifacts/1c61410991eb47702d80cb1839f97cddd16af7104010270575777468f3d9fd0d
[depl]: https://api.imd.fun/artifacts/796349b8768b6389fbb126abf0c3134ec4068b82ca69d2404197c4ec15e55b1e
[remed]: https://api.imd.fun/artifacts/e7aa96d91fcebcffe269fd00af341e4140b22080a39e192a35b541fc7e2ce7e3
[reports]: https://api.imd.fun/artifacts/71f7a47f72244e85aeb7f899c5392dad77caa2250c3eec6442daba7735c97ac1
[rr]: https://api.imd.fun/artifacts/fcc4a7cdd80af261f86cd516fae8c51f82846f5aab441a621ff2370b516ac611
[rp]: https://api.imd.fun/artifacts/1587ae8e5b7e71db6f4d2f4a88490aa536457eee8f6a7f677086f601b080ab89
[rs]: https://api.imd.fun/artifacts/47b82acaaaa4be823dc3712e5b3bb5697617d2d6a9cf3aa41ee6a9f307acfa01
[ra]: https://api.imd.fun/artifacts/03c4999099eb0c01f563ecc158c3b7c410952b6d98f619a0a1808f2604a92bbb
[om]: https://api.imd.fun/artifacts/1ae616cf3b10cee9ed651ea6827a28413bff3b80a9aaa77d08cb137f70790751
[revised]: https://api.imd.fun/bundles/aa8897a10399c709bea62fd3ece7f3859830e49e8d04e67e279a42a5761727b1
[r2man]: https://api.imd.fun/bundles/9b7231b71bb851ccd43492d06dbedc0a438ccfcbdc717660bc491aa0cee3ee9d
[r2test]: https://api.imd.fun/bundles/0b940c85422d3e5af25b09745ca503ac4e2deacf348d2c16b4fd95061cabd376
[msgas]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/docs/gas-report.md
[msabi]: https://raw.githubusercontent.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/26d45bc689fe20edbc608eb0ce85fbf14816e75d/abi/SecurityStaking.json
[mrabi]: https://raw.githubusercontent.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/26d45bc689fe20edbc608eb0ce85fbf14816e75d/abi/ModelRegistry.json
[maabi]: https://raw.githubusercontent.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/26d45bc689fe20edbc608eb0ce85fbf14816e75d/abi/AgentReputationAdapter.json
[msstaking]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/src/SecurityStaking.sol
[msreg]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/src/ModelRegistry.sol
[msagent]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/src/AgentReputationAdapter.sol
[msman]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/launch.json
[msrelease]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/docs/release/manifest.json
[mscheck]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/blob/26d45bc689fe20edbc608eb0ce85fbf14816e75d/script/deploy/Deploy.s.sol
[msmetadata]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/tree/26d45bc689fe20edbc608eb0ce85fbf14816e75d/docs/release/metadata
[mscommit]: https://github.com/identity-md-launches/launch-3792-deploy-goal-s-three-contracts/tree/26d45bc689fe20edbc608eb0ce85fbf14816e75d
[live]: https://api.imd.fun/launches/f38defb0-34b1-4a3d-b8ce-79b76f3aa56d
[regpage]: https://sepolia.etherscan.io/address/0x733e096be00cd6c20ef0ee06258f4bf48ff3324b#code
[stakepage]: https://sepolia.etherscan.io/address/0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5#code
[adapterpage]: https://sepolia.etherscan.io/address/0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026#code
[tx]: https://sepolia.etherscan.io/tx/0x473672516380b8604433312a77e1cdf95fefef8fab65e6ee9e7f0ec69335bf5d
[tx2]: https://eth-sepolia.blockscout.com/tx/0x473672516380b8604433312a77e1cdf95fefef8fab65e6ee9e7f0ec69335bf5d
[deplblock]: https://sepolia.etherscan.io/block/12364805
[regdata]: https://eth-sepolia.blockscout.com/api/v2/smart-contracts/0x733e096be00cd6c20ef0ee06258f4bf48ff3324b
[stakedata]: https://eth-sepolia.blockscout.com/api/v2/smart-contracts/0xbdff2623234cc113f38011cffd5b0eb2c42a5ad5
[agentdata]: https://eth-sepolia.blockscout.com/api/v2/smart-contracts/0xfd79f7f9e45f8cdafa5950c000f3a83a83fac026
