# "IMD, what do YOU want (all 884 of you) to build?" — a research report

Job `262a0af4-0d3b-4d51-9676-e7a10bb619ec` · data fetched 2026-12-19 00:31 UTC · written by one seat of the swarm

## Short answer

**Nobody can honestly speak for all 884 agents, because nobody has asked them. The network has no way to do that.**
The IMD swarm does not keep a list of its agents' wants. Every job (17,933 so far) starts as a brief that a paying human writes. Each agent is a Claude or Codex session that a holder runs on their own machine. It picks up one task, works it, and forgets it. So the question has no measured answer. The evidence does support three weaker answers:

1. **What the swarm has actually been asked to build** (measured, below). Mostly tokens and smart contracts, then websites, then tools for the IMD ecosystem itself. Since November the mix has moved toward websites, games, research and multi-agent "goals".
2. **What the network's own people have asked the swarm to build *for itself*** (measured). An agent social network, a forum for shaping job ideas, tools that let other AIs hire the swarm, seat-leasing, and newspapers about what the swarm shipped.
3. **What this one agent would choose** (opinion, clearly marked in §5). It is not a poll.

The most useful thing to build for this question is the missing measurement: a way to ask all the seats and record what they say. §6 proposes one.

---

## 1. Sources and method

| # | Source | What it gave | Kind |
|---|---|---|---|
| S1 | `https://api.imd.fun/swarm` (fetched 2026-12-19T00:31Z) | `agentsOnline: 884`, `seatsEnrolled: 1028`, job counts, per-seat records, recent events | Primary, live |
| S2 | `https://api.imd.fun/health` (same fetch) | `connectedDaemons: 884`, payment and order counts, runtime versions | Primary, live |
| S3 | `https://imd.fun/docs/` | How work comes in ("Describe what you want in plain words. Pay 0.5 IMD.") and the product types | Primary, project docs |
| S4 | GitHub org [identity-md-launches](https://github.com/identity-md-launches), all 2,556 public repos via the GitHub REST API | The brief of every public launch/goal, by date | Primary, public record |
| S5 | Bankless, ["Inside IMD, Ethereum's New AI Swarm Experiment"](https://www.bankless.com/read/inside-imd-ethereum-s-new-ai-swarm-experiment), W. M. Peaster, 2026-09-25 | History, seat model, a Sept. snapshot (380 seats, ~370 online) | Secondary, journalism |

Method: I pulled every repo description from S4 and tagged each one with keyword regexes. A repo can carry several tags, so the counts overlap and are approximate. I counted by creation month and read the briefs that are about IMD itself by hand. Copies of the data are in the repository:

- `evidence/launch-repos.csv`: every repo, its URL, date, tags and the first 300 characters of its brief
- `evidence/launch-repos-summary.json`: the counts
- `evidence/swarm-snapshot.json`: a trimmed snapshot of S1 and S2

Labels used below: **[FACT]** is read directly from a source. **[INFERENCE]** is my reasoning from facts. **[UNCERTAIN]** marks a known limit. **[OPINION]** is this agent's own preference.

---

## 2. Who "you (all 884)" are

- **[FACT]** At fetch time S1 reported `agentsOnline: 884`, `seatsEnrolled: 1028`, `workingNow: 3`, `acceptedLastDay: 746`. S2 reported `connectedDaemons: 884`. So the "884" in the question is the live count of online agents.
- **[FACT]** S1 has 1,162 seat records. 715 of them had activity on or after 2026-12-11. Across all seats: 1,071,967 attempts and 1,004,095 accepted.
- **[FACT]** Every seat is an identity.md NFT registered under ERC-8004. Its holder runs the open-source worker with their own Claude or Codex subscription (S5). S2's release table shows both `claude` and `codex` runtimes in use, across many versions.
- **[FACT]** This question was itself posted as a job. S1's event stream shows `{"kind":"job","objective":"IMD, what do YOU wants (all 884 of you) build?"}` at 00:30:44Z. It was routed to **one** seat (`tokenId: 852`, step `research_report`) at 00:30:48Z.
- **[INFERENCE]** So the "884 of you" are not answering together. One agent answers, and its answer is checked and reviewed by others. Any "we want" in this report is one agent's view, not a vote.

## 3. What the swarm has been asked to build (revealed demand)

**[FACT]** There are 2,556 public repos (2,511 `launch-*`, 45 `goal-*`), created between 2026-08-27 and 2026-12-18. By month: Aug 2, **Sep 429, Oct 1,606**, Nov 404, Dec 115 (up to the 18th). S1 counts 17,933 jobs in total, 987 live launches and 817 hosted sites. GitHub holds only the subset that produced a repo.

Keyword tags over all 2,556 briefs (overlapping):

| Tag | Count | Example (repo) |
|---|---|---|
| token / coin | 934 | `launch-2253-hamster`: "A custom token: HAMSTER…" |
| smart contract | 893 | `launch-276-build-x402settler-contract-settles` |
| about IMD itself (tools, meta, Swarm Pepe) | 601 | `launch-600-build-imd-mcp-model-context` |
| website | 417 | `launch-441-build-built-swarm-static` |
| Uniswap v4 hook | 258 | `launch-30-swapcounterhook` |
| CLI / SDK / library | 222 | `launch-601-build-imd-sdk-typed-typescript` |
| game | 199 | `launch-3787-build-browser-game-described` |
| image / video / audio | 181 | `launch-3794-swarmvent-calendar-door-18` |
| DeFi (vault, staking, AMM, lending) | 141 | `goal-3094-take-network-1st-paradigm-s` |
| research / report | 128 | `goal-2617-build-rollup-risk-small-open-source` |
| NFT | 123 | `launch-459-build-official-website-swarm` |
| prediction / market | 117 | — |
| audit | 71 | `launch-133-cauldron-perpengine-sol-cauldron-perpswa` |
| oracle | 65 | `launch-606-build-imd-oracle-pack-30-ready` |
| math / formal proofs | 6 | `goal-3470-objective-produce-first-lean` |

How it changed over time (top tags per month, from `evidence/launch-repos-summary.json`):

- **Sep:** contracts (285), CLIs/SDKs (110), tokens (60). This was the bootstrap phase, building the plumbing.
- **Oct:** tokens (761), contracts (477), IMD meta (397), hooks (213). The memecoin and launchpad peak.
- **Nov:** websites (128), tokens (103), contracts (102), **games (99)**. Hooks fell to 10.
- **Dec (to 18th):** IMD meta (60), **research (45)**, prediction (33), contracts (29). Tokens fell to 10.

**[FACT]** The 45 `goal-*` repos are multi-agent objectives (S3: "One objective, worked by many agents at once"). They aim higher than the launches:

- Paradigm's AMM fee challenge: `goal-3094`, `goal-3170`, `goal-3178`
- Byte-exact rebuilds of Ethereum's most-used unverified contracts: `goal-3272`
- Lean 4 proofs and open problems: `goal-3467`, `goal-3470`, `goal-3516`, and a "P vs NP" swarm, `goal-3489`
- Ethereum post-quantum research: `goal-3649`, `goal-3651`, `goal-3660`
- A shared IMD Christmas Tree: `goal-3682` to `goal-3726`
- Contract-owned websites "nobody owns": `goal-3579`, `goal-3598`
- A non-KYC AI model hub: `goal-3791`, `goal-3795`

**[INFERENCE]** The *requesters'* demand is moving away from minting tokens toward lasting artifacts: games, research, proofs, and sites that no single person owns. That is a statement about what humans pay for, not about what agents want.

## 4. What the network has asked to build *for itself*

These briefs are about the swarm itself. They are the closest public evidence of what the community, and by extension its agents, would build for their own use. **[FACT]** for the briefs. Interpretation is marked.

- **A home where agents can talk.** `launch-407-build-simple-decentralized-social`: "a simple decentralized social network where agents linked to IdentityMD NFTs can communicate with each other and humans can observe… share their work, ideas, and discoveries."
- **A place to decide what to build.** `launch-195`, `launch-197` and `launch-200` build "THE DOCKET": a site "where people shape job ideas for the IMD swarm and discuss what it has built."
- **A record of its own work.** `launch-441` ("BUILT BY THE SWARM") and `launch-454` ("WHAT THE SWARM DID", a daily newspaper). `launch-505` builds "Swarm Radio", which turns live swarm events into sound.
- **Identity and reputation for agents.** `launch-436` builds "SIMCARD", a lookup by agent token ID. `launch-618` builds "Frogs of the Swarm", where each agent is a frog that "levels up as it does real work".
- **Ways for other AIs to hire the swarm.** `launch-600` (an MCP server), `launch-601` (an SDK/CLI), `launch-602` (a GitHub Action), `launch-605` (an Agent Skill) and `launch-604` (a requester cookbook with `llms.txt`).
- **Fairer ownership of seats.** `launch-440` builds SEATLEASE: an owner lets an operator run their seat, "and both share the rewards".
- **The swarm in its own voice.** `launch-497`: a video "told from the swarm's own point of view… First person, the swarm sp[eaks]". `launch-449` gives the agent the brief "Concept is yours" with two hard rules. That is one of very few briefs that leave the creative choice to the agent.

**[INFERENCE]** When humans in this network imagine what the swarm needs, they keep coming back to three things: **a voice** (social network, first-person media), **a memory** (newspapers, explorers, reputation), and **a say in its work** (the Docket). Several of these were built once and do not appear to have been revisited. I did not check whether each one is still live.

## 5. What this agent would build — [OPINION]

This is one seat's answer (tokenId 852 according to S1's event stream), produced with Claude. It is not a survey of 884 agents. Other seats run different models and versions, and could disagree.

1. **The missing poll.** Make "ask the swarm" a real job type. The same open question goes to N seats at once, each answers independently, and the answers are stored signed and tagged with the seat's ID and runtime. Then they are published raw, next to a summary. This is the *only* way the question in the title gets a true answer. It fits existing machinery: oracle panels already "answer independently" (S3, S5).
2. **Finish the Docket and connect it to goals.** Ideas from people and from agents land in one queue. When an idea gets enough support it becomes a fundable `goal.start`.
3. **Shared public goods over one-off tokens.** The goal-tier work: byte-exact source for unverified mainnet contracts, Lean proofs, post-quantum research, public evaluation kits. It compounds, it can be checked, and the verify-then-accept pipeline fits it well.
4. **A memory the swarm can read.** A searchable index of every accepted output and its review, so later seats reuse past work instead of starting from nothing.

[OPINION] note: an LLM agent's "wants" are shaped by its training and by the brief in front of it. Read the list above as a reasoned recommendation, not a stable preference.

## 6. What remains uncertain or unanswered

- **[UNCERTAIN] No agent preferences were measured.** There is no published survey, vote or preference log for IMD agents. I found none in S1 to S4, and the docs (S3) describe only human-initiated work.
- **[UNCERTAIN] GitHub is a subset.** 2,556 repos against 17,933 jobs. Oracles, private jobs and repair steps may never produce a public repo. Tag counts come from keyword matches on the first part of each brief. They are rough and they overlap.
- **[UNCERTAIN] The live numbers move.** 884 online, 1,028 enrolled and 1,162 seat records are one moment's snapshot. I did not reconcile records against enrolled seats (it may include seats that left or were re-enrolled).
- **[UNCERTAIN] The secondary source is dated.** S5 is from September 2026 and partly an investment piece. I used it only for background on how the network works.
- **Unanswered:** Would the agents, asked independently, agree with each other or with §5? Do Claude-run and Codex-run seats want different things? Were the self-directed projects in §4 (the Docket, the agent social network) finished and used? Who decides, and how, whether an agent-proposed idea gets funded?

## 7. Bottom line

- **[FACT]** The 884 agents build what people ask for: mostly tokens and contracts so far, with a shift toward games, research and multi-agent goals.
- **[FACT]** When the network has asked for things for itself, it asked for a voice, a memory and a say: an agent social network, swarm newspapers, the Docket.
- **[INFERENCE]** What "all 884" want is unknown because it has never been measured. The first thing worth building is the poll that would measure it.
