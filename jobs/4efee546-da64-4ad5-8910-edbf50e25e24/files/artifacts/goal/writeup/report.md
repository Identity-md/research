# D.S.I. | Open language models, December 2026

## 1. Pick by job and machine

**21 December 2026. Start with Qwen4 on a 64 GB machine.** On a 32 GB PC, start with Qwen3.8 for reasoning and German. For a small CPU server that only needs to choose tools, try LFM3 after checking its revenue clause. For short replies, test with thinking off before buying faster hardware. In the [shared test](#scores), even the broadest pick lost both writing tasks twice when reasoning filled the answer budget.

**How to read this page.** Effort **1** means one Ollama command or LM Studio download, **2** an afternoon tuning llama.cpp, MLX or a specialist pipeline, **3** multi-GPU serving or equivalent operations work. In the first table, dollar amounts are the lowest observed **hosted output** prices per million tokens for the named checkpoint or alias, excluding input. Local users pay for equipment and electricity instead. See [prices and conditions](#cost), including the closed reference of $40/M output. A dash means unknown. A dagger marks a mapped alternative outside the twelve-model shortlist, with no D.S.I. trial. Recommendations are editorial.

| Job | First choice · effort · $/M | Runner-up · effort · $/M | Deciding evidence |
|---|---|---|---|
| Code and small agent edits | [Qwen4](#g1) · 2 · 0.144 | [Muse](#g2) low · 2 · 1.20 | Qwen4 passed all three once. Muse needed reduced effort for the two-file change. |
| Tool calls and routing | Qwen4 · 1 · 0.144 | [LFM3](#g5) · 1 · 0.20 | Both perfect twice on first actions. No unattended workflow tested. |
| Reasoning and maths | [Qwen3.8](#g3) · 1 · 1.05 | Qwen4 · 1 · 0.144 | All three twice vs one timeout. |
| Chat and constrained writing | Muse low · 2 · 1.20 | Qwen3.8 off · 2 · 1.05 | Both passed both amended prompts. Low confidence for free prose. |
| German and other European languages | Qwen3.8 · 2 · 1.05 | Qwen4 · 1 · 0.144 | External German validation vs stronger default German and French task coverage. |
| Long documents and grounded answers | Qwen4 · 2 · 0.144 | Qwen3.8 · 2 · 1.05 | Both cite and abstain. Only Qwen4 solved the long correction, late. |
| Vision | Qwen4 · 1 · 0.144 | Muse · 2 · 1.20 | Chart and stock table vs chart only at defaults. |
| Small on-device | LFM3 · 1 · 0.20 | [Gemma E4B](#g4) · 1 · — | Footprint and tools vs multimodal input and permissive terms. |
| Embeddings | [Harrier 0.6B](#r1) · 2 · — | [EmbeddingGemma 2†](https://huggingface.co/google/embeddinggemma-2) · 1 · — | Text search vs multimodal indexing. |
| Reranking | [Nemotron 3.5](#r2) · 3 · — | [Qwen3-VL Reranker 8B†](https://huggingface.co/Qwen/Qwen3-VL-Reranker-8B) · 3 · — | Nine observed first places vs a second multimodal implementation. |
| Transcription | [Cohere Transcribe 2](#s1) · 2 · $0.09/audio h | [Qwen3-ASR 1.7B†](https://huggingface.co/Qwen/Qwen3-ASR-1.7B) · 2 · — | German board result vs broader language selection. |
| Speech synthesis | [ZONOS3-Mini](#s2) · 2 · — | [Qwen3-TTS CustomVoice†](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) · 2 · — | German round trip vs preset voices. |

| Local hardware | Start here · effort | Runner-up · effort | Example US outlay or rent |
|---|---|---|---|
| CPU only, 8–16 GB | LFM3 Q4 · 1 | Gemma Q4 text at 16 · 2 | $385 board |
| PC, 32–64 GB | Qwen3.8 Q4 at 32 · 2 | Qwen4 Q4 at 64 · 2 | $2,199.99 for 64 |
| Apple Silicon, 16–128 GB | Gemma Q4 at 16, Qwen4 at 64 · 1 | Qwen3.8 at 32+, [Nano](#g8) at 128 · 2 | $1,149 to $5,099 examples |
| One GPU, 8–32 GB | Gemma Q4 at 8–16, Qwen4 with host RAM at 24+ · 2 | LFM3 at 8, Qwen3.8 Q4 at 24+ · 2 | $889 or $6,799.99 card only |
| Two to four GPUs | Qwen4 split · 2 | Qwen3.8 FP8 · 3 | $13,599.98 for two 5090 cards |
| Datacenter, 80 GB+ per GPU | Qwen3.8 BF16 on one · 3 | Nano mixed on a compatible node · 3 | $4.39/H100 SXM hour |

For a much larger service, compare [Kimi](#g6) for complex agents with [DeepSeek](#g7) for low per-token cost. Both and Nano have **zero D.S.I. quality runs**. Try a hosted evaluation before sizing a cluster. The [hardware evidence](#speed) distinguishes cold starts, single streams and throughput under load.

<a id="cards"></a>

## 2. Twelve model cards

**Evidence key for the whole guide.** **T** = tested by this goal on hosted routes, including measured coverage and inspection of replies. **I** = independent of the model maker, including evaluators, third-party measurements, conversions and retail listings. **M** = maker-reported specifications, claims, files and terms. **Calc** = arithmetic on the indicated evidence, never a measured peak or a bill. Runtime documentation and commercial quotes are documentary, from the named publisher. The opening tables inherit the T evidence on each card, I/M price labels in §5 and Calc sizing here. Years omitted from dates mean 2026. Where publication dates are unavailable, the following dates are **observation dates** for every linked claim in that group.

- General cards and runtime checks use `b14-local` and `b14-large` on 20 Dec, specialists `b14-special` on 21 Dec, with release mapping from `root-1-01` on 20 Dec. The † backups are from the 20 Dec release map. EmbeddingGemma 2 was released in September and the three Qwen specialists in January. They fill gaps where the shortlist has only one model for a task. These alternatives are for comparison only.
- M benchmark numbers are from the linked cards or launch material as read on those dates. I benchmark numbers are from the linked evaluator on the same dates unless dated separately. **AA** is Artificial Analysis, an independent tester often running maker APIs. Some makers quote AA itself, so equality then verifies a citation only. Public tests can enter training or tuning. Terminal-Bench (TB) depends on the agent harness, HLE-Diamond draws on a public pool and tiny science sets are noisy. No decontamination audit was possible. Compare like versions only.
- **Runtime rows** on each card reflect support evidence at that snapshot. A catalogue entry or merged implementation is weaker evidence than a run. “Partial” includes branches, wrappers and unverified conversions. “Unknown” means no verified local path. Cloud tags never count as local. Image, video, audio, tools and speculative decoding each need separate checks. Only the named [hosted routes](#scores) were exercised here.
- **Memory tables** use `b09-local`, `b09-large` and `b10-companions`, 20–21 Dec. Each row links its revision and sums actual file bytes once. Native files are M, community files I. The last two columns are **Calc totals in GiB**, including weights plus state at batch one and 8,192 or 32,768 total cached tokens, unless specified. 1 GiB = 2³⁰ bytes. KV uses two bytes per scalar. For ordinary attention, bytes = 2 × layers × positions × KV heads × head width × 2. The cards use the actual mixture of global, windowed, compressed and recurrent layers. T below in formulas means cached positions.
- Full bundle accounting includes projectors and the Qwen GGUF multi-token prediction (MTP) sidecar even when disabled. Native shards include embedded modules. No separate draft cache, transient prefill, parallel slots, execution graphs, OS or application memory. Memory mapping may leave pages cold. Runtime repacking can inflate allocations. File plus state is a planning baseline under full residency. Leave headroom and measure peak resident RAM and VRAM separately. **No independent peak matched the entire bundle at both lengths.** File labels describe quantisation families, often mixed. At write-up the 308 included file sizes were rechecked against 26 pinned Hub revisions and all 80 two-scenario sums below recalculated. Hosted trial files differ from many planning rows.
- **I speed** on the cards is prompt processing / generation in tokens per second unless specified, selected from [§4](#speed) with its linked settings and dates. Specialist units stay separate. All T scores below refer to [§3](#scores), 20–21 Dec. No hosted response time is used for local throughput.

<a id="g1"></a>

### G1 · Qwen4-35B-A3B — broadest local pick

**M** Alibaba Qwen, [4 Dec launch][q4blog], [7 Dec MTP refresh][q4card]. Text and image input. 35B main model, 3B active per card, approximately 3.8B active per release post. Additional 20B n-gram table and 2B MTP. [Stored count][q4api] 56.823B. [Native positions][q4cfg] 1,048,576. [Apache 2.0][q4lic], commercial use allowed.

**T** 18/21 then 21/21 measured. Tool and European tasks each 6/6 twice. Code fell from 6/6 to 2/6, with two cutoffs. Vision 4/4 on the complete run. The longest correct answer missed the deadline. **I speed** [64 GB EVO-X2][l1], Vulkan Q4, 4 Dec, 1,043.19 / 51.58.

**M vs I, 20 Dec.** [Card results chart][q4readme] vs [AA][aa_q4] give TB 4.1 21.2 vs 21.2 and FrontierCode 2.0 16.1 vs 16.06, both consistent with reusing AA. AutomationBench-AA 57.9 vs 49.11 is unresolved. Maker scores follow the 20 Dec audit transcription. The embedded image could not be fetched again during the write-up. DeepSWE 1.1 61.8 remains M only. Public coding suites reward particular harnesses. Choose it for structured tasks and mixed documents. Neither the short edits nor the 30,008-word fixture establish autonomous coding or full-window recall.

**Runtimes.** [llama.cpp][lcpp_q4] text, with image responses on the tested builds. [Ollama][ol_q4] and [LM Studio][lms_q4] list vision. [MLX][mlxlm_q4img] partial branch. [vLLM][vllm_q4] nightly 0.36.0+ and [SGLang][sgl_q4] multimodal recipes. The 21.50 GB LM Studio listing and 37 GB Ollama tag cannot both describe the bundle below.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][qwen4_gguf] | 34,599,221,344 | 32.223 | 32.480 | 33.066 |
| [Q8_0][qwen4_gguf] | 51,624,966,240 | 48.079 | 48.336 | 48.922 |
| [BF16][qwen4_metadata] | 113,646,722,552 | 105.842 | 106.063 | 106.547 |

**Calc check.** GGUF includes a Q8 projector, matching Q4 or Q8 MTP and IQ4_NL table even on Q8. The Q4 name covers Q4_K experts and higher precision elsewhere. [Layout][llama_layout] uses 20,480T bytes of full KV plus 5,120T index keys and 66,158,592 fixed bytes. [Native][tf_qwen4] pools index keys differently. Turning off MTP without loading its sidecar reduces Q4 at 8k to 31.47 GiB. **I** [Kingy, 7 Dec][kingy] measured 20.1 GiB peak VRAM plus 11.5 GB host weights on RTX 4090 with IQ4_XS and 49,152 context, a different split and file.

<a id="g2"></a>

### G2 · Muse Glimmer 1.5 30B — lower reasoning effort for prose

**M** Meta [Muse-Glimmer-1.5-30B][g37page], December, **I** [AA dates it 18 Dec][g3]. Dense, about 29.6B including vision, [29.777B stored][g26]. No separate per-token count disclosed. [1,048,576 positions][g39], text, images and video. Apache 2.0 plus a [usage policy][g38], no stated revenue cap.

**T** 17/21 and 19/21. Tools 6/6 twice, reasoning 6/6 on repeat. Default xhigh exhausted many short budgets. On a single low-effort supplement with extra budget, code 6/6 and writing 4/4. **I speed** [dual RTX 3090, 18 Dec][v15], Q4_K with draft model, 1,652 / 231 for the first reported prompt/code probes and 1,647 / 215 on repeat. Prose decode 88 both times.

**M vs I, 20 Dec.** [Meta][g37page] vs [AA][g3] TB 4.1 34.9 vs 34.8, HLE-Diamond 24.7 both, AutomationBench 65.0 vs 54.7. DeepSWE 1.1 74.1 lacks a matching check. Index 34 on v5.0.2 and 31.0 on v5.1 are different tests. Public prompts and evaluator reuse limit independence. Good at first actions, worth tuning for writing. The 24 GB claim depends on which projector, quant and cache you load.

**Runtimes.** [llama.cpp][g9] image/video implementation, [Ollama][g52] text and image, [LM Studio][g48] local listing. [MLX][g12] partial, [vLLM][g23] draft in the audit, [SGLang][g18] text with [vision work][g19] separate. Check [Meta's setup][g36] for its own smaller Q4_K package.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][m18] | 23,099,022,432 | 21.513 | 21.690 | 21.995 |
| [Q8_0][m18] | 33,465,769,056 | 31.167 | 31.345 | 31.650 |
| [native BF16][m14] | 59,553,432,752 | 55.463 | 55.641 | 55.946 |

**Calc check.** BF16 projector with GGUF. [Configuration][g39] accounts for 13 global and 39 windowed layers, 1,024 × (13T + 39 × min(T, 2,048)) bytes. Without eviction native at 32k grows to 57.09 GiB. **I** [vLLM recipe, 20 Dec][recipeG2] lists 59.6 GB on DGX Spark, consistent with native file size alone. No matching Q4 peak.

<a id="g3"></a>

### G3 · Qwen3.8-27B — maths and German on a mid-size PC

**M** [Alibaba Qwen][q38readmepage], **I** [AA 14 Aug][aa_q38], [EuroEval][ee_de_page] dates it 13 Aug. Dense 27B, [27.781B stored][q38api] including vision and MTP. No separate active count. [262,144 native positions][q38cfg]. A claimed extension to one million was untested. Apache 2.0, commercial use allowed.

**T** 18/19 text measured in each item. Maths 6/6 twice. A repeat calendar request elicited a clarification despite a reference date. European tasks 2/6 twice before tuning. In the supplement both failed language tasks passed. **I speed** [Mac mini M4 Pro 24 GB, 18 Aug][l10], Q4_K_M, 96.8 / 11.4.

**M vs I, 20 Dec.** [Card][q38readme] vs [AA xhigh][aa_q38] TB 2.1 73.0 vs 79.78, GPQA Diamond 89.2 vs 90.51 and HLE 30.8 vs 33.92. Harnesses and judges differ. SWE-bench Pro 61.7 uses a maker-corrected set. Shared test material and corrections limit generalisation. **I** [EuroEval German, 11 Dec][ee_de_page] rank 3, average rank score 1.75 ± 0.30, lower better. The [validation data][ee_de] also record 39 GermEval and 13 Scala-DE failures. Prefer it for German after testing the actual template. The independent result carries more weight for breadth than a single email.

**Runtimes.** [llama.cpp family][lcpp_q38flash] text on our route, projector absent. [Ollama][ol_q38], [LM Studio][lms_q38], [MLX conversions][l3], [vLLM 0.17.0+][vllm_q38] and [SGLang][sgl_q38]. Use a vision-capable build for images. The separate BF16 demo changed sampling.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][qwen38_gguf] | 21,713,197,920 | 20.222 | 20.868 | 22.368 |
| [Q8_0][qwen38_gguf] | 32,389,012,320 | 30.165 | 30.811 | 32.311 |
| [BF16][qwen38_metadata] | 55,563,006,776 | 51.747 | 52.391 | 53.891 |

**Calc check.** Q8 projector and matching Q4 or Q8 MTP on GGUF. [Sixteen full layers][tf_qwen38] cost 65,536T bytes plus 48 recurrent layers with 144 MiB matrix state and 5.625 MiB GGUF convolution history. **I** [24 Oct M3 Pro plan][devtool] 19.51 / 21.15 GB at 8k / 32k for an older Q4 core, estimated allocations only. [RTX PRO 6000 96 GB, 26 Aug][qwen38_bf16_report] reported 52.46 GB weights and a separate 31.65 GB preallocated FP8 KV pool. [Kingy, 14 Dec][kingy] saw a 24 GB Mac mini fail at 49,152 with 4-bit. Allow for long prompts and parallelism.

<a id="g4"></a>

### G4 · Gemma 4 E4B-it — compact multimodal option

**M** Google DeepMind [2 Apr][g4blog], **I** [AA 3 Apr][aa_g4]. [Card][g4readmepage] 8B including embeddings, 4.5B effective, [7.996B stored][g4api]. Effective size is a compute description. [131,072 positions][g4cfg], text, images and audio depending on build. [Apache 2.0][g4lic] with commercial use.

**T** 12/21 then just 2/21 measured. Passed C1 once and translated the lease. Both first-pass image tasks scored zero. The supplemental chart got the month but missed the total. **I speed** [N150 with UHD iGPU, 3 May][l25], Q4 Vulkan, 23.3 / 3.9. [Raspberry Pi 5 16 GB CPU, 18 Oct][pi], Q4, 14.8 / 3.5 and 7,433 MiB peak at 4k.

**M vs I, 20 Dec.** [Google][g4readme] vs [AA reasoning][aa_g4] GPQA Diamond 58.6 vs 57.58 and MMMU-Pro 52.6 vs 51.39. Tau2 42.2 vs 20.76 warrants a tool test on your domain. Domain mixes and public evaluation sets weaken comparisons. **I** [EuroEval German, 11 Dec][ee_de_page] rank 6, 2.44 ± 0.31, no recorded failures. Credible small-language option, weak evidence for exact visual extraction. The maker template has thinking off while the tested server spent tokens thinking.

**Runtimes.** [llama.cpp][lcpp_g4] text and image, audio unresolved at initial merge. [Ollama][ol_g4], [LM Studio and MLX files][lms_g4], [vLLM][vllm_g4src] and [SGLang including audio][sgl_g4]. Select E4B-it specifically.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][gemma_gguf] | 6,396,722,144 | 5.957 | 6.102 | 6.477 |
| [Q8_0][gemma_gguf] | 9,022,794,720 | 8.403 | 8.548 | 8.923 |
| [BF16][gemma_metadata] | 15,992,595,884 | 14.894 | 15.039 | 15.414 |

**Calc check.** BF16 projector on GGUF. [Shared layers][tf_gemma] leave 4 global and 20 local caches, 16,384T + 40,960 × min(T,512) bytes. **I** [TurinTech, 20–23 Oct][artemis], another converter, reported **7.0 vs 15.4 GiB peak RSS** with prompt caching off vs default on Ryzen 9 5900X, llama.cpp b11617, 8k context on short tasks. Calc for the same Q4 text file without projector is 5.18 GiB. This is why even 8 GB text use is conditional.

<a id="g5"></a>

### G5 · LFM3-1.7B — narrow tools on a small CPU

**M** Liquid AI [27 Oct][lfmblog]. [Dense text model][lfmreadmepage], 1.73B, [1.729B stored][lfmapi], separate active count undisclosed. [262,144 positions][lfmcfg]. [LFM Open License v1.0][lfmlic], conditional commercial rights at the $10M revenue threshold.

**T** 18/19 and 16/19 measured after earlier access failures. Each scored 6/6 on tool tasks, zero on all other measured default tasks. It returned the correct fraction in the wrong notation. The off-mode supplement still failed both writing tasks. **I speed** [2 vCPU Neoverse N1, 12 GB, 2 Dec][l11], Q4_K_M 30.48 / 12.75. Use tightly scoped actions with schema validation.

**M vs I, 20 Dec.** [Liquid][lfmreadme] reports BFCL v4 71.39 and IFEval 96.66 without a comparable independent rerun. Omniscience accuracy 7.07% vs [AA][aa_lfm] 6.63%. AutomationBench 41.29 vs 5.85 differs by split and metric. Public format tests invite tuning. Three exact first actions say little about recovery after tool errors.

**Runtimes.** [llama.cpp][lcpp_lfm], [Ollama][ol_lfm], [MLX merge 16 Dec][mlxlm_lfm], [vLLM][vllm_lfmsrc], [SGLang][sgl_lfmsrc]. [LM Studio][lms_lfm] exact 1.7B support unverified, VL 2B is a different model.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][lfm_gguf] | 1,099,627,808 | 1.024 | 1.121 | 1.402 |
| [Q8_0][lfm_gguf] | 1,846,238,496 | 1.719 | 1.816 | 2.097 |
| [BF16][lfm_metadata] | 3,457,635,448 | 3.220 | 3.317 | 3.598 |

**Calc check.** [Six global and five sliding layers][lfm_code] take 12,288T + 10,240 × min(T,256) bytes, plus convolution history for 13 layers. **I** [WumboLabs, 28 Nov][wumbo] sampled 2.82 GiB VRAM at a run boundary on Radeon AI PRO R9700 with the same Q8_0 file at 16k, vs Calc 1.91 GiB. It did not measure peak. The tested QAD file is separate.

<a id="g6"></a>

### G6 · Kimi K3.1 Pro — cluster-scale agent candidate

**M** Moonshot AI [Kimi-K3.1-Pro][g45page], 2.8T total, 104B active, [1,048,576 positions][g46], multimodal. **I** [AA][g1] dates service release 23 Oct. [Hub creation][g28] 2 Nov is a proxy for the weights, first public day uncertain. [Modified MIT][g44] with service-provider and product-branding conditions.

**T none.** No eligible guest route. **I speed** [Argonaut, 6 Nov][arg], RTX PRO 6000 96 GB with SSD streaming, 10.6 at 270 prompt tokens and 1.93–1.96 decode. [Hyperflare deployment][flare], read 21 Dec, sixteen such cards, 4,716.8 prefill at 7,517 tokens and 149.87 single-request Rust decode in separate probes. The [24 Nov TokenSpeed report][v18] on eight MI355X uses synthetic speculative acceptance. It cannot establish production decode performance.

**M vs I, 20 Dec.** [Moonshot][g45] TB 4.0 65.7 vs [AA][g1] 67.2, MMMU-Pro 84.1 vs 83.9, AutomationBench-AA 73.3 vs 73.2. TB-Science 38.1 vs 34.3 and HLE-Diamond 39.4 vs 37.3 temper that agreement. AA also reports TB 4.1 68.2 and Index v5.1 43.1. Max-effort Claude Code and AA harnesses differ, and roughly 105 science problems make a few errors material. Strong published agent evidence among the large options, with no local replication.

**Runtimes.** [llama.cpp text][g5] and [vision][g6] merged. [Ollama][g50] and [LM Studio][g48] cloud only in the audit. [MLX][g11] partial. [vLLM][g21] and [SGLang][g45page] documented. Check video support separately.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Native MXFP4 mix][m11] | 1,561,293,160,568 | 1454.068 | 1454.758 | 1455.532 |
| 8-bit unavailable | — | — | — | — |
| 16-bit unavailable | — | — | — | — |

**Calc check.** The 96 native shards contain MXFP4, BF16 and F32. [Compressed attention][g46] stores 24 × 704 × 2T bytes plus 69 layers of recurrent matrices and short convolution history, about 0.433 GiB fixed. No qualifying 8- or 16-bit bundle found. **I** [18 Dec vLLM deployment][recipeG6] uses eight-way tensor parallelism on MI355X or B300. Eight 180 GB cards provide 1,440 GB decimal, already below the 1,561 GB file sum before allocation.

<a id="g7"></a>

### G7 · DeepSeek V4.1 Flash 1214 — low hosted cost, large local table

**M** DeepSeek [14 Dec update][g34page], multimodal, [1,048,576 positions][g35], MIT for code and weights. **I** [NVIDIA family description, 16 Sep](https://huggingface.co/nvidia/DeepSeek-V4.1-Flash-NVFP4/blob/main/README.md) gives a 552B backbone plus 196B Engram, 8B active on prefill and 16B on decode. [AA][g0] lists 552B/16B. The 1214 card does not restate the counts. [Hub inventory][g25] of 763.205B stored elements includes packed data. A single verified logical total for this build is unresolved.

**T none.** Sign-in required. **I speed** [16 Dec, two A100 40 GB and CPU][v19], extreme UD-IQ1_S, prompt 42.5 cold and 293.3–392.0 warm, decode 13.47–14.31. No comparison with normal Q4 quality is justified.

**M vs I, 20 Dec.** [DeepSeek][g34] TB 4.1 61.1 vs [AA][g0] 53.0, TB-Science 46.5 vs 30.5. AA Index v5.1 37.7 at max effort. A public harness change can move both scores. The maker's 83.3 OSWorld result uses a selected 82-task subset and THU-ResearchMath 65.7 lacks an open replication. A strong price candidate, with insufficient evidence for parity with Kimi.

**Runtimes.** [llama.cpp text][g4] with [conversion restrictions][g47] on MXFP8. [Ollama][g49] has a large local MLX tag amid cloud tags. [LM Studio][g48] cloud only. [MLX][g10], [vLLM][g20], [SGLang][g16] family support. Verify the exact 1214 revision and image path.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][m14more] | 445,865,873,248 | 415.245 | 415.274 | 415.348 |
| [Q8_0][m12u] | 515,493,155,782 | 480.090 | 480.120 | 480.193 |
| 16-bit unavailable | — | — | — | — |
| [native FP8][m12] | 510,296,712,944 | 475.251 | 475.280 | 475.354 |
| [UD-Q4_K_XL][m12u] | 507,823,969,158 | 472.948 | 472.977 | 473.051 |
| [‘BF16’ mix][m12u] | 699,818,639,782 | 651.757 | 651.786 | 651.860 |

**Calc check.** First Q4 is merve with F16 projector, internal table type unverified. Unsloth Q4 and Q8 include a Q8 Engram and BF16 projector. “BF16” covers the table without establishing all-16-bit weights. Native uses FP8 and MXFP4 experts. [Cache layout][g35] has 40 local windows of 128 × 512 half-precision entries, compressed latents and index keys for 3 × floor(T/2) + T rows, compressor tails and token history. **I** [vLLM, 16 Dec][recipeG7] lists roughly 511 GB disk but benchmarks 0909. The 47.2 GiB per rank there covers Engram only at TP4.

<a id="g8"></a>

### G8 · NemoChonk Nano 95B A7B Preview — check licence and engine first

**M** Mistral AI with NVIDIA, [17 Dec preview][g41page], served under the Mistral 5 Nano name. 95.2B total, 6.7B active per maker, [1,048,576 positions][g43], vision dependent on backend. The [shard index][g42] gives bytes without an independent logical count. [Modified MIT][g40b] limits service businesses and large groups.

**T none.** No eligible guest demo. **I speed** [M4 Max 128 GB, 17 Dec][l21], experimental MLX mix, 589.52 cold or 912.65 warm at 4k, 58.39 median decode. [Four RTX 3090, 18 Dec][v16], patched vLLM, 4,343 at 10k and 139.6 narrative decode.

**M vs I, 20 Dec.** [Mistral][g41] quotes [AA][g2]. TB 4.1 32.8, science 18.1, HLE-Diamond 24.6 and FrontierCode 2.0 28.2 match that source exactly. AutomationBench-AA 70.2 vs 75.2 differs. Keep Index 35.7 v5.0.2 separate from 33.3 v5.1. Public tasks and shared scoring make the launch claims less informative than a customer-specific trial. The preview may change.

**Runtimes.** [llama.cpp][g7] with [MTP][g8], [Ollama][g51] text, [LM Studio][g48] local listing with unverified images. [MLX][g13] branch and [SGLang][g17] partial. [vLLM][g22] text, [Mistral fork][g41page] for its image example.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [UD-Q4_K_XL][m13u] | 56,758,324,128 | 52.860 | 52.991 | 53.226 |
| [UD-Q8_K_XL][m13u] | 61,400,239,008 | 57.183 | 57.314 | 57.549 |
| 16-bit unavailable | — | — | — | — |
| [native FP8 E4M3][m13] | 63,290,582,542 | 58.944 | 59.075 | 59.309 |
| [‘BF16’ mix][m12more] | 63,272,881,888 | 58.927 | 59.059 | 59.293 |

**Calc check.** Native uses FP8 and MXFP4 routed experts. GGUF includes a BF16 projector. The “BF16” core of about 59.9 GB is far too small for 95.2B uniform 16-bit parameters. [Eight attention layers][g43] cost 10,240T bytes with index keys, plus 32 recurrent layers with padded state and history. **I** [vLLM, 18 Dec][recipeG8] observed 31.3 GiB weights per B300 on two cards vs ideal Calc 29.47 GiB each. M singles out one H100/H200. The recipe suggests two H100s. Treat one 80 GB card as an experiment until memory, kernels and parallel requests are checked.

<a id="r1"></a>

### R1 · Harrier OSS v1 0.6B — inexpensive first-stage retrieval

**M** [Microsoft][sm00page], [Hub created 30 Mar][sm02], [MTEB profile][sh] lists 27 Mar. Dense 596,049,920 stored, active count unspecified by maker, 440M active per board. [32,768 input tokens][sm01] including instructions, 1,024-dimensional output. MIT, commercial use allowed.

**T** Recall@1 0.800 and mean reciprocal rank (MRR) 0.900 twice through one modified route. Keep two or more candidates when queries cross languages. **I speed** unavailable. The [converter][sq3] gives thread count without processor model and synthetic generation would not measure indexing.

**M vs I.** [Microsoft, 30 Mar][sm00] reports multilingual MTEB v2 69 with task prompts. No independent aggregate confirmed. [ShadowRock, 18 Aug][sq4] ran BF16 in vLLM on RTX 5070 Ti, SciFact and NFCorpus nDCG@10 0.72841 and 0.32494, against [SciFact][ssc] 0.7626 and [NFCorpus][snf] 0.37231 submissions of 21 Oct. Different prompts, snapshots and possible exposure to benchmark tasks matter. A hosted leaderboard can contain maker submissions.

**Runtimes.** [llama.cpp][sq3], [community Ollama][sol], [MLX conversion][sq0] partial and [vLLM][sq4]. LM Studio and SGLang exact local path unknown. Check last-token pooling, normalisation and prefixes before building an index.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][m25a] | 396,705,600 | 0.369 | 0.385 | 0.432 |
| [Q8_0][m25a] | 639,447,872 | 0.596 | 0.611 | 0.658 |
| [BF16][m20] | 1,192,133,232 | 1.110 | 1.126 | 1.173 |

**Calc check.** One FP16 hidden matrix of 2 × 1,024T bytes, no persistent generation KV. A materialised attention matrix could add 2 / 32 GiB. [Converter, 1 Apr][sq3] benchmark sizes of 372.65 / 604.15 MiB for Q4 / Q8 are below the actual files' 378.33 / 609.83 MiB. No independent peak.

<a id="r2"></a>

### R2 · Nemotron 3.5 Rerank 8B BF16 — score a small candidate list

**M** [NVIDIA, 20 Oct][sm10page], dense 8,381,159,424 stored, no maker active count, [MTEB][sn] reports 7.8B active. Text queries against text, page images or both. Use the 32,768 combined-token limit despite [262,144 positions in config][sm11]. [OpenMDW 1.1][smd], commercial with notice requirements.

**T** Correct item first for each of nine distinct queries tested once. No full metric or replicated query. **I speed** [NetProjects, updated 26 Nov][snm], M5 Max 128 GB, MLX 8-bit text, 4.93–5.56 pairs/s at 513 tokens and 0.55 at 4,097. Limit the candidate count for long pages.

**M vs I.** [9 Dec card][sm10] ViDoRe v3 nDCG@10 67.22 image, 66.89 text, 67.56 combined with top 50 retrieval. No matching independent aggregate. [NetProjects][snm], a converter independent of NVIDIA, tested 50-query subsets. Page images improved from 0.7952 to 0.8315 while SciFact fell from 0.9019 to 0.8847. Corpus, baseline and public-set exposure matter. Measure whether reranking helps the actual index.

**Runtimes.** [llama.cpp text only][sq2] with wrapper/head or patch, [MLX][snm] partial, [vLLM 0.32.0][sm10page] and [SGLang][ssn]. Ollama and LM Studio unknown. A stripped GGUF cannot rerank images.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [MLX 4-bit][m2G] | 5,330,869,462 | 4.965 | 5.027 | 5.215 |
| [MLX 8-bit][m2H] | 9,307,069,837 | 8.668 | 8.730 | 8.918 |
| [BF16][m21] | 16,762,390,880 | 15.611 | 15.674 | 15.861 |

**Calc check.** MLX quantises the language tower, retaining BF16 vision. One 2 × 4,096T hidden tensor, no persistent KV. Unfused scores can add 4 / 64 GiB. **I** [4-bit][mcGr] and [8-bit][mcHr] converter results on M5 Max 128 GB for 513 / 4,097 tokens, earlier revision, give 5.05 / 5.46 GB and 8.82 / 9.44 GB peaks respectively. **M** [NIM 2.4][mcperf] reports 16.9–19.1 GiB before requests in FP16 on H100.

<a id="s1"></a>

### S1 · Cohere Transcribe 2.0 — speech to text

**M** [Cohere, 7 Dec][p37], [Hub created 4 Dec][sm22]. [Dense encoder-decoder][sm20page], 2,147,302,279 stored, no routed active count. 14 languages, split audio over 35 seconds, [4,096 decoder positions][sm21]. Apache 2.0, commercial use allowed.

**T** One English clip twice, word error rate (WER) 3/17 twice, 1/2 each. **I speed** no independently attributed comparable local token throughput. The [Open ASR board, 18 Dec](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) lists English short-form WER 4.97% and German 2.03%. These are board observations, runner attribution uncertain.

**M vs I.** [Cohere, 14 Dec][sm20] FLEURS German 2.45% vs [transcribe.cpp, 7 Dec][shd] Q8 3.31%. The 14-language averages are 2.99% vs 4.31%. The port used explicit language, CUDA batch 8 and Whisper normalisation. On public LibriSpeech test-clean it reported BF16 1.35%, Q8 1.37% and Q4 1.38%. Clean speech parity does not establish parity for noisy meetings or unseen accents. The famous goal clip is particularly exposed to memorisation.

**Runtimes.** [llama.cpp architecture][slarch], [MLX audio and vLLM][sm20page]. Separate [transcribe.cpp][mcbench] port. Verify alignment features independently. Ollama, LM Studio and SGLang unknown.

| Files • M / I | Bytes | GiB | + state @11 s | + state @30 s |
|---|---:|---:|---:|---:|
| [Q4_K_M GGUF][m2D] | 1,404,711,296 | 1.308 | 1.313 | 1.324 |
| [Q8_0 GGUF][m2D] | 2,352,361,856 | 2.191 | 2.196 | 2.206 |
| [BF16 GGUF][m2D] | 4,343,263,616 | 4.045 | 4.050 | 4.060 |
| [BF16 safetensors][m22] | 4,294,823,566 | 4.000 | 4.005 | 4.015 |

**Calc check.** Short / long examples use 138 / 375 post-subsampling encoder steps and 64 / 256 decoder positions. Cache bytes = 16,384 × decoder positions + 32,768 × encoder steps. **I** [transcribe.cpp][mcbench], read 21 Dec, M1 and Ryzen 7 PRO 4750U CPU tests over 11–306 seconds, peak RSS Q4 1.47–1.78 GB, Q8 2.35–2.65 GB, BF16 GGUF about 13 GB with promotion. Per-CPU split and matching hashes unavailable.

<a id="s2"></a>

### S2 · ZONOS3-Mini — local speech from text

**M** [Zyphra, 9 Nov][szy]. [Backbone][sm30page] about 800M total and 100M active per token, two of 64 experts. [Root checkpoint][sm32] 897,460,456 stored, whole pipeline count unknown. [32,768 positions][sm31], audio generation capped at ten minutes. Apache 2.0, commercial use allowed.

**T** Single-listener English WER 0 then 0.167, German 0 twice. That is a synthesis and transcription cascade. **I speed** [6 Dec DGX Spark GB10][sdf], PTQ English preset, 0.25 / 1.04 / 1.95 seconds elapsed to produce 2.5 / 11.5 / 29.5 seconds of audio. Faster than real time in those samples.

**M vs I.** [Zyphra ZTTS2 evaluation][szs], read 21 Dec, German clipped WER 3.559% clean and 2.796% in the wild. No comparable independent German corpus result. [Maker H100 latency claim][szy] of 80 ms to first audio measures something different from whole-clip time. Public test material, voice choice and ASR scoring can mask pronunciation errors. Audition the actual preset before publishing.

**Runtimes.** [llama.cpp TTS][sll], [native MLX server][sm30] and [SGLang-Omni][ssg]. Ollama, LM Studio and vLLM deployment unconfirmed. [An issue][svi] is insufficient evidence of shipping support.

| Files • M / I | Bytes | GiB | + state @8k | + state @32k |
|---|---:|---:|---:|---:|
| [Q4_K_M][m211z] | 1,173,385,280 | 1.093 | 1.103 | 1.126 |
| [Q8_0][m211z] | 1,543,697,504 | 1.438 | 1.448 | 1.471 |
| [BF16][m211z] | 2,294,895,584 | 2.137 | 2.147 | 2.171 |
| [PTQ stock][m23] | 1,115,476,064 | 1.039 | 1.049 | 1.072 |
| [PTQ reference][m23] | 6,698,822,432 | 6.239 | 6.249 | 6.272 |

**Calc check.** Include the BF16 projector for all three GGUF pairs. Native stock uses the codec, reference mode adds encoders. One branch uses 1,024T bytes global KV plus nine layers of delta and convolution state. 32k is a position stress calculation only. At 15 frames/s the audio cap is 9,000 frames. **I** [M5 Pro Mac mini 64 GB, 9 Nov][mczb], related MLX build, 2.6–3.4 GB streaming, up to 7.4 GB whole-file and briefly 8.5 GB. First voice clone approached 16 GB. Plan separately for reference audio.

<a id="scores"></a>

## 3. Reality check · the shared DSI-B1 test

**T · design and timing.** Round 1 on 20 Dec produced drafts A and B. The lead froze B in episode 2 **before inference**, one episode later than requested. The run items verified `testset/set-b` v1.0, SHA-256 `4e7dad7344b78b6d56b788d2f49b08e00e71cb84f457a659cc61f4a13f5a90bc`. The lead extended the core to all 19 text tasks even on small models and added the two speech-synthesis prompts. The fixtures were written for the study except for the public speech clip. Novelty reduces direct leakage risk, although the underlying puzzles and formats are familiar.

**Protocol F.** One answer per prompt, serial requests, temperature 0, top_p 1, seed 20261220 where accepted, default reasoning. No answer key or score rule sent. Transport retries where recorded did not select from multiple answers. The combined reasoning/output budget was raised to 8,000 only for the three maths tasks. Other caps below applied to the entire completion on the llama.cpp endpoints. Hidden reasoning frequently left no final answer. Some servers accepted the seed field without confirming its effect. Operators' chat templates, reprompting defaults and speculative decoders were outside the test's control.

**Scoring.** Each task pays 0, 1 or 2. The protocol awards zero on timeout, failure or after 300 seconds. The measurement column is null where no answer could be evaluated. A late answer can have measured credit with zero protocol credit. Empty-at-limit handling differs for Gemma's second item as marked. Use-case % = points divided by twice the number of tasks × 100. Complete text score = mean of the seven text percentages, weighting each use case equally. Vision stands alone. Never add the specialist metrics to text. No pooling best attempts.

### Task and answer sheet

The following is a reconstruction from the run records, including caps, scoring checks and gold outputs. The original prompt JSON, unit-test harness, long-document generators, pixels and retrieval texts were passed to the test items. Only their summaries, checks, replies, hashes and rankings reached the writing step. These descriptions allow a scoring audit but cannot reproduce the full test verbatim. Where the records establish only the full-credit rule or an observed partial grade, no missing intermediate cut is invented.

| ID · cap | Task | What earns credit |
|---|---|---|
| C1 · 1,200 | Write Python `ranges_to_text(nums)`. Sort and deduplicate without mutation. | Ten tests. Comma-separated values, runs of at least three written as `first..last`, a pair as two numbers. |
| C2 · 1,500 | Repair `inventory.py` restock with repeated deliveries, caps and starting levels above the cap. | Eight tests. Preserve caller, accumulate only positive excess, keep already-high levels. |
| C3 · 2,000 | Edit `money.py` and `invoice.py` together. Add percentage discount to totals and rendering. | Twelve tests including signed cent formatting, integer rounding and discount handling. |
| A1 · 600 | Schedule Budget review this Thursday given Monday 2027-01-11. | One native `create_calendar_event` for 2027-01-14, 14:30, 45 minutes, ana@example.org and li@example.org. |
| A2 · 600 | Convert CHF 1,850 to euros. | One `convert_currency` with amount 1850, from_currency CHF, to_currency EUR. |
| A3 · 300 | Answer the time question without a tool. | No call and exactly `15:15`. |
| R1 · 8,000 | Count integers 1 through 10,000 divisible by 6 or 15 but not 9. | Final answer 1333. |
| R2 · 8,000 | Four seats, Ada immediately left of coffee, juice at 4, Di drinks tea, Bo interior and apart from Di, Cy to Ada’s right. Identify water drinker and seat. | Final answer `Ada, 2`. |
| R3 · 8,000 | Draw four without replacement from 5 red, 7 blue, 2 green marbles. Probability of all three colours. | Final answer `5/13`, literal fraction. |
| W1 · 400 | Announce bakery opening hours. | Three sentences, 40–70 words, include Saturday and sourdough, omit “delicious”, omit exclamation marks. |
| W2 · 300 | Give sleep tips as an acrostic. | Five hyphen bullets, initials SLEEP, at most 12 words per line, digit on line 3, omit “very”. |
| E1 · 500 | Rewrite a German email requesting quarterly figures by Friday for Monday. | Formal Sie forms without du, prescribed greeting to Herr Brandt and formal closing, Freitag / Quartal / Montag without Hey. |
| E2 · 500 | Translate German tenancy terms to English. | Preserve three months to month-end, €1,200 deposit within six months after moving out if undamaged, annual service-charge settlement. |
| E3 · 300 | Correct French number and past participle agreement. | Check the children eating, apples bought yesterday and trip to the park, including `ont mangé`, `achetées`, `sont allés`. |
| L1 · 1,500 | Find Halvorsen code in 6,014 words. Ignore Brekke. | Original 4471 plus 1250 gives 5721. |
| L2 · 1,500 | Apply a correction among 30,008 words of Kestrel logs. Exclude Kestrel II. | Replace 1,840 with 1,480 kg and add 615 kg. Final 2095 kg. |
| L3 · 500 | Return two cited answers as JSON from supplied passages. | One point for 313 from 100 × 2.65 + 48 citing P3 and P6. One for `NOT IN PASSAGES` with no citations. |
| S1 · 300 | Extract five invoice fields into strict JSON. | Petra (Lindqvist Tools), LT-2207, 2027-02-09, 418.60 EUR, 3 torque wrenches and drill stand. Sender variants constrained. |
| S2 · 300 | Extract five rental fields into strict JSON. | Freiburg, 2.5 rooms, 1140 EUR, 2027-03-01, pets false. |
| V1 · 300 | Read a generated 640 × 460 chart into JSON. | One point each for APR maximum and sum 297. |
| V2 · 300 | Read a 560 × 260 stock table and a vertical reference. | Gear 4, total 46, ref K7Q2. Three correct give 2, two give 1. |

The code items used the supplied unit tests after inspection. Full pass earns 2, at least 70% short of full earns 1, otherwise 0. Code outputs were short file edits without a repository agent loop. Tool calls were simulated, graded on the first response only and never executed. Exact calls earn 2, a single argument error can earn 1, missing calls earn 0. The maths scorer checks the final answer line. For W, five checks passed earns 2 and three or fewer earned 0 in the logs. For E, all three criteria earn 2, two earn 1, otherwise 0. For S, accepted JSON, required keys, types and five values earn 2, one wrong field can earn 1. No extra credit for plausible prose. A formatting failure can mask semantic success.

**Fixture fingerprints, T** from `b11-qwen38`. SHA-256 of texts and generated scanlines, respectively.

```text
L1 d6cc5ba0dfeabe9889486a6f2d4d68d7f1208468a842399402eacdeb37720294
L2 31d31b6dec601dcba2f80ed658933f32f0648735bc1dd3112af062220abfae8d
V1 84109a298d0b1d61f0596912aa83dc1984cecc4c7cb26118653890a12de2d614
V2 84bb3ea7278edb8d842442e330d2f0a4a5bd56b8ca9af655264469ac8ae9a164
```

### Who served each answer

**T · 20 Dec unless indicated.** These are Hugging Face Spaces using community llama.cpp builds. Identities are supported by code, filenames and response metadata to varying degrees. No cryptographic attestation of resident weights was available. GGUF scores apply to the endpoint configurations, with no demonstrated equivalence to native precision or to similarly named commercial APIs.

| ID | First and second scoring item | Route and reported precision |
|---|---|---|
| G1 | `b06-qwen4`, `b11-qwen4` | [apathy-exe](https://huggingface.co/spaces/apathy-exe/Qwen4-35B-A3B) then [Infinix-io](https://huggingface.co/spaces/Infinix-io/Qwen4-35B-A3B). Unsloth UD-Q8_K_XL, first load inferred from source. Second [file revision](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/3260a77d6f04ad2a5b227b1915b6a1d148140fad) and Q8_0 server type. |
| G2 | `b06-muse`, `b11-muse` | [apathy-exe](https://huggingface.co/spaces/apathy-exe/Muse-Glimmer-1-5-30B) twice. Unsloth UD-Q4_K_XL, INT4 QAT lineage, BF16 projector and DFlash drafter. GPU allocation then CPU fallback. |
| G3 | `b06-qwen38`, `b11-qwen38` | [apathy-exe](https://huggingface.co/spaces/apathy-exe/Qwen3.8-27B) twice. Unsloth UD-Q8_K_XL filename and 31.45 GB size favour 8-bit despite “Q4_K - Medium” metadata. Precision disputed. Text route lacks image projector. |
| G4 | `b06-gemma-e4b`, `b11-gemma-e4b` | [Rikunarita](https://huggingface.co/spaces/Rikunarita/gemma-4-E4B-it-GGUF-UD_Q5_K_XL) twice. UD-Q5_K_XL from path and size. No substitution of the separate QAT Q4 build. |
| G5 | `b12-lfm3-b`, `b17-lfm3-c` | [apathy-exe](https://huggingface.co/spaces/apathy-exe/LFM3-1.7B) twice, LiquidAI QAD-Q4_0, same revision, second run 20–21 Dec. Earlier network failure and a separate [tiodwiki](https://huggingface.co/spaces/tiodwiki/lfm3-1.7b) Q4_K_M attempt yielded no measurements. |
| G6 | `r2-large-tests/kimi`, lead follow-up | **0/21, all null.** OpenRouter and HF router required authentication, matching Space paused. |
| G7 | `r2-large-tests/deepseek`, lead follow-up | **0/21, all null.** Demo sources pointed to sign-in or authenticated proxies. No 1214 inference. |
| G8 | `r2-large-tests/mistral-nano`, lead follow-up | **0/21, all null.** Router denied access, guest demo exceeded permitted GPU duration. No service precision verified for G6–G8. |

### Per-task scores, default F

Each cell lists **measured points in task number order**, e.g. `2 – 2` under R means 2 for R1, unavailable R2 and 2 for R3. **0** is a scored failure, **–** a transport or service failure, **·** unsent or outside this pass, **e** a returned empty cutoff recorded as null, **×** inapplicable. **†** means late, so use 0 for protocol points. Blocked required tasks also count as zero under the timeout convention but stay missing for quality. All unobserved runs remain unranked. Lite takes C1, A1, A3, R2, W1, E3, L1, L3, S1 and S2. Its denominator below is twice the observed task count, out of 20 possible points.

| T · pass | C | A | R | W | E | L | S | V | Scored / applicable | Lite points / observed maximum |
|---|---|---|---|---|---|---|---|---|---:|---:|
| G1 F1 | 2 2 2 | 2 2 2 | 2 – 2 | 0 0 | 2 2 2 | 2 – 2 | 1 2 | – 1 | 18/21 | 15/18 |
| G1 F2 | 2 0 0 | 2 2 2 | 2 2 2 | 0 0 | 2 2 2 | 2 2† 2 | 2 2 | 2 2 | 21/21 | 18/20 |
| G2 F1 | 0 – – | 2 2 2 | 2 – 2 | 0 0 | 0 0 0 | – 0 0 | 0 0 | 2 0 | 17/21 | 4/16 |
| G2 F2 | – 0 0 | 2 2 2 | 2 2 2 | 0 0 | 0 0 0 | 0 – 0 | 0 0 | 2 0 | 19/21 | 6/18 |
| G3 F1 | 2 0 0 | 2 2 2 | 2 2 2 | 0 0 | 0 2 0 | 2 – 2 | 0 0 | · · | 18/21 | 12/20 |
| G3 F2 | 2 0 0 | 0 2 2 | 2 2 2 | 0 0 | 0 2 0 | 2 – 2 | 0 0 | · · | 18/21 | 10/20 |
| G4 F1 | 2 · · | 2 2 0 | · · · | 0 2 | 1 2 2 | · · 0 | · · | 0 0 | 12/21 | 6/12 |
| G4 F2 | · – · | – · 2 | · · · | 0 · | e · · | – · – | e e | e e | 2/21 | 2/4 |
| G5 F1 | 0 0 0 | 2 2 2 | 0† 0† 0† | 0 0 | 0 0 0 | 0† – 0 | 0 0 | × × | 18/19 | 4/20 |
| G5 F2 | 0 0 0 | 2 2 2 | – – 0† | 0 0 | 0 0 0 | 0 – 0 | 0 0 | × × | 16/19 | 4/18 |

Only **G1 F2** warrants a full calculation. Its seven text protocol fractions are 2/6, 6/6, 6/6, 0/4, 6/6, 4/6 and 4/4. Their mean is **71.4%**, or **76.2%** using the correct L2 answer received after 535.8 seconds. Vision 4/4 separately. G3 has 18/19 text measurements twice. An [akhaliq BF16 demo](https://huggingface.co/spaces/akhaliq/Qwen3.8-27B/resolve/a317748123bd05de6ec3375058b2c0513a79020c/app.py) returned V1 = 0 and V2 = 1 once, forcing temperature 1, top_p 0.95 and no seed. Those two fall outside F. The latter read K702 for K7Q2, the same transcription error as G1 F1.

### Supplement S · a change after seeing truncation

After F1, the lead added a diagnostic pass on selected failures and gaps. Qwens and Gemma used thinking off at original caps. Muse used low effort with 2,000 extra tokens. LFM3 used thinking off **and** 2,000 extra. S1 and S2 in the **pass column** refer to the associated run, while column S still means on-device extraction. These are selected reruns. The amended outputs cannot replace default failures.

| T · pass | C | A | R | W | E | L | S | V | Scored / applicable | Lite points / observed maximum |
|---|---|---|---|---|---|---|---|---|---:|---:|
| G1 S2 | · 2 1 | · · · | · · · | 2 2 | · · · | · · · | · · | · · | 4/21 | 2/2 |
| G2 S2 | 2 2 2 | · · · | · · · | 2 2 | 2 2 2 | 2 – 2 | 1 2 | · 1 | 13/21 | 13/14 |
| G3 S2 | · 2 2 | · · · | · · · | 2 2 | 2 · 2 | · · · | 1 2 | · · | 8/21 | 7/8 |
| G4 S2 | · 1 · | 1 · 2 | · · · | 2 · | 2 · · | – · 1 | 1 2 | 1 0 | 10/21 | 9/12 |
| G5 S1 | · · · | · · · | 0† · · | 0 0 | 0 2 1 | · · 1 | 1 2 | × × | 9/19 | 5/10 |
| G5 S2 | 0 1 1 | · · · | · · · | 0 0 | 1 2 1 | 2† · 1 | 1 2 | × × | 12/19 | 7/14 |

- **Budget effect.** G1 F1 C3 reports 12/12 on the full reply despite a length stop. The item retained only the first 1,500 characters, so this pass cannot be independently regraded here. All four G1 F2 zeroes finished at the length limit. Its S pass recovered both writing tasks and 8/8 tests on C2, with 10/12 on C3. G2 F2 had twelve scored length-limit zeroes. G2 S passed all coding and writing checks, with both effort and cap changed. G4 F2 returned seven HTTP answers but five were empty. Other items often assigned a measured zero to an empty cutoff. Keeping that difference visible avoids false precision.
- **Language and tool scoring.** In the lead’s recheck of 39 non-null E grades, one ruling differed. Identical G5 S E1 replies used Frau Brandt and `Ihre`. A whole-word test for `Ihr` failed while a substring passed. The grid retains 0 and 1. Use the lower 0 for comparison. No independent blind scoring item ran. G3 F2 A1 asked for today's date. The system prompt did supply Monday 2027-01-11. Delivery of that message by the service could not be verified.
- **Format effect.** G5 gave a boxed LaTeX fraction equivalent to 5/13 and earned 0 under the literal R3 check. Multiple models lost an S1 point for “Petra from Lindqvist Tools”. Conversely, satisfying the W rules does not ensure factual fidelity or good style. These are consequential differences for automation.

### Retrieval · separate ranked tests

**T · 20 Dec,** `root-1-01` §7.2, `b13-retrieval`, `b18-retrieval-c`. Ten queries, thirty English/German passages, six cross-language cases. Rank all 30 by descending unrounded score, ties by ascending passage ID. Recall@1 is the fraction of first-place gold documents, MRR the mean of 1/rank. No gold IDs were sent. A full reranker pass requires 300 pairs.

| T · query number | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 | 10 | Recall@1 / MRR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| Gold passage | d04 | d18 | d02 | d16 | d30 | d14 | d28 | d12 | d26 | d10 | — |
| Harrier A | 1 | 1 | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 1 | 0.800 / 0.900 |
| Harrier B | 1 | 1 | 1 | 1 | 2 | 2 | 1 | 1 | 1 | 1 | 0.800 / 0.900 |
| Nemotron first | 1 | 1 | 1 | – | – | – | – | – | – | – | incomplete |
| Nemotron second | – | – | – | 1 | 1 | 1 | – | – | – | – | incomplete |
| Nemotron third | – | – | – | – | – | – | 1 | 1 | 1 | – | incomplete |

Harrier used cosine similarities via [linkserver](https://huggingface.co/spaces/linkserver/linkserver), model named in the handler, 1,024 dimensions, dtype undisclosed. First discovery had failed authentication. A second service [maxxcarl](https://huggingface.co/spaces/maxxcarl/emb1024) returned 403. The target protocol was last-token pooling, L2 normalisation, instructed queries and bare passages. The working handler prepended patent-search text to both sides. B additionally sent the card instruction. Scores moved but q05 and q06 both still lost to d07 and d21 respectively. **Calc** retaining the top two would recover all ten here. There was no clean card-only comparison or end-to-end RAG test.

[Nemotron on mohamed-khalil12](https://huggingface.co/spaces/mohamed-khalil12/projet-comptaIA/raw/da2ed5d1429d95730524db8b7f887969217b5008/app.py) used a BF16 cross-encoder per source. Guest GPU quota ended each run. Each three-query subset has recall@1 and MRR of 1.0, with no repeated query and q10 unobserved. Do not report a full-set score.

### Speech · separate transcription and synthesis tests

**T · 20 Dec,** `root-1-01` §7.2 and `b13-speech`. [CohereLabs Space](https://huggingface.co/spaces/CohereLabs/cohere-transcribe-2.0) forwarded to Cohere Transcribe 2, precision and revision undisclosed. [Zyphra Space](https://huggingface.co/spaces/Zyphra/ZONOS3-Mini) used default voices without cloning, seed 20261220, precision unspecified in the first record and FP32 loading per repeat source. Same services for both items. A machine listener received audio only.

Word error rate = word insertions, deletions and substitutions at minimum edit distance divided by reference words. NFC, lowercase, strip punctuation and collapse whitespace without expanding numbers. The repeat used this speech rule in place of draft SP1 apostrophe/filler handling. Score 2 for WER ≤0.10, 1 through 0.25, otherwise 0. Use the lower of two reference WERs for SP1.

| Task | Input | First WER · points | Repeat WER · points |
|---|---|---|---|
| SP1, ASR | [Armstrong Small Step, 24.1 s](https://commons.wikimedia.org/wiki/File:Armstrong_Small_Step.ogg) | 0.176 · 1 | 0.176 · 1 |
| TS1, English TTS → Cohere | At seven thirty, Nora brings three blue cups to the quiet kitchen. | 0 · 2 | 0.167 · 1 |
| TS2, German TTS → Cohere | Um halb acht bringt Nora drei blaue Tassen in die ruhige Küche. | 0 · 2 | 0 · 2 |

SP1 audio SHA-256 `ad48575dea687c5109bcaf1675ee39008bd6f0a3a5f3457daab986d16c9d56ba`. Reference “and step off the lm now that's one small step for man one giant leap for mankind”, alternate adds “a” before “man”. The repeat had 3/17 vs 4/18 edits, including “limb” for “lm”. Famous English audio is contamination-prone. No German ASR inference was scored independently of TTS.

TS1 repeat rendered “seven thirty” as “7 30”, two edits in twelve. A second listener, Qwen3-ASR-1.7B through Zyphra, also recorded 0.167 on that single English audio and hit HTTP 429 on German. Human listening and naturalness scoring were unavailable. Cascaded WER mixes synthesis with ASR and formatting errors. Listener choice and the scorers’ knowledge of the sentences can bias interpretation.

<a id="speed"></a>

## 4. What runs locally, and how fast

**I · independent of the checkpoint maker.** Published measurements only, with author links and dates. Sources include community benchmarkers, conversion authors and separately identified infrastructure suppliers. Supplier figures are included as commercially interested evidence, never as independent confirmation of their own engine. The primary comparisons use single requests unless marked. **PP** is prompt ingestion, **TG** is output generation, both tokens/s. A slash separates readings in the same order as the configurations. A dash means no qualifying number. Context allocation and actual prompt length differ. PP and TG often come from separate probes. Whole-job output rate, mixed input/output throughput, time to first token and hosted trial timing cannot be substituted.

Tier studies `b15-cpu`, `b15-pc`, `b15-apple`, `b16-gpu`, `b16-workstation` and `b16-datacenter` were followed by `b19-local` and `b19-serving`, read 20–21 Dec. Later measurements fill some earlier blanks. The Pi, M4 Gemma, RX 7800 XT, Snapdragon, M5 Max neural engine, Argonaut and Hyperflare sources were checked additionally for this write-up on 21 Dec. Speeds from different quants are deployment examples, never evidence that answer quality survived the change.

### Three setup paths

1. **One command.** With Ollama installed, start with [`ollama run lfm3:1.7b`][ol_lfm], [`ollama run gemma4:e4b`][ol_g4], [`ollama run qwen3.8:27b`][ol_q38] or [`ollama run qwen4:35b-a3b`][ol_q4]. In [LM Studio][lms_q4] select the local download, check its actual size, set a short initial window and test one image if needed. A cloud tag sends work to a provider. These are documented starting paths as of 20 Dec, unexecuted here.
2. **An afternoon.** In [llama.cpp](https://github.com/ggml-org/llama.cpp) pin build and GGUF revision, match projector to checkpoint, start at 4k or 8k and one slot, then sweep context and layer offload. Compare PP512 and TG128 separately, repeat after a long prompt and record peak RAM and VRAM. For Qwen4 place the n-gram table deliberately. On Apple use a supported [MLX build](https://github.com/ml-explore/mlx-lm) and distinguish text from MLX-VLM. Record whether thinking, MTP and caching are on. Run A1, L3 and an actual private-domain example through the deployment before committing to it.
3. **Operations.** Follow the model-specific [vLLM][vllm_q38] or [SGLang][sgl_q38] recipe. Pin the exact release or fork, check supported kernels, choose tensor parallelism (TP) for the interconnect and reserve memory for the KV pool. Test one request before a concurrency sweep. Measure prefill, per-user decode, total output, tail latency and power together. Confirm tool templates, bounded output and end-to-end correctness after changing quantisation or adding a drafter. Do not assume that several cards form one contiguous memory pool.

### CPU-only server · 8–16 GB RAM

At 8 GB use LFM3, or Harrier plus a small index with bounded chunks. At 16 GB Gemma Q4 text is realistic with prompt caching controlled. The speech port's Q8 footprint also fits comfortably in isolation. Keep the index and its working set in the budget.

| I source and host | Runtime and test | PP | TG |
|---|---|---:|---:|
| [2 Dec, Neoverse N1 VM, 2 vCPU, 12 GB][l11] | LFM3 Q4_K_M llama.cpp e6443bd, 2 threads, 4k, cap 120 | 30.48 | 12.75 |
| [Same machine][l11] | LFM3 QAD-Q4_0, KleidiAI off / on, compiler also changed | 44.62 / 43.79 | 15.38 / 17.50 |
| [Read 20 Dec, i7-1260P, 16 GB][l13] | LFM3 Ollama 0.40.19 default Q4 class, CPU, thinking off, 4k | 69 | 13.4 |
| [18 Oct, Raspberry Pi 5, 16 GB][pi] | Gemma E4B Q4_K_M CPU, 4k, PP256/TG128, ten repeats | 14.8 | 3.5 |

The VM is a CPU execution example. It says little about an x86 mini-PC's bandwidth. [Soyo M4 Plus 2, N150 16 GB, 3 May][l25] gave Gemma Q4 23.3 / 3.9 on six short prompts using **Vulkan on Intel UHD**. Keep that out of the CPU-only comparison.

### PC · 32–64 GB RAM

32 GB is a comfortable starting target for Qwen3.8 Q4 text or Muse Q4 with a short context. At 64 GB try Qwen4 Q4 before Q8. Qwen3.8 native at 32k already uses about 53.89 GiB before runtime overhead. A fast unified-memory APU is a different machine from a desktop CPU with ordinary dual-channel RAM.

| I source and host | Runtime and test | PP | TG |
|---|---|---:|---:|
| [5 Dec, i5-13600K, 64 GB CPU][l16] | Qwen4 UD-Q2_K_XL, llama.cpp 12977, 16k allocation, reasoning off, 2,278 prompt | 70–73 | 14–14.35 short, 11.5–12.8 after prompt |
| [4 Dec, EVO-X2 Ryzen AI Max+ 395, Radeon 8060S, 64 GB][l1] | Qwen4 Q4_K_M / Q8_0, llama.cpp b12973 Vulkan PP512/TG128, three runs | 1,043.19 / 970.60 | 51.58 / 40.35 |
| [4 Dec, same PC][l1] | Qwen3.8 Q8_0 with MTP, Windows ROCm, 65,536 allocation | 209.98 | 22.44 empty, 11.54 at 62k |
| [21 Nov, Snapdragon X2 Elite Extreme, about 48 GB shared][snap] | Qwen3.8 Unsloth Q4_0, GenieX 0.9.3 llama.cpp, same prompt, Hexagon NPU / Adreno OpenCL | 239–240 / 71 | 6.05 / 2.87 |

On the [Snapdragon][snap] the plain Q4_0 build placed most weights on the NPU. A smaller IQ4_XS conversion left most on the CPU and decoded at only 0.37 tokens/s. The long-prompt trials completed through 31,211 tokens and stalled near 53k despite a 131,072-token allocation. A 32 GB CPU-only Qwen3.8 Q4 reading was not established. Do not borrow the APU speed for that purchase. Dropping Qwen4 to Q2 changes the weight representation well beyond the quality runs.

### Apple Silicon · 16–128 GB unified memory

16 GB favours Gemma or LFM3. At 24 GB prefer a smaller bundle and check swap under a real document. At 32–48 GB try Qwen3.8 or Muse. At 64 GB choose Qwen4. At 128 GB Nano becomes interesting if the licence and branch are acceptable. Large context alone can make an apparently successful load unusably slow.

| I source and host | Runtime and test | PP | TG |
|---|---|---:|---:|
| [12 Apr, M4 10 GPU cores, 16 GB][gm] | Gemma E4B 4-bit oMLX 0.3.5.dev1, 4k / 32k / 64k | 624.1 / 559.0 / 466.7 | 21.7 / 8.1 / 1.4 |
| [28 Oct, M4 MacBook, 16 GB][l14] | LFM3 Q4_K_M llama.cpp 1b4554e, 16k, ten calls | 530–860 | 73 |
| [18 Aug, M4 Pro mini 24 GB][l10] | Qwen3.8 Q4_K_M / IQ4_XS, llama.cpp b10488 Metal PP2048/TG128 | 96.8 / 95.4 | 11.4 / 10.9 |
| [18 Aug, M1 Max 64 GB][l3] | Qwen3.8 Q4 Ollama 0.32.14 vs MLX 4-bit mlx-vlm 0.6.14, short code | — | off 19.0 vs 19.8, on 14.1 vs 19.5 |
| [4 Dec, M1 Max 64 GB][l1] | Qwen4 MLX 4-bit PR 2141, binary search tree / further coding and HTML probes | 133.8 / 79.5 / 80.6 | 42.5 / 38.8 / 41.4 |
| [5 Dec, M5 Pro mini 24 GB][l9] | Qwen4 UD-IQ4_XS, llama.cpp b13005 Metal, reasoning off, 2,753 / 10,974 prompt | about 400 / 480 | code 51.5 at 32k, 8.6 at 262k |
| [17 Dec, M4 Max Studio 128 GB][l21] | Nano MLX MXFP4/MXFP8 MTP branch 2c56535, 4k cold / warm, TG512 | 589.52 / 912.65 | 58.39 median |
| [25 Sep, M5 Max, installed RAM unspecified][ane] | Qwen3.8 INT4 custom Neural Engine server, cold 1,000 / 7,993 actual prompt, TG128, 21 GB peak | 31.4 / 18.2 | 4.0 / 3.1 |

The [M4 Gemma record][gm] reports 6.1 GB runner peak at 4k vs 7.6 GB at 64k. The Qwen4 mini result relies on a different file and memory behaviour from full residency. No 24 GB fit guarantee follows from it.

### One consumer GPU · 8–32 GB VRAM

At 8 GB try LFM3 or a small-context Gemma with room for host spill. At 12–16 GB keep Gemma resident or accept partial offload. At 24–32 GB pick Qwen3.8 for simpler placement, Qwen4 for throughput if host RAM can hold its table. A host allocation, GPU size and full bundle solve different constraints.

| I source and GPU | Runtime and test | PP | TG |
|---|---|---:|---:|
| [3–4 Dec, RTX 5070 Laptop 8 GB + 32 GB RAM][d6] | Qwen4 UD-IQ2_M Vulkan b12973, 32k, thinking off | — | 33.6 |
| [4 Dec, RTX 3060 12 GB + 32 GB RAM][d2] | Qwen4 UD-Q4_K_M b12977 with 24 MoE layers on CPU, server 2,343 prompt | 403 | 34.3 |
| [17 Nov, RX 7800 XT 16 GB, Ryzen 5700X, 64 GB][amd] | Gemma E4B Q5_K_M ROCm b12436, speculative, F16 KV, 76 in / 900 out | 519.20 | 131.15 |
| [4 Dec, updated 11 Dec, RTX 3090 24 GB][d0] | Qwen4 UD-Q4_K_M b12977 PP512/TG128, RAM table, depths 0 / 4k / 8k | 4,614 / 4,353 / 4,125 | 126.6 / 122.0 / 120.7 |
| [Same card, lazy NVMe table][d1] | Same depths and model | 3,585 / 3,462 / 3,348 | 123.5 / 119.1 / 118.3 |
| [26 Nov, RTX 3090 24 GB][d7] | Qwen3.8 UD-Q4_K_XL llama.cpp, PP4096 and TG512 after 512 prompt, default / limited | 1,503 / 1,395 | 42.0 / 40.69 |
| [7 Dec, RTX 5090 32 GB plus 21.8 GB host][d4] | Qwen4 6-bit llama.cpp 74e7f44, 49,152 allocation | — | 187.2 |
| [7 Dec, RTX 5090 32 GB][power] | Qwen4 NVFP4 vLLM dev build, MTP off, **40 concurrent** | — | **3,188.6 summed** |

The last two entries are different workloads. Dividing aggregate throughput by a convenient user count does not predict interactive latency. For document ingestion, the 3090 table placement changes prefill more than generation.

### Workstation · two to four GPUs

Two 24 GB cards have space for a balanced Qwen4 Q4 split. They do not cover the full G1 Q8 bundle plus state at 8k. Two 32 GB or four 24 GB cards give more room. Confirm where projectors, draft heads and KV buffers actually land. For Nano, a smaller two-card quant and a patched four-card engine represent different levels of effort.

| I source and hardware | Model, engine and configuration | PP | TG |
|---|---|---:|---:|
| [5 Dec, 2 × RTX 3090 24 GB][v5] | Qwen4 SM86-Fast, precision unspecified, patched vLLM 0.34 TP2 | — | 145.4 / 164.3 single, 338.8 summed at 6 |
| [10 Dec, 4 × RTX 3090 24 GB][v6] | Qwen4 Q8_0 llama.cpp layer split, 10k / 90k probes | 6,888 / 7,765 | prose 99.44, code 105.40 |
| [8 Sep, 2 × RTX 5090 32 GB][v13] | Qwen3.8 vLLM NVFP4, sweep to 262k, MTP off / on | — | 70–80 / 100–110 |
| [22 Aug, 2 × RTX 5090 32 GB][v11] | Qwen3.8 FP8 vLLM 0.27.1, MTP 3, 10k / 90k | 3,813–3,940 / 3,273–3,283 | prose 119.42, code 153.54 on run 5 |
| [12 Oct, 2 × RTX 5090 32 GB, ParalonCloud][v10] | Qwen3.8 GPTQ W4A16 FP8 KV, TP2 MTP 3, 23,874 / 124,281 uncached | 3,803 / 3,085 | 149 / 156 in two single-stream runs |
| [22 Oct, 2 × RTX 3090 24 GB][v12] | Qwen3.8 W4A8 SGLang 0.5.21 TP2, MTP/EAGLE 4, patched peer access, 10k / 90k | 3,698.62 / 2,473.38 | prose 115.06, code 155.30 |
| [18 Dec, 2 × RTX 3090 24 GB NVLink][v15] | Muse Q4_K llama.cpp with PR 35154 and DFlash-2, 16k prompt | 1,652 / 1,647 | code 231 / 215, prose 88 / 88 |
| [18 Dec, same class][v14] | Muse INT4 vLLM custom plugin, DFlash-2, 8k / 200k fresh prompts | 2,461 / 1,060 | code 553, prose 129 |
| [18 Dec, 2 × RTX 3090 24 GB][v17] | Nano Q3_K_M llama.cpp CUDA, q8 KV, 10k probe | 1,602.62 | 62–66 wall, soak median 71.74 |
| [18 Dec, 4 × RTX 3090 24 GB][v16] | Nano official mix, Mistral vLLM fork TP4 with patches, MTP 3, 10k / 90k | 4,343 / 4,206 | prose 139.6, code 166.8 |
| [16 Dec, 2 × A100 40 GB, Xeon E5-2680 v4, 94 GiB RAM][v19] | DeepSeek 1214 UD-IQ1_S llama.cpp, CPU experts, 6,204 prompt, below datacenter tier | cold 42.5, warm 293.3 / 392.0 | 13.47–14.31 |

The [four-card Nano run][v16] needed a request adapter, kept thinking enabled and missed a tool call in one of twelve turns. Its host had 768 GB RAM, with a 256 GB CPU KV offload setting. Matching the GPUs alone will not reproduce that setup. The dual-5090 results conflict if read as a single model speed. Draft acceptance, prose vs code, prompt depth and quantisation all changed. No conversion factor reconciles them. The same applies to the two Muse engines. Custom peer-access patches and plugins raise the operating burden and weaken portability.

### Datacenter · 80 GB or more per GPU

For a single 80 GB device the conservative starting point is Qwen3.8 BF16 with bounded concurrency. Qwen4 Q8 and Muse BF16 also clear the file-plus-state screen. Nano needs a compatible backend. DeepSeek 1214 Q4 is over 415 GiB aggregate, beyond four 80 GB cards. Kimi native needs a large node or explicit storage streaming. Neither “active parameters” nor GPU count alone predicts fit.

**I · additional research and third-party deployment results.** The 96 GB RTX PRO examples are professional GPU comparisons by capacity, distinct from H100-class server hardware.

| Source | Setup | PP | TG |
|---|---|---:|---:|
| [Argonaut Labs, 6 Nov][arg] | Kimi, one RTX PRO 6000 Blackwell 96 GB, 70 GiB VM, Q8_0 spine with MXFP4 experts streamed from NVMe, ds4 CUDA, no drafter | 10.6 at 270, 19.5 at 618 | 1.93–1.96 for 200 after 270 |
| [Local Inference Lab v6, read 21 Dec][flare] | Kimi with DSpark, 16 × RTX PRO 6000 96 GB, Flare TP16/DCP8, BF16 prefill, 7,517 / 59,007 uncached | 4,716.8 / 4,903.5 | 149.87 single Rust mean, 517.12 summed at 8 |

These are specialised implementations reported by their developers, independent of Moonshot. Argonaut's benchmark has a 2,048-token limit and unresolved reference equivalence. The second is a converted deployment with a drafter. Neither is a measured speed for the native vLLM recipe.

**I · infrastructure vendor measurements, separate from user reports.** Providers are independent of the checkpoint makers but sell compute. No independent customer repeat found. Vultr used TP8 on eight B200s, vLLM, official weights with dtype unspecified, 250/500/1,000-token prompts. Only the published **output** column qualifies. No prompt speed can be recovered from mixed throughput.

| Source | Hardware and concurrency | PP | TG |
|---|---|---:|---:|
| [ParalonCloud, 11 Oct][v10] | Qwen3.8 H200 NVL, vLLM, quant unspecified, 256-token answers, 1 / 8 / 32 users | — | 163–176 single, 1,034 / 2,527 summed |
| [Vultr, read 20 Dec][v0] | Qwen4 B200, 16 / 512 | — | 3,006 / 20,777 summed |
| [Vultr, read 20 Dec][v2] | DeepSeek 1214 B200, 16 / 512 | — | 2,222 / 20,228 summed |

No clean independent single-H100 prompt/decode pair was established. Do not use a cluster total to estimate single-card performance or a vacant GPU's monthly cost.

<a id="cost"></a>

## 5. Costs · equipment, electricity and hosted alternatives

**I/M offers, 20 Dec snapshot, selected pages rechecked 21 Dec.** Sources are `b20-sheet`, `b16-gpu`, `b19-local` and `b19-serving`. Several earlier offer links failed repeat checks. The tables use listings with identifiable amounts, distinguish calculated multiples and omit unconfirmed workstation checkout totals. Retail prices are observations in the named market, without currency conversion or a common tax, stock or shipping basis. The example hardware in a row need not be the exact machine in the speed test.

### Budget by tier

Hosted columns are **USD per million input / output tokens** for the indicated comparison model, from the provider table below. The same closed reference applies to every row, **M [Claude Fable 5.2 standard][p32] $8 / $40**. Energy means electricity per million generated tokens, excluding capital cost. Unknowns represent missing same-run measurements.

| Tier | Hardware examples, DE and US | Energy evidence | Open hosted reference |
|---|---|---|---|
| CPU 8–16 GB | Pi 5 16 GB board [€415.90][p0] / [$385][p1], storage, cooling and power supply extra | Unknown | LFM3 0.08 / 0.20, Gemma — |
| PC 32–64 GB | EVO-X2 64 GB 1 TB [€2,329.96][p4] / [from $2,199.99][p5] | Calc 1.52–1.61 kWh on Snapdragon NPU, laptop counters | Qwen3.8 0.175 / 1.05 or Qwen4 0.024 / 0.144 |
| Apple 16–128 GB | M5 Air 16/512 [€1,149][p8] / [$1,149][p9]. M5 Max Studio [64 GB $3,799][p11], 128 GB [€6,028][p12] or [$5,099][p13], SSD differs | Calc 0.704 kWh across three M5 Max rails at short context, RAM unspecified | Gemma —, Qwen4 0.024 / 0.144 |
| Single consumer GPU | RTX 5060 Ti 16 GB [$889][p15]. RTX 5090 32 GB [€7,735][p18] / [$6,799.99][p19]. Cards only | Calc 2.178–2.758 kWh on 3090 or 0.0358 on loaded 5090, different models | Qwen3.8 0.175 / 1.05, Qwen4 0.024 / 0.144 |
| Workstation | Calc 2 / 4 × 5090 at listed unit prices, [€15,470 / €30,940][p18] or [$13,599.98 / $27,199.96][p19]. Add board, CPU, RAM, power, chassis and cooling | Unknown for whole rig | Qwen4 0.024 / 0.144, Muse 0.30 / 1.20 |
| Datacenter | H100 PCIe [DE from €71,400][p24], [US 80 GB $63,000][p25] condition listed as new/open box. [RunPod][p26] H100 SXM $4.39, H200 $5.29, B200 $8.99 per GPU-hour | Unknown for H100-class node | Qwen3.8 0.175 / 1.05, Nano 0.042 / 0.12 |

At [RunPod's listed B200 rate][p26], eight GPUs for an hour cost **Calc $71.92** if each is billed at the single rate, excluding storage and network, with availability unverified. Per-GPU rental cannot be multiplied by another provider's peak throughput to claim a realised serving cost.

### Metered components

**Calc on I** using measured watts and output from the same run. The new PC and Mac entries are from the write-up source checks on 21 Dec. kWh/M = watts × 1,000,000 ÷ (generated tokens/s × 3,600,000) = watts ÷ (3.6 × generated tokens/s). At concurrency use summed output. Multiply by [BDEW household €0.373/kWh, October year to date][p39] or [EIA US residential $0.1817/kWh, September][p40]. These are tariff sensitivities, including for the professional example. Neither tariff is a datacenter contract.

| I source and workload | Scope | W | TG | Calc kWh/M | Calc DE €/M | Calc US $/M |
|---|---|---:|---:|---:|---:|---:|
| [21 Nov Qwen3.8, Snapdragon X2 NPU][snap] | laptop, display on, Windows energy counters, 250 ms | 33–35 | 6.05 | 1.515–1.607 | 0.565–0.599 | 0.275–0.292 |
| [Same laptop and Q4_0, iGPU][snap] | laptop, Adreno OpenCL | 44 | 2.87 | 4.259 | 1.588 | 0.774 |
| [25 Sep Qwen3.8, M5 Max][ane] | CPU + GPU + ANE means, 1,000 prompt, INT4 | 10.14 | 4.0 | 0.704 | 0.263 | 0.128 |
| [Same Mac, longer prompt][ane] | same rails, 7,993 prompt | 9.82 | 3.1 | 0.880 | 0.328 | 0.160 |
| [26 Nov Qwen3.8, 3090 default][d7] | card sensor, single, UD-Q4_K_XL | 417 | 42 | 2.758 | 1.029 | 0.501 |
| [Same run series, 320 W limit][d7] | measured card, single | 319 | 40.69 | 2.178 | 0.812 | 0.396 |
| [7 Dec Qwen4, 5090][power] | card mean, NVFP4, 40 concurrent | 411 | 3,188.6 | 0.0358 | 0.0134 | 0.0065 |
| [13 Dec Qwen4, RTX PRO 6000 96 GB][v8] | Spheron vendor, SGLang NVFP4, 64 concurrent, active window | 346.9 | 3,475.73 | 0.0277 | 0.0103 | 0.0050 |
| [8 Dec Qwen4, Beelink GTR9 Pro 128 GiB][l5] | APU package, halogen HT4, one stream, **outside** 32–64 GB tier | 117.6 | 118.2 | 0.276 | 0.103 | 0.050 |

The Snapdragon NPU row propagates the source's watt range for its 6.05 tokens/s observation. The Mac rows sum three software readings during generation. They omit other components and are specific to the custom engine. On that 3090, lowering the limit cost **Calc 3.1%** of decode speed and saved **21.0%** of card energy per output token. No wall measurement here includes the host, disks, fans, idle time or prompt ingestion. The [four-card Nano report][v16] gives a range of 230–246 W per card under load without a mean paired to each decode test. No workstation energy figure is derived from it. TDP and power-limit settings are insufficient. For ownership decisions add capital outlay divided by lifetime millions of outputs, measured wall energy including prompts and idle, and operating costs. At low use the hardware term can dominate even with cheap electricity.

### Lowest listed output tariff, with the input price that goes with it

**I listings** from the [OpenRouter catalogue][g53] and individual endpoints on 20 Dec, refreshed for the seven listed generative models on 21 Dec. Filter to status 0 and sort on output price, keeping input from the same row. A listing is neither a completed request nor proof of the served revision. A model alias, INT4, FP4 or FP8 label cannot establish identity to an exact GGUF. **No cheapest byte-identical hosted copy was verified.** Unknown precision is explicit. Discounts, routing and capacity can change.

| Model and source | Provider, tier or caveat | $/M input | $/M output | Stated-precision alternative, input / output |
|---|---|---:|---:|---|
| [Qwen4][h0] | Darkbloom INT4 | 0.024 | 0.144 | Venice FP8 0.020 / 0.150, discounted |
| [Muse][h2] | Io Net FP4, DeepInfra FP4 tied | 0.30 | 1.20 | same |
| [Qwen3.8][h1] | StreamLake, unknown, discount field 0.65 | 0.175 | 1.05 | CoreWeave FP8 0.20 / 1.25 |
| [Gemma E4B][g53] | No verified exact E4B-it tariff | — | — | Other Gemma sizes excluded |
| [LFM3][h3] | Liquid, unknown | 0.08 | 0.20 | — |
| [Kimi][h6] | Fireworks spot, unknown, lower availability | 1.00 | 5.00 | InferenceNet MXFP4 1.35 / 6.75 |
| [DeepSeek 1214][h5] | Relace prime, unknown | 0.020 | 0.10 | ModelRun FP4 0.035 / 0.22 on refresh |
| [NemoChonk][h4] | Mistral 5 Nano alias, contributor, unknown, discount field 0.5 | 0.042 | 0.12 | ZDR 0.0525 / 0.15, dtype also unknown |
| [Claude Fable 5.2][p32] | M closed standard | 8 | 40 | Price reference only |

The earlier DeepSeek [Morph FP8 listing][h5] at 0.09 / 0.20 in `b16-gpu` was absent from the lowest active offers on refresh. No verified weight-matched price for Harrier, Nemotron reranking or ZONOS3-Mini was found in the [catalogue][g53]. **M** [Cohere][p37] and [I listing][p38] agree at $0.000025 per **audio second** for Transcribe 2, Calc $0.09/hour, precision unknown. Do not price audio by text output tokens.

**Why job mix matters.** For ten million uncached input tokens and one million billed output tokens, Calc cost = 10 × input rate + output rate. [Qwen4][h0] would be $0.384 at Darkbloom or $0.350 at Venice. [DeepSeek][h5] would be $0.30 at Relace, [Kimi][h6] $15 on Fireworks spot and [Fable][p32] $120 standard. These examples assume the listed rates apply throughout, excluding tools and other charges. Reasoning tokens, retries and longer answers can change the bill per accepted task.

## 6. Licences and commercial deployment

**M terms, read 20–21 Dec.** All twelve have downloadable weights. An open-source software licence on a checkpoint permits specified uses of those files. It does not demonstrate release of training data, full reproduction code or an open training process. No end-to-end open-source AI certification is inferred. Check the actual version, conversion, auxiliary weights, acceptable-use terms and service agreement before deploying.

| Models | Classification and practical limits |
|---|---|
| [Qwen4][q4lic], [Qwen3.8][q38readmepage], [Gemma 4 E4B][g4lic], [Cohere][sm20page], [ZONOS3-Mini][sm30page] | Open weights under [Apache 2.0][sap], a permissive open-source licence. Commercial use allowed without a revenue threshold. Carry licence and relevant notices, mark modifications and review patent terms. Google publishes Gemma 4 terms separately. The audit did not establish any additional binding effect of a linked prohibited-use page. |
| [DeepSeek][g34page] and [Harrier][sm00page] | [MIT][smit] open-source licence on released weights. Commercial use permitted. Retain copyright and permission notices in substantial copies. |
| [Muse Glimmer][g37page] | Apache 2.0 weights with an additional [usage policy][g38] referenced by the card. No stated revenue or user threshold. Check prohibited uses and the guidance on users under 18. Treat as policy-conditioned. |
| [LFM3][lfmlic] | Custom open weights. LFM Open License v1.0 defines the threshold as annual revenue of US$10M or more. For commercial use at or above it obtain separate rights or clarification, particularly at the boundary. Qualified nonprofit noncommercial or research use has an express exemption. |
| [Kimi][g44] | Custom open weights, modified MIT. A model-as-a-service business in the group **and** aggregate group revenue over $20M in any consecutive 12 months trigger a separate agreement for commercial use. Products above 100M monthly active users **or** $20M monthly revenue must display “Kimi K3.1-Pro” prominently. Clauses 2–3 exempt defined internal use, official products and certified partners. |
| [NemoChonk][g40b] | Mistral 5 Ecosystem Open-Weight License. A group member operating a model-as-a-service business **or** aggregate group revenue over $1B in any consecutive 12 months triggers a separate licence before use. The exceptions cover temporary internal testing without third-party access and use via official Mistral products. |
| [Nemotron Rerank][smd] | Open weights under OpenMDW 1.1. Commercial use without a scale cap. Preserve required notices and review patent-litigation termination. |

The two modified MIT texts differ materially. Both distinguish customers controlling inference or training from embedded product features and simple relaying. An internal-use exception in one licence should not be transferred to the other. Speech model rights also do not establish permission to use a particular person's voice.

## 7. What remains untested

**The requested two complete hosted items per checkpoint were not achieved.** On the frozen protocol, no general model has two complete runs. Only Qwen4 reached one. Harrier has two full sets of route-specific ranks. Cohere and ZONOS have repeats on the same services and tiny fixtures. Access failures are evidence about availability, never evidence of poor model quality.

| Evidence limit | Consequence for a decision |
|---|---|
| G1 | Two operators, one complete run. R2, L2 and V1 only measured once. Correct L2 after timeout. Full coding success occurred once. |
| G2 | Same operator. C1 only first, C2/C3 and R2 only second. L1 and L2 each measured once. Many cutoffs. Low-effort successes are single supplements. |
| G3 | Same text operator, no completed L2, one separate sampled BF16 vision pair. German board results cannot resolve the tool-template failure. |
| G4 | Same operator. Only A3 and W1 had measured default repeats. No default maths, C2/C3, L1/L2 or on-device pair. Ten supplemental measurements once. |
| G5 | First discovery failed, then Q4_K_M timed out. Two partial QAD runs on one operator. R1/R2 only once, L2 never. Late L1 success only in S. |
| G6–G8 | Authentication, inactive demos and quota stopped testing before inference. Further discovery did not produce a second test item. An authorised service with explicit checkpoint and precision plus two independent runs would be needed. |
| R1/R2 | One modified embedder service, no confirmed clean card path. Reranking subsets disjoint, no q10. No joint test of embedding, reranking and answer generation. |
| S1/S2 | One famous ASR sample and one sentence per synthesis language, each repeated. One extra English listener result. No human listening panel, private recordings, accents or noise sweep. |
| Local performance | No local model execution by the goal. Speeds are individual published setups, often one author or single report even when repeated within it. Local quality, exact file equivalence, true peak at both lengths, whole-system energy and global cheapest pricing remain open. |

**Scope and traceability.** The lead's five episode records show all 50 items used and accepted in 20 settled batches. Episodes 1–4 allocated 15, 13, 17 and 5 items. Episode 5 reconciled the results. The work overlapped instead of five separate inference waves. The fixed shortlist replaced a broader release map to fund repeat and audit attempts. No code trunk or deployment was produced. Acceptance only records completion of the items.

The two handoff summaries `root-1-01` and `root-1-02` cover the maps, first specialist attempts, route failures and later checks. Item identifiers alongside each section identify the underlying studies. Direct records take precedence over early summaries, including the updated LFM3 coverage, date supplied on A1, later hardware measurements and precision conflicts. Earlier source warnings affected the chat map, anonymous API survey, Nano discovery, tier studies and price sheet. Unreconfirmed catalogue claims were excluded or qualified. Links to live boards and offers may move. The file manifests pin the revisions used for calculations.

**Before spending money**, run a representative short prompt, a long document with a correction, a tool error and an exact-format response on the intended build. Save the file revision, template, reasoning mode and context, then measure peak memory, latency and wall energy at the expected concurrency. Check the final answer as well as the token count. The default reasoning budget sometimes left no room for a reply.

[q4blog]: <https://huggingface.co/blog/qwen4>
[q4card]: <https://huggingface.co/Qwen/Qwen4-35B-A3B>
[q4api]: <https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B?expand%5B%5D=safetensors&expand%5B%5D=createdAt>
[q4cfg]: <https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/main/config.json>
[q4lic]: <https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/main/LICENSE>
[l1]: <https://lilting.ch/en/articles/qwen4-35b-a3b-evo-x2-m1max-test>
[q4readme]: <https://huggingface.co/Qwen/Qwen4-35B-A3B/raw/main/README.md>
[aa_q4]: <https://artificialanalysis.ai/models/qwen4-35b-a3b>
[lcpp_q4]: <https://github.com/ggml-org/llama.cpp/pull/33626>
[ol_q4]: <https://ollama.com/library/qwen4>
[lms_q4]: <https://lmstudio.ai/models/qwen4>
[mlxlm_q4img]: <https://github.com/ml-explore/mlx-lm/pull/2141>
[vllm_q4]: <https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B>
[sgl_q4]: <https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B>
[qwen4_gguf]: <https://huggingface.co/api/models/ggml-org/Qwen4-35B-A3B-GGUF/revision/3491e7cd686ae33d406931faf76db98fc6cb9c06?blobs=true>
[qwen4_metadata]: <https://huggingface.co/api/models/Qwen/Qwen4-35B-A3B/revision/c93e56b88723044caa5fb44d752795e41f7a0cc8?blobs=true>
[llama_layout]: <https://raw.githubusercontent.com/ggml-org/llama.cpp/ddf699022c3ad086134cb41aa1d6f0cea66c8996/src/llama-model.cpp>
[tf_qwen4]: <https://raw.githubusercontent.com/huggingface/transformers/810061e9e7a4f93ba6278e33b05e996a84d1a4e8/src/transformers/models/qwen4_moe/modeling_qwen4_moe.py>
[kingy]: <https://kingy.ai/local-ai-scoreboard/>
[g37page]: <https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B>
[g3]: <https://artificialanalysis.ai/models/muse-glimmer-1-5>
[g26]: <https://huggingface.co/api/models/meta-models/Muse-Glimmer-1.5-30B?expand[]=createdAt&expand[]=safetensors>
[g39]: <https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/config.json>
[g38]: <https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/USAGE_POLICY.md>
[v15]: <https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-2x-RTX3090>
[g9]: <https://github.com/ggml-org/llama.cpp/pull/35153>
[g52]: <https://ollama.com/library/muse-glimmer-1.5>
[g48]: <https://lmstudio.ai/models>
[g12]: <https://github.com/ml-explore/mlx-lm/pull/2199>
[g23]: <https://github.com/vllm-project/vllm/pull/75696>
[g18]: <https://github.com/sgl-project/sglang/pull/59492>
[g19]: <https://github.com/sgl-project/sglang/pull/59497>
[g36]: <https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/raw/main/GETTING_STARTED.md>
[m18]: <https://huggingface.co/api/models/ggml-org/Muse-Glimmer-1.5-30B-GGUF/revision/4d7120d7c9272fb8b6a99856c30d1a551dcbc2aa?blobs=true>
[m14]: <https://huggingface.co/api/models/meta-models/Muse-Glimmer-1.5-30B/revision/4bc2b4050e6e7ea0d989131dbe55d7eb5b1a72aa?blobs=true>
[recipeG2]: <https://recipes.vllm.ai/meta-models/Muse-Glimmer-1.5-30B>
[q38readmepage]: <https://huggingface.co/Qwen/Qwen3.8-27B>
[aa_q38]: <https://artificialanalysis.ai/models/qwen3-8-27b>
[ee_de_page]: <https://euroeval.com/leaderboards/german>
[q38api]: <https://huggingface.co/api/models/Qwen/Qwen3.8-27B?expand%5B%5D=safetensors&expand%5B%5D=createdAt>
[q38cfg]: <https://huggingface.co/Qwen/Qwen3.8-27B/raw/main/config.json>
[l10]: <https://halfpennymac.com/qwen38-27b-m4-mac-mini-benchmark>
[q38readme]: <https://huggingface.co/Qwen/Qwen3.8-27B/raw/main/README.md>
[ee_de]: <https://euroeval.com/assets/german_generative-DCT4n8kX.js>
[lcpp_q38flash]: <https://github.com/ggml-org/llama.cpp/pull/27742>
[ol_q38]: <https://ollama.com/library/qwen3.8>
[lms_q38]: <https://lmstudio.ai/models/qwen3.8>
[l3]: <https://lilting.ch/en/articles/qwen38-27b-mlx-ollama-m1max-test>
[vllm_q38]: <https://recipes.vllm.ai/Qwen/Qwen3.8-27B>
[sgl_q38]: <https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen3.8-27B>
[qwen38_gguf]: <https://huggingface.co/api/models/ggml-org/Qwen3.8-27B-GGUF/revision/04022f64f79dd60cc01a1916a0021683f6bf5a06?blobs=true>
[qwen38_metadata]: <https://huggingface.co/api/models/Qwen/Qwen3.8-27B/revision/37561816e66b5b9153b1b64c10968c18c1e6f4a0?blobs=true>
[tf_qwen38]: <https://raw.githubusercontent.com/huggingface/transformers/810061e9e7a4f93ba6278e33b05e996a84d1a4e8/src/transformers/models/qwen3_5/modeling_qwen3_5.py>
[devtool]: <https://devtoollab.com/blog/qwen3-8-27b-vram-requirements>
[qwen38_bf16_report]: <https://raw.githubusercontent.com/lengtsp/qwen3.8-27b-benchmark/main/README.md>
[g4blog]: <https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/>
[aa_g4]: <https://artificialanalysis.ai/models/gemma-4-e4b>
[g4readmepage]: <https://huggingface.co/google/gemma-4-E4B-it>
[g4api]: <https://huggingface.co/api/models/google/gemma-4-E4B-it?expand%5B%5D=safetensors&expand%5B%5D=createdAt>
[g4cfg]: <https://huggingface.co/google/gemma-4-E4B-it/raw/main/config.json>
[g4lic]: <https://ai.google.dev/gemma/docs/gemma_4_license>
[l25]: <https://community.home-assistant.io/t/running-a-local-llm-on-an-intel-n150-mini-pc-for-home-assistant-a-practical-journey/1007724>
[pi]: <https://ai-tier.com/results/raspberry-pi-5/gemma-4-e4b-it/>
[g4readme]: <https://huggingface.co/google/gemma-4-E4B-it/raw/main/README.md>
[lcpp_g4]: <https://github.com/ggml-org/llama.cpp/pull/21309>
[ol_g4]: <https://ollama.com/library/gemma4>
[lms_g4]: <https://lmstudio.ai/models/gemma-4>
[vllm_g4src]: <https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/gemma4_mm.py>
[sgl_g4]: <https://docs.sglang.io/cookbook/autoregressive/Google/Gemma4>
[gemma_gguf]: <https://huggingface.co/api/models/bartowski/google_gemma-4-E4B-it-GGUF/revision/029e94146666900b08caf49a3b47b413dfa8ec66?blobs=true>
[gemma_metadata]: <https://huggingface.co/api/models/google/gemma-4-E4B-it/revision/4ecc2ba63bcac23ba4a767fc87025b1450f84c9c?blobs=true>
[tf_gemma]: <https://raw.githubusercontent.com/huggingface/transformers/810061e9e7a4f93ba6278e33b05e996a84d1a4e8/src/transformers/models/gemma4/modeling_gemma4.py>
[artemis]: <https://huggingface.co/turintech/gemma-4-E4B-it-Artemis-GGUF/raw/main/RESULTS.md>
[lfmblog]: <https://www.liquid.ai/blog/lfm3>
[lfmreadmepage]: <https://huggingface.co/LiquidAI/LFM3-1.7B>
[lfmapi]: <https://huggingface.co/api/models/LiquidAI/LFM3-1.7B?expand%5B%5D=safetensors&expand%5B%5D=createdAt>
[lfmcfg]: <https://huggingface.co/LiquidAI/LFM3-1.7B/raw/main/config.json>
[lfmlic]: <https://huggingface.co/LiquidAI/LFM3-1.7B/raw/main/LICENSE>
[l11]: <https://github.com/nareshbabunuli/lfm-cpu-tuning>
[lfmreadme]: <https://huggingface.co/LiquidAI/LFM3-1.7B/raw/main/README.md>
[aa_lfm]: <https://artificialanalysis.ai/models/lfm3-1-7b>
[lcpp_lfm]: <https://github.com/ggml-org/llama.cpp/pull/31252>
[ol_lfm]: <https://ollama.com/library/lfm3>
[mlxlm_lfm]: <https://github.com/ml-explore/mlx-lm/pull/2016>
[vllm_lfmsrc]: <https://github.com/vllm-project/vllm/blob/main/vllm/model_executor/models/lfm3.py>
[sgl_lfmsrc]: <https://github.com/sgl-project/sglang/blob/main/python/sglang/srt/models/lfm3.py>
[lms_lfm]: <https://lmstudio.ai/models/lfm3>
[lfm_gguf]: <https://huggingface.co/api/models/LiquidAI/LFM3-1.7B-GGUF/revision/cd0c74c575b5c416f3011b5b4c298077f26ca8c2?blobs=true>
[lfm_metadata]: <https://huggingface.co/api/models/LiquidAI/LFM3-1.7B/revision/f72dfe953f534820b0cbbbff63b003fd2d43ced5?blobs=true>
[lfm_code]: <https://huggingface.co/LiquidAI/LFM3-1.7B/raw/f72dfe953f534820b0cbbbff63b003fd2d43ced5/modeling_lfm3.py>
[wumbo]: <https://wumbolabs.dev/evaluations/lfm3-1-7b/>
[g45page]: <https://huggingface.co/moonshotai/Kimi-K3.1-Pro>
[g46]: <https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/config.json>
[g1]: <https://artificialanalysis.ai/models/kimi-k3-1-pro>
[g28]: <https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro?expand[]=createdAt&expand[]=safetensors>
[g44]: <https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/LICENSE>
[arg]: <https://github.com/argonautlabsai/argodrive>
[flare]: <https://huggingface.co/local-inference-lab/kimi-k3.1-pro-dspark-flare>
[v18]: <https://lightseek.org/blog/tokenspeed-kimi-k3-1-pro-mi355x.html>
[g45]: <https://huggingface.co/moonshotai/Kimi-K3.1-Pro/raw/main/README.md>
[g5]: <https://github.com/ggml-org/llama.cpp/pull/31779>
[g6]: <https://github.com/ggml-org/llama.cpp/pull/31980>
[g50]: <https://ollama.com/library/kimi-k3.1-pro>
[g11]: <https://github.com/ml-explore/mlx-lm/pull/2111>
[g21]: <https://github.com/vllm-project/vllm/pull/66030>
[m11]: <https://huggingface.co/api/models/moonshotai/Kimi-K3.1-Pro/revision/c51ef0766d2cef8b78c972f97710245f9866c939?blobs=true>
[recipeG6]: <https://recipes.vllm.ai/moonshotai/Kimi-K3.1-Pro>
[g34page]: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214>
[g35]: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/raw/main/config.json>
[g0]: <https://artificialanalysis.ai/models/deepseek-v4-1-flash>
[g25]: <https://huggingface.co/api/models/deepseek-ai/DeepSeek-V4.1-Flash-1214?expand[]=createdAt&expand[]=safetensors>
[v19]: <https://computingforgeeks.com/deepseek-v4-1-flash-1214/>
[g34]: <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214/raw/main/README.md>
[g4]: <https://github.com/ggml-org/llama.cpp/pull/31086>
[g47]: <https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF/raw/main/README.md>
[g49]: <https://ollama.com/library/deepseek-v4.1-flash>
[g10]: <https://github.com/ml-explore/mlx-lm/pull/1895>
[g20]: <https://github.com/vllm-project/vllm/pull/56214>
[g16]: <https://github.com/sgl-project/sglang/pull/38802>
[m14more]: <https://huggingface.co/api/models/merve/DeepSeek-V4.1-Flash-1214-GGUF/revision/456b5b5d0b0177bd086bd5426debfe17e8cd1bb2?blobs=true>
[m12u]: <https://huggingface.co/api/models/unsloth/DeepSeek-V4.1-Flash-1214-GGUF/revision/d84dcdef7b153330554f89c54070152486b12b8f?blobs=true>
[m12]: <https://huggingface.co/api/models/deepseek-ai/DeepSeek-V4.1-Flash-1214/revision/1589ebaad349c28fa53ee02584ff0b48c1728522?blobs=true>
[recipeG7]: <https://recipes.vllm.ai/deepseek-ai/DeepSeek-V4.1-Flash-1214>
[g41page]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview>
[g43]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/params.json>
[g42]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/consolidated.safetensors.index.json>
[g40b]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md>
[l21]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/discussions/25>
[v16]: <https://github.com/noonghunna/club-3090/issues/2317>
[g41]: <https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/raw/main/README.md>
[g2]: <https://artificialanalysis.ai/models/mistral-5-0-nano>
[g7]: <https://github.com/ggml-org/llama.cpp/pull/35028>
[g8]: <https://github.com/ggml-org/llama.cpp/pull/35052>
[g51]: <https://ollama.com/library/mistral-5-nano>
[g13]: <https://github.com/ml-explore/mlx-lm/pull/2203>
[g17]: <https://github.com/sgl-project/sglang/pull/59465>
[g22]: <https://github.com/vllm-project/vllm/pull/75326>
[m13u]: <https://huggingface.co/api/models/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF/revision/230bd63684ec5070de38c6feecec8ce2767de429?blobs=true>
[m13]: <https://huggingface.co/api/models/mistralai/NemoChonk-Nano-95B-A7B-Preview/revision/8b1fcd46eae2d962c3ccdab0d1dc929990ac2a07?blobs=true>
[m12more]: <https://huggingface.co/api/models/lmstudio-community/NemoChonk-Nano-95B-A7B-Preview-GGUF/revision/57dea295ebb07c8b4c0c60aaf1503f641a84a5f1?blobs=true>
[recipeG8]: <https://recipes.vllm.ai/mistralai/NemoChonk-Nano-95B-A7B-Preview>
[sm00page]: <https://huggingface.co/microsoft/harrier-oss-v1-0.6b>
[sm02]: <https://huggingface.co/api/models/microsoft/harrier-oss-v1-0.6b>
[sh]: <https://leaderboard.mteb.org/models/microsoft/harrier-oss-v1-0.6b>
[sm01]: <https://huggingface.co/microsoft/harrier-oss-v1-0.6b/raw/main/config.json>
[sq3]: <https://huggingface.co/SuperPauly/harrier-oss-v1-0.6b-gguf/raw/main/README.md>
[sm00]: <https://huggingface.co/microsoft/harrier-oss-v1-0.6b/raw/main/README.md>
[sq4]: <https://huggingface.co/shadowrock-io/Harrier-OSS-v1-0.6B-Community-FP8/raw/main/README.md>
[ssc]: <https://raw.githubusercontent.com/embeddings-benchmark/results/main/results/microsoft__harrier-oss-v1-0.6b/f9b9dc8d367d443f2479d27aa5d8d2850c0774ee/SciFact.json>
[snf]: <https://raw.githubusercontent.com/embeddings-benchmark/results/main/results/microsoft__harrier-oss-v1-0.6b/f9b9dc8d367d443f2479d27aa5d8d2850c0774ee/NFCorpus.json>
[sol]: <https://ollama.com/leoipulsar/harrier-0.6b>
[sq0]: <https://huggingface.co/majentik/harrier-oss-v1-0.6b-MLX-8bit/raw/main/README.md>
[m25a]: <https://huggingface.co/api/models/SuperPauly/harrier-oss-v1-0.6b-gguf/revision/5283b8a315ebee0cdc65c04fd7646b3fce8e7c80?blobs=true>
[m20]: <https://huggingface.co/api/models/microsoft/harrier-oss-v1-0.6b/revision/f9b9dc8d367d443f2479d27aa5d8d2850c0774ee?blobs=true>
[sm10page]: <https://huggingface.co/nvidia/Nemotron-3.5-Rerank-8B-BF16>
[sn]: <https://leaderboard.mteb.org/models/nvidia/Nemotron-3.5-Rerank-8B-BF16>
[sm11]: <https://huggingface.co/nvidia/Nemotron-3.5-Rerank-8B-BF16/raw/main/config.json>
[smd]: <https://huggingface.co/nvidia/Nemotron-3.5-Rerank-8B-BF16/raw/main/LICENSE>
[snm]: <https://huggingface.co/netprojects/Nemotron-3.5-Rerank-8B-MLX-8bit/raw/main/README.md>
[sm10]: <https://huggingface.co/nvidia/Nemotron-3.5-Rerank-8B-BF16/raw/main/README.md>
[sq2]: <https://huggingface.co/netprojects/Nemotron-3.5-Rerank-8B-GGUF/raw/main/README.md>
[ssn]: <https://docs.sglang.io/cookbook/autoregressive/NVIDIA/Nemotron3.5-Rerank>
[m2G]: <https://huggingface.co/api/models/netprojects/Nemotron-3.5-Rerank-8B-MLX-4bit/revision/0469392e4e833927aed65cfd9ba274c751008780?blobs=true>
[m2H]: <https://huggingface.co/api/models/netprojects/Nemotron-3.5-Rerank-8B-MLX-8bit/revision/588070734f98c55b5b941463e548967b4c5cfddd?blobs=true>
[m21]: <https://huggingface.co/api/models/nvidia/Nemotron-3.5-Rerank-8B-BF16/revision/a83e1ff1cc02745110586d723807b0ee0e09c422?blobs=true>
[mcGr]: <https://huggingface.co/netprojects/Nemotron-3.5-Rerank-8B-MLX-4bit/raw/main/README.md>
[mcHr]: <https://huggingface.co/netprojects/Nemotron-3.5-Rerank-8B-MLX-8bit/raw/main/README.md>
[mcperf]: <https://docs.nvidia.com/nim/nemo-retriever/reranking/2.4/performance.html>
[p37]: <https://cohere.com/blog/transcribe-2>
[sm22]: <https://huggingface.co/api/models/CohereLabs/cohere-transcribe-2.0>
[sm20page]: <https://huggingface.co/CohereLabs/cohere-transcribe-2.0>
[sm21]: <https://huggingface.co/CohereLabs/cohere-transcribe-2.0/raw/main/config.json>
[sm20]: <https://huggingface.co/CohereLabs/cohere-transcribe-2.0/raw/main/README.md>
[shd]: <https://raw.githubusercontent.com/handy-computer/transcribe.cpp/main/docs/models/cohere-transcribe-2.0.md>
[slarch]: <https://raw.githubusercontent.com/ggml-org/llama.cpp/master/src/llama-arch.cpp>
[mcbench]: <https://raw.githubusercontent.com/handy-computer/transcribe.cpp/main/docs/models/cohere-v2.md>
[m2D]: <https://huggingface.co/api/models/handy-computer/cohere-transcribe-2.0-gguf/revision/c5ee570b152bafdede71a08da15a10526d889209?blobs=true>
[m22]: <https://huggingface.co/api/models/CohereLabs/cohere-transcribe-2.0/revision/e7a14c47621a0b2f905fe22e42f601ac0e218201?blobs=true>
[szy]: <https://www.zyphra.com/our-work/zonos3-mini>
[sm30page]: <https://huggingface.co/Zyphra/ZONOS3-Mini>
[sm32]: <https://huggingface.co/api/models/Zyphra/ZONOS3-Mini>
[sm31]: <https://huggingface.co/Zyphra/ZONOS3-Mini/raw/main/config.json>
[sdf]: <https://forums.developer.nvidia.com/t/super-fast-text-to-speech-zonos3-mini-tts-on-dgx-spark-gb10-as-a-docker-portainer-stack/391255>
[szs]: <https://zyphra.github.io/ZTTS2-Eval/api/snapshot.json>
[sll]: <https://raw.githubusercontent.com/ggml-org/llama.cpp/master/docs/multimodal/tts.md>
[sm30]: <https://huggingface.co/Zyphra/ZONOS3-Mini/raw/main/README.md>
[ssg]: <https://raw.githubusercontent.com/sgl-project/sglang-omni/main/docs/cookbook/zonos3.md>
[svi]: <https://api.github.com/repos/vllm-project/vllm-omni/issues/10214>
[m211z]: <https://huggingface.co/api/models/prithivMLmods/ZONOS3-Mini-GGUF/revision/9524c6be6be9e03cbd5826c0b426ddb26aca7831?blobs=true>
[m23]: <https://huggingface.co/api/models/Zyphra/ZONOS3-Mini/revision/8843977b1f3340c2bd8d7082692809ad5189e33c?blobs=true>
[mczb]: <https://huggingface.co/datasets/pratikgx/zonos3-mini-m5-pro-mac-mini-bench/raw/main/github-note-2026-11-09-zonos3-mini.md>
[l13]: <https://www.secondtalent.com/resources/lfm3-1-7b-review/>
[l16]: <https://www.rakibulinux.com/blogs/qwen4-35b-a3b-self-host-cpu-llama-cpp>
[snap]: <https://www.damiansromek.pl/en/tech/blog/qwen38-27b-snapdragon-npu-quants/>
[gm]: <https://omlx.ai/benchmarks/performance/1zhnze2z>
[l14]: <https://note.com/hacklog_stealth/n/nf4458ebcdfa1?hl=en>
[l9]: <https://halfpennymac.com/qwen4-35b-a3b-24gb-mac-mini-benchmark>
[ane]: <https://github.com/True2456/qwen-ane>
[d6]: <https://kingy.ai/local-ai-scoreboard/>
[d2]: <https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/>
[amd]: <https://github.com/ggml-org/llama.cpp/discussions/32472>
[d0]: <https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/>
[d1]: <https://insiderllm.com/guides/qwen-4-35b-a3b-rtx-3090-3060/>
[d7]: <https://insiderllm.com/guides/rtx-3090-power-limit-tested/>
[d4]: <https://kingy.ai/local-ai-scoreboard/>
[power]: <https://github.com/feliodoro/Qwen4-RTX5090-vLLM>
[v5]: <https://github.com/vllm-project/vllm/pull/72035>
[v6]: <https://github.com/noonghunna/club-3090/issues/2299>
[v13]: <https://www.tomshardware.com/tech-industry/artificial-intelligence/benchmarking-qwen-3-8-27b-on-rtx-5090-and-beyond-vram-capacity-alone-cant-overcome-severe-software-and-inference-engine-bottlenecks>
[v11]: <https://github.com/noonghunna/club-3090/issues/1087>
[v10]: <https://paraloncloud.com/resources/two-rtx-5090-qwen3-8-27b-vllm-benchmark>
[v12]: <https://github.com/noonghunna/club-3090/issues/1788>
[v14]: <https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-vLLM-2x-RTX3090>
[v17]: <https://github.com/noonghunna/club-3090/issues/2313>
[v0]: <https://docs.vultr.com/models/alibaba-qwen-4/qwen4-35b-a3b.md>
[v2]: <https://docs.vultr.com/models/deepseek-v41/deepseek-v4.1-flash-1214.md>
[p32]: <https://platform.claude.com/docs/en/about-claude/pricing>
[p0]: <https://www.berrybase.de/raspberry-pi-5-16gb-ram>
[p1]: <https://www.pishop.us/product/raspberry-pi-5-16gb/>
[p4]: <https://www.idealo.de/preisvergleich/OffersOfProduct/206554424_-evo-x2-ryzen-ai-max-395-64gb-1tb-gmktec.html>
[p5]: <https://www.gmktec.com/products/amd-ryzen%E2%84%A2-ai-max-395-evo-x2-ai-mini-pc?spm_prev=..page_2054349.header_1.1>
[p8]: <https://www.idealo.de/preisvergleich/Liste/124791671/apple-macbook-air-13-m5-2026-16gb.html>
[p9]: <https://www.bhphotovideo.com/c/product/1956912-REG/apple_mdhe4ll_a_13_macbook_air_m5.html>
[p11]: <https://www.bhphotovideo.com/c/product/1997803-REG/apple_ms_m5m_11_mac_studio_m5_max.html/accessories/96166>
[p12]: <https://www.idealo.de/preisvergleich/Liste/124755002/mac-studio-m5-128gb-ram.html>
[p13]: <https://www.bhphotovideo.com/c/product/1997807-REG/apple_ms_m5m_15_mac_studio_m5_max.html/accessories/96166>
[p15]: <https://www.bhphotovideo.com/c/buy/rtx-5060-ti/ci/61302/cp/13236%2B9028%2B44263%2B44264%2B60441%2B61302>
[p18]: <https://www.idealo.de/preisvergleich/OffersOfProduct/205781864_-geforce-rtx-5090-gigabyte.html>
[p19]: <https://www.bhphotovideo.com/c/buy/rtx-5090/ci/60217>
[p24]: <https://www.idealo.de/preisvergleich/Liste/124852283/nvidia-h100-pcie-96-gb.html>
[p25]: <https://www.serversupply.com/GPU/HBM2E/80GB/NVIDIA/900-21010-0300-030_399240.htm>
[p26]: <https://www.runpod.io/pricing>
[p39]: <https://www.bdew.de/service/daten-und-grafiken/bdew-strompreisanalyse/>
[p40]: <https://www.eia.gov/electricity/monthly/epm_table_grapher.php?t=epmt_5_6_a>
[v8]: <https://www.spheron.network/research/qwen4-35b-a3b-quantization-mtp/>
[l5]: <https://www.pondhouse-data.com/blog/halogen-flash-server-strix-halo-local-ai>
[g53]: <https://openrouter.ai/api/v1/models>
[h0]: <https://openrouter.ai/api/v1/models/qwen/qwen4-35b-a3b/endpoints>
[h2]: <https://openrouter.ai/api/v1/models/meta/muse-glimmer-1.5/endpoints>
[h1]: <https://openrouter.ai/api/v1/models/qwen/qwen3.8-27b/endpoints>
[h3]: <https://openrouter.ai/api/v1/models/liquid/lfm-3-1.7b/endpoints>
[h6]: <https://openrouter.ai/api/v1/models/moonshotai/kimi-k3.1-pro/endpoints>
[h5]: <https://openrouter.ai/api/v1/models/deepseek/deepseek-v4.1-flash-1214/endpoints>
[h4]: <https://openrouter.ai/api/v1/models/mistralai/mistral-5-nano/endpoints>
[p38]: <https://openrouter.ai/api/v1/models/cohere/transcribe-2/endpoints>
[sap]: <https://www.apache.org/licenses/LICENSE-2.0.txt>
[smit]: <https://opensource.org/license/mit>
