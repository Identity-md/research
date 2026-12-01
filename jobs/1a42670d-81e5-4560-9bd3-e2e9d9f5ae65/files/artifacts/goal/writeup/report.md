# Z32: research result and reproducible assessment

## 1. Outcome and revision finding

**The intended Z32 plaintext has not been identified by this investigation. The original goal, “solve the Z32 zodiac cipher,” remains unmet.** There is no authenticated message, decoding key, or bomb location to give the requester. The delivered result is a checked account of the evidence, several bounded exclusions, and a constructive demonstration of ambiguity under one explicit cipher model. It is not a successful decipherment or a proof that every possible approach must fail.

The final orchestration notes explicitly distinguish readiness to write the report from solving Z32. They record 38 accepted research items, all settled, and no verified decipherment. Acceptance of an item is not scientific validation of its claims. The goal record has `trunk: null`: there is no goal code repository or merged wave commit to name. Public repositories cited below are research sources, not code produced by this goal.

**Review finding `80eb6f1f40a2dca6a5d80e69fb19aecc3b89c99afcfb06a734e3c09ab8822558`: the substantive observation reproduces.** Applying the two explicit 29-entry keys in section 4 to the two ciphertext rows yields the two different readings the reviewer gives. Each covers all 32 positions and satisfies every repeated-glyph equality. Neither the June letter nor the July postscript chooses between them. The earlier report was not present in the revision checkout, so its line numbers cannot be compared; its cited computation is reproducible from the supplied `b20-rival-fits` result.

The revision response records **disputed**, specifically as a demand to replace the unresolved result with an authenticated plaintext on the available evidence. It does **not** dispute the reviewer's arithmetic or the unmet original objective, and does not claim the finding is fixed. Selecting a fitted sentence would introduce an unsupported answer. The evidence and offline checks below explain why no such selection is justified by the landed results.

## 2. Ciphertext and transcription

