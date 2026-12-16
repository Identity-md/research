# Result of the 1 BNB challenge

**The project recovered none of the 20 masked characters and sent no funds** to the requested destination, `0x48E4E74fE1d0c14404cEB57B9fec5b21329C6ec9`. There is no transaction hash or receipt. Whether anyone else claimed the prize remains unknown.

## Offer and prize status

In the [challenge post](https://x.com/mak1111222/status/2133191239361249461), @mak1111222 offered 1 BNB to the first solver. The source review recorded the rule as “规则只有一条，谁先破解，1 BNB 就归谁” and the image reviewer independently confirmed it. The author named `0xf9711d5B226b8f4821c42aaa962fd79b458817d3` as the new challenge wallet. The six-character example in the post concerned an earlier wallet.

**The balance remains unverified.** The post did not specify a network. The source review left `target.chainId` unset and recorded `gates.chainRead` as `unknown`. The prize check required `pass`, so the project cancelled it before it ran. Neither review recorded a later announcement of a payout.

The two completed tasks covered the public offer and the image. The project had no mandate to sign a transaction. No one signed or broadcast a transaction through this project.

## What the image review established

Both reviews identified the same PNG rendition of attachment `HZqeF61asAAOGjG` (`format=png&name=orig`). They recorded 1,842 bytes, 628 × 95 pixels and SHA-256 `8575e7cb27a0fab8053e781aad570d053ed41e8b3b1fa91b17c995f00f76ad23`.

**The recorded statistics lose the order of the columns.** Exchanging the columns with the lowest and highest readings preserves the minimum, maximum, spread and number of distinct levels. Any rearrangement does the same. Even if the figures are accurate, any of the 20 positions could have the lowest reading. The summaries alone cannot assign a character value to a position.

The image reviewer recorded `leakageAssessment.valuesRevealed = false`. The project ran no key search, and the proposed follow-up has no recorded result. Neither review ruled out any character values. Whether recovery from the original image is possible remains open.

## Which measurements can be checked?

Only the middle-band subtraction can be verified from the reported figures. The conclusion above is independent of their numerical values. Here is the full entry from `b02-challenge`, field `observations.measured[7]`.

> Per-block average luminance varies across the 20 columns rather than being uniform: mid band min 159, max 212 (spread 53), with roughly 7 distinguishable quantized levels among the 20 columns; outer bands have smaller spread (21 and 16). Blocks are not all identical.

- **Arithmetic.** The reported middle-band spread follows from `212 − 159 = 53`. Neither outer band has a recorded minimum or maximum from which to recalculate its spread.
- **Sampling.** Entries `[3]` and `[4]` describe a grid. The stated vertical endpoints differ by 27 pixels. Counting both endpoints gives 28 rows, while three rows of nine pixels occupy 27. The record does not say which pixels went into each average.
- **Independent verification.** The reviewer supplied no individual readings, luminance formula or rounding convention. The quoted figures therefore remain unverified and are excluded from the findings about the key.

## Sources

| Record from 16 December 2026 | Evidence used |
| --- | --- |
| `ep01-challenge-evidence/challenge` (`b01-challenge`, 18:57:00 UTC) | Author's rule, public address, media identity, unresolved network and status of the prize check |
| `ep01-image-feasibility/challenge` (`b02-challenge`, 19:03:44 UTC) | Independent check of the terms and file, observations, assessment and limits of the review |
| Project record, episode 2 and `ep01-prize-state` | Two accepted research results, one cancelled prize check, no signing mandate and no transfer |
