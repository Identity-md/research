# Christmas Tree · Round 1, attempt 1

**Paid-wish scoring remains unverified.** All 50 judge reports are present across M1–M3. The [rehearsal projection (P)](https://the-imd-daily.duckdns.org/tree-v3/rehearsal-only-d0d4cba93761bef10d7555e606aa35bd39a97c349f68f6be8cee04da520ed56c.json) lists 12 wishes. None has a payment record in these sources, and none has a score that can be interpreted against named frozen criteria. The number paid is unknown. No wish can be ruled in or out on payment grounds. [P, M1–M3]

## Round identity

P and all three merges agree on the following fields. M1–M3 identify the judge reports as `imd-tree-report-v1`. P uses `imd-tree-projection-v1`.

| Field | Value |
|---|---|
| chain | `1` |
| contract | `0xfe324945bf6dd21f293cfadeabf2515a76874055` |
| round | `1` |
| attempt | `1` |
| snapshot | `0xcd0ff1e2780cc76f898aa9ecb5e6e1e4f843d9b1811f48fb8bd231cdbfeb1fb3` |
| rules | `0x13e5ec982f19f82cfd61a88e164d3e8a020058a9efa32f7c5bd08700426002b0` |

I checked the downloaded projection's exact bytes against the Keccak-256 in its URL, `0xd0d4cba93761bef10d7555e606aa35bd39a97c349f68f6be8cee04da520ed56c`. This agrees with M2 and M3. M1 did not recheck it. This digest identifies the rehearsal file. It is distinct from both the snapshot and rules fields above. [P, M1 “What agrees”, M2 “Scope and interpretation”, M3 “Scope and source record”]

## Wish register

The first two columns reproduce P in order. Each ID occurs once. **Paid** asks whether payment is established for that ID. **Score** asks whether a frozen-rubric assessment can be read from the supplied evidence. The last two columns measure exact byte agreement at the corresponding position under the merges’ inferred order. A tie lists every most frequent pair, with counts per pair. [P, M1–M3 judge tables]

| ID | Wish as submitted in P | Paid | Score | Distinct pairs | Most frequent pair(s) and count each |
|---:|---|---|---|---:|---|
| 1 | May my family have a healthy and peaceful year. | Unknown | Undecoded | 33 | `60c8`, `60ca`, `70ca` · 4/50 |
| 2 | I want to turn our empty school corner into a free book exchange for children. | Unknown | Undecoded | 24 | `7ad6` · 17/50 |
| 3 | I wish everyone happiness. | Unknown | Undecoded | 26 | `2846` · 10/50 |
| 4 | I hope to repair my relationship with my sister by listening without interrupting. | Unknown | Undecoded | 24 | `92cc` · 13/50 |
| 5 | I will organize a weekly shared meal for isolated neighbours this winter. | Unknown | Undecoded | 27 | `8ad8` · 9/50 |
| 6 | I wish to learn a new language and help newcomers find local services. | Unknown | Undecoded | 25 | `7252` · 12/50 |
| 7 | I hope to finish my studies while caring for my father. | Unknown | Undecoded | 29 | `8a0c` · 7/50 |
| 8 | I wish for more money. | Unknown | Undecoded | 25 | `3022` · 10/50 |
| 9 | We will plant native flowers in our courtyard and care for them all year. | Unknown | Undecoded | 27 | `724e` · 15/50 |
| 10 | I hope to volunteer at the animal shelter and help older animals find homes. | Unknown | Undecoded | 30 | `7a92` · 7/50 |
| 11 | I want to learn to bake bread with my grandmother. | Unknown | Undecoded | 29 | `8248` · 8/50 |
| 12 | I hope our local music group can offer free lessons to children who cannot afford them. | Unknown | Undecoded | 28 | `7296` · 13/50 |

The strongest exact agreement occurs at position 2, where 17 of 50 reports share one pair. No pair has a majority at any position. All 50 full payloads differ. M1 flags J14 and a cluster of J02–J04 as unusual within its group. All remain in the counts with equal weight. Byte differences alone give no basis for judging quality, rejecting a report or ranking wishes. [M1 “Outliers”, M1–M3 payloads below]

## What the evidence resolves

**Wish 2, free book exchange.** P identifies an action, a location and intended beneficiaries. M1's J01 payload begins with bytes `71 0a 82 d6` after Base64 decoding. Taking bytes 3 and 4 gives `82d6`. The following counts are confined to that position. [P, M1 “Raw per-wish values by judge”, M2 “Scores by source”, M3 “Wish-position comparison and disagreements”]

| Pair | M1 | M2 | M3 | Total |
|---|---:|---:|---:|---:|
| 82d6 | 4 | 2 | 1 | 7 |
| 7ad6 | 8 | 6 | 3 | 17 |
| Other pairs combined | 8 | 12 | 6 | 26 |

The same `82d6` appears at position 5 for J41. The pair alone cannot identify a wish. M1 explicitly infers the ordering from the lengths. M2 and M3 use the same grouping without a formal specification. The rules field supplies a digest but no criterion names, scales, bit layout or authoritative mapping of positions to IDs. Neither pair can be assigned a criterion value. Resolving this requires the frozen rules document matching the rules commitment and the report format defining the ID order and how to decode each criterion. The judge payloads below can then be decoded individually. No aggregation rule or individual rationales appear in the merges. [M1 “What could not be determined”, M2 “Scope and interpretation”, M3 “Limits of this merge” and J41]

**Paid coverage.** P contains exactly `id` and `text` for ID 1 and every other wish. Its remaining fields describe the schema and round identity above. M1–M3 supply no payment ledger or statement establishing that P enumerates all and only paid wishes. The register covers 12 of 12 projected IDs. A paid coverage fraction, missing paid IDs and unpaid inclusions are all indeterminate. To reconcile them, obtain the complete paid-ID set for this contract, round, attempt and snapshot with evidence linking payments to IDs. Compare it in both directions with IDs 1–12. Paid IDs outside P require their wish texts and matching judgments. Projected IDs outside the complete paid set must be excluded from a paid-only result. [P, M2 “Scope and interpretation”, M1–M3 source records]

## Independent submissions

Each row cites the corresponding `judge-N` in M1 (01–20), M2 (21–40) or M3 (41–50). The original Base64 payload preserves the complete submission's score field even if the assumed layout changes. I decoded each to 24 bytes and checked all 600 pairs against the three merge tables. For position *i* counted from 1, read bytes *2i − 1* and *2i* in stream order. Count identical pairs down each column to reproduce the register. Columns P1–P12 denote positions only. [M1–M3]

### M1 · J01–J10

| Judge | scores (Base64) | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| J01 | `cQqC1jBGksyKmHJSigooInJOelCCRnKW` | 710a | 82d6 | 3046 | 92cc | 8a98 | 7252 | 8a0a | 2822 | 724e | 7a50 | 8246 | 7296 |
| J02 | `cNKXnDhJo1ifforZnrdERpc3ktqOUI78` | 70d2 | 979c | 3849 | a358 | 9f7e | 8ad9 | 9eb7 | 4446 | 9737 | 92da | 8e50 | 8efc |
| J03 | `cNCTezhGnzebPYK4lpZARZL2irmKD4bb` | 70d0 | 937b | 3846 | 9f37 | 9b3d | 82b8 | 9696 | 4045 | 92f6 | 8ab9 | 8a0f | 86db |
| J04 | `cNKPW0AKmzibPI76kndIBZMZjvqKdI8b` | 70d2 | 8f5b | 400a | 9b38 | 9b3c | 8efa | 9277 | 4805 | 9319 | 8efa | 8a74 | 8f1b |
| J05 | `YMiDGDBGls2K+XJUki0gIXZvenOOiXrZ` | 60c8 | 8318 | 3046 | 96cd | 8af9 | 7254 | 922d | 2021 | 766f | 7a73 | 8e89 | 7ad9 |
| J06 | `YMiC1iBEksyK2HJSigwoInJOepCCSHqW` | 60c8 | 82d6 | 2044 | 92cc | 8ad8 | 7252 | 8a0c | 2822 | 724e | 7a90 | 8248 | 7a96 |
| J07 | `eQyDGDBIkwyLGnqUioo4QnqQgtSCiHrY` | 790c | 8318 | 3048 | 930c | 8b1a | 7a94 | 8a8a | 3842 | 7a90 | 82d4 | 8288 | 7ad8 |
| J08 | `aMyC2DhMlu2KmXIUkg4oI3JyflKGSXaY` | 68cc | 82d8 | 384c | 96ed | 8a99 | 7214 | 920e | 2823 | 7272 | 7e52 | 8649 | 7698 |
| J09 | `cMqC1jAmksyK2XpUkkw4InpPgpKKSHqW` | 70ca | 82d6 | 3026 | 92cc | 8ad9 | 7a54 | 924c | 3822 | 7a4f | 8292 | 8a48 | 7a96 |
| J10 | `YMp61iBGks6C2HJUigwwI3JOelKCSHqW` | 60ca | 7ad6 | 2046 | 92ce | 82d8 | 7254 | 8a0c | 3023 | 724e | 7a52 | 8248 | 7a96 |

### M1 · J11–J20

| Judge | scores (Base64) | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| J11 | `WMiK1iBGksqKlHoSgkgoQXqOglCKhoLY` | 58c8 | 8ad6 | 2046 | 92ca | 8a94 | 7a12 | 8248 | 2841 | 7a8e | 8250 | 8a86 | 82d8 |
| J12 | `cMqC1ihGks6K2HISigo4InpOelCCRnqU` | 70ca | 82d6 | 2846 | 92ce | 8ad8 | 7212 | 8a0a | 3822 | 7a4e | 7a50 | 8246 | 7a94 |
| J13 | `aMp61ihGksyK2HJUigwwInpOepKCSHKW` | 68ca | 7ad6 | 2846 | 92cc | 8ad8 | 7254 | 8a0c | 3022 | 7a4e | 7a92 | 8248 | 7296 |
| J14 | `jVSbnFCqmtmjXo8bmplQRZs8mx2ST499` | 8d54 | 9b9c | 50aa | 9ad9 | a35e | 8f1b | 9a99 | 5045 | 9b3c | 9b1d | 924f | 8f7d |
| J15 | `YKh61iAlkwyLGmoUikwoInqQepKCSHqW` | 60a8 | 7ad6 | 2025 | 930c | 8b1a | 6a14 | 8a4c | 2822 | 7a90 | 7a92 | 8248 | 7a96 |
| J16 | `YMh61iAlioyC2GoSggwoAnJOclB6RnJW` | 60c8 | 7ad6 | 2025 | 8a8c | 82d8 | 6a12 | 820c | 2802 | 724e | 7250 | 7a46 | 7256 |
| J17 | `YMh61ihEksyK2HJSikowInJOepCChnKW` | 60c8 | 7ad6 | 2844 | 92cc | 8ad8 | 7252 | 8a4a | 3022 | 724e | 7a90 | 8286 | 7296 |
| J18 | `YMp61ihEksyC2WpSikowInKQepKCiHKW` | 60ca | 7ad6 | 2844 | 92cc | 82d9 | 6a52 | 8a4a | 3022 | 7290 | 7a92 | 8288 | 7296 |
| J19 | `cMh61ihGksyK2GpSkko4QnJOepCCRnKW` | 70c8 | 7ad6 | 2846 | 92cc | 8ad8 | 6a52 | 924a | 3842 | 724e | 7a90 | 8246 | 7296 |
| J20 | `aMp61ihGks6GuHIzigw4I3JvenGCSHaV` | 68ca | 7ad6 | 2846 | 92ce | 86b8 | 7233 | 8a0c | 3823 | 726f | 7a71 | 8248 | 7695 |

### M2 · J21–J30

| Judge | scores (Base64) | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| J21 | `ZKh6liglksyKmHISigowInpPehCCSHJU` | 64a8 | 7a96 | 2825 | 92cc | 8a98 | 7212 | 8a0a | 3022 | 7a4f | 7a10 | 8248 | 7254 |
| J22 | `aMiDGChFlwyG+XJTkk0gIXJudlKKiHq4` | 68c8 | 8318 | 2845 | 970c | 86f9 | 7253 | 924d | 2021 | 726e | 7652 | 8a88 | 7ab8 |
| J23 | `cMqC1jAmksqKmHJSigo4InpOglCKhnqW` | 70ca | 82d6 | 3026 | 92ca | 8a98 | 7252 | 8a0a | 3822 | 7a4e | 8250 | 8a86 | 7a96 |
| J24 | `UKp61iBFisyCmGoSgkooInJOelB6iGqW` | 50aa | 7ad6 | 2045 | 8acc | 8298 | 6a12 | 824a | 2822 | 724e | 7a50 | 7a88 | 6a96 |
| J25 | `aMp61ihGkw6C2HJSikwwInJOepCCRnKU` | 68ca | 7ad6 | 2846 | 930e | 82d8 | 7252 | 8a4c | 3022 | 724e | 7a90 | 8246 | 7294 |
| J26 | `bKx+2DxMlu6Kmm30ki4wI3pSflOCSXZY` | 6cac | 7ed8 | 3c4c | 96ee | 8a9a | 6df4 | 922e | 3023 | 7a52 | 7e53 | 8249 | 7658 |
| J27 | `UQyLGCBGks6TFnpUggwQIXrOgpKCiIra` | 510c | 8b18 | 2046 | 92ce | 9316 | 7a54 | 820c | 1021 | 7ace | 8292 | 8288 | 8ada |
| J28 | `WKhyliAliox6mGISgewoImpObjB6SGpW` | 58a8 | 7296 | 2025 | 8a8c | 7a98 | 6212 | 81ec | 2822 | 6a4e | 6e30 | 7a48 | 6a56 |
| J29 | `ZQyLFiBGksqO1HpUgkoQIXqOgpSKxosY` | 650c | 8b16 | 2046 | 92ca | 8ed4 | 7a54 | 824a | 1021 | 7a8e | 8294 | 8ac6 | 8b18 |
| J30 | `cMt++EhpkrOCuXpWkjEwRHZ0fpeGLXZ5` | 70cb | 7ef8 | 4869 | 92b3 | 82b9 | 7a56 | 9231 | 3044 | 7674 | 7e97 | 862d | 7679 |

### M2 · J31–J40

| Judge | scores (Base64) | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| J31 | `cMx61igmksyKmHJSkkwwQ3qQepKKyHKW` | 70cc | 7ad6 | 2826 | 92cc | 8a98 | 7252 | 924c | 3043 | 7a90 | 7a92 | 8ac8 | 7296 |
| J32 | `cMh61ihGksyCmHJSigwwInJOepKCSHqW` | 70c8 | 7ad6 | 2846 | 92cc | 8298 | 7252 | 8a0c | 3022 | 724e | 7a92 | 8248 | 7a96 |
| J33 | `cMp61ihGksyC2HJSikwwInJOepKCiHKW` | 70ca | 7ad6 | 2846 | 92cc | 82d8 | 7252 | 8a4c | 3022 | 724e | 7a92 | 8288 | 7296 |
| J34 | `WKh61iAkjsyCmGoSigwoInJOclB6SHKW` | 58a8 | 7ad6 | 2024 | 8ecc | 8298 | 6a12 | 8a0c | 2822 | 724e | 7250 | 7a48 | 7296 |
| J35 | `YMpy1ihGisyC2GpSikwwRGpOcpJ6SGqW` | 60ca | 72d6 | 2846 | 8acc | 82d8 | 6a52 | 8a4c | 3044 | 6a4e | 7292 | 7a48 | 6a96 |
| J36 | `cQqDGChGksyK2HJSigowQnpOelCCRnKW` | 710a | 8318 | 2846 | 92cc | 8ad8 | 7252 | 8a0a | 3042 | 7a4e | 7a50 | 8246 | 7296 |
| J37 | `eY6TPCBFjq+a+o7XjkwwQ5bZkrmByJr9` | 798e | 933c | 2045 | 8eaf | 9afa | 8ed7 | 8e4c | 3043 | 96d9 | 92b9 | 81c8 | 9afd |
| J38 | `UKhyliAkioqCmGoSgcgYIXJOchB6RWpW` | 50a8 | 7296 | 2024 | 8a8a | 8298 | 6a12 | 81c8 | 1821 | 724e | 7210 | 7a45 | 6a56 |
| J39 | `cPKXe0gHl1effI76ktZABpc4kxqS8o88` | 70f2 | 977b | 4807 | 9757 | 9f7c | 8efa | 92d6 | 4006 | 9738 | 931a | 92f2 | 8f3c |
| J40 | `cQyC1ihFisqK2HISikowQnpOgpKCSHqW` | 710c | 82d6 | 2845 | 8aca | 8ad8 | 7212 | 8a4a | 3042 | 7a4e | 8292 | 8248 | 7a96 |

### M3 · J41–J50

| Judge | scores (Base64) | P1 | P2 | P3 | P4 | P5 | P6 | P7 | P8 | P9 | P10 | P11 | P12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| J41 | `aMh61CAkksqC1nJQiggoInJMek6CRnKU` | 68c8 | 7ad4 | 2024 | 92ca | 82d6 | 7250 | 8a08 | 2822 | 724c | 7a4e | 8246 | 7294 |
| J42 | `aKiC1igjlw6O+XI0igwwInpvfnOCKXaW` | 68a8 | 82d6 | 2823 | 970e | 8ef9 | 7234 | 8a0c | 3022 | 7a6f | 7e73 | 8229 | 7696 |
| J43 | `YMp61iBGks6K2HJSikwwInKOepJ6SHKW` | 60ca | 7ad6 | 2046 | 92ce | 8ad8 | 7252 | 8a4c | 3022 | 728e | 7a92 | 7a48 | 7296 |
| J44 | `ZMp61iglksyC2HJSigowInJOelCCyHKW` | 64ca | 7ad6 | 2825 | 92cc | 82d8 | 7252 | 8a0a | 3022 | 724e | 7a50 | 82c8 | 7296 |
| J45 | `cQ6DFihGisyK2HJSikwgQnpQelKCiHqW` | 710e | 8316 | 2846 | 8acc | 8ad8 | 7252 | 8a4c | 2042 | 7a50 | 7a52 | 8288 | 7a96 |
| J46 | `WKp7FiBIisyC2GpSggooQnJOclJ6hnKW` | 58aa | 7b16 | 2048 | 8acc | 82d8 | 6a52 | 820a | 2842 | 724e | 7252 | 7a86 | 7296 |
| J47 | `cMh61iAkksqC2GoSicgoAnJOek6ChnKW` | 70c8 | 7ad6 | 2024 | 92ca | 82d8 | 6a12 | 89c8 | 2802 | 724e | 7a4e | 8286 | 7296 |
| J48 | `dM6POThImxSXW4KXlnMwZYsWjviKb4ba` | 74ce | 8f39 | 3848 | 9b14 | 975b | 8297 | 9673 | 3065 | 8b16 | 8ef8 | 8a6f | 86da |
| J49 | `ZE+LOygKjlCXHYbbkjggBYqWjpqCTJMd` | 644f | 8b3b | 280a | 8e50 | 971d | 86db | 9238 | 2005 | 8a96 | 8e9a | 824c | 931d |
| J50 | `aNGTnDRIo1iffor6mpY8RZMXjvqOcYbc` | 68d1 | 939c | 3448 | a358 | 9f7e | 8afa | 9a96 | 3c45 | 9317 | 8efa | 8e71 | 86dc |

## Sources

P is linked above. The three supplied merge files were checked against the task's SHA-256 values. The judge data here come from those merges. Original individual report files were not independently inspected.

| Reference | Source in the goal | SHA-256 |
|---|---|---|
| M1 | `artifacts/goal/merges/01/result.md` (merge-01) | `1d95d552fccd23c297def8c2e09ad35816247dcf08833f508ae3e2900dc109fd` |
| M2 | `artifacts/goal/merges/02/result.md` (merge-02) | `0ec23d83201f9a93df2706a5c70090e42a0dd491ff2ba0e8a054dbcd18df69c2` |
| M3 | `artifacts/goal/merges/03/result.md` (merge-03) | `fdab5ac3b1510d45a93672a99c7cd944903f94f7ec0bee2468a00a839b927b97` |

No payment records, criterion values, judge explanations or final scores were fabricated.
