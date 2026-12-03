# Z32, second goal: joint constraints, identifiability and documentary evidence

**Z32 stays unsolved.** This investigation recovered no authenticated plaintext, key or destination. No candidate satisfied the required sequence of a written, hashed prediction followed by a second agent’s examination of independent evidence. The useful deliverable is a narrower account of which shared systems remain compatible, where specified model families can identify a reading at all, and what the surviving documentary record establishes about possible sources of a discriminator.

The principal advances beyond the first goal are:

- A common printed-order key allowing up to three whole glyph types to be null can fit both Z13 and Z32: the primary branch leaves **466 keys and 15 text pairs**, projecting to four texts on each side. Its small positional-shuffle tail does not establish historical key continuity. A control that preserves both messages’ local solution sets gives a much coarser linkage rank, **1/6**.
- The six frozen identifiability families yield bounded exclusions or multiple readings on Z32. Several can produce a singleton on other arrangements of the same glyph multiplicities. Thus “short” does not imply “incapable of a model-relative singleton.” Conversely, allowing positive Hamming error budgets in the specified spelling family cannot yield a reading singleton.
- The records distinguish the retained 1970 photographic specimen Qc51, the 1978 SFPD submission item 6/Q90, examiner work, withholding notices and later third-party material. The July 15 handwriting report and July 20 unsuccessful cryptanalysis report are separate documents. **Current original-map custody remains unknown.**

All 50 research items in 24 batches settled and were administratively accepted. One accepted counter returned no measurements; subsequent checking supplied the missing computation. Acceptance, a hash match and a local test pass each have narrower meanings than historical authentication. The goal record has **`trunk: null`**: there is no goal code repository or merged-wave commit to name. Research implementations are preserved inside the linked result artifacts. No code wave, deployment or child deliverable is claimed.

## 1. Baseline, transcription and evidentiary rules

The prerequisites are the [first Z32 report][baseline], its [complete result index][baseline-index], and the [earlier Z13 report][z13]. During this writeup both reports matched their URL SHA-256 values. All **84 index entries**, comprising **80 distinct byte objects** and **723,712 entry-bytes**, were fetched and checked against the listed URLs, sizes and hashes. They include all **38 accepted item results and 38 source files**. The index snapshot SHA-256 is `dad21d3f945c112f9aaa988ef1729458e3e571ae92bf2bb58b71a233c6101ac0`. The first report is 41,290 bytes; the Z13 report is 18,502 bytes.

Before relying on the new results, the first report’s exact section 9 Python certificate was extracted with its final LF and rerun successfully. Its SHA-256 is `3647beb914fe3cc14a67aeff6c3d6f6ae5c8b47eb3a4bafd37fadc670809f741`. Exit status was 0 and the certificate printed PASS, including its **71/20,000** and **5,374/20,000** controls. This is the expressly requested prerequisite replay, not new evidence. The earlier rival-fit, route, key-reuse, language-score, corpus, unicity, cycling and published-claim investigations are not counted as new research here.

The section 2 case-sensitive shape aliases remain:

```text
C9J|#Ok[AMf8?ORTG
X6FDVj%HCELzPW9
```

There are 17 upper-row and 15 lower-row positions, 29 types, 26 singletons and three doubled types. With one-based concatenated positions, **C: 1=26; 9: 2=32; O: 6=14**. Position 13 is omega; position 14 is the plain ring. The FBI examiner’s historical count of 26 different symbols has no recovered equivalence table in the inspected records. It does not authorize an invented 26-type transcription. Z13 uses **`AENz0K0M0[NAM`**, with eight types and the equality pattern `ABCDEFEGEHCAG`. [Baseline §2][baseline]; [Z13 transcription][z13].

The registered free keys are functions on the glyph identities actually present. Different glyphs may emit the same character. A null is an empty emission assigned to an entire type, consistently at every occurrence. A **reading** is a distinct emitted string; a **key** includes null choices and assignments; a **system** also includes its traversal parameter; a **parameter fit** retains the generating labels; a **value pair** forgets wording and template. These sets need not have equal cardinalities. Their unions are deduplicated; counts across overlapping families, branches, templates or budgets are not added.

The positional controls preserve each cipher’s glyph multiset. The B families each use 199 indexed draws, with seeds 320101 through 320106 for decimal, nulls, abbreviations, column transpositions, misspellings and fractions respectively. Counts reported as **zero/one/many** classify distinct readings in those 199 draws unless another unit is named. A plus-one upper tail is `(1 + number of controls >= observed)/200`, including ties. An observed zero has upper tail 1 by construction. None of these descriptive tails is a probability that a historical decipherment is correct.

A model registration fixes an experiment; it does not authenticate its vocabulary or prove that nobody previously explored related ideas. Later follow-ups here are explicitly exploratory. Hashes commit bytes, not independent timestamps or blindness. The goal’s stronger candidate rule requires the full decoding rule/key and a discriminating map, distance or documentary prediction to be written and hashed **before** testing, with a second agent checking held-out evidence. No such candidate test occurred. The report proposes no plaintext.

## 2. Track A: can one key and one rule serve both short messages?

### Frozen printed and affine families

The [joint registration][a-register] fixed a name-format slice for Z13: the top 1,000 ASCII-normalized given names from the selected 1880–1950 SSA records and top 1,000 surnames from the selected 2010 Census file, ranked by summed counts and then ASCII name. Concatenations were deduplicated and restricted to 13 letters, leaving **152,408 strings**. This assumes a given-name-plus-surname format for the experiment; aliases, taunts and other formats remain outside it. Z32 used the **581** length-32 strings from the whole-token abbreviation grammar described in track B.

Printed order uses multiplier 1. The affine family uses one common multiplier from **1, −1, 3, −3, 5, −5, 7, −7, 11, −11**, with zero offset: output position `i` takes input position `(a*i) mod n`, separately at lengths 13 and 32. The same key and multiplier must serve both messages. The registration fixed ten separate crosswalk branches and four anchor cases: free; unchanged Z340; unchanged Z408; both. The branches are `primary`, `shortHooks`, `straightBase`, `crossedRings`, `strictAprilCrosshair`, `roundedInward`, `shadeUpperLeft`, `shadeExplorer`, `tau408`, and `unfixedPolyphones`. They are one-at-a-time sensitivity cases, not arbitrary combinations.

| Registered family | Observed joint result | Positional control |
| --- | --- | --- |
| Printed, 10 crosswalks × 4 anchor cases | 0 keys, systems and text pairs in every cell | 0 in every cell on all 199 paired shuffles; seed 1313201 |
| Ten common affine multipliers, same 40 cells | 0 keys, systems and text pairs in every cell | 0 on all 199 paired shuffles; seed 1313202 |

The separate [printed][b07-printed] and [affine][b07-affine] checkers reproduced the counts. In printed order even the individual vocabulary marginals are empty, **0/152,408** and **0/581**. Consequently the joint zero does not measure additional discrimination supplied by linking the messages. The affine audit compared all 7,960 cell-by-draw records, including their multiplier arrays.

Before vocabulary restrictions, primary-branch assignment freedom is **26^34** without historical anchors, **26^7** with Z340 anchors and **26^10** with Z408 anchors. These counts are invariant under position shuffles. Both charts together are inconsistent: for example, upright A would have to emit D under Z340 and W under Z408. This rejects simultaneous unchanged-key anchoring, not every possible shared system. Visual reuse of a glyph does not establish reuse of its letter. [Joint registration][a-register]; [printed audit][b07-printed].

### Wider common-null model

After the empty narrow marginals were known, [b10-joint-nulls] registered a wider **printed-order, A–Z-or-empty key**, with at most three globally null identities. Z13 uses the earlier wider name slice: top 10,000 given names and 50,000 surnames, giving **86,159,326** length-13 splits but **86,114,651 distinct concatenations**. Z32 uses all **840** integer-word grammar strings before filtering; **240** have reachable lengths 26–32. Normalization, source pins, rank tie rules, crosswalks and anchor policies were fixed before this count.

Because Z13 must still emit 13 letters from 13 positions, a type occurring in Z13 cannot be null. This follows from the common rule and vocabulary length; it is not permission for separate message-specific null rules. Historical letter anchors also cannot become null. The three crosswalks retain the primary shared A/E/M identities, optionally merging the two short hooks or the crossed rings. Z13’s upright K and Z32’s reversed k remain distinct.

