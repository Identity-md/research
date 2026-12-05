# D.S.I. | Which coding-agent gains hold up?

**Adoption decision (inference).** Pilot Context7 for executable evaluation scripts on Sonnet 4.5. Trial Ponytail v4.8.4 against stock for cost. RTK increased tool output, context use and cost in Claude Code with the official hook. None of these results establishes savings in Codex. [AWS] · [Ponytail trial] · [RTK sessions]

|Use case|Shortlist and limits (inference)|
|---|---|
|Documentation MCP|**Context7** for Sonnet evaluation code. Haiku's gain is uncertain. [AWS]|
|Skills, hooks, templates|**Ponytail v4.8.4** for tools-on cost. **Chisle** for tools-off billed output. General template gains remain unverified. [Ponytail trial] · [Chisle tests]|
|Command-output filters|No in-agent pick. Stock Claude Code already previews shell output. [Fixtures] · [RTK sessions]|
|Code retrieval/editing|No pick. XERJ pre-injected a retrieved passage, Serena tested read-only questions and Repowise changed the prompt. [XERJ study] · [Serena runs] · [Repowise runs]|
|Memory/context|No general pick. Rubi merits a trial for cache reads on an existing graph. [Rubi CSV]|
|Effort selection|**Effortless** on easy Opus 5.5 tasks. Charge the judge call. Sonnet showed no saving against medium. [Effort trials]|
|Orchestration|No pick. Model, timeout or single-agent baseline differs. [Orchestrator trials]|
|Caching, proxies, model routing|No pick for lower net spend at fixed quality. Heartbeat charges and model substitution matter. [Cache review] · [Routing review]|

## What reached the agent?

**RTK.** Engineering Software Lab captured 12 native/RTK 1.0.1 command pairs once. We counted 225,685→27,961 GPT-4o tokenizer tokens (−87.6%). Savings ranged from 0.3% (one-line git log) and 2.2% (npm test) to 98.4% (337 KB file). The two file reads made up 46% of raw tokens and used `--max-lines 150`. Default reads pass files through. Removing both gives −78.8%. [Fixture protocol] · [Fixtures]

ESL's Claude Code test used the official Bash hook, Fable 5.1, five commands, seven questions and three runs/arm. The hook sent **74.2% more tool-result characters** (30,488→53,119 on average). Context tokens rose **12.9%** and cost rose **96.6%** ($0.471→$0.926). A 23 KB diff summary replaced a 2 KB preview. Correct answers rose 5.7→7.0. Cost ranges were $0.43–0.52 off, $0.58–1.41 on, including cache usage. [RTK sessions] · [Fixture protocol]

JetBrains tested RTK v0.43.0 as shipped vs stock Claude Code 2.1.201, Sonnet 5, SkillsBench/Harbor 0.18. On 80 clean low-effort pairs, median cost rose 7.6% (p=.004), turns 13.8%, cache reads 14.3%, new input 3.2% (p=.23). High-effort median cost was flat. Neither showed a quality difference. Dasein, a competing vendor, ran one Sonnet 4.6 sweep/arm on 100 SWE-bench Verified tasks. RTK solved 54 vs 57 stock, input tokens +15.6%, cost $165.77 vs $147.30 (+12.54%). No comparable Codex trial located. [RTK SkillsBench] · [Dasein]

**Ponytail.** JetBrains emulated v4.8.4's full-mode rules against stock Claude Code 2.1.201, Sonnet 5 medium, on 80 paired SkillsBench tasks. Median task cost −10.3% (p=.004), cheaper on 46 tasks, dearer on 34. The bootstrap median interval touches zero. Time −11%, code −15.4% (p=.088), no detectable quality difference. Skill-placebo, on Opus 5.5 and 15 public coding tasks (30 trials/arm), found cost ×0.88 [0.76,0.97] vs length-matched placebo and −1% [−19%,+13%] vs stock. Its costs use list-priced provider usage. Neither trial verifies v5. [Ponytail trial] · [Skill-placebo]

**Context7.** AWS AI Labs toggled hosted docs in Claude Code 2.1.92's EvalAgent on 40 AgentEvalBench requirements/arm, one first attempt. With docs, Sonnet 4.5 produced 26/40 executable scripts vs 8/40 without (+45 pp). Haiku 4.5 scored 25/40 vs 19/40 (+15 pp). Our two-sided Fisher tests on the margins give p<.001 and p=.261. Haiku is inconclusive. Paired discordances, repeat variance, snapshot IDs and incremental calls, cache, fees and time were unavailable. The universal API claim is untested. On Codex GPT-5.4 xhigh, Marginlab saw 64 vs 63 solves across 89 Terminal-Bench 2.0 tasks, six invoking Context7. [AWS] · [Marginlab]

**Chisle.** Claude Code 2.1.323, 13 tools-off coding/explanation prompts × three runs per arm/model. With only rules added, billed output including thinking was 51% of bare on Opus 5.5 [44–58%], 61% on Sonnet 5.5 [56–66%], 91% on Haiku 4.5 [78–106%] (95% bootstrap intervals). Excludes 1,201 added input/cache tokens on Opus/Sonnet. Both scored 156/156 on Haiku maths/coding. [Chisle tests] · [Response records]

With tools on, Haiku 4.5 passed 31/35 both bare and with v3.14 (seven fixtures × five seeds). Mean cost $0.0487→$0.0510, or 105% of bare [95–114%]. Version 3.13 cost 109% [102–117%]. Three noisy-command tasks × three seeds cost 90% pooled, including 111% on the git regression. All passed the release regression. Excluding the cached rules, cost was 61% on Haiku (five runs), 88% on Sonnet and 81% on Opus (three each). In 32 separate sessions cache reads consumed 75% of spend, writes 17%, billed output 7.5%. [Chisle tests] · [Agent records]

**Effortless.** Author's 96 CLI rows cover four repo tasks (explain, document, script, trace), three runs per task/model/setting. Same main-model alias within pairs, snapshot and CLI version unspecified. Against fixed medium, Opus 5.5 cost $0.190→$0.149/task (−21.4%). Individual pairs ranged from −66.9% to +20.3%. Both scored 12/12, taking 24 vs 20 seconds. Sonnet 5.5 $0.092→$0.096. Main session usage counted, Haiku judge ($0.001–0.002/prompt) excluded. [Effort protocol] · [Effort trials]

**Rubi.** Author's headless Sonnet 5, six Flask/Hono questions × three runs, 18 sessions/arm. Across six repo/repetition pairs, seeded map-and-recall vs bare cut cache reads 32.2% [−56.8%,−7.6%] and turns 34.7% [−56.3%,−13.1%] (Holm p=.10, .055). Billed cost −4.5% [−19.9%,+11.0%]. Session usage includes map input and cache writes (+8.3%). Seed-graph creation and separate indexing latency are unpriced. [Rubi protocol] · [Rubi CSV]

**XERJ.** Our recount of 48 rows confirms native search and passage injection both passed 16/16 on eight API tasks × two trials. Output 26,477→9,982 tokens, cost $3.27→$1.58. Paired output savings −497 to +2,050 tokens. Treatment removed the reference tree. Runner, libraries and hidden specs are unpublished. Rows omit the model ID. Installed MCP selection, indexing and latency remain untested. [XERJ study] · [XERJ trials]

**GitNexus.** GPT-5.6 Sol xhigh, four tasks × three runs. Version 1.6.12 and bare both solved 12/12. Mean output 21,430→24,965, cost $3.25→$4.74 (+45.7%, release candidate +21.6%). The trial excludes indexing. MCP could see later code. [GitNexus trials] · [Outside GitNexus test]

**Claude-mem.** MemDev used v12.1.1, Claude Code with DeepSeek-V4-Flash, 133 baseline-hard tasks × three seeds. Mean resolution (±SD) was 35.3% ±2.7 bare, relevant history 41.6% ±2.3, noisy 40.1% ±3.8, repository 42.6% ±1.1. Gain +4.8 to +7.3 pp. Excludes memory generation. Authors include a competing vendor. Hosted plan usage was unmetered. [MemDev]

**Caveman and Headroom.** JetBrains's older forced Caveman skill cut output about 8.5% and per-task cost about 10%. Total spend rose 11.6% ($40.60 vs $36.39) because one audit crossed the long-context price tier ($8.29 vs $0.33). In Dasein's same 100-task sweep, Caveman solved 58 vs 57 at $118.99 vs $147.30 (−19.2%). Unpinned Headroom solved 58, at $212.14 (+44%). Different builds and endpoints from current claims. [Caveman trial] · [Dasein]

## Most-starred claims awaiting matching evidence

mattpocock/skills **339,536** · Superpowers **332,825** · ECC **316,578** · andrej-karpathy-skills **238,545** · Ponytail v5 **204,874** · UI UX Pro Max **158,762** · Graphify **157,101** · gstack **142,518** · Caveman TB4 **124,902** · agent-skills **122,639** · claude-mem plan usage **121,762**. See the linked claims below. Anthropic's 204,408-star skills library offers educational examples. [Inventory A] · [Inventory B]

## A one-page check for the next claim