The cipher is at the foot of the letter mailed to the San Francisco Chronicle on June 26, 1970. Use the following case-sensitive aliases for the handwritten glyphs, reading the upper row left to right and then the lower row. The aliases name shapes; they are not proposed plaintext letters. [Letter and mailing record](https://www.zodiackiller.com/PLHR.html), [letter facsimile](https://www.zodiackiller.com/images/phillips66letter.jpg).

```text
C9J|#Ok[AMf8?ORTG
X6FDVj%HCELzPW9
```

The row lengths are 17 and 15. Number their concatenation 1–32. There are **29 distinct types: 26 singletons and three types occurring twice**.

| Type | Positions | Visual identity |
|---|---|---|
| `C` | 1, 26 | C opening right |
| `9` | 2, 32 | Upright outline triangle |
| `O` | 6, 14 | Plain ring |

For comparison without font dependencies, the complete sequence of type IDs, assigned on first occurrence, is:

```text
1 2 3 4 5 6 7 8 9 10 11 12 13 6 14 15 16
17 18 19 20 21 22 23 24 1 25 26 27 28 29 2
```

The material distinctions are the filled triangle at 12 versus the outline triangles at 2/32; reversed F at 11 versus upright F at 20; omega at 13 versus the plain ring at 14; dotted ring at 19 versus the crossed ring at 29; and solid square at 5 versus partly shaded square at 24. Names for the unusual singleton forms at 8 and 23 do not change the equality pattern. Shape identity across different ciphers is less certain than identity within this message, so uncertain matches remain free in the key tests below.

`b01-image-crosswalk` and `b13-circle-and-index` support this transcription. During this revision the complete letter facsimile was inspected again: omega is at 13, and 6/14 are rings. The Praetorian audit's claim that 14 is omega is an indexing error and is not carried forward. The separate reproductions depict the same manuscript; they are not independent messages. [Color facsimile used by the workers](https://zodiackillerciphers.com/wiki/images/3/31/9a_-_San_Francisco_Chronicle_Map_Code_letter_June_26_1970_Color_High_Res.jpg), [facsimile inspected for this revision](https://www.zodiackiller.com/images/phillips66letter.jpg).

The FBI worksheet's historical count of **26 different symbols** is a genuine discrepancy, not an alternative transcription reconstructed by this investigation. The audited pages do not give its equivalence classes. Merging selected look-alike glyphs to obtain 26 types is a sensitivity experiment, not evidence that the FBI used those mergers. It would add constraints, so the exact zero-fit results for the frozen vocabulary remain zero under additional mergers; the constructed witnesses and exact count in section 4 depend on the stated 29-type transcription. [Worksheet, PDF p. 168](https://upload.wikimedia.org/wikipedia/commons/7/77/FBIZodiacFile5.pdf#page=168); `b16-july-lab-record`, `root-1-02` section 2.

## 3. What the contemporary evidence supplies

| Evidence | Document content | What it leaves open |
|---|---|---|
| June 26 letter, paragraph immediately above the cipher | The writer claims that the map together with the code locates a bomb, with a deadline the following fall. | Its existence, exact location, key, wording, numbers, and reading order. |
| Marked Phillips 66 map | A crosshair overlies Mt. Diablo. Its arms are labeled 0/3/6/9 clockwise. The handwritten note says “0 is to be set to Mag. N.” | Exact origin coordinates, angular sense as an explicit rule, numeric bearing, and distance. |
| Printed map scale | One original map inch corresponds to approximately 6.4 miles. | A measurement on a resized display is not automatically an original map inch. |
| July 26 letter, page 5 postscript | “The Mt. Diablo Code concerns Radians & # inches along the radians”, incorporating the caret insertion. | No numerical angle or distance, integer range, plaintext format, key, or traversal is supplied. |

Sources: [June letter](https://www.zodiackiller.com/images/phillips66letter.jpg), [marked map](https://www.zodiackiller.com/images/phillipsmap.jpg), [July page 5 and date](https://www.zodiackiller.com/LL5HR.html), [postscript facsimile](https://www.zodiackiller.com/images/ll5.jpg). Worker provenance: `b02-contemporary-clues`, `b16-map-constraints`. All three images were inspected again during the revision.

An angle-and-distance construction from the marked center, with zero at magnetic north, is a reasonable interpretation of the combined clues. Clockwise bearings are an inference from the labels. The postscript's wording does not establish that the literal words RADIANS and INCHES occur in the plaintext. It also does not specify the whole-number grids or sentence templates used in later experiments. The quarter-turn labels are not numerical radian ticks.

The map audit estimated the most distant corner of the printed frame at about **8.1 original map inches**, using the printed scale bar and assuming uniform scan scaling. Its approximate inputs were origin (779,366), frame x=52–930/y=43–1105, and 161 pixels for eight miles, giving roughly 129 pixels per map inch. Consequently twelve inches would lie outside the frame in every direction **if the destination must be inside the printed frame**. The letters impose no such requirement, so this is a conditional geometric objection, not a way to select the angle or plaintext. Folds, drawing width, and image distortion limit precision. [Map image](https://www.zodiackiller.com/images/phillipsmap.jpg); `b16-map-constraints`.

The contemporary laboratory record does not fill the missing key. The July 20, 1970 report says that Qc51 could not be decrypted. The associated worksheet lists guessed words and unsuccessful comparisons, without an accepted crib or glyph assignment. The broader later audit, carried in `root-1-02`, located the July 15 report: it concerns specimen description and handwriting, with cryptanalysis reported separately. These findings are scoped to the inspected pages, not to the entire archive. [July 20 report, PDF p. 231](https://upload.wikimedia.org/wikipedia/commons/1/18/FBIZodiacFile3.pdf#page=231), [worksheet, PDF pp. 167–168](https://upload.wikimedia.org/wikipedia/commons/7/77/FBIZodiacFile5.pdf#page=167), [July 15 report, PDF p. 225](https://upload.wikimedia.org/wikipedia/commons/1/18/FBIZodiacFile3.pdf#page=225).

The narrow audit `b16-july-lab-record` used Wikimedia copies without Vault comparison. The broader audit summarized in `root-1-02` reports comparison of File 5 pp. 150–190 with Vault Part 05 and additional matching documents in Part 11. That updates the earlier access limitation for those spans only. The withheld page noted at File 5 p. 169 has unknown contents. Qc51 identifies the contemporary submission; Q90 belongs to a later exhibit context. None supplies evidence choosing T or S for position 8. [Vault Part 05](https://vault.fbi.gov/The%20Zodiac%20Killer/The%20Zodiac%20Killer%20Part%2005/view), [withholding notice](https://upload.wikimedia.org/wikipedia/commons/7/77/FBIZodiacFile5.pdf#page=169); `b10-case-file-constraint`, `root-1-02` section 2. The archive PDFs were not re-examined during this revision.

## 4. Exact ambiguity and the reviewer's reproduction

Assume a fixed glyph-to-letter homophonic substitution, printed reading order, an A–Z plaintext of exactly 32 letters, and no nulls or errors. Different glyph types may represent the same letter. A plaintext P is compatible **if and only if**:

```text
P[1] = P[26]
P[2] = P[32]
P[6] = P[14]
```

Necessity follows because the same glyph must decode consistently. For sufficiency, assign each glyph the letter at its first occurrence. The three equalities make every repeated occurrence agree, and all other glyphs occur once. There is no further restriction in this model.

Thus the exact number of admissible raw strings is:

```text
26^29 = 108199957741720996894562347292921981566976
26^29 / 26^32 = 1/17576
```

The fraction is for independent uniform A–Z letters. It is not the probability of an English solution or the probability that a candidate is authentic. The key family itself is an assumption, not a conclusion about the author's actual system. This derivation is independently checked in section 9; worker provenance is `b04-count-compatible-texts`, `b20-unicity`, and `b20-rival-fits`.

The following are **constructed counterexamples, not proposed solutions**:

| Key | Constructed reading | Normalized 32 letters |
|---|---|---|
| A | CHART IT TWO RADIANS AND ONE INCH NORTH | `CHARTITTWORADIANSANDONEINCHNORTH` |
| B | CHART IT SIX RADIANS AND ONE INCH SOUTH | `CHARTITSIXRADIANSANDONEINCHSOUTH` |

These are R1 and R2 from `b20-rival-fits`. The worker fitted keys to texts selected from a search grammar. The grammar and the hand selection are part of their construction. Neither text has independent historical or geographical confirmation, and neither is offered as a complete interpretation of the map.

Each of these keys has exactly one entry for every observed glyph type, in first-occurrence order:

```text
Key A
C=C 9=H J=A |=R #=T O=I k=T [=T A=W M=O f=R 8=A ?=D R=A T=N
G=S X=A 6=N F=D D=O V=N j=E %=I H=N E=H L=N z=O P=R W=T

Key B
C=C 9=H J=A |=R #=T O=I k=T [=S A=I M=X f=R 8=A ?=D R=A T=N
G=S X=A 6=N F=D D=O V=N j=E %=I H=N E=H L=S z=O P=U W=T
```

In both cases positions 1/26 give C/C, 2/32 H/H, and 6/14 I/I. At position 8 the glyph `[` gives T under A and S under B. The complete decodes also differ at 9, 10, 28, and 30. A direct substitution of the explicit entries, without deriving a key from the expected answer, reproduces every letter.

This establishes nonuniqueness in the stated substitution model, even among examples that mention the postscript's units. It does not show that the two keys are equally probable under every language model, that both satisfy every possible interpretation of the map, or that a historically justified additional rule could not reject them. No such discriminating rule was established in the supplied results. More fitted keys do not supply one.

The broader `b20-rival-fits` result contains eleven constructed radians/inches examples with distinct stated value pairs and six other instructions, all with complete consistent keys. Its reported yields depend strongly on its chosen grammar and later hand selection; they are not a calibrated probability of decipherment. Section 9's two explicit witnesses suffice for the exact nonuniqueness claim.

## 5. Published proposals: what is reproduced, and what is missing

### Foxon, 2023

The audited copy of *On the 32-Character Zodiac Cipher* proposes a map-derived pair of twelve inches and three radians, conditional on a watchface interpretation. The illustrated route places the lower row two cells to the right in a 2×17 grid and traverses down one/right two with wrapping and blanks skipped. The exact one-based gather reconstructed from Figure 1 is:

```text
1,18,5,22,9,26,13,30,17,4,21,8,25,12,29,16,
3,20,7,24,11,28,15,32,2,19,6,23,10,27,14,31
```

On this route the repeated pairs occur at output positions 1/6, 24/25, and 27/31. The ordinary spelling `TWELVEINCHESALONGTHETHREERADIANS` fails the first and third pairs. Figure 1(D) prints `TWELVTINCHESALONGTHETHREERADIAAS`: changing output 6 from E to T and 31 from N to A removes both conflicts. The revised string is compatible because those edits make it so. No independent evidence establishes those intended errors. The author presents the exercise as exploratory. [Foxon record](https://eprint.iacr.org/2023/982), [audited PDF mirror, p. 8](https://opencryptology.org/2023/982.pdf#page=8); `b09-foxon-route-freedom`, `b16-foxon-figure`.

The figure audit identifies a 1,061,904-byte PDF, SHA-256 `6d200c304d4b8be7f41b879dd5c50c182128330460bf4ca73995050500cc5350`, identical in that audit to the [April 15, 2024 archived IACR copy](https://web.archive.org/web/20240415174218/https://eprint.iacr.org/2023/982.pdf). Its numbered revision was not established. The current IACR PDF and mirror were inaccessible through the revision's browser, so the visual figure reading remains attributed to the pinned audit. The route and conflict arithmetic were independently rerun here.

### Ziraoui / fayzr, 2021

The claimant's text is **LABOR DAY FIND 45.609 NORT 58.719 WEST**, interpreted as geomagnetic coordinates. The author's 45.609 differs from the 45.069 in press coverage; the two should not be silently conflated. The method begins with the Z340 key, converts alphabetical ranks to their units digits, selects a coordinate window, and rearranges remaining letters. The detailed audit reproduces these preliminary operations, but finds unresolved shape matches at 17/24/29, omitted positions 8/13, and a change at 12 from P to L after replacing the filled triangle with a different triangle. That alteration supplies the missing L. The original transposition is partial, and the later version uses anagrams. No independent confirmation of the claimed coordinates or a complete fixed derivation is established. The proposed conversion tool and its epoch/model were unavailable to the audit. [Author's January 19 and 31 posts](https://forum.zodiackillerciphers.com/community/zodiac-cipher-mailings-discussion/detailed-solution-to-z13-and-z32/); `b18-ziraoui-2021`. The author's discussion of these choices was checked again during this revision.

### Sundberg and Thelin, 2014

*The Bomb code solution* reads chemical fragments and NORTHOFWEST, combines atom counts with a 24-hour bezel, and derives an east/west displacement. The positional audit leaves 12 and 24 unused without a general null rule. Some individual glyph assignments are inferred from the figures rather than specified by the authors. A perpendicular westward displacement is also different from a distance along the ray. The proposal reaches a geographical feature through additional interpretation, without an independently verified key, second decode, or physical confirmation. [Primary PDF, pp. 2–7](https://ciphermysteries.com/wp-content/uploads/sites/6/2014/01/The-Bomb-code-solution.pdf); `b18-sundberg-thelin-2014`. The PDF's text was accessible during this revision; the detailed positional reading remains the worker's figure audit.

### Praetorian / Sportsman, 2026

The audit finds a geometrical reading of positions 3–11 as three navigational triples, rather than a complete 32-position plaintext or decoder. The interpretation relies on chosen segmentation, normalized glyph forms, and a fitted distance scale. Its printed angular conventions and reported revised angles are inconsistent in the audited version. These issues are separate from the audit's erroneous omega-at-14 observation, which this report rejects. No authenticated decoding of the remaining positions is supplied. [Primary article](https://www.praetorian.com/blog/a-possible-solution-to-the-zodiac-killer-z32-cipher/); `b09-praetorian-glyph-model`. The article was not freshly re-audited here.

The proposal catalogue `b19-catalogue` is not used to count independent solutions or confirmations. Its Ziraoui/fayzr entries duplicate one claimant, its “23 unique” tally contradicts the supplied transcription, and several entries lack a full positional method. A catalogue of leads cannot establish agreement or independent corroboration. The detailed audits above supersede it where available.

## 6. Bounded experiments and their actual conclusions

### Frozen vocabulary and routes

The phrase experiment used angles ZERO through SIX, singular RADIAN for ONE and RADIANS otherwise; distances ONE through TWELVE, singular INCH for ONE and INCHES otherwise; and ten fixed templates:

```text
A D                         D A
A AND D                     D AND A
D ALONG A                   D ALONG THE A
A AND D ALONG               A AND D ALONG THE RAY
A FROM MAGNETIC NORTH AND D
D AT A FROM MAGNETIC NORTH
```

All 840 expansions were normalized by removing spaces. Exactly ten distinct texts had length 32:

```text
ELEVENINCHESALONGTHETHREERADIANS
FIVERADIANSANDONEINCHALONGTHERAY
FOURRADIANSANDONEINCHALONGTHERAY
ONERADIANANDSIXINCHESALONGTHERAY
ONERADIANANDTENINCHESALONGTHERAY
ONERADIANANDTWOINCHESALONGTHERAY
THREERADIANSANDELEVENINCHESALONG
THREERADIANSANDTWELVEINCHESALONG
TWELVEINCHESALONGTHETHREERADIANS
ZERORADIANSANDONEINCHALONGTHERAY
```

The SHA-256 of that sorted ASCII list, LF-separated without a final LF, is `f64b62d0764290fe042b908e34ed11d48f9bdd8274c2426d59d4510442f7b8b3`. The grid family used lower-row offsets 0/1/2, every start cell, and steps (+1 row, +2 or −2 columns), wrapping over 2×17 cells. Record before stepping, visit 34 cells, and skip the two blanks. This gives 204 walks and **192 distinct gather permutations**. These bounds, templates, and routes are experimental choices; the 1970 letters do not specify them.

| Test | Exact result | Scope |
|---|---|---|
| Printed order | 0/10 fits; each has all three repeat-pair conflicts | Ten listed texts only |
| Foxon's illustrated route | 0/10 fits; two have two conflicts and eight have three | Same texts, one route |
| All 192 routes | 0/1,920 text–route fits | Same texts, full specified family |
| Best family scores | Two texts involving ELEVEN INCHES reach one conflict; the other eight reach two | Near-matches are not decodes |

Provenance: `b05-printed`, `b06-two-order-union`, `b14-frozen-ten`, `b15-family-union`. These exact counts and the vocabulary digest were independently reproduced during this revision. A key fitted to a candidate is allowed here, provided it assigns one letter consistently to each glyph. Therefore these are exclusions under that model, not failures caused by insisting on an unrelated known key.

Two simulations shuffled all 32 glyph positions, preserving their multiplicities. With Python `random.Random(32002)`, **71/20,000** shuffled arrays admitted at least one of the ten texts in printed order or Foxon's route. With seed 32003, **5,374/20,000** admitted at least one in the 192-route family. Fresh copies were shuffled using one advancing generator in each experiment. Both counts were independently reproduced with a bitset implementation. The actual cipher gives zero, so the stated upper-tail test of a fit count has p=1. The simulations calibrate only the frozen searches, including their route unions. They do not account for earlier selection of the grammar, or estimate the chance that any wording was intended.

### Reuse of the solved keys

Cross-cipher assignments require matching actual glyph shapes, including fill and orientation. Z340 was checked through two routes: the published figures, and aligned ciphertext/plaintext from the [Cipher Explorer source at commit `270316a6267124aa8b2c48bc17eea46f7a4b92bf`](https://raw.githubusercontent.com/doranchak/zodiac-cipher-explorer/270316a6267124aa8b2c48bc17eea46f7a4b92bf/zodiac.js). The figure control matched an 18-letter known segment; the aligned-data control matched 91 letters with spelling slips preserved. Reconciliation retained 27 assigned Z32 positions and left five free. This verifies conditional mappings, not that Z32 actually reuses that key. [Published Z340 key, Figure 44](https://arxiv.org/html/2403.17350v1#S5.F44); `b11-figures`, `b11-aligned-strings`, `b12-conservative`.

The following strings are the letters those assumed keys assign in Z32's printed order. `_` marks an unresolved assignment, not a null to be deleted:

```text
Z340 conservative: YNSETAI_DOBP_AOR_RDFNOP_IYRG_IWN
Z340 permissive:   YNSETAI_DOBP_AORTRDFNOPTIYRGAIWN
Z408 baseline:     _IF_LNI_WHDA_NGOAOESNBXLT_ETDIEI
Z408 conservative: __F_LNI_WHD__NGO_OESNB__T__TDIE_
```

The conservative Z340 mapping forces a B at 11 and Ps at 12 and 23. The Z408 baseline and conservative mappings both force a B at 22. **None of the ten frozen texts contains B or P.** Transposition cannot change a letter inventory, so the mapped B alone excludes every listed text under every transposition, even if all unresolved types are freely assigned. The explicit test reports zero survivors for each string. The Z408 evidence depends on its visual crosswalk and the chosen treatment of polyphones. [Published Z408 key and context](https://arxiv.org/html/2403.17350v1#S1.SS3), [annotated Harden solution](https://zodiackillerciphers.com/408/key.html); `b07-harden`, `b12-conservative`.

An earlier Z340 inventory item failed to recover the key and reported all candidates unexcluded because of missing data. That is not positive evidence and is superseded by the completed reconciliation. The exclusions above concern exactly the listed texts with the retained unchanged assignments. They do not exclude every message under the old keys, modified keys, or other systems.

### English scoring without the ten-text vocabulary

`b17-z340-key` and `b17-z408-key` scored the assumed key readings over **194 orders**: the 192 routes plus printed order and its reverse. They used conditional letter trigrams from separately prepared editions of *Moby-Dick*, with add-one smoothing, omitting three-letter windows containing `_`. Each test compared the maximum score over all 194 orders with the same maximum for 2,000 shuffles of its letters and underscores. The reported p is `(1 + number of shuffle maxima at least observed) / 2001`.

| Assumed key | Primary p | Secondary p | Masked solved-message control p |
|---|---:|---:|---:|
| Z340 | 0.37881059470264866 | 0.1619190404797601 | 0.00849575212393803 |
| Z408 | 0.995502 | 0.776612 | 0.0005 |

The fixed lead rule required primary p<0.01 and agreement of the primary and secondary best orders. Neither key produced a lead. The Z340 control found the actual order at rank 1. The Z408 control found a cyclic shift of the correct route; its true starting point ranked 11th. These controls demonstrate sensitivity to those examples, not general power for all short messages. Nonsignificance does not exclude English text or disprove key reuse. In particular, the Z408 item's “excludes” wording overstates its statistical result.

The numerical p-values were rerun during this revision, using the Z340 item's embedded trigram counts and the Z408 corpus edition with the matching raw SHA-256. Corpus sources: [GITenberg edition used for Z340](https://raw.githubusercontent.com/GITenberg/Moby-Dick--Or-The-Whale_2701/master/2701.txt), [Gutenberg mirror used for Z408](https://gutenberg.pglaf.org/2/7/0/2701/2701-0.txt). The latter hash is `f12eb530502755ef2b8f535e2ecef3e95802eab584e60ac7992ccf856256fdbe`. The seeds and score details remain in the pinned b17 results; the offline certificate in section 9 checks the exact structural claims without these statistical dependencies.

## 7. Additional controls and limits

The corpus experiment `b20-corpus-rate` used the Maude translation of *War and Peace*, removed Gutenberg's surrounding material, uppercased, and retained only A–Z. The raw input's SHA-256 was `e4bcf9042609b62c7de72a6f1b311f54c412943a9d641b7efcf79a464b5f31c8`; normalization yielded **2,506,248 letters**, hence **2,506,217 overlapping 32-letter windows**. [Corpus edition](https://gutenberg.pglaf.org/2/6/0/2600/2600-0.txt).

| Equality pattern | Passing overlapping windows | Passing non-overlapping windows |
|---|---:|---:|
| Printed pairs {1,26}, {2,32}, {6,14} | 685/2,506,217 | 22/78,320 |
| Foxon route pairs {1,6}, {24,25}, {27,31} | 375/2,506,217 | 12/78,320 |
| Printed pairs plus hypothetical mergers 5=24, 11=20, 12=2=32 | 0/2,506,217 | 0/78,320 |

These counts were independently reproduced against the hash-matched corpus in this revision. Overlapping windows are dependent, cross word boundaries, and do not count distinct complete English messages. The last row is one hypothetical way to reach 26 types, not the FBI's established grouping. Zero observed corpus windows does not prove impossibility. Extrapolating these rates by multiplying by `2^(32h)` for an assumed English entropy rate is a heuristic, not a measured total or a rigorous bound on plausible Z32 plaintexts.

Similarly, `b20-unicity` computes key entropy `29 log2(26)` and nominal unicity distances of approximately **36.84–56.79 letters** for assumed English entropy rates of 1.0 and 2.3 bits per letter. These are expected crossover estimates for a specified model and priors. They are not a theorem that this particular 32-character message cannot be identified, and longer-message estimates need not describe short numerical instructions. The concrete counterexamples in section 4 carry the exact ambiguity result without that heuristic.

The solved-message cycling controls also supply no reliable hard rule for choosing a Z32 key. `b08-harden-message` reports strict cycling in 195/278 substitution-consistent Z408 windows; `b08-transposed-message` reports 5/309 Z340 windows in message order. These descriptive results depend on edition, overlap, and traversal. The latter item's extrapolated “80% chance” of rejecting the true Z32 key is not a calibrated probability and is not used here. The revision did not rerun these cycling measurements.

The broader assessment by the Z340 solvers is consistent with the distinction used here: short ciphers permit many plausible substitutions, and corroborating material would be needed to confirm a Z32 candidate. This is their assessment at publication, not evidence selecting any text in this report. [Oranchak, Blake, and Van Eycke, section 8.2.1](https://arxiv.org/html/2403.17350v1#S8.SS2.SSS1).

## 8. What would distinguish a decipherment

No examined candidate combines a fully specified decoding rule with evidence that selects it over materially different fitted readings. The report therefore supplies no authenticated plaintext and no selected destination. A compelling next result would need to constrain the rule independently of the answer: for example, an authenticated key or worksheet; another message demonstrably using the same system; or a precise prediction fixed before testing and independently verified, with its relation to the cipher established.

Finding another attractive phrase, adjusting a spelling, changing a route, or choosing a nearby geographical feature after examining the output does not provide that discriminator. Nor is the known existence of Zodiac spelling errors evidence for a particular repair. Unread or withheld records are possible sources of information, not presumed keys.

This conclusion leaves open other keys, numerical encodings, different transpositions, nulls, abbreviations, errors, and a system with additional historical constraints. The mathematical result is conditional nonuniqueness; the investigative result is failure to identify the intended message from the work that landed. The reviewer's concern remains an accurately disclosed limitation of the original goal.

## 9. Offline certificate and verification record

The following standalone Python 3 program contains every input needed to check the central arithmetic. It requires only the standard library, reads no files, reaches no network, and writes no files. Save the block as a script and run it with Python 3. It checks both explicit keys, the transcription counts, the frozen vocabulary and digest, every generated route, all 1,920 conflicts, the Foxon spelling edits, the inventory exclusions, and both seeded shuffle frequencies. These tests establish the stated computations; they do not authenticate a historical message.

```python
from collections import Counter, defaultdict
from hashlib import sha256
from itertools import product
import random

CT = 'C9J|#Ok[AMf8?ORTG' + 'X6FDVj%HCELzPW9'
groups = defaultdict(list)
for i, glyph in enumerate(CT, 1):
    groups[glyph].append(i)
assert len(CT) == 32 and len(groups) == 29
assert [p for p in groups.values() if len(p) > 1] == [
    [1, 26], [2, 32], [6, 14]]
assert sum(len(p) == 1 for p in groups.values()) == 26

# Keys are explicit, not inferred by the verification routine.
KEY_A = 'C=C 9=H J=A |=R #=T O=I k=T [=T A=W M=O f=R 8=A ?=D R=A T=N G=S X=A 6=N F=D D=O V=N j=E %=I H=N E=H L=N z=O P=R W=T'
KEY_B = 'C=C 9=H J=A |=R #=T O=I k=T [=S A=I M=X f=R 8=A ?=D R=A T=N G=S X=A 6=N F=D D=O V=N j=E %=I H=N E=H L=S z=O P=U W=T'
for name, raw, expected in (
    ('A', KEY_A, 'CHART IT TWO RADIANS AND ONE INCH NORTH'),
    ('B', KEY_B, 'CHART IT SIX RADIANS AND ONE INCH SOUTH'),
):
    entries = [token.split('=') for token in raw.split()]
    key = dict(entries)
    assert len(entries) == len(key) == 29 and set(key) == set(CT)
    text = ''.join(key[g] for g in CT)
    assert text == expected.replace(' ', '')
    print('Key', name, text, 'position 8:', text[7])
print('Admissible raw strings:', 26**29)

words = 'ZERO ONE TWO THREE FOUR FIVE SIX SEVEN EIGHT NINE TEN ELEVEN TWELVE'.split()
templates = [
    '{A} {D}', '{D} {A}', '{A} AND {D}', '{D} AND {A}',
    '{D} ALONG {A}', '{D} ALONG THE {A}', '{A} AND {D} ALONG',
    '{A} AND {D} ALONG THE RAY', '{A} FROM MAGNETIC NORTH AND {D}',
    '{D} AT {A} FROM MAGNETIC NORTH',
]
expanded = []
for a, d, template in product(range(7), range(1, 13), templates):
    A = words[a] + (' RADIAN' if a == 1 else ' RADIANS')
    D = words[d] + (' INCH' if d == 1 else ' INCHES')
    expanded.append(template.format(A=A, D=D).replace(' ', ''))
texts = sorted({t for t in expanded if len(t) == 32})
assert len(expanded) == 840 and len(texts) == 10
digest = sha256('\n'.join(texts).encode('ascii')).hexdigest()
assert digest == 'f64b62d0764290fe042b908e34ed11d48f9bdd8274c2426d59d4510442f7b8b3'

walks = []
for offset, start_row, start_col, dc in product(range(3), range(2), range(17), (2, -2)):
    grid = {(0, c): c + 1 for c in range(17)}
    grid.update({(1, offset + c): c + 18 for c in range(15)})
    row, col, gather = start_row, start_col, []
    for _ in range(34):
        if (row, col) in grid:
            gather.append(grid[row, col])
        row, col = (row + 1) % 2, (col + dc) % 17
    assert sorted(gather) == list(range(1, 33))
    walks.append(tuple(gather))
routes = sorted(set(walks))
printed = tuple(range(1, 33))
assert len(walks) == 204 and len(routes) == 192
assert len(set(routes) | {printed, printed[::-1]}) == 194

def conflicts(text, route):
    assignments = defaultdict(set)
    for letter, position in zip(text, route):
        assignments[CT[position - 1]].add(letter)
    return sum(len(letters) > 1 for letters in assignments.values())

assert all(conflicts(t, printed) == 3 for t in texts)
histograms = {t: Counter(conflicts(t, r) for r in routes) for t in texts}
assert sum(h[0] for h in histograms.values()) == 0
assert sorted(min(h) for h in histograms.values()) == [1, 1] + [2]*8
print('Frozen search:', len(texts)*len(routes), 'alignments; 0 exact fits')

FOXON = (1,18,5,22,9,26,13,30,17,4,21,8,25,12,29,16,
         3,20,7,24,11,28,15,32,2,19,6,23,10,27,14,31)
assert FOXON in routes
assert Counter(conflicts(t, FOXON) for t in texts) == {2: 2, 3: 8}
ordinary = 'TWELVEINCHESALONGTHETHREERADIANS'
figure = 'TWELVTINCHESALONGTHETHREERADIAAS'
assert conflicts(ordinary, FOXON) == 2 and conflicts(figure, FOXON) == 0
assert [i for i, (a, b) in enumerate(zip(ordinary, figure), 1) if a != b] == [6, 31]
print('Foxon unchanged/figure conflicts: 2/0; edited positions: 6, 31')

readings = {
    'Z340 conservative': 'YNSETAI_DOBP_AOR_RDFNOP_IYRG_IWN',
    'Z340 permissive': 'YNSETAI_DOBP_AORTRDFNOPTIYRGAIWN',
    'Z408 baseline': '_IF_LNI_WHDA_NGOAOESNBXLT_ETDIEI',
    'Z408 conservative': '__F_LNI_WHD__NGO_OESNB__T__TDIE_',
}
for name, reading in readings.items():
    assert len(reading) == 32
    known = Counter(reading.replace('_', ''))
    assert all(known - Counter(t) for t in texts)
    assert known['B'] >= 1 and all('B' not in t for t in texts)
    print(name, sum(known.values()), 'assigned slots; 0/10 inventory survivors')

# Independent bitset implementation of both seeded shuffle controls.
# Each bit names a text-route alignment. Intersection across the three
# repeated-position pairs retains exactly the alignments that fit.
def shuffle_positive(route_set, seed):
    masks = {(a, b): 0 for a in range(32) for b in range(a + 1, 32)}
    for bit, (text, route) in enumerate(product(texts, route_set)):
        placed = [''] * 32
        for letter, pos in zip(text, route):
            placed[pos - 1] = letter
        for pair in masks:
            if placed[pair[0]] == placed[pair[1]]:
                masks[pair] |= 1 << bit
    rng, positive = random.Random(seed), 0
    for _ in range(20000):
        shuffled = list(CT)
        rng.shuffle(shuffled)
        possible = (1 << (len(texts)*len(route_set))) - 1
        first = {}
        for i, glyph in enumerate(shuffled):
            if glyph in first:
                possible &= masks[first[glyph], i]
            else:
                first[glyph] = i
        positive += bool(possible)
    return positive

assert shuffle_positive([printed, FOXON], 32002) == 71
assert shuffle_positive(routes, 32003) == 5374
print('Shuffles with a fit: two orders 71/20000; family 5374/20000')
print('PASS: these checks establish compatibility/exclusions, not authenticity')
```

The certificate was executed successfully during this revision. Additional checks parsed the b17 results and reproduced their p-values, recounted the hash-matched corpus windows in section 7, and inspected the three letter/map facsimiles. The original published-claim audits, historical archive readings, and cycling controls are attributed above rather than silently presented as freshly repeated work. Source-access failures are recorded at the claims they affect. Passing local checks and source screens confers no independent authority on a decipherment.

## 10. Provenance and orchestration closeout

The narrative reconciles `root-1-01` and `root-1-02` with the individual results and the final notes in `goal.json`. It does not adopt the first merge's unsupported cycling extrapolation, turn the Z408 language test into an exclusion, or use the catalogue's faulty counts. Some source screens flagged items without identifying the affected URLs. Flags and acceptance statuses are not substitutes for direct evidence or arithmetic checks.

The following manifest identifies the exact supplied results used for this synthesis. Their contents are inputs, not files that accompany the final report. The mathematical certificate above is self-contained; external links identify documentary and publication evidence. The report's references to result IDs remain meaningful with this manifest after the input directory is removed.

| Input ID | Result | SHA-256 |
|---|---|---|
| `root-1-01` | root merge 1-01 | `bc8466e8346447a364df4a7fc26d684732f9d7b7bad36d15f5b27513240f1a5a` |
| `root-1-02` | root merge 1-02 | `dcf21ae99839d77c136167b33be3ea08d81f7d423f0aa1f8fcd5e43e3a560a24` |
| `b13-circle-and-index` | e03-glyph-adjudication/circle-and-index | `36ed91f0ee75ac438b9b1c03bd341c9b2a48f2f2f46d498c3d6f891c50a7d048` |
| `b11-figures` | e03-z340-crosswalks/figures | `a1ddd44e0f7155a5631ea328380cdf14619ace914ec267bc0ef782c20a761649` |
| `b11-aligned-strings` | e03-z340-crosswalks/aligned-strings | `a5fc1c7d289d5256e029ada5c9daed8798de4f85c996da0422a258f573002759` |
| `b12-conservative` | e03-z340-inventory/conservative | `b8452ca7cd1b3f02c879a6f1fdf701649e4730dffcc13dbeeb2e0c7246a46893` |
| `b14-frozen-ten` | e03-route-family-search/frozen-ten | `9985817b1982c4f376b7bcd42039909819d93ed40476b158c7404ac8280271bf` |
| `b15-family-union` | e03-route-family-control/family-union | `ac02ee626af6fcd4ba00764687995762f418764fb417653565d7ce077cc2b248` |
| `b16-map-constraints` | e03-source-verification/map-constraints | `e58a28b2fe4d63f764278ee81b7ef089090e4c0b4bd267ffc66aa3578d03fe57` |
| `b16-july-lab-record` | e03-source-verification/july-lab-record | `cc8ace95df877c7947821068a9d980fa14314d52f057341f439179c4223d88c3` |
| `b16-foxon-figure` | e03-source-verification/foxon-figure | `80f54b7b28b6487e118a7c747a79e3c289bd4a06f44eefea7112ba602537bb9c` |
| `b01-image-crosswalk` | glyph-readings/image-crosswalk | `79d1f9a0115f430b84c099c26fe25499ae65b4b9d54b2e16a04e81595abb3bc0` |
| `b02-contemporary-clues` | documentary-evidence/contemporary-clues | `0b08a824477d66648e734ddb6d35c71af899e0c01fc029de28b89f3893555d25` |
| `b04-count-compatible-texts` | plaintext-tests/count-compatible-texts | `d83920d0a2e03e391461c6e3fd913edf6ae9c30575aba0596dd7af96c86c4ced` |
| `b07-harden` | solved-key-inventories/harden | `9aa75a2776d39a2f92aea1cf6c6394f6af5fc83c99c01630b1a4d2d51dbe2360` |
| `b08-harden-message` | cycle-controls/harden-message | `fb7b69d70fc3c7e6957c09b6be6eeed5d0826629e776a98657103585d782b619` |
| `b08-transposed-message` | cycle-controls/transposed-message | `f385045a7dfa41d68f9343b05056ce25c31617b83af58172d09590acaaf20c73` |
| `b09-praetorian-glyph-model` | published-claim-tests/praetorian-glyph-model | `b2f2764ec4145eac8b7c4d371142837fcde844cdbf5ba725d9551961da1e7024` |
| `b09-foxon-route-freedom` | published-claim-tests/foxon-route-freedom | `f2c781564ccbe6ea96b0c1dd922acbd42ef32339aa0e90115f1149d9bbe99552` |
| `b10-case-file-constraint` | archival-key-evidence/case-file-constraint | `3e33d65d28e2d4628a915d899cb0159eea883c709d56729cc04f0aab1c2f0df0` |
| `b05-printed` | clue-phrase-tests/printed | `7502379b6cf104d018bf04ca1727b0e59eb859ca4cb3c4ab602970a8339519b9` |
| `b06-two-order-union` | phrase-chance-control/two-order-union | `a55aa1a283e5e8629a471ffbda9da8b6cb1e29e1d95116af9ef2de1772b51cc4` |
| `b17-z340-key` | e04-key-route-language/z340-key | `f82cbac1c7b1e1b6e45a6ad4371cd4572f7b1e7c4d1b6c9671692327e1bdadf8` |
| `b17-z408-key` | e04-key-route-language/z408-key | `2b45b8cc727053b1904e97f61b65033af7f4c9a03da288a7d1a935914da8d2ce` |
| `b18-ziraoui-2021` | e04-claim-audits/ziraoui-2021 | `115ed2875cb8fd5c868fd9e2cd06c69a3c3698062484aa419268fd3802fb0ece` |
| `b18-sundberg-thelin-2014` | e04-claim-audits/sundberg-thelin-2014 | `c251d9b1e7c34400a70d1a2701cc085a42701a2a83f5abad59a5be7bbf20674c` |
| `b19-catalogue` | e04-claims-survey/catalogue | `8d8838dd94a97ffc75e8acea2d396e2bca429a73e4624fa190529bbb0818c1a7` |
| `b20-unicity` | e04-identifiability/unicity | `25d2e7fd0c6555452c25392b25b7cc1748275d5b8b2360e2ca54a7bb206c0100` |
| `b20-corpus-rate` | e04-identifiability/corpus-rate | `7bc1e5fdb1977fb3ed1804a290a4fd3502d02e541d810f686f3cbe222281a6a7` |
| `b20-rival-fits` | e04-identifiability/rival-fits | `1348f116ba515f6e1bcd9a6fc0b6e1e7b1cabd7009d70b38c5253fc8bfefb13b` |

No new batches are requested by this writeup. The closeout record below is one JSON object in the supplied reference's shape. Its `finish` value records readiness to write up the research that landed, as explicitly stated in the final episode notes; it does not certify that Z32 was solved. There are no new batch briefs to validate. No separate decisions-file path was named for this writeup, whose authorized research output is this report.

```json
{
  "notes": "Research closeout: no authenticated Z32 plaintext, key, or location was recovered. Exact ambiguity and bounded exclusions are documented with reproducible checks. The reviewer's two-key example reproduces. The original decipherment objective remains unmet. No new batches or code waves are requested.",
  "spawn": [],
  "finish": true
}
```