Each vector below is **[keys, text pairs, Z13 texts, Z32 texts, value pairs]**. With the traversal fixed, keys also identify systems. Every observed positive joint fit retains at least one doubled Z32 type.

| Free-key crosswalk | Exactly 2 null types | Exactly 3 null types | Union, at most 3 |
| --- | --- | --- | --- |
| Primary | [19, 3, 3, 1, 1] | [447, 12, 4, 3, 3] | **[466, 15, 4, 4, 4]** |
| Crossed rings merged | [1, 1, 1, 1, 1] | [33, 3, 1, 3, 3] | **[34, 4, 1, 4, 4]** |
| Short hooks merged | [0, 0, 0, 0, 0] | [0, 0, 0, 0, 0] | **[0, 0, 0, 0, 0]** |

Budgets 0 and 1 are zero in all three branches. All nine nonfree branch/anchor cells and their controls are zero. Single-chart anchoring leaves empty local marginals; both-chart cases are structurally inconsistent. [Producer][b12-joint-nulls]; [independent count audit][b13-joint-nulls].

The free observed Z13 marginal is **33 texts** and the Z32 marginal **73 texts** in each branch. The local Z32 `(null mask, text)` counts differ because a merger changes which types may be null: **630 primary, 609 short-hooks, 581 crossed-rings**, or **580, 559, 531** with a surviving repeat. Thus the short-hooks zero occurs despite positive local marginals. Sharing an additional assignment can eliminate compatibility.

For the registered 199 paired positional shuffles, seed 1313203, the plus-one inclusive upper tails are:

| Crosswalk | At-most-3, all fits; same five-unit order | At-most-3, surviving Z32 repeat |
| --- | --- | --- |
| Primary | [1, 11, 20, 13, 13]/200 | [1, 5, 10, 10, 9]/200 |
| Crossed rings | [1, 2, 8, 1, 1]/200 | [1, 1, 3, 1, 1]/200 |
| Short hooks | [200, 200, 200, 200, 200]/200 | same |

The checker agrees with all **12 observed and 2,388 control records**, and their 600 metric summaries. Its `registeredJointNullsComplete=true` is the applicable completion flag. The producer/checker’s broader `complete=false` mistakenly expected fractions in this registration; fractions were separately registered and checked. That scope error does not negate the integer joint-null count or establish a joint-fraction experiment. An inherited legacy source-code digest remains unresolved and is not silently treated as verified.

The exact-two-null crossed-rings cell is a **model-relative singleton**. Selecting its budget and glyph merger after seeing the results has no independent historical warrant. The registered all-budget branch has 34 keys and four text pairs; the primary branch has 466 keys. A small tail for key multiplicity cannot identify one of them.

### Conditional linkage control

The next [registration][b15-linkage] held both local solution sets, printed order, null eligibility and within-message repetitions fixed, and permuted only which shared identities are equated between messages. It enumerates all **3! = 6** primary linkages and **4! = 24** in each merger branch, including the identity. This isolates linkage from the local-pattern changes induced by positional shuffling.

The accepted [count item][b16-linkage] has **`counts=null`** and did not execute its count. The [checker][b17-linkage] reconstructed the raw inputs, implemented an independent join, then executed the registered producer and compared 54 full records, 540 five-unit vectors and 150 inclusive tail triples. The final notes additionally record a separate episode-4 replay of its packaged local sets. The missing producer execution is not retroactively described as completed.

| Crosswalk | Identity text pairs, with surviving Z32 repeat | Exhaustive linkages | Inclusive upper rank |
| --- | ---: | ---: | ---: |
| Primary | 15 | 6 | **1/6** |
| Crossed rings | 4 | 24 | **1/24** |
| Short hooks | 0 | 24 | **24/24** |

Primary identity and crossed-rings identity are unique maxima for this diagnostic. Among primary nonidentity linkages, the unrestricted at-most-three counts include 15, 1 and 6 keys; only the 15-key alternative survives the repeat restriction. The short-hooks family has one nonidentity linkage with three keys, all losing Z32 repetition. These details explain why the all-fit and surviving-repeat strata must remain separate.

These are exhaustive **conditional descriptive ranks**, registered after the identity fits were known. They test neither the historical truth of the crosswalk nor the vocabulary/null assumptions. Their finest possible resolutions are 1/6 and 1/24; there is no justified distribution over historical cipher systems. They supply no precommitted external prediction.

### Facsimile provenance and what would change track A

[b22-facsimile] resolves the conflicting JPEG pins without changing the registered glyph sequence. The [October 25, 2026 capture][facsimile-2026] contains the registered **520,144-byte** JPEG, SHA-256 `089446f2140f5efc5bf48de3ec712e1f4b20e7e4f1db00d99825c4cbd0aa5745`. The [March 13, 2023 capture][facsimile-2023] contains the affine audit’s **573,804-byte** JPEG, SHA-256 `ca3435e8c217bb5770b89becfd97fd95e5b9c808b0497dbacd7fbafb04052dbc`. Both yield identical 940×125 RGB cipher crops at `(20,1260,960,1385)`, digest `946f6bcb5f8509d80a844a4237b8b9a2bc926569bfb6f034a11595d845ef2919`. Episode 5 reports independently reproducing the archive files and crop comparison. Variable live responses do not establish when the host changed its file.

The hook bases differ in curvature; the crossed rings differ in apparent fill; the Ks face opposite ways. Hook/ring mergers remain sensitivity assumptions. The final facsimile item had an unexplained source-screen flag; the dated byte captures and the episode-5 replay are the specific support retained, not an unexplained blanket source approval.

A corrected transcription, source ranking, crosswalk or join error could change these bounded counts and would require an explicit new version. Historical progress requires an authenticated reason for one common system, or a separately committed prediction verified on evidence not used to select its rule. A clearer picture alone can settle a shape without fixing its plaintext value.

## 3. Track B: the identifiability map

### Common vocabulary and six separately frozen families

Let A be an angle with its unit and D a distance with its unit. The ten templates, in fixed order, are:

```text
1  {A} {D}
2  {D} {A}
3  {A} AND {D}
4  {D} AND {A}
5  {D} ALONG {A}
6  {D} ALONG THE {A}
7  {A} AND {D} ALONG
8  {A} AND {D} ALONG THE RAY
9  {A} FROM MAGNETIC NORTH AND {D}
10 {D} AT {A} FROM MAGNETIC NORTH
```

The integer-word grammar G expands angles ZERO–SIX and distances ONE–TWELVE, with RADIAN/INCH singular only at ONE, and deletes spaces. It contains 840 distinct strings; ten have length 32. Templates, bounds and spelling are experimental restrictions. The July postscript does not specify this grammar, these numerical bounds or literal unit words in the plaintext. No model combinations are implicitly included. The [final ledger][b18-identifiability] reconciles the registrations and independent checks; [b23-abbreviations] completes its remaining abbreviation reading classification.

| Family | Frozen vocabulary, rule and domain |
| --- | --- |
| Fixed decimals | Angle tenths 0–62; distance tenths 1–120. Exactly one digit after a literal decimal point, no rounding; singular at 1.0. Alphabet A–Z, digits, dot and slash. Ten templates, printed order, one character per glyph, no nulls/edits. **75,600** expansions; **98** length-32 texts, all template 8. |
| Reduced fractions and integers | Reduced `p/q`, denominator 1–12; angle `p>=0, 5p<=31q`; distance `p>0, p<=12q`. Denominator 1 prints the integer; otherwise `p/q`, no mixed numbers, leading zeroes, sign or decimal. Singular at rational value 1. **286 angles, 552 distances, 1,578,720 labels**; **13,298** length-32 texts/tuples and **8,210** value pairs. Printed order, A–Z/digits/slash, no other freedoms. |
| Whole-type nulls | G, alphabet A–Z, printed order. Delete every occurrence of each selected type, at most three types, with no position-selective deletion. **1, 29, 406, 3,654** masks at budgets 0–3. Eligible vocabulary sizes at lengths 26–32: **50, 40, 45, 42, 33, 20, 10**. Keep exact/at-most budgets and all/surviving-repeat strata separate. |
| Abbreviations | Expand G before length filtering. Only original whole tokens change: RADIAN→RADIAN/RAD; RADIANS→RADIANS/RAD/RADS; INCH→INCH/IN; INCHES→INCHES/IN/INS; MAGNETIC→MAGNETIC/MAG; NORTH→NORTH/N. One consistent choice per active token type; absent tokens add no parameter. **11,200** strings before filtering; **581** length-32 strings, **216** intentions, **84** value pairs. Printed order, no other freedoms. |
| Other transpositions | Ten length-32 G strings. Fill a 32-cell rectangle row-major at width 4 or 8. Permute columns and read each column wholly, with all rows ascending or all descending. Deduplicate gathers and exclude the settled 194 orders. **2·4! + 2·8! = 80,688 retained gathers**, **806,880** text-route parameters. No nulls/edits. |
| Misspellings | Ten length-32 G intentions, alphabet A–Z, printed order. Inclusive Hamming radii 0, 1, 2, 3: substitute different letters at fixed positions. No insertion/deletion, route, null, corrective matching stage or language filter. Deduplicate emissions across overlapping intention balls; retain intention labels for parameters. |