1. Pin the release and quote the promise. Choose a quality floor, a worthwhile gain and an endpoint such as dollars per accepted patch.
2. Freeze model, effort, task commits, tools, permissions, timeout and grader. Use native search as shipped. Match instruction length with a placebo or extra agents with equal compute.
3. Verify tool use and control isolation. Record prompt changes, indexing and cache warmth.
4. Grade with an official harness or reproducible eval. Count provider usage or exact-tokenizer output. Capture what the client sends the model.
5. Interleave fresh paired trials. Publish task IDs, raw receipts, failures, seeds and grader. Compare effects, intervals and outliers.
6. Count input, thinking/output, cache writes/reads, helper calls, retries, setup, fees and wall time. Divide spend across all attempts by accepted results.
7. Check the replicator's funding, version and endpoint. Inspect installer, settings diff, permissions and data destinations. Recheck on your team's tasks.

## Census

We screened activity from 1 January through 5 December 2026. GitHub star/recency searches, topics, awesome lists, markets, releases, HN, Reddit and blogs supplied leads. Failed HN queries, rate limits and partial pagination limit coverage. Stars are 4–5 December snapshots, dates are default-branch commits in 2026 unless shown. Evidence ranges from listings to raw trials. Some Reddit and HN leads survive only in discovery records. No paid calls or installs. [Code search](https://github.com/topics/code-search) · [MCP registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=code) · [Inventory A] · [Inventory B]

|Goal dataset|Rows|
|---|---:|
|dsi-discovery-e01|126|
|dsi-audit-e02|45|
|dsi-gaps-e02|74|

Verdicts and adoption judgments are **inferences**. Each verdict grades the **quoted claim**, using its endpoint, version and baseline. **P** proven = independent reproduction. **B** benchmarked = reproducible, matched, repeated author trials, accepted harness/framework or provider/tokenizer counts and public raw results. **X** contradicted on the tested configuration. **C** claim only, including descriptive leads. A measured secondary gain can inform a pilot while the headline remains C. Drop/Pending retain excluded or unresolved leads.

Repository links source the quotes and README-only assessments. Separate study links point directly to the measurements. Installation notes cover documented routes, including optional ones. **R** = remote shell/PowerShell installer. A dash means no flag seen on that path. **?** = unavailable. Of 216 original rows, 29 had unknown access and seven partial checks. We screened the 30 reachable READMEs. Six repos remain unavailable. Gizzant uses an outside install report. pp = percentage points. Apache = Apache-2.0. ¹ GitHub licence metadata. ² XERJ binaries include proprietary components.

|Repository|Category|Quoted excerpt|Stars|Last commit|Licence|Verdict|Measured gain or evidence gap · source|Install and access|
|---|---|---|---:|---|---|---|---|---|
|[JayPokale/Chisle](https://github.com/JayPokale/Chisle/blob/2f927e7bfa/README.md#benchmarks)|Output rules|39% fewer billed output tokens|1,316|11-27|MIT|B|Output −39% Sonnet, −49% Opus. Haiku tools-on cost 105% [95–114%], both 31/35. [Chisle tests]|Opt. R, rules and shell hooks|
|<https://github.com/HeyCubit/effortless>|Effort selector|21% less than medium|380|10-23|MIT|B|Opus mean cost −21.4%, 12/12 both, judge excluded. [Effort trials]|Plugin hooks, opt. TypeSafe key|
|[YURIBEDRAN/rubi](https://github.com/YURIBEDRAN/rubi/blob/6780b453a1/README.md#4-results)|Memory graph|−37% steps, −37% context re-read|14|10-21|MIT|B|Cache reads −32.2%, Holm p=.10. Cost interval crosses zero. [Rubi CSV]|Hooks, compaction settings|
|[rtk-ai/rtk](https://github.com/rtk-ai/rtk/blob/c089965bb4/README.md)|Output filter|up to 90% less command output|88,814|12-01|Apache CLI / BUSL-1.1|X|Claude hook: output +74.2%, context +12.9%, bill +96.6%. Raw shell −87.6%. [RTK sessions] [Fixtures] [RTK SkillsBench] [Dasein]|R, global hook/rules, opt. keyed proxy/pipelines|
|[abhigyanpatwari/GitNexus](https://github.com/abhigyanpatwari/GitNexus/blob/c4ecf398de/README.md)|Code graph|Token efficiency — no 10-query chains to understand one function|49,053|12-04|PolyForm NC 1.0|X|v1.6.12 cost +45.7%, higher output, same solves. [GitNexus trials]|npm postinstall, hooks/rules|
|<https://github.com/mattpocock/skills>|Skills|spends fewer tokens on thinking|339,536|12-04|MIT|C|Placebo study cost +5% [−1,+12%]. Thinking unmeasured. [Skill-placebo]|npx @latest, config, auto-updates|
|obra/superpowers|Skills framework|roughly twice as fast and while spending almost 50% fewer tokens|332,825|11-03|MIT|C|[v6 vs v5 untested by stock trials](https://github.com/obra/superpowers/blob/22f0b463e7/RELEASE-NOTES.md#L338)|SessionStart hook|
|affaan-m/ECC|Config/hooks|significantly reduce costs without sacrificing quality|316,578|11-20|MIT|C|[No paired cost/quality trial](https://github.com/affaan-m/ECC/blob/4adeee6732/README.md#L1875)|Bootstrap, user hooks, opt. auth/key|
|multica-ai/andrej-karpathy-skills|CLAUDE.md|Fewer unnecessary changes in diffs|238,545|04-20|MIT (README only)|C|[Diff size only](https://github.com/multica-ai/andrej-karpathy-skills/blob/2c60614193/README.md#L144)|Appends/replaces CLAUDE.md|
|[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail/blob/ebd8654/README.md#L41-L44)|Skill/plugin|-53% code · -41% time · -26% cost · -45% tokens|204,874|11-22|MIT|C|v5 raw trials missing. v4.8.4 median cost −10.3% vs stock. Other study ×0.88 [0.76,0.97] vs placebo. [Ponytail trial] [Skill-placebo]|npx, hooks, opt. status line|
|<https://github.com/anthropics/skills>|Skill library|for demonstration and educational purposes only|204,408|12-04|Per skill|C|Drop: teaching examples|Installs rules, executable skills|
|<https://github.com/nextlevelbuilder/ui-ux-pro-max-skill>|UI skill|design intelligence for building professional UI/UX|158,762|12-04|MIT|C|Search tests only|Global CLI, skills, opt. gallery secret|
|Graphify-Labs/graphify|Code graph|from 70.8% (a grep and read baseline) to 82.0%|157,101|12-03|Apache + MIT file|C|[6 questions, model judge](https://github.com/Graphify-Labs/graphify/blob/32836e2b92/BENCHMARKS.md)|Opt. uv bootstrap, rules, opt. key|
|<https://github.com/garrytan/gstack>|Review plugin|caught 78.9% of planted bugs vs 42.2% for one plain read|142,518|12-04|MIT|C|Custom grader, ~2.4× cost [study](https://github.com/garrytan/gstack/blob/56045fc83e/docs/evals/ship-panel-plain-reads-results.md)|Opt. Bun, hooks, cookies/GitHub auth|
|[JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/41d4d9afb0/README.md)|Output style|21% less than Codex per solved task on Terminal-Bench 4.|124,902|11-30|Apache|C|TB4 trials missing. Older skill: −8.5% output, one outlier flipped total cost to +11.6%. Dasein −19.2%. [Caveman trial] [Dasein]|R, Claude/Codex hooks, opt. login|
|[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills/blob/57d90c8/README.md#L3-L5)|Skills|Production-grade engineering skills|122,639|12-03|MIT|C|vs placebo: Opus 5.5 cost ×0.95 [0.90,0.99], 83% pass both (30/arm). Codex GPT-6 Sol ×1.24 [1.10,1.42], 100% vs 80% pass (10/arm). [Skill-placebo]|npx|
|[thedotmack/claude-mem](https://github.com/thedotmack/claude-mem/blob/3717fbc32e/README.md)|Memory plugin|up to 100% more usage from your plan|121,762|12-04|Apache|C|Plan unmetered. MemDev +4.8 to +7.3 pp across three histories. [MemDev]|Opt. R, tool hooks, paid hosted login|
|<https://github.com/Egonex-AI/Understand-Anything>|Code graph|can consume a significant number of tokens|95,482|11-25|MIT|C|Drop: token warning|R, Git hooks, skill links|
|cheaper-inference/OmniRoute|Router|saves 15–95% tokens (~89% avg)|92,245|12-04|MIT|C|[Upstream estimates, chars/4](https://github.com/cheaper-inference/OmniRoute/blob/e5853e435d/README.md)|Claude/Codex config, keys/OAuth|
|<https://github.com/ruvnet/ruflo>|Orchestration|wins cold start, single turn, RSS by 1.3×–1953×|~82,900|12-04|MIT|C|Framework overhead|R from main, hooks/config, user grants|
|<https://github.com/headroomlabs-ai/headroom>|Compression proxy|20% fewer tokens for coding agents|~81,500|12-04|Apache|C|Older token-mode build: +44% cost, 58 vs 57 solves. [Dasein]|Opt. bootstrap, API routing|
|<https://github.com/colbymchenry/codegraph>|Code graph|62% fewer tokens · 44% cheaper|79,565|12-04|MIT|C|1 question/repo, 7 repos, no raw logs [study](https://github.com/colbymchenry/codegraph/tree/636b6a2cb9/docs/benchmarks)|R, MCP/rules, allowlist, opt-out telemetry|
|mem0ai/mem0|Memory|smaller memory footprint for the same task|70,064|11-27|Apache|C|[13,700→445 memory tokens, 31 vs 26 tests. Hosted](https://mem0.ai/blog/how-mem0-cut-claude-code-s-memory-footprint-by-97)|Cloud/admin keys, opt. skills|
|[upstash/context7](https://github.com/upstash/context7/blob/864b5aaa70/README.md)|Docs MCP|no hallucinated APIs that don't exist|65,886|12-04|MIT|C|AWS Eval@1: Sonnet 8→26/40, Haiku 19→25/40 inconclusive (p=.261). Hallucination rate untested. [AWS]|npx, MCP config, hosted OAuth/key|
|<https://github.com/BerriAI/litellm>|Gateway|8ms P95 latency at 1k RPS|64,504|12-04|NOASSERTION|C|Drop: gateway latency only|Provider keys|
|<https://github.com/ayghri/i-have-adhd>|Output skill|ADHD-friendly outputs|64,337|12-04|MIT|C|−8% vs placebo, adjusted test inconclusive [Skill-placebo]|opt. SessionStart hook|
|<https://github.com/MemPalace/mempalace>|Memory|96.6% R@5 raw on LongMemEval|60,812|12-04|MIT|C|500 questions, retrieval only [study](https://github.com/MemPalace/mempalace/blob/develop/benchmarks/BENCHMARKS.md)|opt. auto-save hooks|
|<https://github.com/DeusData/codebase-memory-mcp>|Code graph|10× lower token use|49,602|12-04|MIT|C|Approximate token counts [study](https://arxiv.org/html/2603.27277v1)|R, config/hooks, codebase access|
|anthropics/claude-plugins-official|Review plugin|Confidence-based scoring reduces false positives|49,158|12-04|Apache|C|[Score threshold, no task A/B](https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-review/README.md)|Plugin hooks, opt. login/key|
|<https://github.com/zhayujie/CowAgent>|Agent harness|self-evolves with memory and knowledge|48,226|12-04|MIT|C|Drop: separate harness|R, models, connected service auth|
|wshobson/agents|Agent plugins|faster problem resolution|43,225|12-02|MIT|C|[Custom judge, no control](https://github.com/wshobson/agents/blob/e66c24f24d/docs/plugins.md)|Agent permissions, provider auth|
|<https://github.com/Yeachan-Heo/oh-my-claudecode>|Orchestration|Smart model routing saves 30-50% on tokens|41,210|12-01|MIT|C|No routing A/B|Settings, agents, OAuth, opt. bot token|
|<https://github.com/musistudio/claude-code-router>|Router|Manage every agent and provider from one place.|38,481|11-21|MIT|C|Component timings|Settings, OAuth/key import, API traffic|
|<https://github.com/openai/codex-plugin-cc>|Review plugin|same quality of code review|35,701|07-08|Apache|C|No equivalence trial|Opt. Stop hook, ChatGPT login/key|
|[mksglu/context-mode](https://github.com/mksglu/context-mode/blob/593777aeab/README.md)|Context filter|median reply is 99.4% smaller than the raw output|34,811|12-04|ELv2|C|Bytes. Local v1 cost +34.6%, v2 +2.2% [study](https://github.com/mksglu/context-mode/blob/593777aeab/bench/evidence/gateway/README.md)|Opt. R, trusted hooks, shell/API traffic|
|<https://github.com/Yeachan-Heo/oh-my-codex>|Codex SDK plugin|a faster, cheaper, simpler, and more powerful SDK-based path|33,898|12-01|MIT|C|No task A/B|Hooks, Codex OAuth|
|<https://github.com/getzep/graphiti>|Memory graph|Typically sub-second latency|33,310|12-01|Apache|C|Drop: graph latency|Default OpenAI key, graph DB|
|[tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph/blob/bbdda4b9e4/README.md#benchmarks)|Code graph|about 63x (whole-corpus baseline vs graph query)|33,043|11-12|MIT|C|Whole corpus, estimated counts [study](https://github.com/tirth8205/code-review-graph/tree/bbdda4b9e4/evaluate/results)|Hooks, MCP/rules, opt. embedding key|
|[oraios/serena](https://github.com/oraios/serena/blob/ea2578fd3a/README.md)|Editing MCP|symbolic editing tools are less error-prone and much more token-efficient|31,966|12-04|GPL-3.0+ / SolidLSP MIT|C|Output −14.8%, total +15.1%, 43 read-only Codex Django pairs, competitor trial. [Serena runs]|Opt. uv bootstrap, config, edit/shell|
|<https://github.com/rohitg00/agentmemory>|Memory|every required source for 84.7%|30,763|11-30|Apache|C|Recall@5 vs 72.1%, one pass [study](https://github.com/rohitg00/agentmemory/blob/main/docs/benchmarks/2026-10-28-retrieval-evaluation.md)|Bootstrap, session hooks, opt. keys|
|<https://github.com/yamadashy/repomix>|Repo packer|Reduces token usage by ~70%|29,617|12-02|MIT|C|No paired packing trial|npx, MCP, opt. commands/scan bypass|
|<https://github.com/OthmanAdi/planning-with-files>|Planning skill|96.7 percent assertion pass rate with skill|28,363|12-04|MIT|C|Author: 29/30 vs 2/30 workflow checks, one run/task. Opus 5.5 task passes 24/30 vs 30/30 placebo (−20 pp [−37,−7]), 26/30 stock. Cost ×1.152, elapsed ×2.055 vs stock. [Skill-placebo] [study](https://github.com/OthmanAdi/planning-with-files/blob/d2ad4277f0/docs/evals.md)|Opt. npx, lifecycle hooks|
|<https://github.com/EveryInc/compound-engineering-plugin>|Workflow plugin|each unit of engineering work easier than the last|26,337|12-04|MIT|C|Topbot single-task cost ×1.05. Codex pilot ×1.42 [1.23,1.64] vs placebo, 10/arm [Topbot] [Skill-placebo]|Legacy bunx, skills, shell access|
|<https://github.com/letta-ai/letta>|Memory harness|The current source code lives in|25,650|10-18|Apache|C|Drop: moved to letta-code|Cloud account optional|
|[xerj-org/xerj](https://github.com/xerj-org/xerj/blob/95751de916/README.md)|Code retrieval|output tokens by 2.7x at the same 16/16 solve rate|23,036 / 22,769|11-29|Apache engine²|C|Injected passage, equal 16/16 solves. Runner/specs absent, model ID missing. [XERJ trials] [XERJ study]|R, MCP/rules, keys, insecure full access|
|<https://github.com/lidge-jun/opencodex>|Provider proxy|use any LLM|18,879|12-04|MIT|C|Drop: provider access|Remote Bun prerequisite, provider OAuth|
|<https://github.com/composio-community/awesome-codex-skills>|Directory|skills for automating workflows|17,508|07-26|Undetected|C|Drop: catalog|Skill copies, opt. gateway auth|
|<https://github.com/OrchestratorInc/agent-orchestrator>|Orchestration|Start merging real work.|15,461|12-04|Apache|C|Throughput unmeasured|Code-host/agent auth, opt. cloud key|
|[zilliztech/claude-context](https://github.com/zilliztech/claude-context/blob/c5326ccb8e/README.md#evaluation)|Code search|~40% token reduction|12,754|11-24|MIT|C|30 SWE cases ×3, retrieval only [study](https://github.com/zilliztech/claude-context/blob/c5326ccb8e/evaluation/README.md)|npx @latest, MCP, OpenAI/Zilliz keys|
|[trailhq/Trail-Code](https://github.com/trailhq/Trail-Code/blob/d8a59c17cf/README.md#L71)|Context map|33 of 50|11,628|11-19|MIT|C|27/50 bare, −23% tokens on common solves, one sweep [study](https://github.com/trailhq/Trail-Code/blob/d8a59c1/README.md#L342-L361)|Hooks, shell allow rule, GitHub/session auth|
|Gentleman-Programming/gentle-ai|Agent config|routing rules above came from benchmarks|9,764|12-04|MIT|C|[1 run/cell, list prices](https://github.com/Gentleman-Programming/gentle-ai)|R, shell profile, agent config|
|[repowise-dev/repowise](https://github.com/repowise-dev/repowise/blob/45df5782ce/README.md)|Code search|up to 47% faster|8,508|12-04|AGPL-3.0|C|Sonnet 4.6 time −47.2% [−69.0,−26.2%], 24 questions ×3. Added prompt sentence. [Repowise runs]|Global MCP, preapproved rewrite hook|
|<https://github.com/microsoft/TokenEconomizer>|Hooks/controller|18.4–30.9% lower mean cost|8,366|12-01|MIT|C|277 tasks ×3 seeds, per-seed raw missing [study](https://arxiv.org/html/2610.22732)|Eval bootstrap, pruning settings, opt. keys|
|<https://github.com/VoltAgent/awesome-codex-subagents>|Subagents|specialized Codex subagents|6,586|11-02|MIT|C|Drop: collection|Copies global/project agent TOMLs|
|<https://github.com/MinishLab/semble>|Code search|using ~99% fewer tokens than grep+read|6,525|12-04|MIT|C|cl100k vs simulated full reads, one pass [study](https://github.com/MinishLab/semble/tree/main/benchmarks)|uvx, MCP, local index|
|<https://github.com/eugeniughelbur/obsidian-second-brain>|Vault memory|loads your identity in ~120 tokens|5,564|12-04|MIT|C|No counter|Settings, permission bypass, OpenAI key|
|<https://github.com/basicmachines-co/basic-memory>|Memory MCP|Your AI never forgets again.|4,836|12-04|AGPL-3.0|C|No task A/B|Hooks, opt. cloud sync/keys|
|<https://github.com/zvec-ai/zvec-grep>|Search MCP|fewer tool calls, fewer tokens, and less noise|4,399|12-04|Apache|C|Cross-file Claude +10.7% tokens, outside raw missing [study](https://zenn.dev/kyopan_pan/articles/369315dee62348)|postinstall, settings/allowlist/rules, opt. keys|
|<https://github.com/sourcebot-dev/sourcebot>|Code search|search repos you haven't checked out locally|4,052|11-30|MIT|C|Drop: access|MCP, code-host auth, opt. model key|
|<https://github.com/tigerless-labs/agent-memory>|Memory|127/240 = 52.9%|4,052|11-12|MIT|C|MemCore 86/240, custom judge [study](https://github.com/tigerless-labs/agent-memory/blob/1605a1515e/experiments/results/p10-memcore.md)|Settings, Codex hook trust, API key|
|<https://github.com/letta-ai/letta-code>|Memory harness|more like people than tools|3,966|12-05|Apache|C|Harness changes too|Self-edits rules/grants, BYOK, opt. remote hosts|
|<https://github.com/Ar9av/obsidian-wiki>|Vault memory|build and maintain a digital brain|3,854|12-04|MIT|C|Drop: vault workflow|Plugin reads/writes vault, web search|
|RunMaestro/Maestro|Orchestration|compacted to a manageable size (~40k tokens or less)|3,661|12-04|AGPL-3.0|C|[190k illustrative example](https://github.com/RunMaestro/Maestro/blob/f34c40d40c/docs/context-management.md)|Opt. R/sudo, MCP/auth|
|<https://github.com/edison7009/EchoBird>|Router|priority and automatic failover|3,609|12-04|MIT|C|Drop: failover|Config and authorized accounts|
|<https://github.com/ciembor/agent-rules-books>|Rules|ready-to-use rule sets|3,433|09-10|MIT|C|Drop: templates|npx installs skills/rules|
|<https://github.com/liaohch3/claude-tap>|Trace proxy|Intercept and inspect Coding Agent API traffic|3,383|11-25|MIT|C|Drop: observability|Intercepts authenticated traffic|
|<https://github.com/alexgreensh/token-optimizer>|Context manager|Cut the tokens you waste.|3,252|12-02|PolyForm NC|C|List-price estimate|npm fetch, hooks, usage logs|
|<https://github.com/aoci-spec/aoci-code>|Code map|an index of about 300K tokens|3,212|12-04|FSL-1.1-MIT|C|One deployment|MCP config, opt. guard hooks|
|<https://github.com/cocoindex-io/cocoindex-code>|Code search|70% token savings.|3,006|11-25|Apache|C|Paired raw usage missing|MCP/hooks, opt. Compose, mounts/key|
|<https://github.com/jgravelle/jcodemunch-mcp>|Symbol search|96.3% fewer tokens per lookup|2,896|12-05|Dual-Use 1.3|C|15 cl100k lookups, one pass [study](https://github.com/jgravelle/jcodemunch-mcp/tree/main/benchmarks)|uvx/bootstrap, settings/hooks, telemetry, opt. keys|
|<https://github.com/redhat-et/ripwire>|Code search|Cut agent token costs by finding code without reading the repo|2,592|12-03|Apache|C|96% on private corpus [study](https://github.com/redhat-et/ripwire/blob/main/bench/BENCHMARK.md)|R, skills/hooks, project index|
|<https://github.com/nizos/tdd-guard>|TDD hook|ensures Claude Code follows Test-Driven Development principles|2,398|11-03|MIT|C|Hook tests only|npx @latest per event, hooks, model auth|
|<https://github.com/MemTensor/memmy-agent>|Memory service|initializes Memory without changing Codex, Claude Code, Cursor, or other agents|2,381|11-30|MIT|C|Pending: setup only|R, init edits clients, service/login|
|<https://github.com/HKUDS/TokenWise>|Context pruning|Up to 50% Token Savings|2,295|12-02|MIT|C|Target-model results unverified|Plugin hooks, Codex trust|
|<https://github.com/doobidoo/mcp-memory-service>|Memory MCP|context in 5ms|2,186|12-04|Apache|C|Recall@5 86.0% vs 80.4%, retrieval only [study](https://github.com/doobidoo/mcp-memory-service/blob/main/docs/BENCHMARKS.md)|Opt. hooks, MCP, remote OAuth|
|<https://github.com/yoanbernabeu/grepai>|Code search|Drastically reduces AI agent input tokens|1,958|10-30|MIT|C|No matched usage|R, MCP config, opt. OpenAI embeddings|
|<https://github.com/NeoLabHQ/context-engineering-kit>|Skills/plugin|produce working code in 99% of cases|1,871|08-26|GPL-3.0|C|No denominator/raw trials|npx skills, hooks, CLAUDE.md edits|
|<https://github.com/vshulcz/deja-vu>|Session memory|58% fewer tokens on repeat tasks|1,738|12-04|MIT|C|Counter/repeats unknown|R, client setup, transcripts|
|<https://github.com/hashgraph-online/awesome-codex-plugins>|Directory|curated list of awesome OpenAI Codex / ChatGPT plugins|1,647|12-04|Apache|C|Drop: catalog|Adds marketplace, per-plugin access|
|<https://github.com/michaelshimeles/rstack>|Workflow plugin|ship with before/after proof|1,600|12-04|Undetected|C|No task A/B|Skills, authenticated code-host CLI|
|<https://github.com/Houseofmvps/codesight>|Repo context|Saves thousands of tokens per conversation|1,432|07-27|MIT|C|Task denominator missing|npx generates agent rules|
|<https://github.com/Paritok-official/paritok-4b-v1>|Compression proxy|Cut input token bills from ~25% on turn one to past 85%|1,418|11-17|Apache|C|Long-session projection|Upstream keys, opt. routing edits|
|<https://github.com/kerpopule/hermes-jev-skills>|Handoff skill|recalled less than one written from the plain transcript|1,377|11-12|MIT|C|Digest 37.5% vs transcript 58.7% [study](https://github.com/kerpopule/hermes-jev-skills/blob/main/evals/compaction/results/SCORECARD-2026-09-20.md)|Skills, likely external key (inference)|
|<https://github.com/asheshgoplani/agent-deck>|Orchestration|If Agent Deck saves you time|1,356|12-04|MIT|C|Conditional, no timings|R, connection config|
|[Mibayy/token-savior](https://github.com/Mibayy/token-savior/blob/9d407c5827/README.md)|Context hooks|97.9% on tsbench at -80% tokens|1,234|12-02|MIT|C|8 tasks ×3, cost −45%, time +40%. Private harness [study](https://github.com/Mibayy/token-savior/tree/9d407c5827/benchmarks)|Merges settings, intercepts reads|
|<https://github.com/karanb192/awesome-claude-code-mods>|Directory|9,500+ Claude Code mods|1,125|12-03|CC0-1.0|C|Drop: catalog|—|
|<https://github.com/shanraisshan/codex-cli-best-practice>|Config guide|practice makes codex perfect|1,042|11-23|MIT|C|Qualitative guide|Guide, opt. config/hooks/rules|
|<https://github.com/routatic/proxy>|Failover proxy|route Claude Code requests through multiple upstream providers|985|09-21|AGPL-3.0|C|Drop: failover|Redirects client endpoint|
|<https://github.com/bgauryy/octocode>|Research MCP|in a fraction of the tokens|976|11-30|MIT|C|Schema/routing costs|npx, MCP, GitHub OAuth/token|
|<https://github.com/sno-ai/sno-station-skills>|Workflow skills|Better every day|876|12-04|Apache|C|Qualitative team workflow|R, agent hooks, vendor quota access|
|<https://github.com/bartolli/codanna>|Code search|warm-server lookups under 10 ms|765|11-22|Apache|C|Component latency|R, MCP/plugin config|
|<https://github.com/probelabs/probe>|Code search|structural search with zero setup|746|11-11|Apache|C|No task A/B|R, MCP, opt. agent login/key|
|<https://github.com/ojuschugh1/sqz>|Context compressor|24.7% average reduction across 3,003 real compressions|680|11-12|Apache¹|C|Pooled telemetry|R, settings hook|
|nadimtuhin/claude-token-optimizer|Context pruning|11,000 tokens per session|678|11-24|MIT|C|[~800 after pruning, counter unknown](https://github.com/nadimtuhin/claude-token-optimizer)|npx, rewrites CLAUDE.md|
|<https://github.com/NadirRouter/NadirClaw>|Router|Better answers at lower cost|666|11-30|PolyForm NC|C|RouterArena ranking only [study](https://github.com/RouteWorks/RouterArena/pull/112#issuecomment-4584540505)|R, opt. sudo, hooks, keys/broad OAuth|
|<https://github.com/gglucass/headroom-desktop>|Desktop proxy|cuts Claude Code and ChatGPT Codex token costs by ~50%|660|12-03|MIT|C|Paid wrapper, no matched bill verified|Self-updater, client hooks/endpoints, authed traffic|
|<https://github.com/defendend/Claude-ast-index-search>|Code search|~40-50% economy tokens|609|11-06|MIT|C|Agent usage unverified|Repo index, opt. agent integration|
|[ooples/token-optimizer-mcp](https://github.com/ooples/token-optimizer-mcp/blob/47fd0b4/README.md)|Hook/proxy|at 0.71× the cost|600|12-04|MIT|C|10 SWE pairs once. Synthetic ledger cost ×0.664 [0.630,0.697], model IDs absent [study](https://github.com/ooples/token-optimizer-mcp/blob/47fd0b4de6/bench/ledger/competitors-v1.jsonl)|R, routing/hooks, eval bypass|
|<https://github.com/sbhooley/ainativelang>|Workflow runtime|~90–95% fewer orchestration tokens|597|11-08|Apache|C|Drop: simulated workflows|MCP config|
|<https://github.com/KarpelesLab/teamclaude>|Account proxy|rotates on quota|550|12-04|MIT|C|Drop: quota rotation|Endpoint/alias, opt. MITM, OAuth/key import|
|<https://github.com/zacdcook/openclaw-billing-proxy>|Billing proxy|instead of Extra Usage|521|04-10|MIT|C|Drop: redirects billing|Reads account OAuth|
|<https://github.com/obra/episodic-memory>|Session memory|Faster problem-solving|511|11-22|MIT|C|Cost ×0.99 [0.92,1.08], speed unresolved. [Topbot]|Start hook, opt. Anthropic key|
|<https://github.com/josstei/maestro-orchestrate>|Orchestration|parallel subagents, persistent sessions|493|10-20|Apache|C|Pending: coordination|Plugin, opt. Git hook, host grants|
|<https://github.com/edouard-claude/snip>|Output filter|Reduce LLM Token Usage by 60-90%|490|12-02|MIT|C|Fixtures, counter unknown|PreToolUse hook|
|<https://github.com/karanb192/cache-tax>|Cache warmer|Keep Claude Code’s prompt cache warm during breaks|487|12-03|MIT|C|Unpaired, paid heartbeat|Remote hook, opt. settings, session auth|
|<https://github.com/cnighswonger/claude-code-cache-fix>|Cache proxy|up to 20x cost increase on resumed sessions|449|09-05|MIT|C|One warm sequence/arm [study](https://github.com/cnighswonger/claude-code-cache-fix/pull/201)|postinstall, routing, OAuth, opt. MITM|
|<https://github.com/activeing123/mcptoon>|Schema compressor|MCP tool schemas 46,808→3,303 tokens|448|12-03|Apache|C|Counter/repeats unknown|MCP/skills, opt. OAuth|
|<https://github.com/Druthulu/ProjectArchitect>|Orchestration|a token-saving system|448|12-04|?|C|Different project histories|Plugin, opt. OpenRouter key|
|<https://github.com/mutable-state-inc/ensue-skill>|Memory skill|what you learn today enriches tomorrow's reasoning|421|01-29|Undetected|C|No task A/B|Hooks capture sessions/tools, hosted key|
|<https://github.com/luohy15/y-router>|Provider proxy|enabling Claude Code to work with OpenRouter|384|01-11|MIT|C|Drop: archived proxy|Hosted proxy receives key|
|<https://github.com/yonatangross/orchestkit>|Skills/hooks|quality gates, browser safety|315|12-04|MIT|C|Classifier scores|Hooks, Codex MCP, opt. keys|
|<https://github.com/yanstd888/9routerx>|Router|20-40% token saver|302|12-04|NOASSERTION|C|Routing and compression combined|R, upstream keys/OAuth, proxy logs|
|<https://github.com/codecoradev/uteke>|Memory MCP|98.2% recall@5 on LongMemEval-S|296|12-01|Apache|C|Retrieval endpoint|R, embedding download, opt. cloud|
|<https://github.com/habit-hooks/habit-hooks>|Hooks|remove code smells 5× more effectively than traditional linters alone|295|11-19|MIT|C|Coaching vs linter prompts|Config and agent hooks|
|<https://github.com/ClickHouse/loom>|Memory MCP|what one agent learns in a session, the next agent or tool can find|280|12-05|Apache|C|Pending: continuity|Plugins, code index, opt. model keys|
|blendbunjaku/optimaizr|Usage guard|Spend fewer tokens on the same work.|259|11-23|MIT|C|[Log estimate ≤30%](https://github.com/blendbunjaku/optimaizr)|Opt. hooks/config and verification key|
|<https://github.com/pleaseai/shunt>|Router|selective, per-agent inference-layer routing proxy|257|12-02|Apache¹|C|Provider selection|Pools OAuth accounts|
|claudioemmanuel/squeez|Output filter|Token count = `chars / 4`|256|11-24|Apache|C|[−88.7% estimated](https://github.com/claudioemmanuel/squeez)|R, host hooks, AGENTS.md|
|[mralexivy/AutoMode](https://github.com/mralexivy/AutoMode/blob/a436c8e30e/README.md)|Effort router|AutoMode costs half as much as Claude Code on Opus|225|11-21|MIT|C|Model switch. Style alone +47% cost [study](https://github.com/mralexivy/AutoMode/blob/a436c8e30e/bench/results/style-check-2026-10-27-run1.json)|Unsandboxed hooks, existing login|
|<https://github.com/mbruhler/claude-orchestration>|Orchestration|Multi-agent workflow orchestration plugin|221|06-01|MIT|C|Pending: coordination|Plugin, agents use host tools|
|<https://github.com/spences10/svelte-claude-skills>|Skills/hooks|90%+ verified|218|11-14|Undetected|C|41 prompts, activation 62→93%, output ×1.88. Topbot independence unclear. [Topbot]|Prompt hook|
|<https://github.com/kevin-hs-sohn/hipocampus>|Memory|21.6x better than no memory|211|04-24|MIT|C|900 conversation questions [study](https://github.com/kevin-hs-sohn/memaware)|npx init, compaction hooks/session index|
|<https://github.com/GabrielMartinMoran/mind>|Memory|86.67% answer accuracy on OmniMemEval LongMemEval-S|207|10-27|MIT|C|No coding baseline|—|
|<https://github.com/nikolai-vysotskyi/trace-mcp>|Trace MCP|72.7% fewer input tokens|207|12-03|MIT|C|PR payloads, mismatched tokenizer|MCP/guard hooks, daemon, opt. key|
|<https://github.com/markmdev/meridian>|Context memory|less likely to lose the plot halfway through a long task|189|03-11|Undetected|C|No task A/B|R|
|<https://github.com/ringlochid/oh-my-subagents>|Orchestration|durable, accountable AI teams|182|09-14|MIT / console SUL|C|Walkthrough|Service, provider credentials|
|<https://github.com/PAIArtCom/Clipal>|Failover proxy|intelligent traffic controller|158|12-04|?|C|Drop: failover|R, endpoint config, upstream keys|
|<https://github.com/DFKHelper/token-goat>|Tool filter|Cuts AI tool costs 40–80%|151|12-04|NOASSERTION|C|Fixtures and traces, no matched task bill|Client hooks/MCP intercept file, tool reads|
|<https://github.com/mem0ai/memory-benchmarks>|Evaluation suite|measure memory recall, extraction quality, and retrieval accuracy|141|05-13|Apache|C|Drop: vendor eval|Mem0/OpenAI keys|
|<https://github.com/0xhimanshu/governor>|Budget hooks|45.5%|133|09-06|MIT|C|Mixed live/replay fixtures [study](https://github.com/0xhimanshu/governor/blob/eda8f4a884/benchmarks/v2-fixture-results-sonnet.md)|Global plugin, opt. status line|
|nassim-arifette/jevgrep|Search MCP|reduced both context usage and search time|119|11-24|MIT|C|[Builder anecdote](https://www.reddit.com/r/ClaudeCode/comments/1wlm8wr/a_jevpowered_mcp_tool_that_gives_claude_code/)|npm, MCP, key, remote eval|
|<https://github.com/sliday/tamp>|Compression proxy|52.6% fewer input tokens|101|12-01|Undetected|C|Author fixtures|R, endpoint rewrite, subscription OAuth|
|<https://github.com/5m0k3/cache-maxxing>|Cache monitor|what your next message will cost, before you send it|99|11-21|MIT|C|Display only|Settings, Haiku handoff|
|<https://github.com/ARahim3/cachebeat>|Cache warmer|reads from cache instead of paying full price|94|10-13|MIT|C|Break-even model|Stop hook, paid heartbeat|
|<https://github.com/alexzh3/codex-orchestrator>|Orchestration|9/10|91|10-16|MIT|C|Solo 8/10, unequal timeouts/models, single run [Orchestrator trials]|Codex access, Git exclude edits|
|<https://github.com/olivieropinotti/orchestrator-skill>|Orchestration|a dispatcher that never blocks|81|10-17|MIT|C|No paired timing|npx skill, subagents, ledger|
|<https://github.com/ccf/agentcairn>|Memory service|Long-term, cross-project memory for AI coding agents.|80|09-28|Apache|C|Drop: memory feature|uvx, hooks, transcript sweep, plaintext vault|
|<https://github.com/khasky/awesome-agents-md>|AGENTS.md|concise token-efficient communication|74|11-20|MIT|C|Archived, word counts|Imports rules, opt. hooks/config|
|<https://github.com/gannonh/kata>|Orchestration|dispatches parallel agent sessions|68|09-02|Per package|C|Pending: kata lineage|GitHub token or Linear key|
|hermes-labs-ai/zer0dex|Memory|91.2% average recall and 80.0% cross-reference recall|64|10-19|Apache|C|[97-case author eval](https://github.com/hermes-labs-ai/zer0dex)|—|
|<https://github.com/christiandoxa/prodex>|Router|token saving for Codex CLI and Claude Code|63|12-05|Apache|C|No matched bill verified|Imports account profiles/OAuth, keys|
|<https://github.com/Madhan230205/token-reducer>|Compressor|Cut Claude API costs by 90%+|55|05-01|MIT|C|Raw repeats missing|Agent settings|
|<https://github.com/Avazbek22/DevProjex>|Repo packer|up to 40% fewer context tokens for AI agents|51|12-04|Apache|C|1 session/task, builds vary [study](https://github.com/Avazbek22/DevProjex/blob/43b23e0dce/Docs/Benchmarks/data/sessions.csv)|npx, MCP, workspace read|
|<https://github.com/contextstream/mcp-server>|Context MCP|23/24|49|12-04|MIT|C|Internal A/B, raw unverified|R, hook, opt. cloud login/key|
|<https://github.com/smorky850612/Aurakit>|Skill/hooks|75% token savings|47|04-16|MIT|C|Catalog says ~55%, raw unverified [study](https://github.com/composio-community/awesome-codex-skills)|npx, 23 hooks per listing|
|AzozzALFiras/claude-context-optimizer|Context filter|Cut Claude Code token consumption by up to 97%|46|05-01|MIT|C|[Fixtures, chars/4](https://github.com/AzozzALFiras/claude-context-optimizer)|npx, client setup|
|<https://github.com/MarceloCaporale/codex-agent-mem>|Codex memory|an approximate 95.35% reduction|42|05-07|Apache|C|Synthetic fixtures|—|
|<https://github.com/ThomasLangbroek/frugal>|Delegation|delegated work costs ~85% less|41|11-23|MIT|C|Mixed models, delegated work only|Hooks and session logs|
|<https://github.com/ASK-Ai-Canada/ASK-Claude-Token-Optimizer>|Output filter|up to 98.9%|40|07-05|Community/commercial|C|One grep example|Pre/post-tool hooks|
|<https://github.com/hatawong/claude-recap>|Memory|never lose context across sessions or compactions|39|03-06|MIT|C|No task A/B|Settings hooks|
|[spences10/claude-code-toolkit](https://github.com/spences10/svelte-claude-skills)|Skills/hooks|Forced-eval hook + core skills|38|10-01|?|C|Bundled activation test [Topbot]|Prompt hook|
|<https://github.com/Barnett-Studios/cxpak>|Context packer|Spends CPU cycles so you don't spend tokens.|36|11-22|Apache|C|Listing, no task A/B|Repo volume mount, opt. MCP|
|<https://github.com/trailofbits/codex-config>|Codex config|reduce token spend on repeated queries|36|11-02|Undetected|C|Upstream search default|Opt. Rust bootstrap, global hooks/rules, broad reads/auth|
|<https://github.com/Haustorium12/continuity-v2>|Memory|Long-term memory layer for Claude Code|35|06-14|MIT|C|No task A/B|Hooks index session logs, proxy|
|<https://github.com/Sigillion-AI/sigillion>|Memory|skim weeks of work in a few hundred tokens|35|11-22|NOASSERTION|C|Estimate|—|
|<https://github.com/ucsandman/claude-harness>|Agent config|under a token budget|34|11-09|MIT|C|Hook probes, Agnostic-AI mirror|Settings, grants, pretrusted hooks|
|<https://github.com/d-date/retok>|Usage meter|estimate cost, and print actionable recommendations|33|07-09|MIT|C|Drop: usage meter|Fetches binary, reads usage logs|
|<https://github.com/jameskomo/config-drift-checker>|Eval suite|CI for your coding agent's instructions|33|12-04|NOASSERTION|C|Drop: measurement tool|Plugin, model calls for live evals|
|<https://github.com/shinefuer/frugent>|Cache runtime|Cost-efficient coding-agent runtime|31|10-30|MIT|C|Drop: separate harness|Local pip dev install|
|<https://github.com/Taiizor/agents-md-cookbook>|Instruction kit|reduce task success ~3% and raise cost|30|08-08|MIT|C|Studies other rulesets|Downloads AGENTS.md, opt. npx migrator|
|masondelan/selvedge|Memory lead|Long-term memory for AI-coded codebases.|28|11-30|MIT|C|[Listing, no task A/B](https://github.com/hesreallyhim/awesome-claude-code)|[Rules, pre-tool hook, opt. Git hook](https://github.com/masondelan/selvedge)|
|<https://github.com/replete/grug>|Persona skill|practical grug-based engineering takes|28|04-06|MIT|C|Drop: style, alias grug-skill|Downloads skill archive|
|<https://github.com/aileron-tech/wingbox>|Code map|2-4x cheaper, no missed files.|27|12-04|MIT|C|Coverage/cost unverified|Search hook, rules|
|<https://github.com/memtomem/memtomem>|Memory MCP|hook-free by default|26|12-05|Apache|C|Drop: setup|Opt. hooks/hosted embeddings|
|<https://github.com/wrg32786/aigent-os>|Agent harness|memory that survives|26|12-03|MIT|C|Pending: continuity|Merges settings, agents, rules|
|<https://github.com/Phelan164/codex-howto>|Codex guide|verifiable engineering workflow|25|10-27|MIT|C|Pending: guide and benchmarks|npx global skills|
|<https://github.com/bledden/claude-recall-plugin>|Session memory|recover earlier decisions|23|09-09|MIT|C|Pending: recall|Plugin reads agent history|
|julymetodiev/post-cortex|Session memory|instead of re-reading the codebase|23|11-28|MIT|C|[Builder anecdote](https://www.reddit.com/r/ClaudeAI/comments/1y0kjxk/what_claude_code_plugins_are_you_guys_using/)|[Setup, session capture, opt. service keys](https://github.com/julymetodiev/post-cortex)|
|<https://github.com/condense-chat/dense>|Compression proxy|63.8% lower estimated model cost|16|12-04|MIT|C|Offline replay, simulated cache, fees excluded [study](https://github.com/condense-chat/minmax-bench/blob/f675f3837e/runs/run-5c61ab52-8eea-4fee-97a4-5c64ee5344af/README.md)|R, client routing, hosted traffic|
|<https://github.com/mlapeter/counterparts>|Memory plugin|it keeps what matters|16|12-05|BSL 1.1|C|Pending: qualitative memory|Settings hooks, local/hosted memory|
|<https://github.com/erson/orchestration-atlas>|Directory|tools for running, coordinating, and supervising AI agents|15|12-04|Undetected|C|Drop: catalog|Opt. publishing key|
|<https://github.com/vamsiramakrishnan/straitjacket>|Context hooks|Cut wasteful token spend|15|12-04|Apache|C|3 tasks all pass, $0.67→$0.92 [study](https://github.com/vamsiramakrishnan/straitjacket/blob/main/evals/agentbench/RESULTS.md)|R, hooks persist output|
|<https://github.com/liatrio-labs/claude-code-gauntlet>|Review agents|it caught 79% of them over three runs|13|11-30|Apache|C|66 bugs, no baseline [study](https://github.com/liatrio-labs/claude-code-gauntlet/blob/87ac0e3/bench/MEASUREMENT.md)|Opt. preapproval, code-host posting|
|<https://github.com/CarlosEGuerraSilva/AGENTS.md>|AGENTS.md|reduce input and output tokens|12|06-10|MIT|C|Unmeasured template|Copies project rules|
|<https://github.com/congvmit/awesome-llm-token-reduction>|Directory|techniques, tools, and research for reducing LLM token usage|12|06-13|CC0-1.0|C|Drop: catalog|—|
|<https://github.com/Kuberwastaken/subagentmaxxing>|Delegation|~15–30× cheaper|12|07-14|MIT|C|Mixed-model estimate|Skill, CLI auth, opt. SSH|
|<https://github.com/ryu-tada/agent-operating-protocol>|Templates|templates for high-agency coding assistants|10|06-14|MIT|C|Drop: descriptive|Writes global agent rules|
|<https://github.com/midego1/claude-orchestrate>|Orchestration|frontier-quality output at a fraction of frontier cost|9|09-10|MIT|C|No matched repeats|Rules/settings, proposed shell/MCP grants|
|sara-star-quant/presence|Memory lead|Per-repo memory, outcome telemetry|9|11-26|Apache|C|[Listing, no task A/B](https://github.com/hesreallyhim/awesome-claude-code/blob/main/README.md)|[R, settings, six worktree hooks](https://github.com/sara-star-quant/presence)|
|<https://github.com/sosacrazy126/greptile-mcp>|Search MCP|AI-powered code search and querying capabilities|9|2025-09-28|MIT|C|Drop: inactive|MCP, Greptile key, repo GitHub token|
|<https://github.com/alibaizhanov/densely>|Compressor|2x–8x fewer tokens|8|08-13|MIT|C|Examples, counter unknown|Claude settings hooks|
|Kir93/scrooge-mode|Output skill|same answer, fewer tokens on every reply|8|12-04|MIT|C|[One example, 693→188](https://github.com/Kir93/scrooge-mode)|Plugins/hooks|
|<https://github.com/bvolpato/ivygrep>|Code retrieval|Context pack contains a fixed file|7|11-30|MIT|C|77% localization, 30 issues [study](https://bvolpato.github.io/ivygrep/benchmarks/evidence-dashboard.html)|R, MCP, web session token|
|<https://github.com/francescogabrieli/glyph>|Instruction compiler|compact, measurable|7|07-26|MIT|C|No paired counts|Plugin or git+pip, compiles rules|
|maheshmakvana/graphsift|Code graph|Reduce LLM API Costs by Up to 99%|7|07-26|MIT|C|[22-file CLI timing](https://github.com/maheshmakvana/graphsift)|Cross-client hooks|
|npow/kompact|Compression proxy|cuts your token bill 40-70%|7|05-14|MIT|C|[BFCL −0.5% to −3.9%, repeats unknown](https://github.com/npow/kompact)|Endpoint/API traffic (inference)|
|<https://github.com/philipppohlmann/compaction>|Compressor|validated ~48–50% less billed input on uncached API sessions|7|11-03|Apache|C|Raw usage missing|R, hooks, account|
|<https://github.com/samzong/codex-agents-local>|Codex rules|Local AGENTS.local.md overlays|7|10-05|MIT|C|Drop: config feature|Registers instruction hooks|
|<https://github.com/bengous/claude-code-plugins>|Orchestration|Parallel multi-agent orchestration for complex features|6|11-23|MIT|C|Pending: migration|Opt. hooks, rule sync, secret handling|
|<https://github.com/FlorianBruniaux/agent-router>|Router|Stop paying frontier prices for routine coding steps.|5|12-04|Apache|C|Simulations only|Native CLI credentials/grants|
|<https://github.com/halv-ai/halv>|Proxy|Cuts context tokens with a local proxy|5|12-05|Apache|C|No matched task trial verified|Redirects authed model traffic|
|<https://github.com/omar-y-abdi/furl-ctx>|Compression hook|0–54% token savings on real high-entropy content|5|10-22|Apache|C|Payload tokenizer only|Self-fetch (inference), hook|
|<https://github.com/asanabrial/leteo>|Memory MCP|long-term memory across sessions|4|12-05|MIT|C|Drop: persistence|R, lifecycle hooks|
|<https://github.com/crossben/orchestra-code>|Orchestration|one supervised interface|4|11-07|MIT|C|Pending: workflow|R, opt. prompt bypass/keys|
|<https://github.com/Edmonds-Commerce-Limited/claude-code-hooks-daemon>|Hook daemon|adding more handlers has negligible cost|4|12-04|MIT|C|No paired handler timings|R, uv bootstrap, project hooks|
|phuetz/lm-resizer|Output filter|12735 tokens to 1340|4|11-16|Apache|C|[One o200k fixture](https://github.com/phuetz/lm-resizer)|R, Rust bootstrap, hooks, opt. proxy|
|<https://github.com/robertn702/reasoning-router>|Effort router|Keep the quality. Spend less reasoning.|4|11-24|MIT|C|10 issues, 44 trials/arm, input −20.2%, no traces [study](https://github.com/robertn702/reasoning-router/blob/main/eval/results/router-consolidated-2026-09-25.md)|Codex config, keys, sends excerpts|
|<https://github.com/satyamamarpandey/ClaudeTokenSAP>|Context filter|reductions can exceed 70%|4|04-02|MIT|C|No raw runs/counter|Rules, settings, ignore file|
|<https://github.com/bgokden/reasongraph>|Memory graph|multi-hop recall with a cited chain|3|09-30|MIT|C|Drop: recall feature|Hosted service key optional|
|<https://github.com/danielchappell/scuba-stack>|Orchestration|Parallelize everything, never block the executive|3|06-15|MIT|C|No paired timing|Appends user CLAUDE.md|
|omelas-tech/brain|Memory MCP|one brain shared across Claude, Cursor, Codex and more|3|12-04|MIT|C|[Drop: sharing](https://registry.modelcontextprotocol.io/v0/servers?search=memory&limit=50)|[Global npm, MCP, opt. hosted sync](https://github.com/omelas-tech/brain)|
|st0nebridge/conPACT|Compaction hook|compact its own context|3|10-28|MIT|C|[−4.7%, unmatched periods](https://github.com/st0nebridge/conPACT)|Hooks, paid model calls|
|<https://github.com/alexandrbasis/codexops>|Codex template|quality checks run automatically|2|04-30|MIT|C|Workflow feature|Skills, agents, hooks|
|<https://github.com/CataDef/LongMemCode>|Eval suite|benchmark for code memory|2|06-01|MIT|C|Drop: instrument|Fetches corpora, runs adapters|
|<https://github.com/gannonh/kata-skills>|Orchestration|Spec-driven development framework for Claude Code.|2|02-18|MIT|C|Pending: workflow|npx installs skills|
|<https://github.com/masskrdjn/codexskills>|Agent config|preserve quality while reducing total cost or latency|2|11-09|?|C|Earlier delegations cost more|Trusted hooks, repo config|
|MinniAI-com/minnimemory-plugin|Memory MCP|-37.7% session cost|2|11-25|Apache|C|[30 questions ×3 Sonnet 5.5, per-turn raw unverified](https://minniai.com/evidence.md)|npx, rewrites memory/rules, hooks. [Setup](https://github.com/MinniAI-com/minnimemory-plugin)|
|<https://github.com/Stahldavid/sensegrep>|Search MCP|smaller, more relevant context|2|11-04|Apache|C|Qualitative retrieval cases|MCP, opt. cloud embeddings/key|
|<https://github.com/T-Celor/the-dam>|Output filter|Spend fewer tokens in Claude Code, Codex and Copilot without losing a line.|2|11-11|NOASSERTION|C|No raw repeats|Client plugins, Codex hook trust|
|<https://github.com/ucsandman/context-handoff-bundle>|Handoff|Resume yesterday's AI coding session for ~3% of the tokens|2|09-17|MIT|C|Replay of handoff context|Writes local session bundle|
|<https://github.com/zc277584121/cc-tmux-worktree-orchestration>|Orchestration|Dramatically reduce development time|2|01-29|Undetected|C|No paired timing|tmux/worktrees, opt. sudo prerequisite|
|Farhanward/winnow|Output filter|Local-first CLI output compression for Codex and Claude Code.|1|10-11|MIT|C|[One example, 3,060→37](https://github.com/Farhanward/winnow)|Opt. Claude/Codex command hooks|
|gkrtjd99/Jev_Orchestration|Routing hooks|pick a model/effort profile|1|11-30|MIT|C|[Synthetic labels, 96.7% precision](https://github.com/gkrtjd99/Jev_Orchestration)|Trusted hooks, opt. judge key|
|<https://github.com/HarryBurd33/claude-mods-for-codex>|Codex hooks|optional activity journaling|1|11-29|MIT|C|Drop: lifecycle utilities|Hook dispatcher, opt. session journal|
|<https://github.com/Holetron-lab/fleet-memory>|Memory MCP|A recall costs CPU and zero model tokens|1|08-28|MIT|C|Read path only, delivered context still billed|Self-hosted service, opt. LLM key|
|<https://github.com/nigeldaniels/codex-readguard>|Read guard|reuse unchanged reads|1|11-16|MIT|C|Unmeasured|Repo hooks/trust, AGENTS.md|
|<https://github.com/NourEldinShobier/claude-tuning>|Config bundle|uses fewer tokens and answers faster|1|11-29|MIT|C|No installed-tool A/B|R (Bun/RTK), settings, opt. key|
|<https://github.com/owgit/codex-effort-hooks>|Effort hook|Those outcomes have not been measured.|1|09-08|Undetected|C|Drop: no gain claim|Changes effort settings|
|<https://github.com/serenakeyitan/awesome-token-efficient-skills>|Directory|Claude Code skills, ranked by what they cost.|1|06-22|MIT|C|Drop: ranks skill files|—|
|<https://github.com/slashml-ai/ml-memory>|Memory MCP|sub-millisecond persistent memory|1|11-17|NOASSERTION|C|Service latency only|Hooks, hosted API key|
|<https://github.com/TensusDS/flotilla>|Orchestration|Claude Code multisession orchestration plugin|1|11-20|MIT|C|Pending: coordination|Repo settings, opt. auto-approval|
|<https://github.com/Toragonite/claude-code-orchestrator>|Orchestration|3 points with zero functional defects on either side|1|10-20|MIT|C|Orchestrators only, model judge|Rules/allowlist, multiple CLI logins|
|<https://github.com/Zubiarka8/mini-consumes-tokens>|Context packer|about 85% fewer tokens than chaining the lookups by hand|1|12-04|Apache|C|Fixture, counter unknown|R, MCP config, repo index|
|<https://github.com/2cmddev/2Cmd>|Output rules|64% less code and costs 32% less|0|12-05|MIT|C|Opus 5.5, 44 tasks ×3. Per-trial records private [study](https://github.com/2cmddev/2Cmd/blob/HEAD/benchmarks/results/2026-12-04-agentic-2cmd-0.0.6.md)|Node hooks, Codex hook trust|
|aeron2k4/astlens|Code search|Outlines use 81% fewer tokens than full source|0|12-04|Apache or MIT|C|[Bytes/4 estimate](https://github.com/aeron2k4/astlens)|R, opt. settings hook|
|<https://github.com/Allmight-456/SkillForge>|Skill memory|tomorrow's tokens cost a fraction|0|05-09|?|C|No matched agent bill verified|Provider API key, stores skill records|
|<https://github.com/atomsai/contextdb-mcp-plugin>|Memory MCP|checks that memory before a consequential|0|11-29|NOASSERTION|C|Drop: memory checks|MCP settings, project-scoped OAuth|
|<https://github.com/cassus/startup-cache-proxy>|Cache proxy|Every new session after it reuses all of that from the cache.|0|11-12|MIT|C|One case, ~35k→<1k cache writes [study](https://github.com/anthropics/claude-code/issues/98513#issuecomment-6271908660)|Downloads add-on, API traffic/endpoint|
|<https://github.com/curiohunter/hybrid-search-mcp>|Memory MCP|Questions you ask in one agent become context the other agent sees tomorrow.|0|10-26|MIT|C|Pending: continuity|Hooks/config, Q&A capture, embedding key|
|<https://github.com/garwin925-wq/codex-auto-handoff>|Handoff hook|Save task state near the context limit|0|11-18|Undetected|C|Drop: handoff|User rules, opt. hook, handoff|
|<https://github.com/greptileai/claude-plugin>|Review MCP|searching your knowledge base and coding patterns|0|12-04|MIT|C|Drop: access|Hosted MCP, Greptile OAuth|
|<https://github.com/HarzerHeribert/chorus>|Delegation|cheapest model within 90% (routine) or 75% (light)|0|12-04|MIT|C|Upstream model ranking|Spawn hook, CLI auth, opt. ranking key|
|<https://github.com/jandrescodes/baton-kit>|Delegation|keep every change verified and scoped|0|12-04|MIT|C|No control|Three hooks, all host tools|
|<https://github.com/justmytwospence/codex-cache-guard>|Cache guard|warn before a prompt would re-send|0|10-14|MIT|C|No measured saving|Hooks read Codex rollouts|
|<https://github.com/kawacode-ai/kawa.mcp>|Memory MCP|Team-aware memory for AI coding assistants|0|11-03|NOASSERTION|C|Drop: capability|npx user MCP, repo/worktree access, opt. Anthropic key|
|<https://github.com/Navi-20/handoff-claude-plugin>|Memory hook|preserves context|0|12-02|MIT|C|Pending: continuity|Compaction hook writes handoff file|
|<https://github.com/Rubilax84/codeglance>|Code navigation|outline it reads the 40 lines it needs|0|12-04|MIT|C|Hypothetical reads, mirror|Config, opt. hooks/transcript access|
|<https://github.com/Sarb0Z/colloid-swarm>|Delegation|cheapest tier that can solve and verify it|0|12-03|No repo-wide grant|C|No paired costs|Client settings, opt. keys/browser|
|<https://github.com/soulmachine/claude_code_bridge>|Agent bridge|Sends lightweight prompts instead of full file history.|0|04-05|?|C|Fork, no paired usage|Rules, opt. prompt bypass, keyring|
|<https://github.com/tj-nova-labs/claude-code-house-rules>|Guard hooks|stop hanging Bash commands|0|12-04|MIT|C|Latency/fixtures only|Opt. settings merge|
|<https://github.com/udaydeep1992/gsd-x>|Workflow config|67.5% aggregate token reduction|0|10-07|MIT|C|Benchmark scenarios, task bill unverified|npx user/project install|
|<https://github.com/verdana86/korely-memory>|Memory SDK|knows what is still true|0|11-26|MIT|C|Pending: memory freshness|Hosted trial key stored by CLI|
|<https://github.com/vssehdave/almnc>|Proxy|makes each session start with less context|0|12-04|MIT|C|No repeated task bill verified|Proxy, sandboxed settings copies|
|<https://github.com/yoonjae26/AgentBridge>|Orchestration|Does multi-agent collaboration improve software-engineering task completion|0|11-08|MIT|C|Pending: research question|Claude auth, opt. container token|
|0xcvaliente/claude-code-orchestration|Orchestration|Unavailable|?|?|?|C|[Pending: 404, possible EMBERFIELDS alias](https://github.com/0xcvaliente/claude-code-orchestration/blob/main/bench/RESULTS.md)|?|
|bengous/claude-orchestration|Orchestration|Unavailable|?|?|?|C|[Pending: 404, possible claude-code-plugins alias](https://www.claudepluginhub.com/plugins/bengous-claude-orchestration-orchestration)|?|
|Dealwatch/claude-code-orchestration-benchmark|Eval lead|Unavailable|?|?|?|C|[Drop: unavailable instrument](https://www.reddit.com/r/ClaudeAI/comments/1wp119w/i_benchmarked_claude_code_orchestration_against_a/)|?|
|gannonh/kata-orchestrator|Orchestration|Unavailable|?|?|?|C|[Pending: 404, possible kata alias](https://www.reddit.com/r/ClaudeCode/comments/1qxuf0h/kata_orchestrator_v16_now_100_agent_skills_spec/)|?|
|Gizzant/context-horizon|Cache hooks|cut task cost by 15.8%|?|?|?|C|[Forum [10.3,20.8%], repo 404](https://discuss.ai.google.dev/t/highbeam-free-open-source-cache-and-token-visibility-for-antigravity-and-claude-code/204469)|External account of hooks/config|
|itsgaldoron/multi-swarm|Orchestration|Unavailable|?|?|?|C|[Pending: 404](https://www.reddit.com/r/ClaudeCode/comments/1rp8a4p/multiswarm_plugin_run_parallel_agent_teams_with/)|?|
|pauhu/claude-codex-review|Review skill|uses Codex as MCP server for code review|?|?|?|C|[Pending: listing, repo 404](https://news.ycombinator.com/item?id=46934203)|?|

[AWS]: https://arxiv.org/html/2605.11378v1#S4.T10
[Ponytail trial]: https://blog.jetbrains.com/ai/2026/07/ponytail-skill-claude-tested/
[RTK sessions]: https://github.com/zuwasi/rtk-token-benchmark/blob/9803a55383/agents/claude_results.json
[RTK SkillsBench]: https://blog.jetbrains.com/ai/2026/07/rtk-claude-code-token-savings/
[Fixtures]: https://github.com/zuwasi/rtk-token-benchmark/blob/9803a55383/results.json
[Fixture protocol]: https://github.com/zuwasi/rtk-token-benchmark/blob/9803a55383/README.md
[Dasein]: https://github.com/daseinlabs/code-compression-bench/blob/466077f002/results/2026-07-04/summary.json
[Caveman trial]: https://blog.jetbrains.com/ai/2026/07/speak-to-ai-agents-like-cavemen-tosave-tokens/
[Skill-placebo]: https://github.com/simonether/skill-placebo
[Marginlab]: https://marginlab.ai/blog/do-mcps-improve-coding-agents-part-1/
[Chisle tests]: https://github.com/JayPokale/Chisle/blob/2f927e7bfa/docs/benchmarks.md
[Response records]: https://github.com/JayPokale/Chisle/tree/2f927e7bfa/benchmarks/results
[Agent records]: https://github.com/JayPokale/Chisle/tree/2f927e7bfa/benchmarks/agentic/raw-314
[Effort protocol]: https://github.com/HeyCubit/effortless/blob/e5c590dfd9/bench/RESULTS.md
[Effort trials]: https://github.com/HeyCubit/effortless/blob/e5c590dfd9/bench/results/agentic-2026-10-10.json
[XERJ study]: https://github.com/xerj-org/xerj/blob/95751de916/docs/case-studies/reference-coding/CASE_STUDY.md
[XERJ trials]: https://github.com/xerj-org/xerj/blob/41270fc94f/docs/case-studies/reference-coding/data/results-multilang-final.json
[Rubi protocol]: https://github.com/YURIBEDRAN/rubi/tree/6780b453a1/bench
[Rubi CSV]: https://huggingface.co/datasets/YuriBedran/rubi-benchmark/resolve/main/rodada-2-leitura.csv
[Serena runs]: https://github.com/repowise-dev/repowise-bench/blob/0fb3c03aab/results/bakeoff_2026_08/rung9/layerb_codex_rung9_django/swe_qa.jsonl
[Repowise runs]: https://github.com/repowise-dev/repowise-bench/tree/results/per-model-2026-11
[GitNexus trials]: https://github.com/abhigyanpatwari/GitNexus/blob/main/eval/workflow_bench/measurement-2026-10-24.json
[Outside GitNexus test]: https://github.com/100yenadmin/gitnexus-agent-bench-1.6.12
[MemDev]: https://arxiv.org/html/2610.27524v1
[Topbot]: https://topbot.fyi/repositories
[Orchestrator trials]: https://github.com/alexzh3/codex-orchestrator/blob/14aeca1/docs/benchmarks.md
[Cache review]: https://api.imd.fun/artifacts/53a334cab38fdf4d5f49943b114435817fe13e61da043e753b7cccefb19d595c
[Routing review]: https://api.imd.fun/artifacts/b84e7a6491a02a87fa9c10fe54eb13f50cbc0726e022a3fcd4833e53869f22f1
[Inventory A]: https://api.imd.fun/artifacts/d2578229b70caeacf46ddbf3276da95faae19a05869dd289d15a87d64a0e75b4
[Inventory B]: https://api.imd.fun/artifacts/6f216bb4fee784ecfbd067d88e67998a23949f0572816517ea9ad0b64daa3ac3
