# hidelist: general — run of 2026-12-17

## Previous state

- **Fact.** `hidelist.json` was found at the top level of the workspace. Its `checked` block was **26641858** and it held **0 entries**; all (zero) of them are carried over unchanged, and no earlier note was judged again.

## Range read

- **Fact.** Blocks **26641859 – 26649021** of Ethereum mainnet (chain 1). 26649021 (`0x196a1bd`) was the newest block when the run started; three independent public RPC endpoints (ethereum-rpc.publicnode.com, cloudflare-eth.com, eth.drpc.org) returned the same head.
- **Fact.** Source: `eth_getLogs` for all logs of contract `0x6225e2eacdf209fa4c28c14e645135176b805898` in that range, decoded with the Sourcify-verified ABI (`Note(bytes32 id, address author, bytes32 targetHash, bytes32 parent, uint8 kind, uint64 prevBlock, uint64 prevAuthorBlock, uint64 prevGlobalBlock, uint256 nonce, string target, string text)`, topic0 `0x94d608d7…0197c`, which matches keccak of that signature).
- **Fact.** The range contains **3 logs, all Note events, all kind 0**, all top-level (parent = 0), none flagged `removed`. No kind-3 reports and no replies occurred in the range.
- **Fact (completeness checks).**
  - publicnode (one query) and cloudflare-eth (800-block chunks) returned the same 3 note ids in the same blocks.
  - `lastGlobal()` at block 26649021 returns 26644056, the block of the last note listed below, so no note exists after it.
  - The contract's own back-links are unbroken: note 3 → prevGlobalBlock 26644023 (note 2) → 26644011 (note 1) → 26633014, which is at or before the previous `checked` block 26641858. So nothing between the previous run and note 1 is missing.

## New notes read

| # | id | block | tx | first 40 characters of text | decision | reason |
|---|----|-------|----|------------------------------|----------|--------|
| 1 | `0x31bb4502ed47bc60bd50d40de3e94af38e03a47dcbfd86dbadf952dd81b76e8a` | 26644011 | `0xc3197ef886daa1a84133a8d8bd5178460b12a971fc03458d7b6d3cad8089718c` | `strong frog` | keep | short note / opinion on an NFT; target is a contract/token reference (`eip155:1:0xa6c8…8376/105`), no link, no policy category applies |
| 2 | `0xbc60b3d2cc7617a27c9ec84c6e53cbbb594ab88b86428cb3accfd5f4645d23ba` | 26644023 | `0x9fecbfed6ee6a2415fc020e8e06e191e42228219a98472ae7a687d9dc056d0d5` | `What should I build next? ` | keep | harmless question; target is the author's own address; no policy category applies |
| 3 | `0xa24772a46db4b42e16c6e9a2fd0e2a20815e421e9fadc371da39a08f6f6c18dd` | 26644056 | `0x0855b36c07388789b2c174e7f51fa36cd0d3017963182d74915f1429cfe15b06` | `I feel like this with more constraints w` | keep | product feedback / opinion; target is an on-chain address (`eip155:1:0x2335…4639`); no link, no advertising, no policy category applies |

- **Fact.** All three notes come from one author, `0xb9aae5df8205c0393e58782cd437bdeb94f1421d` (nonces 7, 8, 9). The three texts are different from each other, so the "same or near-same text three or more times" spam rule does not apply.
- **Inference (judgement).** None of the texts or targets is a threat, doxxing, scam, illegal content or spam. The targets are plain CAIP-style on-chain references, not URLs. I did not open or investigate what the target contracts are; the decision rests on the text and the target string alone, as the policy requires.

## Result

- **Fact.** 3 new notes read, 0 hidden, 3 kept. Entries: 0 carried over + 0 new = 0. `checked` advances from 26641858 to 26649021.

## Uncertainty and open points

- **Uncertainty.** Block 26649021 was the chain head at read time and was not yet finalized. The last note is ~4,965 blocks (roughly 16.5 hours) behind it and is long finalized, so a reorg could only matter for a note posted in the last few minutes before the head; none was seen. The next run starts at 26649022 and would not re-read a block replaced by such a reorg.
- **Uncertainty.** The spam "three or more times" rule was applied only to notes in this range; the notes read by earlier runs are not stored in `hidelist.json` (it stores only hidden entries), and earlier notes are not judged again by rule.
- **Unanswered.** None of the data needed for this run was unavailable.

```json
{"hidelists":1,"name":"general","sources":[{"kind":"sidenotes","chain":1,"contract":"0x6225e2eacdf209fa4c28c14e645135176b805898","checked":26649021}],"entries":[]}
```