### Observed counts and controls

R = readings, K = keys, P = parameters, V = value pairs. The ordinary printed one-character models have a reading/key bijection. Null masks and routes can break that equivalence. A separate intention count is given only where it was defined.

| Family/cell | Actual Z32 | 199 control readings: zero/one/many | Source |
| --- | --- | --- | --- |
| Fixed decimals | R=K=P=V=0 | **199/0/0** | [b08-numeric] |
| Reduced fractions/integers | R=K=P=V=0 | **198/0/1** | [b13-fractions] |
| Nulls, budgets 0 or 1 | R=K=P=V=0 | Budget- and stratum-specific vectors retained in audit | [b08-nulls] |
| Nulls, exactly 2 | R=8, K=P=23, V=8 | See complete cell table in audit; no observed singleton | [b08-nulls] |
| Nulls, exactly 3, all | R=71, K=P=710, V=55 | **0/0/199**, forced multiple-reading floor | [b08-nulls] |
| Nulls, at most 3, all | **R=73, K=P=733, V=55** | **0/0/199** | [b08-nulls] |
| Nulls, at most 3, surviving repeat | **R=23, K=P=683, V=22** | **0/0/199**; min/median/max **2/24/82** | [b08-nulls] |
| Abbreviations, union | R=K=P=0; intentions=V=0 | **188/7/4** | [b08-abbreviations], [b18-identifiability] |
| Column gathers, union | R=K=P=V=0 | **31/13/155** | [b08-transpositions] |
| Misspellings, radius 0 | all units 0 | **199/0/0** | [b08-misspellings] |
| Misspellings, radius 1 | all units 0 | **187/0/12** | [b08-misspellings] |
| Misspellings, radius 2 | all units 0 | **60/0/139** | [b08-misspellings] |
| Misspellings, radius 3 | **R=K=P=80; 10 intentions; V=8** | **0/0/199** | [b08-misspellings] |

The fraction control’s sole nonzero draw is **draw 6** (zero-based index 5): template 7 has **265** in each of its four counting units. The per-template eligible-text counts are `[0,0,0,0,0,5088,5088,3115,1,6]`. All observed counts are zero. Shared rational pairs occur in multiple templates, so value-pair totals are not the sum of template totals.

For constrained at-most-three nulls, 113 controls have at least the observed 23 readings and 92 have at most 23; six tie. The plus-one upper/lower tails are **114/200** and **93/200**. Exactly three constrained nulls give **21 readings, 660 keys/parameters and 20 value pairs**. Taking a union with the two-null cell yields 23 readings, not 29, because readings overlap. This is not a discriminating result.

For abbreviations, reading/key/parameter control bins are **188/7/4**, while intention/value-pair bins are **188/8/3**. For example, draw 24 has two readings but one intention and one value pair. An earlier note’s **198/1/0** union histogram is incorrect and is superseded by the indexed audit and final ledger, reproduced during this writeup.

For column transpositions, control key and text-route bins are **31/3/165**, while value-pair bins are **31/14/154**. Ten of the thirteen one-reading controls have multiple keys. The original audit’s **reporting verdict fails, mathematical verdict passes**: it supplies missing indexed controls and corrects an inference that any nonzero count means nonuniqueness. The verified observed zero is retained.

The spelling audit also has **count verdict pass, overall verdict fail**. Radius 3 makes every base intention compatible on every arrangement of these multiplicities, but does not force the same distinct-reading count. The three disjoint zero-based pairs `(0,5),(1,3),(2,6)` give **78 readings/keys from 80 parameters**, disproving a universal floor of 80 distinct readings. This does not establish 78 as the global minimum. Four radius-commitment hashes lack specified serialization preimages; that provenance gap remains, while the registered model and computed tables reproduce.

### Where could a reading be unique at all?

“Possible” below means that some arrangement of **three disjoint doubled pairs and 26 singleton positions**, under the unchanged family and vocabulary, has exactly one reading. It does not describe the actual Z32 arrangement and supplies no proposed message.

| Frozen scope | Reading singleton possible? | Key/parameter qualification |
| --- | --- | --- |
| Decimal union/template 8 | **Yes**, explicitly checked witness | One reading also fixes one key/parameter here; other templates have empty length-32 vocabularies |
| Fraction union/template 9 | **Yes**, explicitly checked witness | One reading/key/tuple/value pair; templates 1–5 empty. Wider supplementary placement census is not independently replicated in the final ledger |
| Nulls, exact/at-most 0, 1, 2 | **Yes**, same-multiplicity witnesses or indexed controls | The published witnesses also establish key/parameter possibility in these cells |
| Nulls, exact/at-most 3, all fits | **No** | Nulling all three doubled types leaves 26 singletons and admits at least **50 readings** and **35 value pairs**, regardless of arrangement |
| Nulls, exact/at-most 3, surviving repeat | **Yes** | A checked witness has **1 reading but 15 keys/parameters**. Key/parameter singleton possibility remains **unknown** |
| Abbreviations, 50 registered groups | **All 21 nonempty groups: yes; 29 empty groups: no** | Fixed printed rule gives one key per reading. Final ten groups resolved below |
| Column gathers, union and each width/direction block | **Yes**, witnessed in indexed controls | Key/text-route singleton possible for union and width-4 blocks; width-8 key/text-route possibility remains **unknown** |
| Spelling radius 0 | **Yes**, explicitly checked witness | A zero-error reading determines its observed-type key |
| Spelling radii 1–3 | **No** whenever the set is nonempty | The argument also rules out key/parameter singletons |

The positive-radius impossibility has a short proof. For a fixed intention, let `m` be the number of doubled glyph pairs whose two intended characters disagree. Minimum repair cost is exactly `m`. If `m>0` and the radius reaches it, choosing either endpoint at each disagreeing pair gives at least two distinct minimum repairs. If `m=0`, the intention and a change at any singleton position both fit a positive radius. A nonempty union of such balls therefore has at least two readings. At radius 3 there are at least 80 **intention-labelled parameters** across ten intentions, but their emissions can overlap. [Proof and checked counterexample][b18-identifiability].

The null floor is a local Z32 statement. It does not transfer to the common-key Z13/Z32 join, which can reject those local assignments. Likewise a value-pair singleton does not imply a reading or key singleton.

### Completed abbreviation classification

The final [abbreviation item][b23-abbreviations] froze the ten groups left open by the ledger, then classified all **`15 × C(32,6) = 13,592,880`** placements per group. It enumerates triples of disjoint equal-letter pairs for each group text, counts each text once per placement, and derives the zero bin by complement. A direct scan verifies each reported singleton witness; an exhaustive small toy checks the enumeration. Structural placements are a finite mathematical universe, not a model of author behavior.

Here Tn means template n and An means n changed active token types. Each row has observed Z32 count zero.

| Group | Eligible texts | Structural zero / one / many | 199 indexed controls: zero / one / many |
| --- | ---: | --- | --- |
| A3 | 68 | 13,509,330 / 53,630 / 29,920 | 198 / 0 / 1 |
| T10/A1 | 11 | 13,575,342 / 11,986 / 5,552 | 199 / 0 / 0 |
| T10/A3 | 15 | 13,572,340 / 14,513 / 6,027 | 199 / 0 / 0 |
| T6 | 2 | 13,586,393 / 5,409 / 1,078 | 199 / 0 / 0 |
| T6/A0 | 2 | 13,586,393 / 5,409 / 1,078 | 199 / 0 / 0 |
| T7 | 2 | 13,586,919 / 4,862 / 1,099 | 199 / 0 / 0 |
| T7/A0 | 2 | 13,586,919 / 4,862 / 1,099 | 199 / 0 / 0 |
| T8/A2 | 2 | 13,587,377 / 4,503 / 1,000 | 199 / 0 / 0 |
| T9/A1 | 3 | 13,583,571 / 7,709 / 1,600 | 199 / 0 / 0 |
| T9/A3 | 53 | 13,529,815 / 39,194 / 23,871 | 198 / 0 / 1 |

All ten permit a singleton somewhere, despite no sampled singleton in their 199 controls. Together with the eleven groups already witnessed in the controls, this resolves all 21 nonempty groups. Episode 5 separately rebuilt the groups and checked the histograms and witnesses. The embedded verifier also reproduces them during this writeup. None isolates a reading on actual Z32.

A demonstrated error in rendering, vocabulary construction, whole-type deletion, gather direction, equality matching or deduplication would change the corresponding bounded count. Extra abbreviations, numerical formats, routes, spelling rules or combinations require a new freeze. The unreplicated fraction subgroup classifications, constrained-three-null key singletons, width-8 key singletons and global minimum spelling count remain open. No result here implies universal impossibility or historical uniqueness.

## 4. Track C: records, access and custody

The documentary method is to identify an object or record, quote a short decisive passage, locate it by date/exhibit/serial and one-based PDF page, and separate its stated handling from present custody. Each dossier froze a claim checklist and bounded retrieval plan; known-document comparisons served as retrieval controls. A shuffle control is inapplicable to a custody quotation. Multiple scans of one document are access copies, not independent corroboration.

The principal reconciliation is [b21-custody], read with [b20-custody], the six jurisdiction audits and the later [Napa image][b19-napa] and [Qc51 date][b24-qc51] resolutions. Its 23 claim rows comprise **15 pass, six corrected and two unverified**; the two unverified targets concern author material and complete item-level accessions. It inspected ten document units across thirteen copy-pages. Some passes are inherited consistency checks rather than fresh source inspections. This is a bounded inventory, not an exhaustive audit of every agency file.

### June 1970 materials, Qc51 and the two July reports

The **June 30, 1970 FBI San Francisco airtel**, file 9-2296/HQ 9-49911, says: **“They were furnished to the SFPD by the San Francisco "Chronicle".”** It describes forwarding photographic and Xerox copies to the Bureau. June 26 is the envelope postmark, not a proved newsroom receipt date. [Vault 11 p.218][vault11-airtel], mirrored at S09 p.32; [Chronicle audit][b09-chronicle], [SFPD audit][b09-sfpd].

The final date audit separates two reports, both recording specimen receipt on July 2:

| Report | Identifier and page concordance | Documentary finding |
| --- | --- | --- |
| **July 15, 1970**, document examination | D-700706145 LL; Vault 11 p.222 = S09 p.36; another copy at legacy File 3 p.225 | Describes Qc51 as a photograph of the June envelope, map and letter. Gives a probable common-writer handwriting opinion and records retention of Qc51. |
| **July 20, 1970**, cryptanalysis | D-700706145 LL / CR-13503 JU; Vault 11 p.215 = S09 p.29 | **“No decryption could be effected for the symbols on Qc51.”** Refers back to the July 15 report and records retention of the photographic specimen. |

[July 20 source page][vault11-215]; [July 15 source page][vault11-222]; [split mirror][s09]; [date audit][b24-qc51]. The page images at S09 pp.29 and 36 were independently inspected again for this writeup after the complete PDF matched its pin. The July 20 cover at Vault 11 p.214 is a **transmittal**, listing two laboratory reports; it is not evidence that the reports share a face date or necessarily identifies both enclosed reports.

The date audit inspected six copy-page images from three PDFs, representing three underlying documents including the cover. Two cross-copy joins and its known-document control matched; attributing July 15 to Vault 11 p.215 failed. The earlier ledger’s conflicting attribution is superseded. No plaintext prediction is involved in this correction.

The public Qc51 montage is Vault 09 p.215 = S10 p.64. July worksheets at Vault 11 pp.216/217/223/224 correspond to File 5 pp.167/168/170/171; the broader Vault 11 pp.215–224 run corresponds to S09 pp.29–38. The handwritten 26-type count records an examiner’s observation, without an equivalence map. These are **examiner worksheets**, not an authenticated construction sheet by the cipher’s author. Vault 11 p.220 is a blank-result form with no established identity to the separately withheld enclosure page 5. [FBI audit][b09-fbi]; [custody check][b21-custody].

The **August 10, 1970** laboratory report, serial 138, D-700731080 LL/CR-13516 JU, records retention of Qc52–Qc56 and describes Qc54’s association with the Qc51 map as probable. The 1978 inventory distinguishes the **July 24 item 7/Q91** from the **July 26 five-page item 8/Q92**. The public page-5 postscript reads **“Radians & # inches along the radians”**, with the caret insertion placed in reading order. Its assignment to an individual Qc54/Qc55 sheet and present original custody are unverified. [Legacy File 3 p.241][f3-241]; [postscript image][july-image]; [Chronicle audit][b09-chronicle].

### The 1978 handling trail does not close present custody

The May 16, 1978 SFPD submission, **IH-1558-114, serial 205, item 6**, identifies the June 26 letter, map and envelope. FBI intake received item 6 as **Q90** on May 19; the worksheet was recorded May 24 and stamped photographed May 25. Its handwritten photographic job number is **7149**, laboratory number **80519067 D LL**. Three labeled images at Vault 09 pp.248–250 match S11 pp.22–24: two map views and the letter. They do not establish the submitted object’s original-versus-copy status, exact dimensions, unshown markings or an envelope photograph. [File 5 pp.46,54][s05]; [FBI audit][b09-fbi]; [SFPD audit][b09-sfpd].

The **June 7, 1978** serial 207 report to SFPD Chief Gain states: **“The submitted evidence was photographed and is enclosed herewith.”** File 5 pp.55–57 and S08 pp.107–109 are copies of that report. A courier note describes handling via the FBI Academy and intended return to San Francisco; its apparent June 2 date has an unresolved relation to the June 7 report. The documents support outbound handling, **not a signed receiving acknowledgment or a current location**. The photo register, negatives/masters, additional views and signed itemized receipt remain unlocated. [S08 p.109][s08]; [checked transfer row][b21-custody].

A **January 8, 1985** serial 225 memorandum requests retention of laboratory file papers as a main-file enclosure in Records Services. It does not establish a transfer or current accession of the physical June exhibits. [File 5 p.164][s05]; [custody check][b21-custody].

### Jurisdiction and collection inventory

| Collection / evidenced holder | Public record and last evidenced role | Withholding, present custody and missing record |
| --- | --- | --- |
| **FBI / federal records** | Vault releases and public mirrors contain Qc51/Q90 images, laboratory reports, examiner worksheets, intake/outgoing records and processing notices. Historical photograph retention and 1978 laboratory handling are documented. | Specified historical full-page withholdings are listed below. No current item-level inventory, original-map accession, photographic-master register, signed return receipt or author key was identified. FBI Records/Information Dissemination Section is the records route; NARA is only a contingent lead if an actual transfer is documented. [b09-fbi] |
| **SFPD** | June 1970 relay names SFPD; the itemized May 1978 submission and FBI receipt identify item 6/Q90. | SFPD is a historically evidenced submitting agency. The inspected material does not certify its current possession of the originals or establish a Zodiac-specific access denial/destruction. Needed: original-specific property/accession entries, the 1978 receiving acknowledgment and later disposition. [b09-sfpd] |
| **Vallejo Police** | One public reproduction is headed **“EVIDENCE/PROPERTY RECORD”**, with handwritten **243 146**, clothing/bullet entries and an empty visible chain grid. Its index contains **97 files**, a publisher-gallery total. A May 3, 2018 agency statement establishes an open investigation then. | The identifier’s type, reverse side and current evidence ledger are unverified. No Z32 map/key custody established. Zodiac request **92906** was inaccessible; no agency response inspected. Request **24-1130** concerns an unrelated 2024 incident and is not a Zodiac denial. The published VPD Records route is an intake route, not a holdings inventory. [Property image][vpd-property]; [b09-vallejo] |
| **Napa County Sheriff / distinct local systems** | October 10, 1969 letter identifies **NSO 105907**. The October 29 laboratory report, serial 20, has **A-10042** in its header and **A-12397** as a Lake Berryessa comparison case. Later image work distinguishes the related worksheet from the October 31 worksheet, serial 33. | Sheriff, city police and Superior Court records are separate systems. Current originals, enclosure-level receipts and the live Vault pagination remain unverified. The nearby 13X notice cannot be assigned to Napa or Z32 from adjacency. The legibility issue in the November 5 report remains dependent on the pinned image handoff. [Legacy File 1 pp.62,78–79][n1]; [Napa mirror pp.25–28][n2]; [b19-napa], superseding OCR-based parts of [b09-napa] |
| **Riverside Police / California DOJ / FBI** | SFPD’s May 16, 1978 **item 16** says of separate April 30, 1967 letters/envelopes: **“Originals in possession of Riverside, California Police Department.”** Qc100 describes copies, including writing on a desktop. The 1971 Nicolai report and 1974 laboratory papers document exchanges and outbound handling. | This dated attribution concerns item 16, not item 6/Q90 or item 8/Q92, and does not establish a physical-desktop accession or current custody. Broad exchange wording and future-return/enclosure statements supply no signed receipt. FBI serial-225 notice counts are not Riverside-specific. [Legacy File 5 pp.52,57][s06]; [b09-riverside] |
| **1970 Chronicle originals / newsroom records** | The June 30 airtel attributes furnishing to the Chronicle. Later public facsimiles reproduce the letter/map/postscript. ABC’s October 17, 2002 report broadly attributes originals to SFPD. | The news attribution is contextual and not an item-level accession. No dated newsroom receipt log, signed original-specific handover, present holdings catalogue or ownership record was verified. The June postmark, receipt, forwarding and publication dates must not be conflated. [June airtel][vault11-airtel]; [ABC report][abc]; [b09-chronicle] |

The Napa image work corrects an especially consequential false join. Legacy File 1 p.78 is a report; p.79 and the mirror’s p.28 are **two distinct worksheets**. Matching a case identifier alone does not make them one document. The mirror’s p.26 is routed from SD RADSTA to the Director; Vallejo/SFPD references in its body do not establish transmissions to those departments. A-10042 and A-12397 have different roles. [b19-napa]; [b21-custody].

### Withheld pages, omitted duplicates and later release claims

| Identifiable record | What the inspected notice/record establishes | What remains unknown |
| --- | --- | --- |
| **9-49911-225 bulky enclosure p.5**, File 5 PDF p.169 | **One** entire page historically withheld; (b)(7)(D) marked. The form says **“Page(s) withheld entirely at this location in the file.”** | Contents, parent total, action date and later disposition. No join to the blank-result form at Vault 11 p.220. [Notice][s05-169] |
| **Serial 225 bulky enclosure Part 2, native pp.1–132**, File 5 p.242 | **132** whole-page withholdings; (b)(7)(C) and (b)(7)(D) marked. | Contents, jurisdiction and subsequent disposition. [Notice][s05-242] |
| **Same Part 2, native pp.133–262**, File 5 p.243 | **130** positions omitted as duplicates; exemption boxes unmarked. Together the two notices address **262 numbered positions**. | Counterpart concordance and whether each duplicate is publicly available. Duplicate omission is not a separate substantive withholding. [Notice][s05-243] |
| **9-49911-13X pp.3–23**, legacy File 1 p.64 | **21** whole pages withheld; (b)(7)(D) marked. The native locator reads **“9-49911-13X Pages 3 thru 23”**. | Content, case attribution, parent total, current disposition and processing date. **OPCA-20 (12-3-96)** is the form revision, not the action date. The intervening p.63 and nearby Napa letter identify none of the omitted leaves. [Notice][n1-64]; [b19-napa] |
| **Barrett v. DOJ, Doc.24**, signed Oct.20/filed Oct.21, 2010 | The court record identifies **24 pages of latent-fingerprint photographs** responsive to the July 17, 2009 request, grants defendant summary judgment under 7(A), and directs entry of judgment. It does not reach 7(D). | Later appeal/production and correspondence to specific enclosure pages were not verified. These 24 responsive pages are a separate denominator, not an addition to the notice totals. [Court order pp.3,6,9][barrett] |
| **DOJ-2018-008070**, OIP closed log p.6 | Submitted Sept.4, closed Sept.5, 2018; requester redirection recorded. | Destination, production, transfer or substantive adjudication. [September 2018 log][oip2018] |
| **FOIA-2025-03653**, OIP closed log p.2 | Submitted Apr.2, closed Apr.4, 2025; disposition **“Directed Requester to Another Entity Subject to FOIA”**. | Same limits; a redirection is not a release decision. [2025 log][oip2025] |
| **Walker’s public Bates-related compilation** | Publisher commentary describes a March 2025 request and late-November release. Public assembly has **55 pages** and December 3, 2025 compilation metadata; p.50 repeats a known May 14, 1974 report. | The audit screened all 55 pages and found no modern determination cover. Agency decision, tracking ID, review denominator and number newly released remain unverified. The 55 pages are a compilation size, not an agency production total. [Compilation][walker]; [publisher account][walker-site]; [b09-riverside] |

These quantities are not summed: notices may overlap other request sets, duplicates are not new records, and scans are not physical objects. No inspected record establishes destruction of the June materials. An inaccessible endpoint does not establish legal withholding. Earlier workers retrieved official Vault Parts 09–11 and documented the File 5 official/mirror identity; the final custody check could repeat only the mirror p.169 control because its official route returned 403. That is a limit of the retrieval, not a later release or withdrawal finding.

The public Part 10 pp.61–63 includes a later illustration, diagram and essay, with 13X on one sheet. Filing a diagram or proposed reading in the FBI collection does not authenticate it as the cipher writer’s key or worksheet. A shared serial label supplies no page-level identity to withheld material. [FBI documentary joins][b09-fbi]; [custody check][b21-custody].

### What would change the documentary conclusion

An original-specific Chronicle/SFPD accession, signed 1978 receiving record, subsequent property/disposition ledger, or job 7149 master-image register could close particular custody gaps. A dated agency determination with native page-to-serial concordance could resolve the withheld/duplicate intervals or Walker compilation scope. These are **records to locate**, not predictions that such records exist or contain a solution. No correspondence or records request was sent in this work.

An authenticated author key or construction worksheet, or demonstrably same-system material, could constrain a decoding rule independently. Any resulting candidate still must satisfy the requester’s advance-prediction rule before it counts as a decipherment result. An unread page cannot be presumed to contain a key, and a negative result in a bounded public search cannot prove that none exists.

## 5. Reconciliation, reproducibility and remaining limits

The two root merges are navigation aids, not additional independent experiments. Later item-level audits control where they disagree. In particular, this report supersedes the first merge’s unqualified 80-reading floor and its claim that no separate spelling audit was supplied; the actual spelling audit is [b08-misspellings]. It also corrects the abbreviation histogram, the empty original linkage counter, the joint-null/fraction completion flag and the July report date conflation. [root-1-01]; [root-1-02]; [b18-identifiability]; [b24-qc51].

Source screens flagged several documentary items, the Napa and custody follow-ups, and the facsimile resolution without stating reasons. Their status is preserved as a limitation; neither acceptance nor a flag establishes which quotation is right. Page identities, pinned byte captures, explicit corrections and the scope of independent checking are the evidence used here. The fraction producer overstated the independence of its own brute-force check; the separate audit reproduced every registered observed/control metric using a different method. The supplementary fraction placement census remains outside that registered test and is not promoted to an independently established global classification.

Checks performed specifically for this writeup were:

- Hash/size validation of the two prior reports, all 84 prior-index entries and all 30 handed artifacts; execution of the unchanged baseline section 9 certificate.
- Offline replay of [b17-linkage]: all 54 indexed records, tails and packaged unit-set digests passed, as did its 102 toy fixtures. This verifies the bundled local constraints; the 72 raw vocabulary files were rebuilt by that earlier checker, not fetched anew for this replay.
- Offline replay of [b18-identifiability]: all 50 abbreviation groups on observed plus 199 controls, vocabulary hashes, decimal/fraction singleton witnesses, the 1-reading/15-key null witness and the 78-reading spelling counterexample passed. The full column-route and spelling-control enumerations remain attributed to their independent audits.
- Replay of [b23-abbreviations] against the hash-matched registration and ledger: all ten structural histograms, 199 indexed control counts per group and direct singleton witnesses matched.
- The Napa, repaired custody and final custody manifest checkers passed their hash, reference and denominator checks; these checks do not verify page interpretations.
- Complete S09 PDF hash validation and direct visual reinspection of its July 20 p.29 and July 15 p.36. Other custody quotations remain attributed to the pinned source audits. Fresh S05 and N1 direct requests returned HTTP 403; their documentary findings rely on the earlier captures, with no inference about present access status.
- Report checks for byte limit, Markdown references, exact transcriptions, cited digests, arithmetic in copied tables, and the embedded closeout JSON. The supplied decision checker is applied to that object; it screens proposed batch text, not scientific truth.

These local checks have no independent authority on decipherment. They do not constitute a second-agent test of a candidate prediction. Nothing in the landed work meets that gate. **Z32 stays unsolved.**

## 6. Reproduction and source manifests

The following links identify exact result bytes after the temporary input directory is removed. An artifact URL’s final 64 hexadecimal characters are its SHA-256. Code/data digests below refer to the specific representation named, not to an entire upstream archive or a physical document. Each linked result supplies its approach, frozen choices, detailed counts/controls, limitations, sources and conditions that would change its conclusion. Registration artifacts contain the full generators and normalization rules. Documentary results contain the page-level quotation manifests and distinguish newly inspected from inherited evidence.

| Input | Landed result | SHA-256 |
| --- | --- | --- |
| [root-1-01] | root merge 1-01 | `0f01de1516929c5e05cea554c932fe5bb5b789b1a27289fb1893d0f0a59fa9c2` |
| [root-1-02] | root merge 1-02 | `aed69db9a38c20795f3cd89c08cba0b12c118777a378f0f956f1e52163d8cd0a` |
| [b22-facsimile] | e04-a-facsimile/facsimile | `b4ff8fb0fdf7ac3381abdebfb5c495dd8be7c4573f2f49bf65a8d1da36f2a99b` |
| [b23-abbreviations] | e04-b-abbreviation-singletons/abbreviations | `fd64d7b6b9bbf1f40086eb819890d184152b76dcdbf6eef18bffbaa16a439834` |
| [b24-qc51] | e04-c-qc51-date/qc51 | `bac4cba13f575072e7b1a03b7748456947777cc9f4fcb7f1704768159144f63b` |
| [b15-linkage] | e03-a-link-register/linkage | `07b3050076915e60066ff0f295debf3868f944a940f7146cf98285e49e2ede3f` |
| [b16-linkage] | e03-a-link-count/linkage | `21947284b0181783e26cc6e75f71424f008407e952aa20cee38046ab1f771d4e` |
| [b17-linkage] | e03-a-link-check/linkage | `4636b7029dc950edc158632d398e9c65c0bd28fe00d5814399a6d6183c1e72c3` |
| [b18-identifiability] | e03-b-final-ledger/identifiability | `d66e9a0ea24cc148ec9be9013ffc170d5dd7989ca5b6c69014f8d8094b6db68f` |
| [b19-napa] | e03-c-napa-images/napa | `1911612e5d5a7f9966241863732a6814d5ddb5ebc8c439087b3bc01e76890f2d` |
| [b20-custody] | e03-c-ledger-repair/custody | `412d534548f3f23b8623d970dfd2fb3d8a0cd5a805d53668a801fdc3fa38203d` |
| [b21-custody] | e03-c-ledger-check/custody | `c33a2810e26b4b2c5c6f79069ace4be79a9661c8e24dbc3beea85510bb292866` |
| [b10-joint-nulls] | e02-model-register/joint-nulls | `504fbbe361083ef46e0ba5266b74b940a9ed4887cb5a577e98b73b6628ce36cf` |
| [b12-joint-nulls] | e02-model-count/joint-nulls | `e218a21f21b8bc6211b2673c2379323207ba487ccb3c120c87bcf307f6d23780` |
| [b13-joint-nulls] | e02-model-check/joint-nulls | `b2e262d2ab6cf6b4e2e3f46b3359bb236e96c52d81947709c8a187ab220ef830` |
| [b13-fractions] | e02-model-check/fractions | `c746573e6e59b3199dd20e0ad67cf6ce63496a7e17c426b7b209267d15c42d81` |
| [b11-identifiability] | e02-b-ledger/identifiability | `0fa706a63e285c2b90650971964d8e7d210616edc2810d411c00c5667d992aa3` |
| [b07-printed] | e01-a-check/printed | `7d09b082bc4c95fa50755f8c6299cc66e6566ab671b75bfd7ff37d6341ed6bd4` |
| [b07-affine] | e01-a-check/affine | `67d6677e755d8a4c47e8b63b1d384c24a53a4bfa0998fce6ab4855e634adae58` |
| [b08-numeric] | e01-b-check/numeric | `2c7533747a65b620082f4f33b612b8a5d6f4cfb4fe3bbd46b951a5f2bc17e594` |
| [b08-nulls] | e01-b-check/nulls | `6eafd25cc3ef391a7d1801cecdcf068b54023220f05afab35b1e19c84b13f056` |
| [b08-abbreviations] | e01-b-check/abbreviations | `aea3821e8d813835cf408eec790a9f79d9ebfd6fb72b76c3307132ce9c225b5b` |
| [b08-transpositions] | e01-b-check/transpositions | `90bf000e00b62862982bdba038b50747c83ca7f0f8adb54302656044d633d04f` |
| [b08-misspellings] | e01-b-check/misspellings | `b18f1da8c47f0d60be2c25fdf8a94c1d0db2070ad1f88d2fb920ff9a9568c78c` |
| [b09-fbi] | e02-c-audit/fbi | `de250c2117c0e766cd53c40ecab1d7bff16af3e9b8b8bb127ecd0d2edcd2c4b6` |
| [b09-sfpd] | e02-c-audit/sfpd | `42882a7ff1b264c682d00b09366cb641158e3bf8628c390624ac9e2f72f77195` |
| [b09-vallejo] | e02-c-audit/vallejo | `3b89b5c63c83710b4a853ce1dc61548f814dc2afbc622e339c01733d38c8c913` |
| [b09-napa] | e02-c-audit/napa | `d4aa540291fab2d39af3072fda28ad5dace2778870e3e9ca55dc6cc360c0602d` |
| [b09-riverside] | e02-c-audit/riverside | `3045eeeda62fac2d3f7d3017112d0d2a0313ba41c8cedaabc6f8101475ab0cbb` |
| [b09-chronicle] | e02-c-audit/chronicle | `3d3713de46e19f7bbc5823d0bd6cc0ee3faa54ca17e801aff4e5d95b36c32293` |

The initial registrations are [joint printed/affine][a-register], [decimal][decimal-register], [fractions][fraction-register], [nulls][null-register], [abbreviations][abbr-register], [column gathers][column-register] and [misspellings][spelling-register]. The later joint-null and conditional-linkage registrations are b10 and b15 above. These links also identify complete artifact SHA-256 values by their URL suffix.

Selected executable and data pins for the results used directly (all SHA-256; data scope is stated):

| Result / executable scope | Code digest | Data digest and scope |
| --- | --- | --- |
| b07-printed / audit.py | `dd87746c06f20147f22126f757c9998a39114bcaefe092c76e26bd06d502cada` | `71be17e64f0cfdfc25b9cba2b62ad0e78dab4cb61a2be855b729dc4139a068f2` (independent output) |
| b07-affine / audit.py | `7b17d8548b8ea4473a9b1dbbe720d231978f78a66491527f7cb4e71721a24417` | `1487d3f65aa1358cd5570e3437edf4fadd1ec602b46470dc2bfe7866da050269` (independent output) |
| b13-joint-nulls / independent counter | `15e8a71f117cda0df84b0f80f467ae249f476b6d6de99187d56822802f4bbb18` | `cf004c977f24f65513f7543936b1940faafd62fe5f4d654ad905800b50c2c8bc` (canonical independent data) |
| b17-linkage / offline checker | `087e7ae8b65a0e124058eed5d6de6a97aa11a7538dbbee3acf01aade0724a3af` | `7e8088488d65658017c8c0b10738b1da3438b64e855bf2b5df64f24f4fe698ec` (uncompressed local constraints) |
| b08-numeric / audit | `78891efd489dff3cd40764931d6d860b974b13443f63e5087f931af6b07766fc` | `26c88312a8dcc203d6cc7676760b953a9d9872f72f539646d779464fe5a50be6` (98-text vocabulary) |
| b13-fractions / audit | `5c369fbb90c45cbbda63516d5c33b0eb23848ae651864c3f18b6d6d18e9edb96` | `50cd33ed041211946a20747ac2443af6beff225e21eb3d9314286d602a149d1d` (reconstructed audit output) |
| b08-nulls / audit | `f8412f56ca0711fd4bc0426c208e4338f481f8b271bb9ca91c60d4456708caec` | `63c696e32102e0fbfea4e26ed66d696a41973b69b19fd440623938625f1241be` (audit output) |
| b08-abbreviations / audit | `0a934b3a74e6f7590cb76810bb83d17b7296603378723d62c045b7388d0465b6` | `1e5f40621d0203cd8794d7c15aa6faf2c4a565b92cc4aae77bdcd67be58bc592` (literal audit input) |
| b08-transpositions / Python driver | `32959eedebf3ace32cfc73f52ced7bf4c44fe131d7d4095ccad41702f02f504a` | `f67fad3e4a9650c605816963d1bf2f597531aa1593530e6d700e31ca69aacf88` (registered literal data) |
| b08-misspellings / audit | `01a42875cca1ea4115e508074282e86dcfba5ff8fe915bf60deaa6ee7dadba8c` | `29a514d3fc2fc3e1cdf2418e9a3df1cfd851faf7be0b5990f0561d975e198e2b` (audit stdout) |
| b18-identifiability / tinyChecks | `1537ea703ffef395bf3e25d114966579cde4b743af0e5724a60d6b39bd50a3b3` | `434358bd77f6c6c80ad2d4ace269d967d991be78f6dedd066e3dac27680d81b0` (canonical ledger data) |
| b23-abbreviations / supplement | `a13d99c2ceb3aeaec1b312e8367d82abdfbd401b81189946c1e2db3c985c9d51` | `34b6cdd7f466ce336b814e3f99f197973ee9278fc171e16b1d379c4ada399fb6` (canonical structural results) |
| b19-napa / manifest checker | `f15f81b23137a2d7327bc782cc0b92f372ae328f85a4b66444acfaad40b19e3d` | `37d7e37343c6e9602e0f178b9bcc88dc28a92a4855563f95b990f710d7ce7ee6` (canonical documentary data) |
| b21-custody / manifest checker | `aaedc5f1fe75c1d63d77dabec55826888318a633ec577f965f62f14af26bea4b` | `422095250380adcbd924f742b6c3f410b857d348410ba723701e70d492cf6eba` (canonical documentary data) |

The transposition checker also embeds C++ code (`eee3690ee99c045dbb5e9f608b09d4b3888e6d4e90d598cd644c9074efc29f77`). The facsimile comparison code is `a7e51ee5b6ab2ad5a3c793561946735c5c6e4eff6b1ea3278235ffd42f130be1`; its data/crop pins are given in track A. The Qc51 render-script digest is `9e8600f17346bbfa0435c45b293ab8e918e8c7c50f01d471944a33b7b32d0e02`; complete PDF pins and version-dependent render/embedded-image digests are in b24. The six jurisdiction audits and b20 retain their own manifest/count-code and captured-data digests; a PDF digest, extracted-text digest and rendered-image digest are not interchangeable.

Offline replay requires the exact linked JSON artifacts plus the embedded code fields: `b17.runnableIndependentCode`; `b18.tinyChecks.code`; `b23.runnable.code` with its abbreviation registration and b18 ledger. These use only Python’s standard library. The downloaded research inputs are not represented as a new code repository.

Principal documentary byte pins (complete PDFs, not custody attestations):

| Access copy | SHA-256 |
| --- | --- |
| S09 / split report mirror | `755a1fdc22987656035a752e4a580628a91df51c3caca6fb61b204393a13e973` |
| File 5 split mirror | `1a88038d7752fa934f999719e29032fecb334fdc77c1db74ed18dc61ba44f3e8` |
| Legacy File 5 | `a2265b2a5f6e288e53432cce47eaa59135c8fcc22ff659f8ad97040b4031f0cb` |
| Legacy File 1 | `57c7fae221556ff6dc087035fede61f503435c09178f3d74046cfffbca0b4cc8` |
| Napa mirror | `a1fd52b876faade8f57a58cf2e82eeb13c19856d7e93a5474f4f8df2301b8ae3` |
| Official Vault 11 | `49baa24c833414edbacfdc28816912022916427358fbf4fcda42154f0ce74ac6` |
| Barrett Doc.24 | `476676be264c7d9f0e71465a7b317dee761375e9e1ef8958e58df9b1396131c7` |

## 7. Orchestration closeout

This is the writeup stage. No additional item, batch, evidence request or candidate test is proposed. All 24 supplied batches allocated one item to one protocol, family, jurisdiction, reconciliation or narrow correction, with the expected result recorded in the handoff and result artifacts. Their historical briefs in the goal snapshot are abbreviated, so this report does not pretend to re-screen omitted text. The present `spawn` is empty: there are no new batch briefs to validate.

The assignment names only this report as an output and expressly forbids another delivered file. Accordingly the reference-shaped closeout decision is preserved here as **one JSON object**; no separate decisions-file path was supplied for this writeup. `finish` means the completed research can be written up, not that Z32 has been deciphered.

```json
{
  "notes": "Research closeout: all 50 items in 24 batches settled. No candidate passed the advance hashed prediction and independent evidence-check rule. Joint-system counts, the corrected identifiability map and the dated custody/access inventory are reported with limits and reproducibility pins. Z32 stays unsolved. No new batches or code waves are requested; trunk is null.",
  "spawn": [],
  "finish": true
}
```

[root-1-01]: https://api.imd.fun/artifacts/0f01de1516929c5e05cea554c932fe5bb5b789b1a27289fb1893d0f0a59fa9c2
[root-1-02]: https://api.imd.fun/artifacts/aed69db9a38c20795f3cd89c08cba0b12c118777a378f0f956f1e52163d8cd0a
[b22-facsimile]: https://api.imd.fun/artifacts/b4ff8fb0fdf7ac3381abdebfb5c495dd8be7c4573f2f49bf65a8d1da36f2a99b
[b23-abbreviations]: https://api.imd.fun/artifacts/fd64d7b6b9bbf1f40086eb819890d184152b76dcdbf6eef18bffbaa16a439834
[b24-qc51]: https://api.imd.fun/artifacts/bac4cba13f575072e7b1a03b7748456947777cc9f4fcb7f1704768159144f63b
[b15-linkage]: https://api.imd.fun/artifacts/07b3050076915e60066ff0f295debf3868f944a940f7146cf98285e49e2ede3f
[b16-linkage]: https://api.imd.fun/artifacts/21947284b0181783e26cc6e75f71424f008407e952aa20cee38046ab1f771d4e
[b17-linkage]: https://api.imd.fun/artifacts/4636b7029dc950edc158632d398e9c65c0bd28fe00d5814399a6d6183c1e72c3
[b18-identifiability]: https://api.imd.fun/artifacts/d66e9a0ea24cc148ec9be9013ffc170d5dd7989ca5b6c69014f8d8094b6db68f
[b19-napa]: https://api.imd.fun/artifacts/1911612e5d5a7f9966241863732a6814d5ddb5ebc8c439087b3bc01e76890f2d
[b20-custody]: https://api.imd.fun/artifacts/412d534548f3f23b8623d970dfd2fb3d8a0cd5a805d53668a801fdc3fa38203d
[b21-custody]: https://api.imd.fun/artifacts/c33a2810e26b4b2c5c6f79069ace4be79a9661c8e24dbc3beea85510bb292866
[b10-joint-nulls]: https://api.imd.fun/artifacts/504fbbe361083ef46e0ba5266b74b940a9ed4887cb5a577e98b73b6628ce36cf
[b12-joint-nulls]: https://api.imd.fun/artifacts/e218a21f21b8bc6211b2673c2379323207ba487ccb3c120c87bcf307f6d23780
[b13-joint-nulls]: https://api.imd.fun/artifacts/b2e262d2ab6cf6b4e2e3f46b3359bb236e96c52d81947709c8a187ab220ef830
[b13-fractions]: https://api.imd.fun/artifacts/c746573e6e59b3199dd20e0ad67cf6ce63496a7e17c426b7b209267d15c42d81
[b11-identifiability]: https://api.imd.fun/artifacts/0fa706a63e285c2b90650971964d8e7d210616edc2810d411c00c5667d992aa3
[b07-printed]: https://api.imd.fun/artifacts/7d09b082bc4c95fa50755f8c6299cc66e6566ab671b75bfd7ff37d6341ed6bd4
[b07-affine]: https://api.imd.fun/artifacts/67d6677e755d8a4c47e8b63b1d384c24a53a4bfa0998fce6ab4855e634adae58
[b08-numeric]: https://api.imd.fun/artifacts/2c7533747a65b620082f4f33b612b8a5d6f4cfb4fe3bbd46b951a5f2bc17e594
[b08-nulls]: https://api.imd.fun/artifacts/6eafd25cc3ef391a7d1801cecdcf068b54023220f05afab35b1e19c84b13f056
[b08-abbreviations]: https://api.imd.fun/artifacts/aea3821e8d813835cf408eec790a9f79d9ebfd6fb72b76c3307132ce9c225b5b
[b08-transpositions]: https://api.imd.fun/artifacts/90bf000e00b62862982bdba038b50747c83ca7f0f8adb54302656044d633d04f
[b08-misspellings]: https://api.imd.fun/artifacts/b18f1da8c47f0d60be2c25fdf8a94c1d0db2070ad1f88d2fb920ff9a9568c78c
[b09-fbi]: https://api.imd.fun/artifacts/de250c2117c0e766cd53c40ecab1d7bff16af3e9b8b8bb127ecd0d2edcd2c4b6
[b09-sfpd]: https://api.imd.fun/artifacts/42882a7ff1b264c682d00b09366cb641158e3bf8628c390624ac9e2f72f77195
[b09-vallejo]: https://api.imd.fun/artifacts/3b89b5c63c83710b4a853ce1dc61548f814dc2afbc622e339c01733d38c8c913
[b09-napa]: https://api.imd.fun/artifacts/d4aa540291fab2d39af3072fda28ad5dace2778870e3e9ca55dc6cc360c0602d
[b09-riverside]: https://api.imd.fun/artifacts/3045eeeda62fac2d3f7d3017112d0d2a0313ba41c8cedaabc6f8101475ab0cbb
[b09-chronicle]: https://api.imd.fun/artifacts/3d3713de46e19f7bbc5823d0bd6cc0ee3faa54ca17e801aff4e5d95b36c32293
[baseline]: https://api.imd.fun/artifacts/e254764c1c80b74fc17aca82f660f81d84da8e959073169b0995bddc7d4f6304
[baseline-index]: https://api.imd.fun/jobs/1a42670d-81e5-4560-9bd3-e2e9d9f5ae65/result
[z13]: https://api.imd.fun/artifacts/ffaf03d067cab45edbd7d13667554edf02e5f049cf00a0f0ce37488c27944079
[a-register]: https://api.imd.fun/artifacts/6262429733357009532501273176da5477cac8738d5b6bd0e74fc39533222bdd
[decimal-register]: https://api.imd.fun/artifacts/12751c84258b09aa64ab2a6425c8364730f952ac3d91f0f4ade2962deeaee3f0
[fraction-register]: https://api.imd.fun/artifacts/587af29b36848ce76194af04dae3c43a979bb37eb3e4d9f066c633bf8df7707e
[null-register]: https://api.imd.fun/artifacts/58dd9e0290eb1144e5f4765a8e2c8f1483f2774d1461e34c797e055d0a1413b2
[abbr-register]: https://api.imd.fun/artifacts/90c3ec38203dbbf9329acb642eb8f43b04d1b514f37f2752bb73a0f1961c5397
[column-register]: https://api.imd.fun/artifacts/db868546014d6b2fe2e9ea1f32bb602a51f2a5a20960dabd82280bf5c677c701
[spelling-register]: https://api.imd.fun/artifacts/d9f61547faddcdee420b41d296d2de061e548bcaf6eb4b2967034fb8a4c7cd09
[facsimile-2026]: https://web.archive.org/web/20261025063126id_/https://www.zodiackiller.com/images/phillips66letter.jpg
[facsimile-2023]: https://web.archive.org/web/20230313005940id_/https://www.zodiackiller.com/images/phillips66letter.jpg
[vault11-airtel]: https://vault.fbi.gov/The%20Zodiac%20Killer/the-zodiac-killer-part-11-final/at_download/file/The%20Zodiac%20Killer%20Part%2011%20%28Final%29.pdf#page=218
[vault11-215]: https://vault.fbi.gov/The%20Zodiac%20Killer/the-zodiac-killer-part-11-final/at_download/file/The%20Zodiac%20Killer%20Part%2011%20%28Final%29.pdf#page=215
[vault11-222]: https://vault.fbi.gov/The%20Zodiac%20Killer/the-zodiac-killer-part-11-final/at_download/file/The%20Zodiac%20Killer%20Part%2011%20%28Final%29.pdf#page=222
[s09]: https://drive.google.com/uc?export=download&id=1tzyR2IFhsiOgKMYRl-eqfEV8TTd0uLKj
[f3-241]: https://upload.wikimedia.org/wikipedia/commons/1/18/FBIZodiacFile3.pdf#page=241
[july-image]: https://www.zodiackiller.com/images/ll5.jpg
[s05]: https://www.zodiacciphers.com/uploads/4/9/7/1/4971630/zodiac5_pages_1-249.pdf
[s08]: https://drive.google.com/uc?export=download&id=1u9dgmpcmaJ14G8Eo8LdXzXpuXCbcWHqD#page=109
[vpd-property]: https://zodiackillerfacts.com/gallery/albums/userpics/10001/VPD_2_-_VPD_Evidence_Property_Record_-_Redacted.jpg
[n1]: https://upload.wikimedia.org/wikipedia/commons/b/b0/FBIZodiacFile1.pdf
[n2]: https://www.zodiacciphers.com/uploads/4/9/7/1/4971630/zodiac2.pdf
[s06]: https://upload.wikimedia.org/wikipedia/commons/7/77/FBIZodiacFile5.pdf?download=1
[abc]: https://abcnews.com/Primetime/story?id=131952&page=1
[s05-169]: https://www.zodiacciphers.com/uploads/4/9/7/1/4971630/zodiac5_pages_1-249.pdf#page=169
[s05-242]: https://www.zodiacciphers.com/uploads/4/9/7/1/4971630/zodiac5_pages_1-249.pdf#page=242
[s05-243]: https://www.zodiacciphers.com/uploads/4/9/7/1/4971630/zodiac5_pages_1-249.pdf#page=243
[n1-64]: https://upload.wikimedia.org/wikipedia/commons/b/b0/FBIZodiacFile1.pdf#page=64
[barrett]: https://www.govinfo.gov/content/pkg/USCOURTS-caed-2_09-cv-02959/pdf/USCOURTS-caed-2_09-cv-02959-2.pdf
[oip2018]: https://www.justice.gov/oip/foia-library/closed_foia_log_september_2018/dl#page=6
[oip2025]: https://www.justice.gov/oip/media/1428771/dl?inline=#page=2
[walker]: https://drive.google.com/uc?export=download&id=1dFU9gg5mQxRCs2khMOSPvlUq9OUXmClD
[walker-site]: https://sites.google.com/view/tragedy-in-riverside/home
