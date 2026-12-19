# D.S.I. · Reading Ethereum PFP taste with consent

## PFP collection registry

**Ethereum mainnet, 2017 through 19 December 2026 UTC.** Start with what the holder could see and choose. A collection purchase can show interest in the project even when a random allocation says little about the face. Keep purchases, retention and public display separate.

With holder consent, extend the [D.S.I collector reference, goal 21e8009e, §§1 and 5](https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50) by joining its collection registry on chain and contract. Keep purpose, platform and media provenance separate. Add token identity, appearance at the relevant date and evidence of selection or use. Owning a portrait alone leaves avatar use unknown. For keyless reads share a block snapshot and retain the responses, following the [pinned free-data report](https://raw.githubusercontent.com/Identity-md/research/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md).

[Mapping](#trait-families-and-mapping-rules) · [Preference](#measuring-preference) · [Identity](#identity-signals) · [Rarity](#rarity-against-looks) · [Style](#style-and-character-families) · [Eras](#culture-eras) · [Rights](#licenses-and-the-copy-boundary) · [Generation](#how-to-make-a-new-pfp-in-code) · [Listings](#can-listed-matches-be-found-without-paid-keys) · [Limits](#what-nobody-could-verify)

The tables cover contrasting styles and rights models. Each contract links to its explorer record. Code and call results are the supplied researchers’ observations on the cutoff date unless dated otherwise. First-person measurement notes below refer to those researchers. Code confirms a deployment. Dates, art and licenses require separate evidence. Treat documentary claims as provisional given the source recheck failures detailed at the end.

### Early avatars and wrappers

Code lengths are bytes. Name and supply come from latest-state calls. The block label was inconsistent. Unsourced chronology and trait descriptions are provisional.

Collection and year | Contract · code · name | Supply evidence | Character, fields and identification | Rights evidence
---|---|---|---|---
CryptoPunks · 2017 (Jun 23) | [0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB](https://etherscan.io/address/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB#code) · 6,969 · CRYPTOPUNKS | 0x2710=10,000 | [Project](https://www.cryptopunks.app/cryptopunks) gives 24×24 pixel portraits, type and 87 attributes including hair, accessories and facial details. Pre-ERC-721. The early registry reports `punkIndexToAddress(i)`, `PunkBought`, `PunkTransfer` and internal offers/bids. | [NODE holder terms](https://licenseterms.cryptopunks.app/CryptoPunksTerms.pdf) for the complete Punk. See rights below.
CryptoPunks V1 · 2017 | [0x6Ba6f2207e343923BA692e5Cae646Fb0F566DB8D](https://etherscan.io/address/0x6Ba6f2207e343923BA692e5Cae646Fb0F566DB8D#code) · 4,131 · CRYPTOPUNKS | 10,000 | The early registry describes an earlier buggy contract, same images, traits and pre-ERC-721 interface. Preserve version. | Unclear.
Wrapped CryptoPunks · deploy year unchecked | [0xb7F7F6C52F2e2fdb1963Eab30438024864c313F6](https://etherscan.io/address/0xb7F7F6C52F2e2fdb1963Eab30438024864c313F6#code) · 10,557 · Wrapped Cryptopunks | 0x165=357 wrapped | ERC-721 `ownerOf`. Map tokenId to punk index for exposure. | The early registry assumes inherited terms. Unverified.
MoonCatRescue · 2017 (Aug 9) | [0x60cd862c9C687A9dE49aecdC3A99b74A4fc54aB6](https://etherscan.io/address/0x60cd862c9C687A9dE49aecdC3A99b74A4fc54aB6#code) · 10,126 · MoonCats | **[Site](https://mooncat.community/) gives 25,440 rescued vs RPC 0x6400=25,600**. Cause unresolved. | Generative pixel cats. The early registry identifies a pre-ERC-721 5-byte catId (bytes5) encoding colour, pattern, pose, facing, pale/genesis. | Unknown.
Acclimated MoonCats · wrapper year unchecked | [0xc3f733ca98E0daD0386979Eb96fb1722A1A05E69](https://etherscan.io/address/0xc3f733ca98E0daD0386979Eb96fb1722A1A05E69#code) · 23,775 · name unreported | 0x51e0=20,960 acclimated | ERC-721. The early registry reports tokenId is rescue order. Resolve to catId before joining visuals. | Unknown.
CryptoKitties · [2017 (Nov), secondary](https://en.wikipedia.org/wiki/CryptoKitties) | [0x06012c8cf97BEaD5deAe237070F9587f8E7A266d](https://etherscan.io/address/0x06012c8cf97BEaD5deAe237070F9587f8E7A266d#code) · 12,435 · CryptoKitties | 0x1ee979=2,025,849 at check, open-ended breeding | Cartoon cats. The early registry reports early ERC-721 draft, `ownerOf`, `Transfer`, `Birth`. Decode 256-bit genes to cattributes such as body, pattern, eye shape/colour, mouth, colours, wild, environment and secret. | The early registry associates Dapper’s [NFT License](https://www.nftlicense.org/) with the project. Its example alone cannot confirm operative terms.
Avastars · year unverified | [0xF3E778F839934fC819cFA1040AabaCeCBA01e049](https://etherscan.io/address/0xF3E778F839934fC819cFA1040AabaCeCBA01e049#code) · 24,575 · Avastar | 0x67f9=26,617 | The early registry describes ERC-721 layered onchain SVG humanoids with gene-based skin, hair, eyes, mouth, ears, clothing and background. Rendering and schema unsourced. | Unknown.

**Identity rule.** Keep mainnet + contract + native token identifier as the record key. The early registry proposes combining raw, wrapped and V1 Punks for visual exposure and grouping raw and acclimated MoonCats. Retain the distinct assets and histories. Collapse a custody change only with a documented underlying link. Shared artwork across versions alone cannot establish that two purchases are the same event. Never use wrapper supply as the whole visual population.

### Collections associated with 2021

Edition sizes and caps here come from documentary sources. The separate population measurements below establish BAYC inventory and a dated Nouns count. The first observed BAYC code precedes the filing’s launch date. Keep these events separate.

Collection · year | Contract · supply and provenance | Style and trait evidence | License lead and limitation
---|---|---|---
Bored Ape Yacht Club (BAYC) · 2021 | [0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D](https://etherscan.io/address/0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D#code) · 10,000 original ERC-721. [SEC filing, 2022](https://www.sec.gov/Archives/edgar/data/1925698/000192569822000005/f1aa2022_publicalts001.htm) gives April 23, 2021. | Algorithmically composed cartoon apes. Filing describes expression, clothing and headgear. See the archive study and the metadata probe for actual keys. | [BAYC license](https://www.boredapeyachtclub.com/bayc-license) reportedly sets conditional owner rights.
Mutant Ape Yacht Club (MAYC) · 2021 | [0x60e4d786628fea6478f785a6d7e704777c86a7c6](https://etherscan.io/address/0x60e4d786628fea6478f785a6d7e704777c86a7c6#code) · the 2021 survey reports 20,000 maximum including 10,000 serum mutations plus public sale. [Yacht Club Report, 2023](https://assets-global.website-files.com/6230bd207ad3817a8efd7cf8/63ed0269a6941d3931896cf2_The%20Yacht%20Club%20Report.pdf) indexed 19,456 at measurement. | Mutated ape portraits. The archive study shows prefixed categories. Serum outcome selection and full schema unknown. | [Mutant-specific owner license](https://boredapeyachtclub.com/mayc-license).
Cool Cats · 2021 | [0x1a92f7381b9f03921564a437210bb9396471050c](https://etherscan.io/address/0x1a92f7381b9f03921564a437210bb9396471050c#code) · [project](https://www.coolcats.org/) reports original 9,999. | [Blue cartoon cats](https://coolcats.com/). The 2021 survey suggests body, clothes, hats, face and accessories without a complete schema. | [NFT License, 2023-02-02](https://coolcats.com/nft-license) reportedly reserves creator IP and grants conditional personal and commercial merchandising use to owners.
World of Women (WoW) · 2021 | [0xe785E82358879F061BC3dcAC6f0444462D4b5330](https://etherscan.io/address/0xe785E82358879F061BC3dcAC6f0444462D4b5330#code) · 10,000 portraits. [Christie’s #5672](https://www.christies.com.cn/en/lot/lot-6358878) records mint 2021-07-28. | Illustrated women. Lot sample lists background, clothes, earrings, eyes, facial features, hairstyle, mouth, skin tone and lips color. | [Ownership FAQ](https://worldofwomen.notion.site/FAQ-on-owning-your-WoW-G-b6c45315f24a4dc3886c08f1c877fe2e) reportedly describes later transfer of artwork rights. Verify the work, version and timing.
Doodles · 2021 | [0x8a90CAb2b38dba80c64b7734e58Ee1dB38B8992e](https://etherscan.io/address/0x8a90CAb2b38dba80c64b7734e58Ee1dB38B8992e#code) · [terms](https://www.doodles.app/legal/terms) identify 10,000 originals and contract. | Bright hand-drawn cartoon portraits with varied combinations. The archive study supplies sample fields absent from the 2021 survey’s terms evidence. | The 2021 survey reports default [Digital Collectibles Media License](https://www.doodles.app/digitalcollectibleslicense) subject to additional terms.
CloneX · 2021 | [0x49cf6f5d44e70224e2e23fdcdd2c053f30ada28b](https://etherscan.io/address/0x49cf6f5d44e70224e2e23fdcdd2c053f30ada28b#code) · [secondary catalog](https://uploads-ssl.webflow.com/6230bd207ad3817a8efd7cf8/6372dc9837a9841c62e7fd5a_cloneX%20report.pdf) gives 20,000 cap and 2021-12-12 creation. Live mint count unknown. | Stylized 3D RTFKT and Takashi Murakami avatars. [Rarible sample](https://rarible.com/ethereum/items/0x49cf6f5d44e70224e2e23fdcdd2c053f30ada28b%3A15874) suggests DNA/species, clothing, eye color, facial feature, hair, jewelry and mouth. Compare the archive study. | Historical and current authoritative terms unestablished.
Meebits · 2021 | [0x7bd29408f11d2bfc23c34f18275bbf23bb716bc7](https://etherscan.io/address/0x7bd29408f11d2bfc23c34f18275bbf23bb716bc7#code) · [Larva Labs archive](https://larvalabs.com/project/meebits) gives 20,000. | Generative 3D voxel characters. Detailed schema missing. | [License updated 2025-12-03](https://meebits.com/legal/license) reportedly identifies contract. Do not backdate it.
Nouns · 2021-08-08 | [0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03](https://etherscan.io/address/0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03#code) · [protocol](https://nouns.center/dev/nouns-protocol) describes ongoing issuance and one auctioned character per day by design. 2,074 surviving at [block 26,661,000](https://etherscan.io/block/26661000) by creation and burn logs. | Pixel characters assembled from onchain parts. See the metadata probe for seed fields and SVG observation. | [DAO](https://www.nouns.world/) and protocol reportedly describe art as CC0/public domain. Scope beyond art unresolved.
mfers · 2021 | [0x79FCDEF22feeD20eDDacbB2587640e45491b757f](https://etherscan.io/address/0x79FCDEF22feeD20eDDacbB2587640e45491b757f#code) · the 2021 survey reports an initial/max convention of 10,021 (10,000 public plus 21 reserved). Exact count basis weak, explorer snapshots may vary. | Minimal rough hand-drawn stick figures. Background and clothing/accessory variations reported. Full schema missing. | The 2021 survey reads a public-domain invitation on the linked explorer page. Original instrument unverified.

### Later launches and changes from 2022

Supply is the reported latest `totalSupply()`. Chronology reflects the linked sources and may describe a different event from deployment.

Collection · chronology | Contract · RPC supply | Character and source vocabulary | License lead and limitation
---|---|---|---
Milady Maker · [Remilia history](https://wiki.remilia.org/Milady_Maker) reports 2021 launch and 2022 mint completion | [0x5af0d9827e0c53e4799bb226655a1de152a425a5](https://etherscan.io/address/0x5af0d9827e0c53e4799bb226655a1de152a425a5#code) · 10,000 | Neochibi/anime Tokyo street fashion. [Design notes](https://remilia.org/blog/thought/milady-maker/) describe profile-first design and thumbnail-readable rare traits. [Generator](https://maker.remilia.org/) shows Overlay, Hat, Shirt, Glasses, Hair, Eyes, Eye Color, Earrings, Necklaces, Mouth, Brows, Face, Face Deco, Neck, Skin, Background. Compare the archive study’s different JSON keys. | Generator reportedly labels assets Viral Public License (VPL), copyleft. Check share-alike and notice terms for those assets. Keep separate from CC0.
Pudgy Penguins · [official story](https://www.pudgypenguins.com/pages/our-story) reports 2021 launch and 2022 takeover | [0xbd3531da5cf5857e7cfaa92426877b022e612cf8](https://etherscan.io/address/0xbd3531da5cf5857e7cfaa92426877b022e612cf8#code) · 8,888 | Friendly cartoon penguins. [Metadata guide](https://buildwithnfts.com/collection/0xbd3531da5cf5857e7cfaa92426877b022e612cf8/) lists Background, Body, Face, Head, Skin. The archive study independently observes these slots. | [IP page](https://huddle.pudgypenguins.com/ip-rights) reportedly describes limited worldwide nonexclusive holder rights ending on transfer and a **US$500,000/12-month gross-revenue** limit without broader permission. Verify before relying on any limit. No brand grant assumed.
Azuki · [about page](https://www.azuki.com/about) dates original manifesto to 2022 | [0xed5af388653567af2f388e6224dc7c4b3241c544](https://etherscan.io/address/0xed5af388653567af2f388e6224dc7c4b3241c544#code) · 10,000 | Anime/streetwear humanoids. [Sample](https://www.coinspot.com.au/nft/asset/azuki/0xed5af388653567af2f388e6224dc7c4b3241c544/7648) lists Type, Hair, Headgear, Clothing, Eyes, Mouth, Offhand, Background. See the archive study for exceptions. | [PBT terms](https://h-moser.azuki.com/terms-conditions) reportedly cover non-commercial display of PBT products. Original NFT rights unresolved.
Moonbirds · [Verse](https://iframe.verse.works/series/moonbirds-by-proof) gives 2022-04-15 | [0x23581767a106ae21c074b2276d25e5c3e136a68b](https://etherscan.io/address/0x23581767a106ae21c074b2276d25e5c3e136a68b#code) · 10,000 | [Coincheck, 2022-09-14](https://www.monexgroup.jp/en/news_release/irnews/auto_20220914532388/pdfFile.pdf#page=2) describes April 2022 release, 10,000 owl PFPs, owl colour, background colour, eyes, ornaments and expressions. Verse’s contract image output claim unaudited. | [Report, 2022-08-05](https://www.nftgators.com/web3-media-company-proof-makes-moonbirds-and-oddities-public-domain/) dates PROOF’s CC0 announcement to 2022-08-04. Historical claim only. Current terms and coverage unresolved.
Goblintown · [Footprint, Q2 2022](https://static.footprint.network/report/2022-Q2-NFT-Industry-Report.pdf#page=17) describes 21 May free mint plus gas and 9,999 | [0xbce3781ae7ca1a5e050bd9c4c77369867ebc307e](https://etherscan.io/address/0xbce3781ae7ca1a5e050bd9c4c77369867ebc307e#code) · 9,999 | Grotesque pointy-eared goblins. See mapping below for [trait UI](https://nftrarity.cash/nft/goblin-town) spellings. | [Secondary CC0 report](https://decrypt.co/305350/ethereum-nft-goblintown-really-hard-driving-game). No enduring official license recovered.
OCM Karma · **[official history](https://onchainmonkey.com/about) says February 2022 vs [guide, 2022-11-07](https://momentranks.wpcomstaging.com/2022/11/07/a-guide-to-onchainmonkey-a-community-forged-on-chain/) July 2022** | [0x86cc280d0bac0bd4ea38ba7d31e895aa20cceb4b](https://etherscan.io/address/0x86cc280d0bac0bd4ea38ba7d31e895aa20cceb4b#code) · **13,194** vs **20,000** in agreement example | Monkey membership characters. Agreement examples include open/partly closed eyes, mouth, hat and colour categories. Project’s onchain rendering claim untested. | [Agreement, 2023](https://onchainmonkey.com/Nfinita_-_NFT_Purchase_and_License_Agreement_Commercial_License_rev._2023.pdf#page=1) reportedly distinguishes Core Art IP from a license while owned. Its example cannot establish actual issuance.
Nakamigos · **[OpenSea](https://opensea.io/collection/nakamigos) March 2023 vs [community history](https://nakamigo.ai/) appearance 2022-10-31** | [0xd774557b647330c91bf44cfeab205095f7e6c367](https://etherscan.io/address/0xd774557b647330c91bf44cfeab205095f7e6c367#code) · 20,000 · [token page](https://etherscan.io/token/0xd774557b647330c91bf44cfeab205095f7e6c367) | Community describes 24×24 pixel humans, animals, robots and zombies. Appearance and collection dates may refer to different events. No complete primary trait list. | [Official site](https://nakamigos.io/) reportedly advertises 20,000 characters with worldwide gaming and commercial rights. Exact holder terms unavailable.

### Additional examples with partial coverage

Collection | Contract and supply | Style and traits | Rights
---|---|---|---
Chain Runners · year disputed | [0x97597002980134bea46250aa0510c9b90d87a587](https://etherscan.io/address/0x97597002980134bea46250aa0510c9b90d87a587#code) · 10,000 by supply call below | [Generative pixel figures](https://jeremy.felder.link/chain-runners-breakdown), race, face, accessories and split head layers | CC0 unconfirmed
CrypToadz · year and supply unverified | [0x1cb1a5e65610aeff2551a50f76a87a7d3fb649c6][c5] | [Pixel amphibians, Body, Head and accessories][s13] | [Marketplace public-domain claim](https://opensea.io/collection/cryptoadz-by-gremplin/overview)
0xmons · avatar use, year and supply unverified | [0x0427743df720801825a5c82e0582b1e915e0f750][c11] | [Pixel monsters][s7], [lore and encoding][s18] | Unknown

**Additional dictionary example only.** RumbleKongLeague · [0xef0182dc0574cd5874494a120750fd222fdb909a](https://etherscan.io/address/0xef0182dc0574cd5874494a120750fd222fdb909a#code). The archive study checked code and name and observed a fur, clothing and sports-stat schema below. Launch year, supply, precise art style and license are absent from this evidence. Do not rank it with the dated registry on that basis.

### How the registry was checked

The early and later surveys used [PublicNode](https://ethereum-rpc.publicnode.com). The 2021 and URI checks reported mainnet without identifying a public endpoint. Use each row address in the applicable request.

```json
{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["<contract>","latest"]}
{"jsonrpc":"2.0","id":1,"method":"eth_call","params":[{"to":"<contract>","data":"0x18160ddd"},"latest"]}
```

**Early contracts.** See the early table for `eth_getCode` byte lengths, `eth_call` supply answers (selector `0x18160ddd`) and reported names (selector `0x06fdde03`). The survey records `latest` alongside **`0x196d398` and 26,662,808**. The hex and decimal do not represent the same block. Neither is used as a pin.

**2021 survey.** Runtime lengths in bytes from the first request, in registry order.

Collection | Bytes
---|---:
BAYC | 16,790
MAYC | 23,977
Cool Cats | 9,347
WoW | 21,081
Doodles | 18,385
CloneX | 8,801
Meebits | 24,477
Nouns | 17,520
mfers | 16,877

**Later survey.** Both requests. Supply answers are shown without leading padding.

| Contract | `eth_getCode` answer | `eth_call totalSupply` answer | Decimal |
|---|---|---|---:|
| Azuki `0xed5af388653567af2f388e6224dc7c4b3241c544` | `0x6080604052600436…`, 14,251 bytes | `0x…2710` | 10,000 |
| Moonbirds `0x23581767a106ae21c074b2276d25e5c3e136a68b` | `0x6080604052600436…`, 19,499 bytes | `0x…2710` | 10,000 |
| Milady `0x5af0d9827e0c53e4799bb226655a1de152a425a5` | `0x6080604052600436…`, 11,410 bytes | `0x…2710` | 10,000 |
| Pudgy `0xbd3531da5cf5857e7cfaa92426877b022e612cf8` | `0x6080604052600436…`, 18,878 bytes | `0x…22b8` | 8,888 |
| Goblintown `0xbce3781ae7ca1a5e050bd9c4c77369867ebc307e` | `0x6080604052600436…`, 7,854 bytes | `0x…270f` | 9,999 |
| OCM Karma `0x86cc280d0bac0bd4ea38ba7d31e895aa20cceb4b` | `0x6080604052600436…`, 15,961 bytes | `0x…338a` | 13,194 |
| Nakamigos `0xd774557b647330c91bf44cfeab205095f7e6c367` | `0x6080604052600436…`, 16,988 bytes | `0x…4e20` | 20,000 |

**Token examples.** Separate fixed-block check by POST to [Ethereum PublicNode](https://ethereum-rpc.publicnode.com), JSON-RPC 2.0 id 1. `eth_chainId([])` → `0x1`, `eth_blockNumber([])` → `0x196d39a`, `eth_getBlockByNumber(["0x196d39a",false])` → hash `0xf65cc99ea9196b56aaf5f7906774431b02645320508e3d2ed9fe8cf3bb2bd3aa`, 2026-12-19 03:41:47 UTC. For each A below, `eth_getCode([A,"0x196d39a"])` gave runtime summarized by byte count. `eth_call([{"to":A,"data":"0x06fdde03"},"0x196d39a"])` gave the decoded name. Cache date is first-record `timeLastUpdated`.

name() | Bytes | Archive timestamp
---|---:|---
CloneX | 8801 | 2023-01-03T00:42:52.770Z
Milady | 11410 | 2022-12-20T17:20:29.458Z
MutantApeYachtClub | 23977 | 2023-01-03T02:28:08.219Z
Doodles | 18385 | 2022-12-15T03:50:19.908Z
BoredApeYachtClub | 16790 | 2023-01-01T06:43:29.031Z
PudgyPenguins | 18878 | 2022-12-28T09:53:25.004Z
Azuki | 14251 | 2023-01-02T21:40:01.569Z
RumbleKongLeague | 11060 | 2022-12-21T15:14:27.950Z

## Trait families and mapping rules

Use the meaning of each value before its slot name. Keep the original label alongside the shared family. This prevents a search for hats from returning a haircut under “Head”.

Family | Decision rule
---|---
Background | Scene or backdrop, including a flat color. Never merge with the same color on a body.
Character kind | Explicit base class or species. Preserve fictional categories locally.
Surface | Skin, coat, material or base head finish. No inference about human ancestry.
Hair | Scalp style or color, including buns.
Headwear | Worn cap, hat, helmet or band.
Eyes | Eye shape, gaze, color or ocular effect. Keep these subtypes separate.
Eyewear | Glasses, goggles or eye covering.
Mouth | Lip, teeth, mouth expression or action.
Other face | Beard, mustache, blush or whole-face expression.
Marking | Tattoo, scar or applied paint on any body region.
Clothing | Garment or outfit. Retain compound outfits intact.
Accessory | Jewelry, wearable device or ornament outside W and G.
Prop | Held or mouth-carried object, including a staff.
Special effect | Explicit visual effect or scene overlay. Never infer rarity.
Local only | Edition, named variant, score, style taxonomy or identifier. Exclude from pooled visual features.
Unresolved | Insufficient meaning, conflicting readings or unseen type. Retain for review.

1. **Keep the raw record.** Key the dictionary by chain, contract, metadata version, exact trait type and typed value. Store token ID, raw URI, block, response digest, fetch time and dictionary version. Parse an ordered list retaining index, repeated pairs, JSON types, `display_type` and `max_value`. Keep numeric scores numeric. Trim and case-fold only to propose aliases for review.
2. **Resolve meaning.** Match exact pair overrides before type defaults. Use explicit schema semantics, then supported visual evidence. Leave masks, horns, stylized names, one-offs and unseen values unresolved when unclear. Avoid substring rules. Keep compound outfits intact. A secondary tag never creates another token.

### Worked examples and exceptions

Each **archive** is a GET of nazariyv’s Ethereum JSON cache. Each **token** links the separate GET matching that record. The middle column transcribes the full observed pairs in order and adds proposed families. The right column uses additional archive observations only. Quoted digits denote strings. Bare type rules apply only to clear cases.

Collection and checked sources | Token pairs → family | Further rules and exceptions from archive
---|---|---
CloneX [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0x49cf6f5d44e70224e2e23fdcdd2c053f30ada28b.json) [token #1](https://clonex-assets.rtfkt.com/1) | DNA=Human → character kind, Eye Color=BLU-PURP → eyes, Eye Color=BLU → eyes, Clothing=JELLYFISH BLW UP JCKT → clothing, Jewelry=GLD Iced Cuban → accessory, Type=ARTIST EDITION → local only, Type=SPLIT → local only, Type=MURAKAMI DRIP → local only | Hair=DOB Hat → headwear, PURP KO2 Tiara → headwear, BLU OCTOPUS → unresolved. Helmet → headwear. Accessories → accessory. Eyewear → eyewear for clear glasses but 3RD Eye → unresolved. Facial Feature=Scratch Scarz → marking. Back=Energy Wings → special effect. Mouth=Cigar → prop. Keep Type local even when repeated.
Milady [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0x5af0d9827e0c53e4799bb226655a1de152a425a5.json) [token #0](https://www.miladymaker.net/milady/json/0) | Background=tennis → background, Race=clay → surface, Eyes=teary → eyes, Eye Color=lilac → eyes, Shirt=sweater and tie → clothing, Hair=og orange → hair, Neck=anime chest tattoo → marking, Drip Score=“25” → local only, Core=prep → local only, Drip Grade=normal → local only, Number=“0” → local only | Hat → headwear. Glasses → eyewear. Necklace and Earring → accessory. Face Decoration=nose ring silver → accessory, crescent tattoo → marking. Neck is a location, inspect value. Race is a fictional palette here. Drip Score, Drip Grade, Number and Core stay local.
MutantApeYachtClub [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0x60e4d786628fea6478f785a6d7e704777c86a7c6.json) [token #0](https://boredapeyachtclub.com/api/mutants/0) | Background=M1 Purple → background, Fur=M1 Cheetah → surface, Eyes=M1 Scumbag → eyes, Clothes=M1 Toga → clothing, Mouth=M1 Bored Unshaven → mouth | Hat=Police Motorcycle Helmet with M1 prefix → headwear, M1 Horns → unresolved. Eyes=M1 Eyepatch → eyewear. Earring → accessory. Name=Mega Radioactive → local only. Split leading M1 or M2 plus space into a variant facet for lookup only. Preserve the full label.
Doodles [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0x8a90cab2b38dba80c64b7734e58ee1db38b8992e.json) [token #0](https://gateway.pinata.cloud/ipfs/QmPMc4tcBsMqLRuCQtPmPe84bpSjrC3Ky7t3JWuHXYB4aS/0) | face=mustache → other face, hair=purple long → hair, body=blue and yellow jacket → clothing, background=green → background, head=tan → surface | face=designer glasses → eyewear, happy → other face. hair=white bucket cap → headwear, poopie → unresolved. piercing=airpod → accessory. body=purple sweater with satchel → clothing as a bundle. Keep head shades separate from background.
BoredApeYachtClub [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d.json) [token #0](https://gateway.pinata.cloud/ipfs/QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/0) | Earring=Silver Hoop → accessory, Background=Orange → background, Fur=Robot → surface, Clothes=Striped Tee → clothing, Mouth=Discomfort → mouth, Eyes=X Eyes → eyes | Hat → headwear for caps and hats. Clothes=Bone Necklace → accessory. Mouth=Bored Cigarette → mouth with optional secondary prop tag for cigarette. Eyes=Blue Beams → eyes effect. Fur=Robot describes the coat slot, insufficient to assert species.
PudgyPenguins [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0xbd3531da5cf5857e7cfaa92426877b022e612cf8.json) [token #0](https://gateway.pinata.cloud/ipfs/QmWXJXRdExse2YHRY21Wvh4pjRxNRQcWVhcKw4DLVnqGqs/0) | Background=Purple → background, Skin=Mint → surface, Body=Hoodie Pink → clothing, Face=Winking → eyes, Head=Wizard Hat → headwear | Head=Bowl Cut → hair, Durag Red → headwear. Body=Tribal Necklace → accessory. Face=Beard → other face. Face=Normal remains local baseline, no positive expression tag.
Azuki [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0xed5af388653567af2f388e6224dc7c4b3241c544.json) [token #0](https://gateway.pinata.cloud/ipfs/QmQFkLSQysj94s5GvTHPyzTxrawwtjgiiYS2TBLgrvw8CW/0) | Type=Human → character kind, Hair=Water → hair, Clothing=Pink Oversized Kimono → clothing, Eyes=Striking → eyes, Mouth=Frown → mouth, Offhand=Monkey King Staff → prop, Background=Off White A → background | Headgear → headwear. Hair=Pink Hairband → headwear. Ear → accessory for jewelry or earbuds. Neck=Chain → accessory, Tribal Tattoo → marking. Face=Blue Sunglasses → eyewear, Blush → other face, Red Stripes Face Paint → marking. Special=Lightning → special effect. Offhand=Gloves → clothing. Type=Blue stays a local character kind class, no inferred skin color.
RumbleKongLeague [archive](https://media.githubusercontent.com/media/nazariyv/nft-metadata/main/ethereum/0xef0182dc0574cd5874494a120750fd222fdb909a.json) [token #0](https://gateway.pinata.cloud/ipfs/QmaWwYXk4WwAX6kMRzbQfhrit2mkiw8FYixo2ChbEwwHnh/0) | Background=Gold → background, Fur=Grey → surface, Clothes=White Tee → clothing, Mouth=Saber Toothed → mouth, Eyes=Bloodshot → eyes, Shooting=42 → local only, Defense=41 → local only, Vision=54 → local only, Finish=81 → local only | Head=Green Beret → headwear, Blonde Bun → hair. Head Accessory=3D Glasses → eyewear, Gold Stud → accessory. Jewellery → accessory. Shooting, Defense, Vision and Finish are numeric fields excluded from visual comparison, including Vision despite its name.

**Archive comparison.** The archive study traversed each linked archive array, enumerated distinct `metadata.attributes` pairs and inspected first occurrences by type. The archive study read `contract.address`, `id.tokenId` and `tokenUri.raw` for the worked record. Direct GETs for CloneX, Milady and MAYC and Pinata GETs preserving CID and path for the rest matched the archived attributes in order and JSON types. The archive study relied on a moving branch and the cache’s URI association. The archive study did not verify the IPFS DAG, read current tokenURI, inspect every image or establish mint-time appearance. Keep conflicting versions separately.

### Collection rules for ambiguous fields

Use the registry sources and token examples above. Where evidence is limited these are candidates requiring visual confirmation.

Collection | Rule
---|---
Punks including variants | Type → character kind, preserving each source class locally. Map individual hair, accessories and facial details by value. Do not infer identity of the holder.
MoonCats and Kitties | Coat colour/pattern → surface, eye shape/colour → eyes, mouth → mouth, environment → background if backdrop. Keep pose/facing, genesis, wild and secret local pending interpretation. Resolve body and pale by meaning.
Avastars | Conditional skin → surface, hair → hair, eyes → eyes, mouth → mouth, clothing → clothing, background → background. Ear anatomy needs a supported mapping. Jewelry → accessory.
BAYC and MAYC | Fur → surface. Expressions localized to mouth → mouth, overall → other face. Keep mutation/serum variant local, explicit visible effects only → special effect. See examples for Eyes and Clothes exceptions.
Cool Cats and WoW | Clear clothes → clothing, hats → headwear, earrings → accessory, eyes → eyes, hairstyle → hair, background → background, skin tone → surface, mouth/lips color → mouth. Inspect body, face, facial features and accessories individually.
CloneX vs Azuki | CloneX DNA=Human → character kind. Edition-like Type → local only, unlike Azuki Type. No automatic equivalence between projects’ classes. Azuki Offhand depends on value, including prop and clothing.
Doodles | Use the archive’s supported pairs and record versions. No transfer of BAYC keys. Leave #1 unverified.
Meebits and mfers | Keep model/rig state local. Map explicit mfers backgrounds → background, garments → clothing, other worn accessories → accessory after retrieval. Avoid inferring token attributes from style.
Nouns | Seed background → background, glasses → eyewear, accessory → accessory when supported. Decode body and head against the descriptor. Use character kind for class, surface for finish, clothing for garment, headwear for hat. Otherwise retain local part index and unresolved.
Milady and Pudgy | Glasses → eyewear, earrings/necklaces → accessory, overlay effect → special effect, brows → other face. Do not alias controls to JSON without evidence. The archive shows why Neck, Body, Face and Head require value overrides.
Moonbirds | Owl colour → surface, backdrop → background, eyes → eyes, expression → other face, ornament → headwear or accessory if supported.
Goblintown | Check values or images. Candidate Boddee → surface or clothing, Collrzes → surface, Eye On Dat Side and Eyz On Dis Side → eyes, MUNCHYHOLE → mouth, Hedz → headwear only if worn. Preserve side. Eers, Egg and Stankfinder → unresolved until resolved. Never decide from spelling alone.
OCM Karma and Nakamigos | Karma eyes → eyes, mouth → mouth, hat → headwear, body colour → surface if confirmed. Nakamigos explicit character type → character kind. Require actual fields for face, accessories and background.

For [Punks][marketS09], Knitted Cap is headwear and Nerd Glasses is eyewear even when indexed under eyes. For [Chain Runners](https://jeremy.felder.link/chain-runners-breakdown), retain layer position, map explicit eyes and mouth directly and check split head parts and masks by value. The style samples below extend these rules to CrypToadz and 0xmons.

### Retrieving the right version

The metadata probe used `eth_getCode([A,"latest"])` and `eth_call([{"to":A,"data":D},"latest"])` where D is selector `0xc87b56dd` plus ABI-encoded uint256 token ID `1`. Use the registry address for A.

Collection · A | Runtime prefix | tokenURI(1) result | What this supports
---|---|---|---
BAYC | `0x60806040` | `ipfs://QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/1` | Pointer only. The probe cites a separate [Stanford/Cravath example, 2022](https://www.cravath.com/a/web/ghBgQbs4KB7qUjjdfzcFi4/4PtynZ/nfts-incentives-and-control-b.pdf#page=12) for token-1217 with Clothes, Mouth, Fur, Background, Eyes, Hat and Earring. Treat that example as provisional. The archive matched #0, which lacks Hat in the observed pairs.
Doodles | `0x60806040` | `ipfs://QmPMc4tcBsMqLRuCQtPmPe84bpSjrC3Ky7t3JWuHXYB4aS/1` | Pointer only. The archive’s matching #0 uses the same CID and a different path.
Nouns | `0x60806040` | `data:application/json;base64,` payload. The probe decoded name, description and image with `data:image/svg+xml;base64,`, no attributes member. | The probe’s summary assigns 14,069 characters to the URI while its evidence assigns 14,069 to decoded JSON. Length basis unresolved. [Protocol](https://nouns.center/dev/nouns-protocol) reportedly specifies background, body, accessory, head, glasses and onchain RLE parts. Join seed indices to descriptor names. No such complete decode reported.
Legacy CryptoPunks | `0x60606040` | RPC error `InvalidFEOpcode` | The early registry’s pre-ERC-721 account fits the probe’s failed call. [Larva Labs archive](https://www.larvalabs.com/archive) reportedly documents `punkAttributes` and pixel/SVG APIs. The market test below checked the data contract and sampled rows only.

**Gateway disagreement.** The probe requested [BAYC /1](https://gateway.pinata.cloud/ipfs/QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/1) and the corresponding Doodles /1 via Pinata and received challenge HTML. The archive study obtained JSON for the linked /0 paths. Both report service-worker notices from ipfs.io and dweb.link. Different paths and access results can coexist. Neither a challenge nor a successful neighboring fetch establishes validity or completeness of an entire collection.

These operating rules draw on the metadata probe’s documentation leads, subject to the recheck warning above, and the archive study’s [OpenSea Markdown reference](https://docs.opensea.io/docs/metadata-standards.md). The probes support particular observations only.

- **Read at a recorded block.** Determine eligible extant native IDs using the collection’s interface and history. Record enumeration method, block hash, exclusions and failures. Avoid inferring a contiguous ID range from supply. Try ERC-721 `tokenURI(uint256)` or ERC-1155 `uri(uint256)` as applicable. [EIP-721, created 2018-01-24](https://eips.ethereum.org/EIPS/eip-721) describes optional metadata and allows mutable URIs. The `attributes` list of `trait_type` and `value` is a [marketplace convention](https://docs.opensea.io/docs/metadata-standards). Use the native decoder for legacy, gene or seed systems.
- **Resolve without losing provenance.** Keep `ipfs://CID/path` and derive `https://<gateway>/ipfs/<CID>/<path>` for access. Use [gateway guidance](https://docs.ipfs.tech/concepts/ipfs-gateway/), [NFT best practices](https://docs.ipfs.tech/how-to/best-practices-for-nft-data/) and [immutability documentation](https://docs.ipfs.tech/concepts/immutability/). Retry another provider or a local node after a challenge. Verify content against the CID and path where possible. Record verification status separately from a local response hash. Availability requires a provider even for fixed content. For `ar://transaction-id`, preserve the identifier and gateway response. For data URIs decode the declared encoding, including nested image payloads. The metadata probe cites [OpenSea storage](https://docs.opensea.io/docs/metadata-storage) and observed no Arweave URI.
- **Archive before interpreting.** Save exact request, raw URI, response bytes, retrieval date, JSON hash, media provenance and parsed list. Distinguish invalid responses, failed fetch, undecoded seed, pre-reveal placeholder, missing field, explicit null and explicit absence label. Record pre-reveal, revealed, changed and frozen-supported separately from values. An old block alone cannot recover a vanished HTTP response.
- **Refresh on change.** Requery after `MetadataUpdate` or `BatchMetadataUpdate` where implemented. [EIP-4906, created 2022-03-13](https://eips.ethereum.org/EIPS/eip-4906) describes optional refresh events. The metadata probe did no historical scan. Event silence or a badge cannot prove permanence. Check whether the contract can replace the URI even if the current CID fixes content. Preserve earlier versions. Leave acquisition-time traits unknown without dated evidence.
- **Publish coverage.** Mark a collection complete only with deterministic, auditable trait recovery across the defined token set. A pointer, sample or seed without full interpretation is partial. A failed fetch or decode leaves the affected traits unverified. Report the token set, request, successes, failures and distinct concept counts before publishing a distribution.

**Counting across slots.** Combine the IDs carrying a concept before counting. For example, count designer glasses and blue sunglasses as glasses, keep eyepatches in the broader eyewear family, and count a token with multiple eye colors only once for eye presence. Require evidence from every relevant slot before marking a negative.

## Measuring preference

**Chosen versus chance.** Count a revealed resale when the holder selected that token. Separate blind mints, random claims and seller-selected fills. For each collection show deliberate acquisitions over all eligible deliberate acquisitions, separate purchase occasions, dates and how many choices remain unresolved. For style or character, repeat with verified labels and report missing coverage. A share describes the mix of purchases. To argue preference over available projects requires a comparable opportunity set.

Agree on accounts, dates, provider disclosures, profile scope and retention before lookup [collector][a]. Use local infrastructure if disclosure is excluded. Preserve overlapping art and avatar classifications. For Punks distinguish assignment, transfer and purchase and reconcile accepted bids against settlement [registry][a].

#### What the agent should count

**Start with a bounded ledger.** Use the [collector reference][a] category tree to identify PFP scope and its registry to route native markets, wrappers and settlement versions. Treat collection membership and art overlap as independent of taste. Keep the consented account set fixed. Record chain, first and last observed blocks and hashes, UTC cut, missing ranges, adapters and metadata version. Stop at the earlier of agreed end and finalized coverage. Exclude any unobserved remainder of December.

For a future consented run, pin `eth_chainId` and `eth_getBlockByNumber("finalized",false)`, then request `eth_getLogs` separately for inbound and outbound transfers using the relevant standard and native-market events. Bisect failed or capped spans, check suspect blocks against receipts, preserve holes, and order canonical events by block, transaction and log position. Deduplicate by chain, transaction hash, log index and batch position. Reconcile opening inventory and final ownership. An ERC-721 creation can omit the transfer event during construction. Adapt nonstandard collections separately. Before using an address, save its explorer link and `eth_getCode` request and result at the relevant block, plus version and proxy resolution if applicable. [D.S.I. §§5–6][a] · [ERC-721][e] · [endpoint tests][b]

For each episode store canonical collection and ID, units, transaction and order references, payer, chooser, beneficiary, acquisition route, commitment time, reveal evidence, contemporaneous trait source, consideration by currency, custody changes and exit. Collapse proven internal transfers and wrapper changes without resetting the clock. Keep unmatched transfers, ambiguous custody, suspected circular trades and unreconciled fills in separate counts. Do not infer a sale from a transfer or a gift from missing payment. [D.S.I. §§4, 6][a]

**Determine who could choose what.** The following decision rules operationalize [Seaport models][o], [events][v], [interface][i] and [OpenSea reveal timing][d].

1. Recover the order or calldata, receipts, payment legs and NFT delivery. Match the buyer’s action to the specific item. For a listing take use the buyer’s fill decision. For a standing bid use the last documented buyer decision before seller acceptance. Require evidence of then-visible metadata or image and an attributable choice. An order start time alone need not establish when a bid was signed. If timing or visibility is unknown, mark unresolved.
2. A revealed, individually chosen resale enters the main set even if subsequently sold. An eligible purchase includes the first collector-to-collector trade. A visible primary pick goes in a parallel set. Keep canceled orders and unsuccessful bids out of acquisition counts.
3. A collection bid allowing any ID contributes no specific trait pick. For a restricted bid require the original scope and proof of the buyer’s requested predicate. If a buyer specified a hat, record that predicate once per decision in a separate intent table. Other features of the delivered token remain unchosen. A criteria root or fulfilled ID alone cannot tell which visual property motivated the order.
4. A blind mint, unrevealed resale or random claim contributes no selected traits. Keep voluntary participation separate from unsolicited receipts. Call an allocation random only with evidence for the draw mechanism, eligible pool and lack of buyer control. Check reserved supply, phases, predictable IDs, rerolls and selective claims. For a documented draw compare with its actual pool. Otherwise label blind or unknown and give no chance probability.
5. Keep sweeps, automated fills and bundles apart unless separate item choices are documented. Count distinct decisions alongside IDs. Run the main analysis on first eligible purchase per canonical ID within the window. Report reacquisitions separately. Compare against a version dropping each order or linked buying session in turn. If the pattern vanishes, identify the dependence.

**Why split primary purchases?** In the Nouns source, [NounsSeeder][n] derives part indices using the previous block hash and ID. [NounsToken][t] saves a seed and emits `NounCreated`. [NounsAuctionHouse][l] calls `nouns.mint()` when creating the auction and checks the auction ID on bids. A bidder can therefore face an already generated item. Check the actual reveal and auction version before treating any win as a visible primary choice. This source review establishes neither fair randomness nor any deployment history.

#### Selection against the right base

For collection, metadata epoch and trait predicate fixed in advance, define `U` as the eligible issued collection at the snapshot. Record treatment of burns, reserved tokens, editions and changed media. Use a consistent unit of distinct designs or IDs throughout. For one-of-one IDs use the following quantities. [Calenge’s use/availability ratio][w] motivates the ratio. The NFT definitions and checks below are proposed here.

- `N` is the number of IDs in U whose trait status is known. `K` of them match. `p = K/N`.
- `n` is the number of distinct selected IDs in that same known universe. `x` match. Selected share `q = x/n`.
- Expected under a uniform subset `E = n p`. **Lift** `L = q/p = x/E`. Also show `100(q − p)` percentage points and excess count `x − E`. Equality at one follows from the ratio. It is no decision threshold.
- Require `0 ≤ x ≤ K`, `x ≤ n ≤ N` and `n − x ≤ N − K`. Return unavailable for missing denominators or `n = 0`. With `K = 0` lift is undefined. With `K = N` there is no contrast. A zero observed count alone cannot establish avoidance.

Freeze the trait mapping before looking at the wallet. Save raw key/value, normalized family and value, version and source. For a family use the **union of matching IDs**, counting each once. Do not sum overlapping accessory rates. A documented bare head can be a known negative for headwear. A missing file, ambiguous label or collection that never exposes that distinction is unknown. Report unknown totals in both populations. With `u` unknown among the full population, prevalence lies from `K/(N+u)` to `(K+u)/(N+u)`. Apply the analogous bounds to selections. If plausible missingness reverses the direction, withhold a directional claim.

Keep rows per collection. For comparable predicates across disjoint strata `c`, give `sum(x_c) / sum(n_c p_c)` alongside the rows, so each collection contributes its own expected count given the wallet’s mix. Show the result dropping each collection in turn. Never import another series’ rate for a missing family. Keep overlapping metadata snapshots out of a pooled finite-population test.

**Supply is only the first comparison.** If possible, reconstruct all distinct eligible, visible, executable alternatives just before each choice, using documented venue, currency, restrictions and any known budget. Include the chosen item and record missing venues. For choice `i` let `p_i` be the fraction matching in that set. For single-item choices compare observed matches with `sum(p_i)` and report their ratio. This is a uniform-alternative sensitivity check. Also vary price band and co-traits where supported. A change in direction between supply and availability is a reason to report exposure sensitivity. If order history is absent, label the estimate supply-relative only. [Order validity][i] · [floor scope][a]

#### How fragile is the result?

For a fixed universe and simple uniform sampling of `n` distinct IDs without replacement, use the [hypergeometric distribution][h]. This is a reference model for enrichment, not a claim that actual purchases were independent random draws.

```text
Pr(X = j) = choose(K,j) choose(N−K,n−j) / choose(N,n)
enrichment = Pr(X ≥ x) = phyper(x−1, K, N−K, n, lower.tail=FALSE)
depletion  = Pr(X ≤ x) = phyper(x,   K, N−K, n)
```

Use the direction specified before inspection. Include both tails in the testing family if searching both ways. For a scan, disclose every tested collection, value and direction and return raw and [Holm-adjusted][j] tails together (`p.adjust(pvals, method="holm")`). Holm allows dependence among valid tests. It cannot repair an implausible sampling model. For repeated IDs, linked orders, moving opportunities or missing inventories, default to descriptive ratios and leave-one-decision-out ranges. A null tail is neither the probability of liking a trait nor a confidence level for intent.

Report the number of independent occasions supported by evidence, `n`, `x`, expected matches and what survives removing the largest contributing occasion. With a single decision, removing it leaves no evidence. With small `n`, one changed match moves lift by `1/(n p)` at fixed `n`. Show this resolution. Do not use a universal minimum sample, multiple of floor, holding duration or significance cutoff. No wallet-taste calibration was found in the sources reviewed.

##### Public arithmetic check, no holder example

GET [CryptoPunks Types and Attributes][r] on 2026-12-19 returned HTTP 200. I extracted the label and **#** cells in the three tables, ignoring Avail, Avg Sale and Cheapest. The publisher’s counts, not a historical onchain enumeration, gave the following checks.

| Request subset | Answer and calculation |
|---|---|
| Punk Types | Alien 9 + Ape 24 + Zombie 88 + Female 3,840 + Male 6,039 = 10,000 IDs. |
| Attribute Counts, ordered from zero through seven attributes | Counts 8, 333, 3,560, 4,501, 1,420, 166, 11, 1 sum to 10,000. Weighting each by its attribute count gives 27,539 occurrences. |
| Attributes | Summing the 87 attribute counts independently gave 27,539 occurrences. The denominator for an ID-level value is 10,000. |
| Beanie | 44 / 10,000 = 0.44%. A one-ID sample containing it has lift 10,000 / 44 ≈ 227.27. |
| Earring | 2,459 / 10,000 = 24.59%. A one-ID sample containing it has lift 10,000 / 2,459 ≈ 4.07. |

These are exact single-draw cases, with rounded lifts. Across all possible singleton subsets, exactly 44 give a Beanie hit. Its prespecified upper tail on a hit is therefore 0.0044. Looking up whichever rare feature happened to occur after the draw changes the question. Even the large Beanie ratio supplies no evidence of repetition. The marginal table also cannot establish the number wearing both features.

#### Holding and selling by trait

Use [D.S.I. disposal and custody rules][a] with the [Aalen–Johansen competing-risk estimator][k]. This is a proposed time-to-event application.

- Start a spell when the holder controls a visible, transferable item. For a blind mint retained through reveal, use the later of reveal and ability to dispose. Report pre-reveal exits separately. Separate chosen, allocated and other acquisitions. Keep unknown entry times out of duration comparisons. For changing traits freeze at decision for choice and state the version used at risk entry for retention.
- Record first verified paid exit, first other confirmed loss of ownership (such as a burn or documented gift), or right censoring at the common cut or last reliable observation. Custody continuity preserves the spell. Report unresolved exits and rerun treating ambiguous departures as sales versus other exits. If observation loss is related to selling, flag potential bias. A later repurchase starts another spell for a separate repeat analysis.
- For each trait-present and known-absent group within collection and comparable entry period, publish starting IDs, risk counts over time, sale count, other exits, censored spells and total observed token-days. Report `sale intensity = confirmed first sales / token-days at risk` when exposure is positive. Never compare raw sold fractions across unequal follow-up as if exposure were equal.
- At duration `t`, let `Y` be IDs at risk immediately before it, `d` sales and `b` competing exits. Initialize still held `S = 1` and sale incidence `F = 0`. Update `F ← F + S_before d/Y` and `S ← S_before (1 − (d+b)/Y)`. Remove censored IDs from later risk sets. With only sales as exits the product is Kaplan–Meier. With competing exits, `1 − S` includes every exit. It overstates sales whenever other exits occurred. [Estimator documentation][k]
- At agreed horizons with follow-up in both groups report differences `S_present − S_absent` and `F_present − F_absent`, risk counts and censoring. Skip unsupported horizons. Check entry cost, rarity, executable bids and restrictions where available. Long retention with no bids is weak evidence. Treat post-reveal sorting of blind allocations as corroboration only, conditional on reaching reveal. Show contradictions such as enriched purchases followed by faster sales.

#### What paying above floor can establish

The [OpenSea glossary][f] defines floor by the lowest collection item price. For reproducibility use this stricter transaction-level comparison, informed by [Seaport fulfillment][v], [status][i] and [D.S.I. §6][a].

1. Recover gross buyer outlay `P` for a clean single-ID sale, by currency. For listing takes sum required seller, fee and royalty consideration once. For bids reconcile fungible offer and actual buyer debits, refunds and matched legs. Keep seller net and gas separate. Exclude inseparable bundles, barter and mixed currencies from scalar premiums. Never divide a bundle equally without evidence.
2. At the last observable instant before commitment, find `F`, the lowest executable public single-item ask for that collection in the same currency, venue scope and buyer cost convention. Include the taken listing if executable. Check remaining quantity, price at that time, expiry, cancellation, ownership, approvals and buyer restrictions. Preserve timestamp, order IDs, venues, coverage and quote age. A filled bid can fall below ask. For a standing bid distinguish the commitment-time comparison from settlement-time context.
3. For `F > 0` give absolute excess `P − F` and relative premium `100(P/F − 1)%`. Report per-trait median, range, eligible count and omitted count with reasons. Compare with purchases lacking the trait in the same collection and market period. A current floor, trailing sale or trait-specific floor cannot replace the historical collection ask. If unavailable, return unknown. A separately labeled contemporaneous sales benchmark can still be useful.
4. To isolate a possible trait association compare against executable alternatives or arm’s-length sales similar in time, venue, other traits and rarity excluding the target. Report matching rules, overlap, counts and unmatched IDs. With enough independent market observations, fit a hedonic model of log price with collection-by-time controls, other attributes and target indicator. Compare wallet residuals to market comparables and show the specification. Drop redundant controls and withhold a trait estimate when features cannot be separated. A premium over the whole collection alone cannot assign value to a specific hat.

### Measured examples from public collections

For the counts below, [BAYC](#bayc-counts) and [Azuki](#azuki-counts) use archived labels and [Nouns](#nouns-counts) uses part indices. A missing field (∅) in a complete record differs from an unavailable record. Recompute any shared concept from individual IDs. [Skip to identity signals](#identity-signals).

In a common 20,000-block Ethereum window (16–19 December 2026 UTC), **19/49 BAYC, 24/43 Azuki and 1/11 Nouns transfers** matched paid secondary Seaport 1.6 orders. Zero-origin mints accounted for **0, 0 and 3** respectively. These are venue-specific lower bounds on paid transfers. Counting every non-mint as a purchase would turn three additional Nouns movements into apparent choices just from routing newly minted tokens to auction.

The trait tables below give exact base rates for 168 BAYC, 454 Azuki and 460 Nouns values plus absent fields. BAYC and Azuki use archived metadata with onchain ID checks. Nouns uses live supply at the cutoff and onchain seeds. In the 13 BAYC listing fills, Zombie fur occurred twice against a collection rate of 302/10,000. That 5.09× lift describes a tiny public sample. It cannot establish anyone’s taste.

|Collection or rule|Measured result|Evidence and check|
|---|---|---|
|B · Bored Ape Yacht Club, 2021|10,000 IDs, 7 fields. 38.78% matched, 0% minted, 30 unresolved logs.|Checked contract, mints, [archive][bc4], [repair][ape0] and receipts, chain reads through trait counts.|
|A · Azuki, 2022|10,000 IDs, 12 fields. 55.81% matched, 0% minted, 19 unresolved.|Checked contract, mints, [archive][ed5], [current sample][az0] and receipts. URI changed, population reconstruction.|
|N · Nouns, 2021, CC0 artwork|2,074 surviving IDs, 5 fields. 9.09% matched, 27.27% minted, 6 auction-related, 1 unresolved.|[DAO brand page source][brand], [Foundation MOU §5.1][mou] (execution date blank), [avatar project][noun]. Checked code, seeds, burns, descriptor counts and receipts. CC0 is a published dedication, outside the chain check.|
|Population|One vote per ID for each field. Include missing field as ∅. Keep distinct values within each collection.|Checked full ID sets, unique fields and totals, population reconstruction and trait counts.|
|Transfer unit|One ERC-721 log per block hash and log index. Keep repeated sales. Separate mint, auction, order and unknown.|[ERC-721][erc], [auction ABI][auction], [Seaport events][event]. Checked every receipt in transfer sample.|
|Preference unit|For a consenting holder use distinct chosen IDs per collection. Separate bids, mints and unknowns. Review intermediary transfers before attributing a choice.|Method illustrated on public listing fills in transfer sample. [D.S.I collector reference][ref] §§1,5,6 supplies overlapping PFP/art categories, B/N registry anchors and settlement logic.|
|Keyless replication|Fix block bounds, get collection logs first, then receipts. Split oversized ranges and union by log key.|Adapted [free data survey][free] and [collector recipe][ref]. Tested reads below. No cross-provider availability claim.|

### Where the evidence differs

|Question|One observation|Other observation|Use|
|---|---|---|---|
|BAYC Background Aquamarine|[Archive][bc4] with [repair][ape0], trait counts give 1266|[OpenSea][marketS04] market probe D gives 1265. Both give Solid Gold Fur 46.|Use 1266 over 10,000 for this archive. Cause unresolved.|
|Azuki metadata|[Archive][ed5] uses the older root in population reconstruction|Contract queries and [gateway sample][az0] use another root. Sample traits agreed.|Version the rates. Unsampled changes remain possible.|
|Nouns renderer|Generation found [release](https://github.com/nounsDAO/nouns-monorepo/releases) descriptor [0x0Cfdb3Ba1694c2bb2CFACB0339ad7b1Ae5932B63](https://etherscan.io/address/0x0Cfdb3Ba1694c2bb2CFACB0339ad7b1Ae5932B63#code)|inventory check token getter returned [0x33a9c445fb4fb21f2c030a6b2d3e2f12d017bfac](https://etherscan.io/address/0x33a9c445fb4fb21f2c030a6b2d3e2f12d017bfac#code)|Use the getter at the population block. Release source illustrates mechanics only.|
|Punk rights|Generation found no license on the [history page](https://www.larvalabs.com/cryptopunks?_needChain=eth)|Licenses found [NODE terms](https://licenseterms.cryptopunks.app/CryptoPunksTerms.pdf) updated 20 Aug 2025.|Use the narrower holder scope below, subject to current verification.|

### Mainnet request ledger

JSON-RPC 2.0 POST, one method and params per expansion below. Integers in RPC quantities are minimal 0x hex. Use a mainnet reader supporting the historical state and log ranges (the [survey][free] lists public routes and caps). Explorer links locate the measured contracts and logs. All returned lengths exclude the 0x prefix.

- `eth_chainId []` → 0x1. `eth_blockNumber []` → 26,661,805 at discovery. I chose the preceding round thousand H = 26,661,000 (0x196d088) and L = H−19,999 (0x1968269) for a recent common sample. No lifetime extrapolation.
- `eth_getBlockByNumber [b,false]` for [L](https://etherscan.io/block/26641001) → 2026-12-16 06:10:35 UTC, `0xbc0b6b8b715de371962d8c20546244b494fb6eee9c19979100fe57d86d5ce64c`. [H](https://etherscan.io/block/26661000) → 2026-12-19 01:03:35 UTC, `0xa6d213212f283d6a9e541cd23bb4ba3c8c780c87e08fbe6da3e3585f17d701e5`.
- `eth_getCode [address,H]` for each row → runtime byte count and SHA-256 of decoded bytes. `eth_call [{"to":address,"data":selector},H]` for B,A,N with name 0x06fdde03 and totalSupply 0x18160ddd → decoded last column.

|Key and contract|Bytes|SHA-256|Name / supply or role|
|---|---:|---|---|
|B [0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d](https://etherscan.io/address/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d#code)|16790|d136834d7a46b4ea7751fc174edab3f3fd1dee8f79864708c58e32925da90207|BoredApeYachtClub / 10000|
|A [0xed5af388653567af2f388e6224dc7c4b3241c544](https://etherscan.io/address/0xed5af388653567af2f388e6224dc7c4b3241c544#code)|14251|8671d518432eed69da871a5cc26a053aed0b70dcc6bdff65421addc24e0570e6|Azuki / 10000|
|N [0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03](https://etherscan.io/address/0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03#code)|17520|027b13f031d51c51d8f433d5556e440ff6b4767aabe67a6a0214b471cd1a09ca|Nouns / 2074|
|S [0x0000000000000068F116a894984e2DB1123eB395](https://etherscan.io/address/0x0000000000000068F116a894984e2DB1123eB395#code)|23981|ddb298880d43346e28e2d6668b23f4e76112e68922d2df9e17cd02315908fb71|Seaport 1.6|
|D [0x33a9c445fb4fb21f2c030a6b2d3e2f12d017bfac](https://etherscan.io/address/0x33a9c445fb4fb21f2c030a6b2d3e2f12d017bfac#code)|12427|024254baafbb848cf57c37d4d2ee035ca402da7a1b8958c325d6144ea3911e55|N descriptor|
|U [0x830bd73e4184cef73443c15111a1df14e495c706](https://etherscan.io/address/0x830bd73e4184cef73443c15111a1df14e495c706#code)|2673|3701584b036e009d41c4514b05deb51846e0c66c39ea6b4937348459b2076405|N minter|
|W [0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2](https://etherscan.io/address/0xc02aaa39b223fe8d0a0e5c4f27ead9083c756cc2#code)|3124|5566bf50796faf93c9b6f6adacd3b32c70bfe16b48ffc59db6cd144cbdc89739|Bid currency|

N calls descriptor 0x303e74df and minter 0x07546172 returned D and U. D calls backgroundCount, bodyCount, accessoryCount, headCount and glassesCount (0x4531c0a8, 0xeba81806, 0x4daebac2, 0xcc2aa091, 0x4479cef2) returned 2,31,145,258,24. S matches [OpenSea deployments][deploy]. W is the payment token seen on the matched bids.

For B and A I also located first code by binary search with `eth_getCode [address,mid]` on inclusive [12000000,13000000] and [13500000,14500000]. While lo < hi take floor midpoint, move lo to mid+1 for 0x, otherwise hi to mid. Empty below the boundary and nonempty at/above on tested points. Same block header request at each result → [12287507](https://etherscan.io/block/12287507) 2021-04-22 03:03:16 and [13975838](https://etherscan.io/block/13975838) 2022-01-10 05:19:57 UTC. N start [12985438](https://etherscan.io/block/12985438) dated 2021-08-08 from [registry §5][ref].

### Reproduce the populations

Use `eth_getLogs [{"address":X,"fromBlock":lo,"toBlock":hi,"topics":topics}]` inclusive. Z = zero word. T = `0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef` (Transfer). Topics 1–3 give from, to, ID. C = `0x1106ee9d020bfbb5ee34cf5535a5fbf024a011bd130078088cbf124ab3092478` (NounCreated(uint256,(uint48,uint48,uint48,uint48,uint48))).

|X, topics|Inclusive bounds per request|Answer|
|---|---|---|
|B [T,Z]|lo = 12287507 + 10000j, hi = lo+9999, j=0…5|30,86,71,62,83,9668. First and last mint blocks 12292922–12347249.|
|A [T,Z]|lo = 13975838 + 10000j, hi = lo+9999, j=0…6|0,8900,1056,27,0,0,17. First and last 13988541–14043833.|
|N [C]|12985438…H|2,100 creations, IDs 0–2099, first block 12985732, last 26660011.|
|N [T,null,Z]|12985438…H|26 burns, IDs 1888–1913. Subtraction gives exactly totalSupply.|

N topic 1 is ID. Read the five 32-byte data words in [Seed order][seed] from [creation events][token], remove burned IDs and count by field and index. Example #632 = (0,10,134,74,22). All observed indices fit D. [Published image data][assets] had only 30 bodies, 143 accessories, 254 heads and 23 glasses. Retain the authoritative numbers instead of guessing labels.

For B,A use HTTP GET [B JSON][bc4] and [A JSON][ed5] at Git commit ffdfc311a3c5f27c9e348b54e29716c1c56a99ea (2023-03-16, [commit][commit], capture dates uncertain). Response bytes and SHA-256, matching Git LFS pointers:

- B 14,128,408 · `0a525978761499de432dd136b63e17451b56307796dbd0d7f927115952bc5d82`
- A 16,346,520 · `4e99f4fd4fc58844e579c347ac8d264b80a5911d4d47f12c613b6a20081e9254`

Each array’s contract.address matched its row. Each id.tokenId set equalled its mint IDs 0…9999 once each. Group metadata.attributes by exact trait_type and value. B #4781 alone lacked attributes (“Unable to get token URI”). Replace its metadata with [this GET response][ape0]. No empty records or duplicate types remained. Count ∅ by subtracting field occurrences from 10,000.

Call with data 0xc87b56dd followed by ID as 64 hex digits (tokenURI) for B 0,4781 and A 0 returned `ipfs://CID/ID`:

- B `QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq`, also the 9,999 good cache paths.
- A `QmZcH4YvBVVRJtdn4RdbaqgspFU8gH6P9vomDpBVpAL3u4`. All cached paths instead contained `QmQFkLSQysj94s5GvTHPyzTxrawwtjgiiYS2TBLgrvw8CW`.

GET `https://gateway.pinata.cloud/ipfs/{CID}/{ID}` with these returned roots for B 4781, A 0 and every listing ID in transfer sample. All 28 returned JSON. [B 4781][ape0] gives New Punk Blue, Phoneme Vuh, Coins, Cross, Tan, Striped Tee. [A 0][az0] and all 26 listing samples matched archived (type,value) sets. The root substitution beyond the queried tokenURIs is a sampling assumption. No claim of full present-day metadata equality.

### Transfers and worked comparison

Repeat the population query with [T] over L…H separately for B,A,N. Fetch `eth_getTransactionReceipt [transactionHash]` for each distinct hash returned per row. All 92 succeeded (status 0x1). Each unremoved transfer matched receipt logIndex and topics. No burns in this window.

|Set|Logs|Receipts|S OrderFulfilled events|Listing + bid transfers|Mints|Auction routing + settlement|Unresolved|
|---|---:|---:|---:|---:|---:|---:|---:|
|B|49|47|25|13 + 6|0|0|30|
|A|43|40|29|13 + 11|0|0|19|
|N|11|5|2|0 + 1|3|3 + 3|1|

Divide matched transfers by logs, likewise mints. From Z means mint. For distinct nonzero endpoints seller s and receiver b require the same receipt, S emitter, [OrderFulfilled][event] topic `0x9d9af8e38d66c62e2c12f0225249fd9d721c54b83f48d9352c97c6cacdcb6f31`. Offerer is topic 1. Data words 0–3 are order hash, recipient and two byte offsets to length-prefixed arrays. Decode [items][models] as type, token, identifier, amount, plus recipient on consideration. [Types][types] 0/1/2 mean native/ERC20/ERC721. Match NFT = (2,X,ID,1).

- Listing requires offerer s, recipient b, sole offered item NFT and positive native consideration to s. [B #5677](https://etherscan.io/tx/0x26064c4f3efb442c9723d744fbe4eea6df3c8a3348103b307c1d4e0de144b6a7) returned 16,830,000,000,000,000,000 and 170,000,000,000,000,000 wei in consideration.
- Bid requires offerer b, recipient s, sole offer W amount above W consideration, NFT consideration to b and positive W Transfer to s (topic T, three topics, data amount). [N #632](https://etherscan.io/tx/0x4c8a470a963c206128c3e10418a2583993cc6ad42ead2c84455a8d2a37ce8048) offered 803000000000000000 units, seller received 794970000000000000.
- Count each matching transfer once even for paired orders. [B #2762](https://etherscan.io/tx/0x066cad5e9408431592a14cb4652b843f3497b6ba6660c8323549f275806ba91f) matched at log 22 only. Further hops 24 and 26 remain unresolved.
- N #2097–2099 each moved to U in the mint receipt after the mint. For #2096–2098 the outgoing U transfer matched U [AuctionSettled(uint256,address,uint256)][auction] by indexed ID in the receipt ([example](https://etherscan.io/tx/0x9847106fa92e2cca75fb8b43a694b39dd78f126f485974b1a2d4dc4fd4fcb51b)). Both data words were zero each time. Do not infer a paid winner.

Matched IDs in log order within each side, retaining repeats:

- B listings 5677, 2557, 7897, 4784, 706, 9396, 6028, 1755, 5739, 5551, 9446, 1190, 2762.
- B bids 1723, 706, 9933, 8820, 2762, 2968.
- A listings 5173, 2976, 6048, 8305, 2089, 805, 1064, 2841, 2894, 2587, 8381, 6927, 8207.
- A bids 3823, 7556, 611, 9463, 8706, 7556, 7680, 2587, 589, 8207, 6927.
- N bid 632.

**Choice example.** For value v compare distinct IDs with v among listing fills divided by distinct listing IDs, against the corresponding trait counts fraction. Use their ratio as lift. B Zombie #5677 and #9446 give (2/13)/(302/10000) = 5.09×. A Blue **Type** #6048 and #8381 give (2/13)/(444/10000) = 3.47×. Keep Blue Fur and Blue Type separate. N head 74 has base 12/2074, but zero listing fills makes this lift undefined. A bid may leave selection to the seller. A blind mint can allocate traits by chance. Neither enters this illustration. Even a listing may reflect price or automation. With consent, check that the holder chose and retained the token before interpreting the same calculation as identity evidence.

### Exact trait rates

Each trailing integer is the numerator over **10,000** for B and A (equivalently basis points, e.g. 302 = 3.02%). Divide by the full population even when a field is optional. Every field including ∅ sums to its denominator. [B archive][bc4], [repair][ape0], [A archive][ed5] and population reconstruction chain reads supply all entries.

#### BAYC counts
Background — Aquamarine 1266, Army Green 1243, Blue 1242, Gray 1170, New Punk Blue 1232, Orange 1273, Purple 1291, Yellow 1283

Clothes — Admirals Coat 64, Bandolier 163, Bayc T Black 215, Bayc T Red 140, Biker Vest 253, Black Holes T 205, Black Suit 42, Black T 334, Blue Dress 95, Bone Necklace 203, Bone Tee 230, Caveman Pelt 163, Cowboy Shirt 119, Guayabera 232, Hawaiian 283, Hip Hop 128, Kings Robe 68, Lab Coat 144, Leather Jacket 206, Leather Punk Jacket 153, Lumberjack Shirt 213, Navy Striped Tee 334, Pimp Coat 80, Prison Jumpsuit 235, Prom Dress 103, Puffy Vest 227, Rainbow Suspenders 135, Sailor Shirt 284, Service 142, Sleeveless Logo T 144, Sleeveless T 252, Smoking Jacket 221, Space Suit 105, Striped Tee 412, Stunt Jacket 178, Tanktop 235, Tie Dye 144, Toga 202, Tuxedo Tee 235, Tweed Suit 141, Vietnam Jacket 224, Wool Turtleneck 240, Work Vest 188, ∅ 1886

Earring — Cross 149, Diamond Stud 222, Gold Hoop 462, Gold Stud 439, Silver Hoop 882, Silver Stud 823, ∅ 7023

Eyes — 3d 487, Angry 432, Blindfold 264, Bloodshot 846, Blue Beams 49, Bored 1714, Closed 710, Coins 479, Crazy 407, Cyborg 108, Eyepatch 333, Heart 394, Holographic 151, Hypnotized 220, Laser Eyes 69, Robot 350, Sad 551, Scumbag 233, Sleepy 751, Sunglasses 352, Wide Eyed 549, X Eyes 243, Zombie 308

Fur — Black 1229, Blue 490, Brown 1370, Cheetah 406, Cream 636, Dark Brown 1352, Death Bot 175, Dmt 215, Golden Brown 778, Gray 496, Noise 155, Pink 511, Red 474, Robot 265, Solid Gold 46, Tan 626, Trippy 77, White 397, Zombie 302

Hat — Army Hat 294, Baby's Bonnet 158, Bandana Blue 89, Bayc Flipped Brim 231, Bayc Hat Black 228, Bayc Hat Red 119, Beanie 578, Bowler 262, Bunny Ears 195, Commie Hat 304, Cowboy Hat 354, Faux Hawk 136, Fez 377, Fisherman's Hat 345, Girl's Hair Pink 105, Girl's Hair Short 150, Halo 324, Horns 252, Irish Boho 225, King's Crown 77, Laurel Wreath 72, Party Hat 1 120, Party Hat 2 107, Police Motorcycle Helmet 130, Prussian Helmet 130, S&m Hat 235, Safari 182, Sea Captain's Hat 304, Seaman's Hat 420, Short Mohawk 318, Spinner Hat 181, Stuntman Helmet 157, Sushi Chef Headband 187, Trippy Captain's Hat 65, Vietnam Era Helmet 223, Ww2 Pilot Helm 110, ∅ 2256

Mouth — Bored 2272, Bored Bubblegum 119, Bored Cigar 121, Bored Cigarette 710, Bored Dagger 49, Bored Kazoo 74, Bored Party Horn 88, Bored Pipe 132, Bored Pizza 50, Bored Unshaven 1551, Bored Unshaven Bubblegum 65, Bored Unshaven Cigar 94, Bored Unshaven Cigarette 438, Bored Unshaven Dagger 28, Bored Unshaven Kazoo 61, Bored Unshaven Party horn 45, Bored Unshaven Pipe 101, Bored Unshaven Pizza 26, Discomfort 208, Dumbfounded 505, Grin 713, Grin Diamond Grill 78, Grin Gold Grill 91, Grin Multicolored 116, Jovial 296, Phoneme  ooo 255, Phoneme L 241, Phoneme Oh 237, Phoneme Vuh 333, Phoneme Wah 163, Rage 266, Small Grin 272, Tongue Out 202

#### Azuki counts
Background — Cool Gray 483, Dark Blue 524, Dark Purple 463, Off White A 1814, Off White B 1758, Off White C 1962, Off White D 1990, Red 1006

Clothing — Alpine Jacket 115, Archer 88, Azuki Sweater 129, Azuki Tech Jacket 199, Azuki Track Jacket 157, Bandage Top 62, Beige Poncho 36, Black Blazer 94, Black Bomber 134, Black Hoodie 137, Black Kimono 129, Black Ninja Top 122, Black Oversized Kimono 32, Black Perfecto Jacket 35, Black Qipao 126, Black T-Shirt 77, Black Tech Jacket 69, Black Yukata 207, Bloody Bomber 128, Blue Bikini 93, Blue Bomber 130, Blue Floral Kimono 186, Blue Kimono 212, Blue Kimono with Bow 156, Blue Qipao 117, Brown Yukata 107, Bumblebee Jacket 102, Camo Hoodie 80, Camo Tech Jacket 80, Cat Hoodie 46, Cat Kigurumi 25, Cat Kimono 68, Cat T-Shirt 87, Cat Yukata 36, Cloud Poncho 42, Denim Jacket 82, Dress Shirt 155, Frog Hoodie 51, Frog Kigurumi 35, Frog Kimono 59, Frog T-Shirt 94, Frog Yukata 42, Fur Hoodie 145, Golden Cat Kigurumi 5, Golden Frog Kigurumi 10, Golden Red Panda Kigurumi 6, Golden Sloth Kigurumi 6, Green Yukata 208, Hawaiian Shirt 85, Hoodie 148, Hoodie with Bag 134, Hoshi Jacket 122, Kimono with Jacket 116, Kimono with Straw Hat 114, Kung Fu Shirt 112, Lavender Kimono with Bow 177, Light Armor 142, Light Kimono 311, Maroon Yukata 221, Matsuri Happi 88, Pink Oversized Kimono 71, Plated Samurai Armor 45, Rain Jacket 116, Red Floral Kimono 182, Red Hoodie 168, Red Kimono 95, Red Ninja Top 140, Red Panda Hoodie 51, Red Panda Kigurumi 25, Red Panda Kimono 55, Red Panda T-Shirt 75, Red Panda Yukata 37, Red Perfecto Jacket 83, Red Qipao with Fur 82, Shinto Robe 125, Sloth Hoodie 54, Sloth Kigurumi 30, Sloth Kimono 47, Sloth T-Shirt 91, Sloth Yukata 42, Stitched Samurai Armor 36, Straw Poncho 41, Suikan 74, Suit with Turtleneck 136, Tank Top 137, Tank Top with Jacket 117, Turquoise Kimono 208, Turquoise Kimono with Bow 178, Vegan Mink Coat 81, Vest 160, White Blazer 102, White Hoodie 109, White Layered Yukata 155, White Qipao with Fur 84, White T-Shirt 167, White Yukata 167, Yellow Bikini 94, Yellow Jumpsuit 24, ∅ 5

Ear — Blue Bean 16, Blue Cylinder 22, Blue Fan 69, Blue Tassel 26, Cat 23, Chill 82, Chiyogami 81, Corded Earbuds 164, Dragon 76, Ear Cuffs 85, Ethereum 40, Frog 25, Hoop 27, Pearl 35, Red Bean 14, Red Cylinder 27, Red Panda 35, Red Spiked Ring 80, Red Tassel 33, Sakura 61, Skull Ear Cuffs 70, Sloth 22, Small Hoop 81, Spiked Ring 82, Square Stud 55, Stud 82, Sunflower 35, Sword 67, Wireless Earbuds 85, Wu 69, Yellow Fan 80, Yin Yang 70, ∅ 8181

Eyes — Amethyst 386, Bored 330, Calm 376, Careless 381, Chill 392, Closed 1551, Concerned 382, Curious 354, Daydreaming 387, Determined 742, Fire 57, Focused 338, Glowing 78, Hopeful 368, Indifferent 355, Joyful 385, Lightning 46, Meditating 318, Pensive 322, Pierced Eyebrow 289, Red 154, Relaxed 339, Ruby 381, Striking 408, Suspicious 312, Tired 371, White 198

Face — Bandaid 252, Black Glasses 195, Blue Sunglasses 150, Blush 108, Clear Glasses 136, Eye Patch 225, Eye Scar 277, Heart Eye Patch 65, Ji Eyeband 95, Kabuki Facepaint 147, Lipstick Kiss 72, Reading Glasses 183, Red Bandana 87, Red Fang Face Paint 268, Red Stripes Face Paint 290, Round Blue Sunglasses 275, Round Purple Sunglasses 89, Seer Eyeband 111, Sleep Mask 185, ∅ 6790

Hair — Black Bangs 75, Black Blonde Half Bun 12, Black Disheveled 115, Black Fluffy 66, Black Hairband 77, Black Orange Bangs 23, Black Pigtails 99, Black Pink Long 40, Black Swept Back 68, Black Teal Bangs 25, Blonde Bob 80, Blonde Bun 110, Blonde Flowy 114, Blonde Hairband 88, Blonde Long 120, Blonde Messy 91, Blonde Pixie 93, Blonde Short Spiky 124, Blonde Swept Back 98, Blue Bob 91, Blue Bun 107, Blue Hairband 90, Blue Half Bun 104, Blue Nightshade Flowy 33, Blue Nightshade Half Bun 36, Blue Pink Ombre Flowy 44, Blue Samurai 98, Blue Short Spiky 119, Blue Spiky 122, Braids 32, Brown Bangs 71, Brown Blonde Flowy 34, Brown Blonde Long 34, Brown Disheveled 113, Brown Dreadlocks 21, Brown Flowy 95, Brown Fluffy 52, Brown Half Bun 92, Brown Long 134, Brown Messy 88, Brown Ponytail 107, Brown Samurai 98, Brown Spiky 142, Buzzcut 115, Dreadlocks 82, Fire 22, Gray Samurai 75, Green Flowy 102, Green Fluffy 61, Green Half Bun 82, Green Ombre Bangs 57, Green Ombre Flowy 30, Green Pigtails 94, Green Ponytail 114, Green Samurai 100, Green Spiky 117, Green Teal Long 36, Indigo Bangs 84, Indigo Disheveled 108, Indigo Fluffy 72, Indigo Long 129, Indigo Messy 87, Indigo Pixie 99, Indigo Ponytail 114, Indigo Swept Back 81, Long Dreadlocks 82, Magenta Flowy 110, Magenta Long 131, Magenta Messy 86, Magenta Pigtails 120, Maroon Bob 131, Maroon Bun 150, Maroon Disheveled 133, Maroon Fluffy 76, Maroon Half Bun 103, Maroon Ponytail 142, Maroon Short Spiky 128, Orange Pixie 100, Orange Samurai 98, Orange Short Spiky 117, Orange Swept Back 90, Pink Bangs 51, Pink Flowy 87, Pink Hairband 77, Pink Pixie 58, Pink Samurai 50, Powder Blue Disheveled 89, Powder Blue Pigtails 120, Powder Blue Swept Back 84, Purple Bangs 30, Purple Bun 108, Purple Dreadlocks 41, Purple Half Bun 28, Purple Pigtails 98, Purple Spiky 115, Silver Bangs 59, Silver Bob 70, Silver Bun 91, Silver Disheveled 88, Silver Dreadlocks 49, Silver Flowy 72, Silver Hairband 58, Silver Half Bun 56, Silver Long 81, Silver Pixie 82, Silver Ponytail 96, Silver Short Spiky 90, Silver Spiky 73, Silver Swept Back 82, Spirit Bob 12, Spirit Fluffy 15, Spirit Goddess 20, Spirit Long 12, Spirit Ponytail 15, Spirit Spiky 22, Teal Bangs 74, Teal Bob 78, Teal Bun 109, Teal Hairband 107, Teal Long 103, Teal Messy 91, Violet Flowy 97, Water 21, ∅ 8

Headgear — Ayaigasa 108, Azuki Cap 67, Backwards Cap 151, Beret 98, Black Bucket Hat 133, Broken Straw Hat 124, Cat Baseball Cap 57, Cat Beanie 30, Cat Ears 58, Cat Headband 83, Cat Mask 50, Chef Headband 157, Cowboy Hat 119, Distressed Beanie 160, Frog Baseball Cap 60, Frog Beanie 30, Frog Headband 94, Frog Mask 52, Full Bandana 182, Fur Bucket Hat 70, Horns 124, IKZ Baseball Cap 265, Newsboy Cap 106, Pointy Straw Hat 126, Purple Kanzashi 163, Red Panda Baseball Cap 74, Red Panda Beanie 28, Red Panda Headband 74, Red Panda Mask 44, Sandogasa 93, Sloth Baseball Cap 61, Sloth Beanie 31, Sloth Headband 78, Sloth Mask 53, Straw Hat 117, Yellow Kanzashi 168, ∅ 6512

Mouth — 420 164, Bubble Gum 281, Chewing 351, Chuckle 411, Closed 812, Face Mask 193, Frown 363, Gaiter 109, Grass 390, Grin 352, Growl 391, Laughing 382, Lipstick 408, Long Stubble 95, Meh 380, Not Bad 416, Pout 403, Relaxed 834, Scroll 173, Sleep Bubble 88, Smile 371, Smirk 726, Smoking 413, Stubble 91, Surprised 74, Tactical Knife 147, Tongue Out 202, Toothpick 344, Wheat Straw 341, Whistling 295

Neck — Beads 206, Cat Headphones 45, Chain 189, Chill Headphones 400, Choker 148, Contract Tattoo 85, Frog Headphones 52, Golden Headphones 35, Koi Tattoo 248, Red Panda Headphones 50, Sloth Headphones 36, Sneakers 108, Towel 235, Tribal Tattoo 202, Zen Headphones 215, ∅ 7746

Offhand — Banner 436, Bat 392, Bean Juice 299, Blue Bean 53, Bokken 137, Boombox 142, Coin 286, Earth 58, Fan 236, Fireball 67, Fishing Rod 153, Floorsweeper 268, Gloves 111, Golden Bat 13, Golden Bean 19, Golden Boombox 16, Golden Fan 15, Golden Fishing Rod 13, Golden Floorsweeper 15, Golden Guitar 16, Golden Hook Sword 14, Golden Kanabo 16, Golden Katana 12, Golden Monk Staff 14, Golden Monkey King Staff 12, Golden Sheathed Katana 12, Golden Shinai 14, Golden Shuriken 14, Golden Skateboard 14, Golden Ticket 13, Golden Umbrella 13, Golden Zanbato 11, Guitar 125, Hand Seal 121, Hand Wrap 120, Hook Sword 117, Kanabo 144, Katana 439, Lantern 403, Leather Katana 414, Lightning Orb 69, Monk Staff 146, Monkey King Staff 145, Red Bean 64, Sake 155, Sakura Katana 429, Shinai 163, Shuriken 153, Skateboard 92, Talisman 80, Umbrella 197, Water Orb 61, Zanbato 294, ∅ 3165

Special — Butterfly 86, Earth 53, Fire 58, Fireflies 88, Fox Fire 86, Lightning 48, Sakura 80, Smoke 81, Water 49, ∅ 9371

Type — Blue 444, Human 9018, Red 441, Spirit 97

#### Nouns counts

Each integer below is a numerator over **2,074**, one per consecutive seed index in the indicated inclusive range. Example background 0 = 1061/2074. Source population reconstruction, [seed ABI][seed].

```text
background 0–1 | 1061 1013
body 0–24 | 50 63 82 63 83 60 65 60 65 69 108 60 90 86 71 66 51 56 68 75 57 62 84 74 79
body 25–30 | 56 61 56 76 58 20
accessory 0–24 | 11 6 8 17 9 7 17 13 8 9 19 10 11 14 10 15 20 18 16 16 14 32 16 22 15
accessory 25–49 | 16 15 13 17 21 15 16 9 15 11 16 12 19 7 12 10 9 9 11 22 11 21 10 8 13
accessory 50–74 | 12 15 32 14 18 11 13 18 25 12 11 19 11 6 11 7 17 17 8 9 17 20 13 14 11
accessory 75–99 | 10 10 19 33 12 10 17 12 12 18 12 12 12 17 18 16 17 14 11 14 10 21 18 15 11
accessory 100–124 | 17 19 20 11 8 10 13 11 24 23 12 12 14 11 12 13 12 18 9 14 24 19 11 19 11
accessory 125–144 | 8 5 12 10 7 7 6 16 17 38 39 11 29 22 11 8 17 9 8 4
head 0–24 | 4 3 8 7 11 5 5 4 4 6 7 9 7 5 8 5 7 9 13 11 3 13 4 3 7
head 25–49 | 9 7 7 8 6 5 8 11 7 5 11 17 9 4 8 5 13 7 10 9 9 7 7 3 4
head 50–74 | 10 5 6 5 10 16 7 8 7 8 10 4 11 9 10 11 4 5 6 18 6 7 11 9 12
head 75–99 | 8 9 12 4 11 6 6 5 8 11 9 9 4 8 19 9 5 14 6 16 7 6 8 6 9
head 100–124 | 4 8 5 4 6 7 5 4 9 5 15 13 9 6 11 7 12 14 3 6 4 5 5 10 8
head 125–149 | 7 8 5 9 11 8 10 17 9 10 9 5 7 6 9 15 4 12 5 13 7 11 9 4 5
head 150–174 | 8 9 12 5 4 9 8 11 12 13 8 9 3 10 8 12 7 9 16 14 8 5 13 10 7
head 175–199 | 4 5 11 11 8 8 4 5 4 15 6 6 5 10 13 16 6 7 3 7 6 7 8 6 8
head 200–224 | 5 9 11 5 10 8 11 7 5 4 15 7 9 8 13 7 10 4 4 45 5 5 7 11 5
head 225–249 | 7 19 5 7 6 9 5 14 13 6 7 5 13 10 7 8 4 5 4 7 7 4 11 9 8
head 250–257 | 3 7 4 5 2 4 4 2
glasses 0–23 | 82 78 85 100 107 96 92 109 70 90 98 110 96 86 62 83 118 86 84 80 92 64 76 30

```

## Identity signals

| Signal or method | Decision for a wallet W | Evidence and check |
|---|---|---|
| ENS reverse-node avatar | Read this first. A nonempty NFT reference directly on the address's reverse node can qualify without a primary name. | [ENSIP-12][spec], read and tested empty on ENS DAO |
| Primary-name avatar | Accept only after reverse → normalized name → same ETH address. A resolver failure is a coverage gap. | [ENSIP-23, 2024-10-14][ip23] and [Universal Resolver V2][ur], round trip tested |
| Other consented ENS name | A forward match alone shows a name points to W. Require separate evidence of W's adoption before treating someone else's naming decision as W's profile. | Proposed attribution rule based on [ENS text records][records] and [primary-name verification][ip23] |
| ERC-721 | Require chain, collection contract and token ID, then `ownerOf(id) == W`. Read `tokenURI(id)` when available. | [ERC-721, 2018-01-24][e]. Tested metadata path on a public token, no personal owner lookup |
| ERC-1155 | Require `balanceOf(W,id) > 0`. The reference identifies a token type, potentially shared. Resolve `uri(id)`, replacing `{id}` with lowercase hex padded to 64 digits without `0x`. | [ERC-1155, 2018-06-17][1155], specification checked only |
| ENS image URL or embedded image | HTTPS, IPFS and data URIs can show the same art. An exact image match supports visual use. It does not identify a unique token, prove possession or distinguish copies. | [ENSIP-12 examples][spec], BAYC metadata match tested |
| ENS `header` | Treat a matching banner as supporting profile imagery. Keep it separate from the avatar slot. | [Draft ENSIP-18, 2023-08-02][ip18], key counted |
| ENS `description`, `url`, `com.twitter` | An explicit self-description can corroborate a collection affiliation. A handle or link alone is a lead. Never expand consent to another account from a text field. | [Key definitions][records], key counts checked, no handle searches |
| Snapshot user profile | Read raw `user.avatar` by wallet. Compare with metadata only when present. `cover` is separate. Leave authorship, synchronization and historical time unresolved unless evidenced. | [Snapshot API][snap] and [Hub schema][schema], DAO query tested |
| Collection purpose | Use the registry's chain and contract match, retain overlapping art/PFP roles. An art token used as an avatar is evidence of that use alone. | [Collector taxonomy and registry][a] checked, Nouns and BAYC controls below |
| Historical adoption | Count settings separately from owners, active names and NFT references. Preserve the publication's units. | [ENS DAO Newsletter 67, 2024-08-13][stats] read, underlying dashboard query unverified |

### ENS DAO and public controls

**Transport.** HTTPS POST, `Content-Type: application/json`, to [Pocket Ethereum](https://eth.api.pocket.network) with no key. Each RPC below abbreviates `{"jsonrpc":"2.0","id":1,"method":METHOD,"params":PARAMS}`. `eth_chainId []` returned `0x1`. `eth_getBlockByNumber ["finalized",false]` returned height `0x196d357`. I chose an earlier round block B = [26,660,000](https://etherscan.io/block/26660000), `0x196cca0`, for all wallet and collection state. Its hash was `0x7d189de5ea28c8ef4e5453c8c8d004615e6e4595838914c5b3891a81834e9040`. For a new read pin and record your own finalized block and hash.

**Code requests and answers.** `eth_getCode [address,"0x196cca0"]` for every address below returned nonempty runtime code. Sizes and SHA-256 are over decoded bytes, excluding the hex prefix. Links lead to explorer code pages. Addresses came from [ENS deployments][dep], [ENS DAO proposal 7.14][prop], the [ENSIP-12 example][spec] and the [collector registry][a]. Code presence alone cannot certify behavior.

| Role and mainnet address | Bytes | SHA-256 of answer |
|---|---:|---|
| U, Universal Resolver proxy [0xeEeEEEeE14D718C2B47D9923Deab1335E144EeEe](https://etherscan.io/address/0xeEeEEEeE14D718C2B47D9923Deab1335E144EeEe#code) | 2491 | `9233542ddddb23f81a572891f60dd54e3702ae8343cf1080a232b0916f5a501d` |
| P, ENSv1 Public Resolver [0xF29100983E058B709F3D539b0c765937B804AC15](https://etherscan.io/address/0xF29100983E058B709F3D539b0c765937B804AC15#code) | 14512 | `dc1bdb83924d8765d16aa114ca2b18ff1f38f6fba5712a20a3cb1b708050a6ba` |
| W, ENS DAO wallet [0xFe89cc7aBB2C4183683ab71653C4cdc9B02D44b7](https://etherscan.io/address/0xFe89cc7aBB2C4183683ab71653C4cdc9B02D44b7#code) | 11395 | `b9c3057c672da4a33d09effb0ea85d509e8af9b5ffec09a220530e419c0f24cf` |
| A, BAYC [0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d](https://etherscan.io/address/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d#code) | 16790 | `d136834d7a46b4ea7751fc174edab3f3fd1dee8f79864708c58e32925da90207` |
| N, Nouns [0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03](https://etherscan.io/address/0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03#code) | 17520 | `027b13f031d51c51d8f433d5556e440ff6b4767aabe67a6a0214b471cd1a09ca` |

I also repeated the code calls for P, A and N at February's end block `0x175d720` with identical hashes and sizes.

**ENS DAO worked example.** Each row uses `eth_call [{"to":U,"data":ABI(call)},"0x196cca0"]`. For `read(n,f)` encode `resolve(bytes,bytes)` with the DNS wire name (each UTF-8 label prefixed by byte length, final zero) and ABI calldata f. Decode `(bytes,address)` then decode the first field according to f. Here h is the namehash of n. Use a normalization-aware ENS library and reject unnormalized primary names. The [Universal Resolver][ip23] selects the applicable resolver, which may differ from P. Follow verified CCIP-Read callbacks where supported and consented. If the lookup cannot complete, record unknown.

| Request in ABI notation | Decoded answer |
|---|---|
| R = lowercase hex W without `0x`, followed by `.addr.reverse`. `read(R,text(bytes32,string)(h,"avatar"))` | `""` |
| `read(R,name(bytes32)(h))` | `wallet.ensdao.eth` (call this D) |
| `read(D,addr(bytes32)(h))` | W exactly |
| Cross-check `reverse(bytes,uint256)(W as 20 bytes,60)` | First return value `wallet.ensdao.eth` |
| `read(D,text(bytes32,string)(h,"avatar"))` | `""` |

The [ENSIP-12][spec] fallback to the name applies on empty reverse text or a text revert with a reverse resolver. Do not silently replace a nonempty but invalid selection with a different image. Distinguish an RPC outage from an onchain revert. The DAO had a verified primary name and **no ENS avatar returned** at B.

**Snapshot.** POST JSON to [Hub GraphQL](https://hub.snapshot.org/graphql), a separate offchain observation on 2026-12-19. [API endpoint][snap] · [User fields][schema]

```graphql
{ user(id:"0xfe89cc7abb2c4183683ab71653c4cdc9b02d44b7"){id name avatar} }
```

Returned the checksummed W with `name:null, avatar:null`. Introspection `{ __type(name:"User"){fields{name}} }` included `avatar` and `cover`. Null supplies no evidence of an explicit image in that field. It says nothing about other clients' defaults.

#### From a setting to a character

1. Preserve the source, observation block or offchain retrieval time and raw scheme. Parse a supported [ENS NFT reference][spec] as `eip155:1/erc721:CONTRACT/ID` or `eip155:1/erc1155:CONTRACT/ID`. Reject malformed values. Separate other networks and unsupported formats from empty fields.
2. Verify contract code and collection identity against the registry. Apply the [721][e] or [1155][1155] check in the catalog at the same block. A mismatch invalidates the direct held-avatar claim. A sale, vault or delegation may explain it, but need separate evidence. Never assume related wallets. Mark calls that fail as unresolved.
3. Fetch token metadata and its `image` separately. Treat remote bytes as untrusted, disable active content, and record the resolved URI, digest and fetch time if permitted. A broken fetch leaves a reference with unknown appearance. A crop or similar drawing needs review. Preserve an explicit image match without inventing a token ID.
4. Join only verified token references to the collection's trait map. Report the specific visible traits and compare against independent chosen purchases. Record repeat observations with dates. Two snapshots cannot prove uninterrupted use. To assess a past sale, recheck the resolver, avatar and holding at the historical block. Today's metadata may differ.

**Public collection control.** With the same `eth_call` wrapper targeting A and N, `name()` returned `BoredApeYachtClub` and `Nouns` respectively at both end blocks. A's `tokenURI(uint256)(0)` at B returned `ipfs://QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/0`. [GET via Pinata][gateway.pinata.cloud] returned an `image` of `ipfs://QmRRPWG96cmgTn2qSzjwr2qvfNEuhunv6FNeMFGa9bx6mQ` and traits including Orange background and Robot fur. That image URI matches the [ENSIP-12 example][spec]. A plain IPFS avatar could therefore depict this work while escaping an NFT-syntax count. I checked the metadata pointer, without testing image rendering or identifying a holder.

<a id="counts"></a>

#### How common are explicit references?

The [ENS DAO's July 2024 summary][stats] reported 4.3k new avatar records and 184k cumulative, citing Dune. I read the newsletter's ENS Stats section. It does not supply a matched count of primary names with current, owned, mainnet PFP avatars. Dividing the cumulative figure by registered names or accounts would mix populations.

**Own measurement.** I sampled two equal 50,000-block intervals on P for a reproducible comparison of edits. These are convenience windows ending on round blocks. Start and end times come from `eth_getBlockByNumber [hex(height),false]` on [Pocket](https://eth.api.pocket.network). No individual wallets were queried for these counts.

| Interval, inclusive, UTC 2026 | All text events / distinct nodes | Avatar events / distinct nodes | Nonempty avatar events | Mainnet NFT syntax / all avatar events |
|---|---:|---:|---:|---:|
| [24,450,001](https://etherscan.io/block/24450001) Feb 13 19:38:59 to [24,500,000](https://etherscan.io/block/24500000) Feb 20 18:57:23 | 1,164 / 624 | 575 / 564 | 565 | 24 / 575 (4.17%) |
| [26,610,001](https://etherscan.io/block/26610001) Dec 11 22:36:11 to [26,660,000](https://etherscan.io/block/26660000) Dec 18 21:43:35 | 439 / 80 | 43 / 39 | 43 | 0 / 43 (0%) |

**Request.** Split each inclusive range into consecutive 5,000-block slices, lower bound L and upper bound H = L + 4,999. Substitute hex quantities and P from above. Per [ITextResolver][itext], T is Keccak-256 of `TextChanged(bytes32,string,string,string)` and K of UTF-8 `avatar`. Use Ethereum Keccak, e.g. `cast keccak`.

```text
T = 0x448bc014f1536726cf8d54ff3d6481ed3cbc683c2591ca204274009afa09b1a1
K = 0xd1f86c93d831119ad98fe983e643a7431e4ac992e3ead6e3007f4dd1adf66343
eth_getLogs [{"address":P,"fromBlock":hex(L),"toBlock":hex(H),"topics":[T]}]
eth_getLogs [{"address":P,"fromBlock":hex(L),"toBlock":hex(H),"topics":[T,null,K]}]
```

**Answers per slice** in chronological order. The second query independently filtered by key on the same provider.

```text
Feb all     55 87 83  68 173 137 102 164 148 147
Feb avatar  29 40 33  22  87  63  47 119  75  60
Dec all     98  1 28 238   0   0  69   0   5   0
Dec avatar   0  0  4  38   0   0   0   0   1   0
```

I checked emitter, topic, range, removal flag and uniqueness of `(blockHash,logIndex)`. ABI-decode `data` as `(string key,string value)`. Count exact keys. For `avatar` check `topics[2] == K`. Count HTTPS, IPFS and data by literal prefix. For the explicit NFT count require a full byte-string match to `eip155:1/erc(721|1155):0x[0-9a-fA-F]{40}/[0-9]+` and decimal ID below 2^256. This is a deliberately narrow syntax count. I did not resolve these nodes, follow their links or validate tokens or ownership in aggregate.

| Exact key or value class, event counts | February | December |
|---|---:|---:|
| `avatar` HTTPS | 540 | 6 |
| `avatar` IPFS | 1 | 37 |
| `avatar` ERC-721 syntax | 16 | 0 |
| `avatar` ERC-1155 syntax | 8 | 0 |
| `avatar` empty | 10 | 0 |
| `header` | 123 | 37 |
| `description` | 43 | 73 |
| `url` | 55 | 72 |
| `com.twitter` | 51 | 1 |

Of the ERC-721 syntax matches, case-insensitive contract comparison gave **0 BAYC and 0 Nouns** in February, with no ERC-721 matches to compare in December. These counts omit URL depictions. They tell us nothing about the fraction of either collection's holders using its art.

**Repeat edits.** Sort by numeric block number then log index and retain the last `avatar` value per `topics[1]` (ENS node) inside each window. February yielded 533 HTTPS, 1 IPFS, 13 ERC-721, 8 ERC-1155 and 10 empty. Excluding final clears gives (13 + 8) / (564 − 10) = 3.79%. December yielded 2 HTTPS and 37 IPFS, hence 0 / 39. A node can change resolver or become inactive. Its last observed edit on P need not be its current value. A wallet can have multiple names.

## Rarity against looks

**Published evidence and its limits.** [Mekacher et al., Scientific Reports, Aug 16, 2022][g] matched rarity.tools and OpenSea collections, excluded creator-to-user trades and called the first user-to-user trade “primary.” Their Dataset section reports 3,775,040 Ethereum sales involving 1,479,020 NFTs in 410 collections from Jan 23, 2018 to Jun 6, 2022. These are paper figures, not a fresh API count. They summed inverse trait frequencies, normalized within collection and compared rarity quantiles. Rarer items generally fetched higher prices and traded less frequently. That makes rarity a competing explanation for both price and duration. Their terminology differs from this ledger’s first resale rule.

[Alsultan, Kourtis & Markellos, Economics Letters, 2024][z] report a hedonic analysis of CryptoPunks with higher prices associated with greater colorfulness and texture complexity and lower saturation and brightness. These are aggregate relationships. They do not establish one collector’s preferences or separate all appearance effects from scarcity. The proposed wallet method uses these findings as reasons to check competing explanations, without assigning weights from either paper.

**Six sources in the rarity review failed subsequent readability or passage checks.** The notice does not identify which six. Treat all additional results below as unconfirmed leads, excluded from calibration. The preference study separately reports a full [Mekacher][g] read and [indexed aesthetics abstract][z] after a publisher HTTP 403. These support the broad directions only for purposes of comparison. No regressions were rerun.

| Reported result | Comparison and limits |
|---|---|
| [Mekacher 2022][g] / [preprint](https://arxiv.org/abs/2204.10243) gives 3.7M transactions, 1.4M NFTs and 410 collections | Use the Dataset figures above for precision. Additional claims of 195% higher pooled median price from bottom 90% to top 10%, least-rare 1% selling 10.8% more often than rarest 1%, higher ROI and lower loss risk remain provisional. |
| [JACR 2025](https://doi.org/10.1086/734834) reportedly finds a stronger rarity association in larger collections | 863,508 sales across 40 collections, filtered to at least two weeks after first observed sale. Sold items only. Timing proxy cannot establish actual reveal. |
| [Alsultan et al. 2024](https://doi.org/10.1016/j.econlet.2024.111572) / [manuscript](https://ueaeprints.uea.ac.uk/id/eprint/94330/1/Alsultan_etal_2024_EconomicsLetters.pdf) | Reported 21,886 sales involving 6,938 CryptoPunks Jun 2017–Mar 2023. Sample details lack the separate abstract-level support available for direction. |
| [Nguyen Sep 2022](https://doi.org/10.1016/j.econlet.2022.110727) / [summary](https://www.sciencedirect.com/science/article/pii/S016517652200252X) | Reported 18,883 observations Jun 2017–Oct 2021, higher Light/Albino and lower Dark prices with time, rarity and market controls. Never use a reported disparity as a design target. |
| [Loi, Tang & You 18 Jun 2023](https://yangyou1.weebly.com/uploads/1/3/3/8/133813498/nft_culture0618.pdf) | Working paper reportedly estimates 5.7% punk-attribute premium through 19 Dec 2022 controlling for rarity and beauty. Signaling remains an interpretation. |

Proposed sensitivity check following [inverse frequencies][g] (also [unconfirmed method lead](https://paragraph.com/@upshot/determining-what-matters-for-nft-valuation)). Freeze eligible traits and sum `R(i)=Σ_t 1/p(c,t)` over present values. Rank within collection. Measure combinations directly. Compare appearance among similarly rare available alternatives matched on price and time, then rarity among similar looks. Report recurring visual selection, scarcity selection, both or unresolved. Keep raw scores local even when pooling expected counts.

## Style and character families

Keep appearance, production, format, depicted character and cultural role independent. Inspect native pixels, contours, light, palette, materials, expression, pose and framing. Apply overlapping labels.

- Pixel requires intentional cells or stepped contours [Punks][s3]. Cartoon illustration uses simplified contours and stylized shading [Cool Cats][s11]. Anime influence can be documented or a reviewer judgment from hair, facial structure, proportions and cel shading together [Azuki][s14]. Avoid nationality inferences.
- Perspective, reflections and shading support a 3D look. Confirm production with a model or process account [CloneX garments][s20]. Voxel additionally needs volumetric grid construction [Meebits][s4].
- Decode SVG and verify generative assembly separately [Nouns][s5]. Irregular hatching supports sketch-like appearance. [mfers][s6] documents hand-drawn layers. Require specific model and human contribution evidence for AI labels. [0xmons][s7] describes offchain pixel GAN generation and human editing.
- Distinguish declared human from humanoid shape, robot from mechanical modification, head motif from species and punk lineage from anatomy. Keep frogs and toads under amphibian with local subtype. Retain animal, undead, object and monster distinctions. Require lore for alien labels [Punks][s3], [CloneX][s20]. Preserve local terms like visitors [Meebits][s4]. Never infer holder demographics.

DOC = documentation, META = JSON, IMG = media inspection, RPC = chain read. These observations date to 19 December 2026.

The following rows are **collection adapters and sample observations**. Except for broader types explicitly attributed to documentation, findings apply to token **#1** only. The samples were selected for reproducibility, not representativeness. Raw field names are case-sensitive evidence; the arrows are proposed mappings.

| Collection / contract | Style and character assignment | Metadata mapping, exception and evidence; checked? |
|---|---|---|
| [CryptoPunks][c1] | Pixel; humans, apes, zombies and aliens according to creator; punk lineage. | No successful ERC-721 `tokenURI(1)` read. Use a collection-specific adapter, not invented JSON attributes. Native #1 image inspected; canonical composite digest matches `imageHash()`. [Creator][s3], checks below. DOC, IMG, RPC: yes. |
| [Bored Ape Yacht Club][c2] | Illustrated ape; #1 additionally robotic. | `Fur=Robot` → material/state, retaining ape base; `Eyes=Blue Beams` → eyes/effect; `Clothes` → clothing. A field named fur is not necessarily a fur color. [Sample][s10]. META, IMG, RPC: yes. |
| [Cool Cats][c3] | Illustrated cat; #1 thick outlines and flat fills. | `body=blue cat skin` → base/skin; `face=sunglasses blue` → eyewear, not eye anatomy; `hats` → headwear; `shirt` → clothing; `tier` → collection classification, not visual style. [Sample][s11]. META, IMG, RPC: yes. |
| [Pudgy Penguins][c4] | Illustrated penguin; #1 rounded portrait. | `Body=Tribal Necklace` → accessory/jewelry; `Head=Bowl Cut` → hair; `Face=Beard` → facial hair; `Skin` → surface color. Field names alone misclassify these. [Sample][s12]. META, IMG, RPC: yes. |
| [CrypToadz][c5] | Pixel amphibian/toad; #1 is pale with a cap. | `Body=Albino` → surface appearance; `Head=Fun Cap` → headwear; `Accessory II=Long Cigarette` → prop carried in mouth. `# Traits` is a summary field, not a depicted trait. [Sample][s13]. META, IMG, RPC: yes. |
| [Azuki][c6] | Illustrated/anime appearance; #1 human. | `Type=Human` → character; `Hair=Pink Hairband` is a compound label, so retain it while annotating visible hair color/headband separately; `Offhand=Gloves` → clothing (worn gloves). [Sample][s14]. META, IMG, RPC: yes. |
| [Meebits][c7] | 3D + voxel; #1 human. Broader creator vocabulary includes animals, robots, skeletons, visitors and dissected figures. | `Type` → character; `Overshirt` → clothing; `Tattoo=No` is explicit absence. Preserve `image`, `original_image`, portrait and model renditions separately. [Creator][s4], [sample][s15]. DOC, META, IMG, RPC: yes; model/alternate images not inspected. |
| [CloneX][c8] | 3D rendered humanoid; #1 human with a split-head composition. | `DNA` → character; `Type` contains multiple edition/style tags, not species. `Eye Color` occurs twice. Keep the attribute array; conversion to a simple key/value dictionary loses evidence. [Sample][s16], [production collaborator][s20]. DOC, META, IMG, RPC: yes. #1 is atypical, not a default face template. |
| [Nouns][c9] | Pixel + generative SVG; #1 fox-headed humanoid. | JSON has no `attributes` array. Read `seeds(1)` and join versioned parts; `head` supplies motif, `glasses` eyewear, `accessory` can be a shirt graphic. Do not infer a live base rate from the number of repository assets. [Contracts][s5], [parts][s19], checks below. DOC, RPC, decoded IMG: yes. |
| [mfers][c10] | Illustrated/sketch-like; documented hand-drawn layers; #1 stylized humanoid. | `type=charcoal mfer` → local type/surface, not a forced species conversion; `eyes=nerd glasses` → eyewear; preserve headphone/headwear overlap. Creator documents human, zombie, ape and alien variants, but none of those proportions was measured here. [Creator, 2022-02-13][s6], [sample][s17]. DOC, META, IMG, RPC: yes. |
| [0xmons][c11] — boundary example | AI-assisted/generated pixel monster art; **PFP role unknown**. | #1 is Wökr; metadata provides lore and collection/encoding fields rather than conventional wearable layers. Do not convert a lore description into precise visual anatomy without inspection. The launch disclosure does not establish the process of every later release. [Creator][s7], [sample][s18]. DOC, META, RPC, GIF preview: yes; full animation behavior not evaluated. |

Preserve [attribute arrays][s9], types and duplicates. Version mappings by collection and epoch. Store token/block, retrieval date, redirects, rendition, digest, crop/frame, raw fields, label, reason and evidence state (documented, observed sample, candidate, conflicting or unknown). Preserve image disagreements. Distinguish bare, occluded and missing. Census revealed IDs or stratify by type and special edition, recording sample IDs, weights and gaps. Validate any [CLIP][s8] suggestions against manual labels with whole collections held out and fixed prompts, model and preprocessing. No classifier tested.

### Sample verification

**Chain requests and answers.** Public reproducibility route: [Ethereum PublicNode](https://ethereum-rpc.publicnode.com), named in the supplied reference. Requests were executed through the task's authorized Ethereum read transport; this is not a fresh benchmark of that public route. JSON-RPC envelope: `{"jsonrpc":"2.0","id":I,"method":M,"params":P}`. Initial answers, observed **03:46:23 UTC**:

```text
I=1 M=eth_chainId P=[]
answer.result = "0x1"

I=2 M=eth_getBlockByNumber P=["finalized",false]
answer.result.number    = "0x196d357"  (26661719)
answer.result.hash      = "0x403047fbda6fedeeec08a24de317a27bd0cb2b3f9b3746e7cc6992a152ea2ca7"
answer.result.timestamp = "0x6b25f9d7"  (2026-12-19 03:28:23 UTC)
```

Let **H = `0x196d357`**. For each row below, in displayed order starting with index i=0, executed at **03:49:30 UTC**:

```text
I=10+3i: M=eth_getCode P=[address,H]
I=11+3i: M=eth_call P=[{"to":address,"data":"0x06fdde03"},H]  // name()
I=12+3i: M=eth_call P=[{"to":address,"data":"0xc87b56dd0000000000000000000000000000000000000000000000000000000000000001"},H]
                                                                    // tokenURI(1)
```

Code answers below give runtime length and names. All were nonempty. These checks do not establish license, immutability or layer provenance.

| Collection / address | `name()` answer | Code bytes |
|---|---|---:|
| [CryptoPunks][c1] | `CRYPTOPUNKS` | 6,969 |
| [BAYC][c2] | `BoredApeYachtClub` | 16,790 |
| [CoolCats][c3] | `Cool Cats` | 9,347 |
| [PudgyPenguins][c4] | `PudgyPenguins` | 18,878 |
| [CrypToadz][c5] | `Cryptoadz` | 14,611 |
| [Azuki][c6] | `Azuki` | 14,251 |
| [Meebits][c7] | `Meebits` | 24,477 |
| [CloneX][c8] | `CloneX` | 8,801 |
| [Nouns][c9] | `Nouns` | 17,520 |
| [mfers][c10] | `mfer` | 16,877 |
| [0xmons][c11] | `0xmons.xyz` | 11,375 |

Catalog sample links give metadata GET targets. Around **03:49:58–03:50:34 UTC** external JSON returned HTTP 200 after retries via direct URLs or Pinata for IPFS. These observations cannot establish historical rendering at H. CryptoPunks returned RPC error `-32000`, `invalid opcode: INVALID` for `tokenURI(1)`.

CryptoPunks: downloaded [canonical composite](https://files.larvalabs.com/cryptopunks/original/punks.png) and [native token #1](https://files.larvalabs.com/cryptopunks/original/punk0001.png) from the creator's archive. Responses were HTTP 200, respectively **848,174 bytes / 2400×2400 PNG** and **193 bytes / 24×24 PNG**. Viewed #1. Composite SHA-256: `ac39af4793119ee46bbff351d8cb6b5f23da60222126add4268e261199a2921b`. The following additional request at H returned that same value as an ABI string:

```text
I=51 M=eth_call
P=[{"to":"0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb","data":"0x51605d80"},"0x196d357"]
method: imageHash()
decoded answer: ac39af4793119ee46bbff351d8cb6b5f23da60222126add4268e261199a2921b
```

This verifies the downloaded **composite's file digest** against this contract field; it does not claim that the original 2017 contract itself stores all image pixels. The single-token image was obtained from the publisher's archive, not cryptographically checked against a separately decoded composite tile. [Archive explanation][s3]

Nouns: base64-decoded the JSON and its `image` into **7,814 bytes of SVG**, SHA-256 `b0ef531be7ebecdf9ffa676e5df767241f81179320fdb2bde43a80a9884c2c97`. XML parsing found **125 `rect` elements**, a **320×320** viewBox, and no other child-element type. Rendered those rectangles in document order at the declared size and inspected the resulting fox-headed figure. This confirms the sampled rendition, not every Noun or every descriptor version. [Renderer explanation][s5]

```text
I=50 M=eth_call
P=[{"to":"0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03",
    "data":"0xf0503e800000000000000000000000000000000000000000000000000000000000000001"},"0x196d357"]
method: seeds(1)
decoded uint tuple: (background=1, body=20, accessory=95, head=88, glasses=14)
```

Joining that tuple to the [pinned repository part arrays][s19] gives background `e1d7d5`, `body-peachy-B`, `accessory-sunset`, `head-fox`, and `glasses-square-pink-purple-multi`. These names agree with the inspected rendition. This is a repository-index join plus image check, not a complete equality check between repository assets and the live descriptor. Both Nouns source links are pinned to commit `2213eea1c15f331f786784c2621d53bdecf907e2` (commit date **2026-10-05**). The 0xmons creator article is pinned to `de43ac509be85361c349ec23b96d121970eeaf31` (**2021-10-07**); those are repository dates, not asserted original publication dates. The mfers page's structured publication date is **2022-02-13T00:02:13Z**; CLIP's submission date is **2021-02-26**.

## Culture eras

Date creation, acquisition, display and exit separately. Apply only context already available at the action. Read means GET and text inspection on the cutoff date. Reported events rest on their linked accounts.

| Context and date | Evidence and check | How to describe the history |
|---|---|---|
| Claim and exchange · June 2017 | [NODE history][12], read, retrospective. Larva Labs released generative pixel portraits on Ethereum with a built-in market. Claims cost network fees. | Reserve “launch claimant” for an original assignment in that window. Distinguish later buyers of the same vintage. A claim alone does not establish a blind draw or deliberate selection. |
| Standardization · 24 Jan 2018 | [ERC-721][e], read, creation date. Specifies NFT ownership and transfer interfaces. [NODE][12] dates Punks earlier. | Keep native Punk history separate from a generic ERC-721 scan. A missing standard transfer need not mean no activity. |
| Gallery and museum · Nov–Dec 2018 | [NODE timeline][12], reported. Zurich gallery presentation included physical prints with paper wallets. ZKM acquired Punks in December. | Art and PFP contexts overlap early. Museum custody is evidence for collecting, insufficient for personal avatar use. |
| Boundary case · Apr 2019 | [NODE][12], reported. Larva Labs followed Punks with Autoglyphs, an onchain generative work. [D.S.I., 18 Dec 2026][a] separates purpose and medium. | A bridge to generative art in a collection history. Shared creators alone do not bring Autoglyphs into a PFP sample. |
| Market access · Sep 2020 | [NODE][12], reported. Community wrapping made Punks tradable in ERC-721 form. | Link a documented deposit and matching receipt to the same underlying Punk. Mark unresolved custody when linkage fails. Avoid dating the first acquisition from a wrap. |
| Collector lore · 8 Apr 2021 | [Christie’s editorial][13], read. The auction house paired the alien type with a pipe in the nickname “wise alien” and highlighted a low serial number in its offered group. | Separate species, accessory, community nickname and serial prestige. The auction pitch supports salience in that context. A pipe alone cannot establish interest in the meme. |
| Club membership · Apr 2021 | [Yuga history][3], read, retrospective. BAYC doubled as a club pass. The bored expression plays on crypto pioneers who “aped into” everything and still looked bored. Yuga also describes kennel companions and mutant serums. | Record access eligibility separately from attendance. A related dog or mutant may reflect participation in the project ecosystem. Check how it arrived before counting another aesthetic choice. |
| Holder claims · May 2021 | [NODE][12], reported. Punk holders could claim a Meebit, a voxel character for virtual worlds. A public sale also existed. | A verified claim suggests exercising an entitlement. A separately purchased Meebit is different evidence for choosing a 3D character. Co-holding cannot distinguish the routes. |
| Meme community · 2021 founding year | [Ethereum.org Pudgy Penguins][23], listing reviewed July 2025, read. Its description emphasizes meme circulation and positive affect. | Use “penguin community” as context. Do not backdate the later brand language to an individual’s original intent. |
| Portable identity · 18 Jan 2022 | [ENSIP-12][spec], read, creation date. The avatar text field can carry a URI. The NFT path requires an ownership check. | Separate a token-linked avatar from a plain image URL. A successful resolution evidences a configured image, without proving use across apps. |
| Anime fandom · 2022 founding year | [Ethereum.org Azuki][24], listing reviewed July 2025, read, describes digital collectibles, fashion and events. [Azuki, 17 Jun 2026][22] describes its anime universe. | Keep anime styling distinct from later storytelling fandom. The later release cannot explain a 2022 purchase by itself. |
| Wearable status · Aug 2022 | [NODE][12], reported. Tiffany collaborated on custom Punk pendants. | A physical route for displaying a particular portrait. Never infer pendant ownership from the underlying token. |
| Public collection · Apr 2023 | [NODE][12], reported. Centre Pompidou acquired Punk #110 and Autoglyph #25 for its permanent collection. | Institutional example of collecting across categories. Preserve both subjects and classify their functions independently. |
| Licensed characters · 26 Sep 2023 | [Pudgy Penguins release][14], read. Walmart toys linked to Pudgy World and the issuer described royalties for corresponding NFT holders. | Separate toy audiences from holders. Check the specific licensed character before discussing possible economic exposure. |
| Holder submissions · 12 May 2024 | [Pudgy Penguins release][15], read. Target expansion included Lil Pudgys and the project described submissions through OverpassIP. | Distinguish eligibility, submission, accepted licensing and actual payment. A recognizable toy does not prove its buyer holds the NFT. |
| Stewardship · May and Dec 2025 | [NODE][12], reported. NODE acquired Punk IP in May. Its timeline records MoMA acquisitions in December. | Label a contemporary acquisition as occurring amid institutional recognition. Keep collection IP, individual tokens and museum accession distinct. |
| Exhibition · Jan 2026 | [NODE][12], reported. The Palo Alto opening exhibition presented the Punk market itself as part of the work. | Record exposure opportunities without assuming attendance. Trading and artistic interest can coexist. |
| Fan events · 17 and 29 Jun 2026 | [Azuki manga announcement][22] and [Azuki TCG event post][16], read. Both advertised Anime Expo programming, including a chapter preview and card game presence. | Expanded ways to encounter a character. A later token purchase alone cannot identify the route. |
| Reaction memes · 30 Sep 2026 | [Kung Fu Tea announcement][28], read. The partner describes penguin memes used to express affection and friendship in announcing an October collaboration. | Tag the social use of the image separately from its visual traits. This is partner language, with no measured frequency. |
| “Huddle” · 19 Nov 2026 | [Pudgy Penguins announcement][21], read. The invitation extends to confectionery customers, with a December retail start advertised. | Community language can include fans without a wallet. Record the plan as announced. |
| Open competition · 16 Dec 2026 | [Azuki TCG roadmap][20], read. The publisher announced open entry for future Nationals. | A dated signal of outreach to players. No inference of NFT gating or completed future play. |
| Governance · undated, read 19 Dec 2026 | [Nouns application source][17], read. Documentation describes recurring auctions, treasury governance, a vote per Noun and glasses among generated parts. | Separate recognizable eyewear from voting power. Check participation independently. Current documentation does not date a holder’s first vote. |

## Licenses and the copy boundary

Use the [Copyright Office idea/expression distinction](https://www.copyright.gov/help/faq/faq-protect.html) as a conservative design rule. Reject traced, recolored or mirrored sprites, extracted paths or RLE parts, recognizable arrangements, logos and implied affiliation. Review both the image and listing language, including for [CC0](https://creativecommons.org/publicdomain/zero/1.0/) art. Record review decisions independently of holder rights.

The source failures particularly limit reliance on grants, revenue ceilings and exceptions. This catalog confers no clearance.

| Collection (contracts in registry) | Rights relevant to an original new PFP | Evidence and checked status |
|---|---|---|
| CryptoPunks | NODE's holder license runs while the NFT is held, permits commercial derivatives of **that complete Punk**, excludes separately exploiting its hair/accessory/other individual elements, and reserves CryptoPunks/NODE marks. A taste for pixel portraits or headwear supplies no right to copy Punk sprites. | [NODE terms, updated 20 Aug 2025](https://licenseterms.cryptopunks.app/CryptoPunksTerms.pdf), §§1–2 |
| Bored Ape Yacht Club | Holder may commercialize the **purchased Ape art**, including derivatives and merchandise, under the posted license. That grant does not authorize a separate creator to reuse another Ape or make a lookalike BAYC brand. | [BAYC license, undated; read 19 Dec 2026](https://boredapeyachtclub.com/bayc-license) |
| Mutant Ape Yacht Club | Holder commercial grant is for the **purchased Mutant Ape art**. Terms expressly reserve BAYC/MAYC names and logos; a mutation theme is a broad idea, while copying the recognisable Ape design/marks is outside this new-character brief. | [MAYC license, undated; read 19 Dec 2026](https://boredapeyachtclub.com/mayc-license), §§1C–D; [Sotheby's contract identification, 2024](https://www.sothebys.com/en/buy/auction/2024/grails-property-from-an-iconic-digital-art-collection-part-v/mutant-ape-yacht-club-27105) |
| Nouns | Nouns states that its artwork is CC0: remixing its art can be lawful without holding a Noun. For this task's **independent** character, use the generic layer idea, not Noun image parts or its signature presentation. CC0 itself does not settle trademarks or endorsement. | [Nouns explanation, undated; read 19 Dec 2026](https://www.nouns.com/learn/what-is-nouns-dao); [protocol contract list](https://nouns.center/dev/nouns-protocol); [CC0 deed](https://creativecommons.org/publicdomain/zero/1.0/) |
| Pudgy Penguins | Posted agreement grants the **primary owner** limited commercial use of its Penguin art, with a stated **$500,000 gross revenue in any 12-month period** ceiling unless broader permission is granted; it restricts use of Penguin marks/characters and third-party promotion. Its definitions and resale clauses need separate review before claiming that every later holder has identical rights. | [Pudgy IP Rights, last updated Dec 2022](https://claim.pudgypenguins.com/ip-rights), §§1, 4, 8; [Sotheby's contract identification, 2022](https://www.sothebys.com/en/buy/auction/2022/snowed-in-a-rare-pudgy-penguins-sale/pudgy-penguin-4609) |
| Doodles Original Collection | The default media license permits a holder to display its specific art as a PFP for personal use; it withholds commercial use, modification, derivatives and making a new NFT with that media. Collection-specific additional terms can override the default. Do not treat an older general claim of Doodles commercial rights as current permission. | [Doodles Terms, revised 16 Aug 2023](https://www.doodles.app/legal/terms) names the original contract and precedence; [media license, revised 15 Aug 2023](https://www.doodles.app/legal/digital-collectibles-licenses/digital-collectibles-media-license-agreement), §§1, 3 |
| CrypToadz | The collection description says its copyright was waived and the art is public domain. Treat this as an **attributed marketplace claim** pending a directly readable creator waiver; it does not make Toadz branding or apparent affiliation safe to copy. | [OpenSea collection overview, undated; read 19 Dec 2026](https://opensea.io/collection/cryptoadz-by-gremplin/overview); [Sotheby's contract identification, 2025](https://www.sothebys.com/en/buy/auction/2025/digital-art-day-auction/cryptoadz-3306) |
| Azuki | **Current art license unresolved here.** No permission to copy Azuki art, character parts or marks can be inferred from code at the address or from past commentary on its license. | [Official license URL](https://www.azuki.com/license) returned a shell with no readable agreement on 19 Dec 2026; [Binance contract list](https://www.binance.com/az-AZ/support/faq/detail/3bee0ac7437649bc94b0903d1e22609f) |

Derivative culture illustrates why the distinction matters: [NODE's CryptoPunks history, read 19 Dec 2026](https://nodefoundation.com/cryptopunks) describes holder-driven commercial work after Yuga's 2022 grant and a Tiffany collaboration; [Nouns' DAO explanation, read 19 Dec 2026](https://www.nouns.com/learn/what-is-nouns-dao) describes funded Nouns-themed projects in a CC0 setting. Those precedents show different routes to authorized reuse, not a blanket license for a third-party PFP generator. In *[Yuga Labs v. Ripps](https://law.justia.com/cases/federal/appellate-courts/ca9/24-879/24-879-2025-07-23.html)* (23 Jul 2025), the appeals court held NFTs can bear trademarks but reversed summary judgment on infringement/cybersquatting because consumer confusion was not established as a matter of law; it did **not** declare every near-copy lawful or decide BAYC image copyright on the merits.

- **No quantitative copy threshold:** Neither the cited [Copyright Office guidance](https://www.copyright.gov/history/copyright-exhibit/artifacts/) nor the [2025 appellate opinion](https://law.justia.com/cases/federal/appellate-courts/ca9/24-879/24-879-2025-07-23.html) supplies a safe pixel-similarity percentage, number of shared traits, or fixed visual-distance limit. The review rule is a conservative creative workflow, not an adjudication of any finished character.

## How to make a new PFP in code

| Object | Trait family / rule / method | Evidence and implication | Checked 2026-12-19 |
|---|---|---|---|
| CryptoPunks, Ethereum `0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb` | Pixel-avatar precedent; broad character families: human, ape, zombie, alien. | Larva Labs says June 2017, 10,000 unique 24×24 algorithmically generated characters and identifies those four types. Use as historical/style reference only; license addressed above. [Source](https://www.larvalabs.com/cryptopunks?_needChain=eth) | Registry and calls below |
| Nouns, Ethereum `0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03`; descriptor `0x0Cfdb3Ba1694c2bb2CFACB0339ad7b1Ae5932B63` | `background`, `body`, `accessory`, `head`, `glasses`; seed chooses each index modulo its available count; descriptor renders multipart RLE to SVG. | The official source declares those five arrays; the seeder shifts a hash into five indices; the descriptor exposes `generateSVGImage`. This is a clean example of a canonical trait stack plus deterministic renderer. [Descriptor](https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsDescriptor.sol); [Seeder](https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsSeeder.sol) | Registry and calls below |
| Chain Runners, Ethereum `0x97597002980134bea46250aa0510c9b90d87a587`; renderer `0xfDac77881ff861fF76a83cc43a1be3C317c6A1cC` | 13 slots: background, race, face, mouth, nose, eyes, ear/face/eye/mouth accessories, mask, and head-below/head-above. DNA selects race/layers/colors; renderer emits SVG. | The code walkthrough transcribes the renderer's layer list and shows `tokenURI` building base64 metadata/SVG. It also identifies owner-controlled renderer/layer setters: useful warning that “onchain” is not automatically frozen. [Source](https://jeremy.felder.link/chain-runners-breakdown) | Registry and calls below |

Use original pixel grids, nearest-neighbour scaling and alpha compositing. For onchain output test [tokenURI][erc] → base64 JSON → base64 SVG. Check for mutable API alternatives.

Requests used latest near the observed head, without a fixed block parameter.

Endpoint: `https://ethereum-rpc.publicnode.com`, JSON-RPC 2.0, observation block returned by `eth_blockNumber`: `0x196d3af` (**26,661,807**). `latest` was used consistently only to obtain this contemporaneous observation; this is not a historical 2017–2026 reconstruction.

```json
{"jsonrpc":"2.0","method":"eth_getCode","params":["ADDRESS","latest"],"id":1}
```

| Address | `eth_getCode` answer (complete-result digest) |
|---|---|
| [0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03](https://etherscan.io/address/0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03#code) | 17,520 bytes; `c81e372fcf54df36463fea6b89f7c07029eec9c0c854965536c2b6d36839620b` |
| [0x0Cfdb3Ba1694c2bb2CFACB0339ad7b1Ae5932B63](https://etherscan.io/address/0x0Cfdb3Ba1694c2bb2CFACB0339ad7b1Ae5932B63#code) | 11,290 bytes; `606d1917f25617dfde1cfdc778d8f95abdf23a6db23ae96680ea7940f94bf585` |
| [0x97597002980134bea46250aa0510c9b90d87a587](https://etherscan.io/address/0x97597002980134bea46250aa0510c9b90d87a587#code) | 13,672 bytes; `2eb571160ec724bfdebdf1873a4b1445191f30306a46643517fcbf2d0d7726be` |
| [0xfDac77881ff861fF76a83cc43a1be3C317c6A1cC](https://etherscan.io/address/0xfDac77881ff861fF76a83cc43a1be3C317c6A1cC#code) | 19,182 bytes; `4f7e9ca29390bf358fe13a3154eb8cd70bade79429c6227cc32d75851cb62024` |
| [0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb](https://etherscan.io/address/0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb#code) | 6,969 bytes; `038726a8bcf024911502c75a2403002611d3f5f4bd2e50c57371a4ff9ee9818f` |

```json
{"jsonrpc":"2.0","method":"eth_call","params":[{"to":"ADDRESS","data":"0x18160ddd"},"latest"],"id":3}
```

Answers were Nouns `0x...081a` (2,074) and Chain Runners `0x...2710` (10,000). I also called `name()` (`0x06fdde03`): ABI-decoded answers were `Nouns` and `Chain Runners`. This verifies code exists and these calls answered; it does **not** prove source-code equivalence, ownership, licence, or permanent immutability.

* `NounsSeeder.sol` reads `blockhash(block.number - 1)` and `nounId`, then uses shifted portions modulo each trait-count. `NounsDescriptor.sol` declares five part arrays, says `tokenURI` defaults to a data URI, and constructs base64 SVG from a seed. [Seeder](https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsSeeder.sol); [descriptor](https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsDescriptor.sol)

Generation hashes use SHA-256 over the complete returned hex string.

### From evidence to an independent drawing

1. Convert the consented holder's observed taste into a **non-proprietary design brief**: style family, character type, palette temperature/value range, and family-level preferences. Keep a provenance field for every input.
2. Pick a new visual grammar before drawing: canvas/grid, line weight or pixel-cell size, original palette, proportions, facial geometry, and one narrative premise. Do not start from a source PNG or a collection trait sheet.
3. Define `Family -> layer slots -> allowed variants -> weights -> incompatibilities`. Example: `headwear` may contain cap/hood/crown-like-shape, but `helmet` excludes `hair-volume`; `face-covering` excludes a visible mouth. Weights express the *new work's* art direction, not a borrowed collection's rarity table.
4. Produce a deterministic record: `seed`, generator version/content hash, chosen variant IDs, palette IDs, and a render. Derive each slot draw from a domain-separated hash such as `H(seed || "eyes")`; never use transaction fields as a claim of secure randomness. Render the same record twice and require byte-identical SVG/PNG output.
5. Export metadata with stable `trait_type`/`value` pairs and an image URI. For onchain work, unit-test `tokenURI`, decoded JSON, decoded SVG, every incompatibility rule, and renderer determinism. If the renderer, parts, or base URI can still be changed by an owner, disclose that mutability instead of calling the image immutable.

Review silhouette at 32–64 px, consistent lighting, grid and palette, independent cues supporting the character, layer collisions and distinctive authorship. These are editorial tests.

### Example · a lantern seed

This original JavaScript sketch takes a quiet background, a plant character and optional headwear as illustrative choices. The coordinates and color values are drawing decisions. The seed selects a palette and expression. Supply the approved hat choice separately. The same inputs reproduce both the ordered metadata and image.

```js
async function portrait(seed, hat) {
  async function pick(slot, values) {
    const data = new TextEncoder().encode(JSON.stringify(["lantern", seed, slot]));
    const bytes = new Uint8Array(await crypto.subtle.digest("SHA-256", data));
    return values[bytes[0] % values.length];
  }
  const [sky, bg] = await pick("sky", [["mist","#cadcd4"],["dusk","#b4b1ce"]]);
  const mood = await pick("eyes", ["resting","awake"]);
  const eyes = [41,65].map(x => mood === "awake"
    ? `<ellipse cx="${x}" cy="57" rx="2" ry="4" fill="#283441"/>`
    : `<path d="M${x-4} 56 q4 5 8 0" fill="none" stroke="#283441" stroke-width="2"/>`
  ).join("");
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100">
    <rect width="100" height="100" fill="${bg}"/>
    <path fill="#296961" d="M50 95Q10 93 9 68Q42 68 50 95Q58 71 90 75Q82 96 50 95"/>
    <path fill="#bd532f" d="M50 91C-6 67 33 42 44 19Q99 50 50 91"/>
    <path fill="#ffd381" d="M50 88Q17 59 46 31Q88 57 50 88"/>
    ${eyes}
    <path d="M49 67q4 3 8 -1" stroke="#713e39" fill="none"/>
    ${hat ? '<path fill="#286861" d="M21 39L55 9L73 32Z"/>' : ''}
  </svg>`;
  const attributes = [["Background", sky], ["Character kind", "lantern seed"],
    ["Eyes", mood], ["Headwear", hat ? "folded leaf" : "none"]]
    .map(([trait_type,value]) => ({trait_type,value}));
  return {attributes, image:"data:image/svg+xml," + encodeURIComponent(svg)};
}
```

For stacked PNGs, draw original transparent layers to one canvas in the same back-to-front order. For pixels, draw directly on the grid and enlarge with nearest-neighbour sampling. For onchain SVG, store the selected indices, implement the drawing as fixed strings or runs of rectangles and return encoded image and metadata from the contract. Compare decoded output against the reference render before release.

## Can listed matches be found without paid keys?

**Search without payment works within limits.** The market checks below found native CryptoPunks asks without an application key and BAYC listings with a free OpenSea key. These were observations on 19 December 2026, with no assurance of continuing availability.

Use native getters for Punks and a free key for [OpenSea REST][marketS03]. [Best listings][marketS05] supports AND filters, price ordering and pagination. Follow next, retain alternate orders and deduplicate tokens. The [guide][marketS04] Gold Background example failed. Use the tested traits syntax in D instead of the older string_traits rendering. Stream untested.

[Seaport][marketS07] can check known orders. Obtain offchain parameters and authorization from publication. [Provider cancellation][marketS06] may stop new signatures while an issued signature remains usable. Chain status alone cannot establish fillability.

|Other route|Reported status, provisional unless measured in D|
|---|---|
|[Rarible][marketS12]|[Free plan][marketS11] 100 requests/month advertised, provisioning untested.|
|[LooksRare][marketS13]|Mainnet key and attribution per docs, 404 in D cannot establish closure.|
|[X2Y2][marketS14]|Shutdown announced for 2025-04-30, contracts may persist.|
|[Magic Eden][marketS15]|Help dated 2026-06-30 reports EVM market end 2026-03-09, direct fetch 403.|
|[Blur][marketS16]|Application reports website closed 2026-11-12 and prior orders cancelled, protocol continues. No cancellation audit.|
|[Reservoir][marketS17]|Indirect mirror reports 2025-10-15 sunset. Original unreadable, API probe blocked.|
|[SimpleHash][marketS18]|Replacement provider reports 2025-03-27 cessation, homepage 404, docs password gated.|
|[sudoswap][marketS19]|Join inventory to traits and call [getBuyNFTQuote][marketS20] for a separate pool quote. No live inventory checked.|

1. For a strict query, include a token only when every requested normalized trait is supported by its metadata and a public ask/quote was observed. No similarity threshold was validated. Price, trait rarity and taste are separate fields. Deduplicate tokens while retaining distinct source orders; paginate before claiming coverage. [ref], [marketS05]; proposed matching rule.
2. Before calling an order executable, check current owner/inventory, approvals where relevant, time bounds, fill/cancel state, counter and authorization/restrictions, then simulate the actual fulfillment for the intended buyer. For native Punks, use their custom sale conditions. Pool prices require a fresh quote. Refresh again before any later transaction. [marketS06], [marketS07], [marketS08], [marketS09], [marketS19], [marketS20]. This research stopped at discovery and the stated reads.
3. Return **chain, checked collection contract, token ID, raw traits, normalized matches, metadata source/time, source market, order hash or native sale key, raw price/currency/decimals, fee/gas knowledge, observed time, block/hash where applicable, validation level and coverage gaps**. Useful levels are `API-listed`, `native-sale-state-checked`, `pool-quote`, and `metadata-match-only`; the last carries no claim of being for sale. Preserve an explicit empty-result reason: authenticated query empty, endpoint denied, missing metadata, or no matching ask in the examined subset. [ref], [marketS05], [marketS06], [marketS07], [marketS08], [marketS09], [marketS19], [marketS20]; output schema is this item's design.

### Market checks

RPC used contributor routing. Direct anonymous performance at the [survey][free] endpoint was untested.

**Observation window.** 19 December 2026, 03:47–03:53 UTC. The [collector reference][ref] and [free data survey][free] informed the choice of methods. Each measurement section defines its own block and contract abbreviations.

At **03:48:07 UTC**, JSON-RPC `eth_chainId([])` returned `0x1`. `eth_getBlockByNumber(["latest",false])` returned:

```json
{
  "number": "0x196d3b8",
  "hash": "0x30c092c8fc2902658dc10bddbf25014be081f7e6547dd48912d85d47aeec9499",
  "timestamp": "0x6b25fe6f"
}
```

This is block **26,661,816**, timestamp **2026-12-19 03:47:59 UTC**. Call it `H`. All subsequent code and state reads below explicitly used `H`, not `latest`. It was a pinned head snapshot, not asserted finalized. Marketplace HTTP results have their own later observation times.

**B. Every contract address used here was code-checked.** At **03:49:23 UTC**, four requests of the following form returned HTTP 200 with nonempty `result` bytecode:

```json
{"jsonrpc":"2.0","id":1,"method":"eth_getCode","params":["0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB","0x196d3b8"]}
```

Repeat with each address in the table; IDs were 1–4 in table order. Answers are compacted to a literal prefix, complete byte length and SHA-256 of decoded bytecode. Explorer links permit independent inspection; collection/protocol identity comes from the linked documents and returned order fields, while code existence is the new RPC observation.

| Alias and address | Identity evidence | Code answer: bytes; prefix; SHA-256 |
|---|---|---|
| P: [0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB](https://etherscan.io/address/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB#code) | CryptoPunksMarket; [verified source][marketS08] | **6969**; `0x6060604052361561015c57`; `075710479c792e7a52a39b2588f98a3710052d2ea3ab23a6372c3d53c83a2a53` |
| D: [0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2](https://etherscan.io/address/0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2#code) | CryptopunksData; [Sourcify source and ABI][marketS09] | **9587**; `0x6080604052348015610010`; `bc2a851ccefa314a6670d00507cf7bd36797e6e94857a9fcd388a109a4d11f11` |
| B: [0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D](https://etherscan.io/address/0xBC4CA0EdA7647A8aB7C2061c2E118A18a936f13D#code) | BAYC; [OpenSea collection example][marketS04] and returned listings | **16790**; `0x6080604052600436106102`; `d136834d7a46b4ea7751fc174edab3f3fd1dee8f79864708c58e32925da90207` |
| S: [0x0000000000000068F116a894984e2DB1123eB395](https://etherscan.io/address/0x0000000000000068F116a894984e2DB1123eB395#code) | Seaport 1.6; [deployment identification in OpenSea docs][marketS06] and returned orders | **23981**; `0x6080604052600436101561`; `ddb298880d43346e28e2d6668b23f4e76112e68922d2df9e17cd02315908fb71` |

**C. Keyless collection-level demonstration.** `GET https://cryptopunks.app/cryptopunks/forsale` redirected to its `www` host and returned HTTP 200. I took the first 60 distinct `/cryptopunks/details/{id}` links in document order. This deliberately uses a public page for candidate discovery and chain state for checking; it does not prove page completeness. [Page][marketS10]. Exact selected IDs:

```text
7897,2004,3450,7840,7932,9035,2875,2403,242,8234,2529,5847,3662,7493,2595,
6485,7226,1917,4957,2086,1280,6394,7702,4351,1241,7812,4075,1194,2845,8605,
2277,5975,1859,4791,2480,2671,9186,9594,3426,2154,3646,7517,2346,9080,1707,
9404,8427,909,5720,8389,7574,4720,8505,628,4089,9176,8131,6805,4046,1812
```

For every selected `i`, **03:49:24 UTC**, I made these three `eth_call` requests in batches of 30 RPC members. `U(i)` means the token ID encoded as one 32-byte, zero-padded hex word; append it without another `0x`:

| Method and ABI | Exact params template | Answer interpretation |
|---|---|---|
| `punksOfferedForSale(uint256)` | `[{"to":P,"data":"0x088f11f3" + U(i)}, H]` | Five ABI words: `isForSale`, `punkIndex`, `seller`, `minValue`, `onlySellTo`. |
| `punkIndexToAddress(uint256)` | `[{"to":P,"data":"0x58178168" + U(i)}, H]` | Current owner; compare internally with sale seller. |
| `punkAttributes(uint16)` | `[{"to":D,"data":"0x76dfe297" + U(i)}, H]` | ABI string: offset, length, UTF-8 bytes. |

All **180 calls** returned results. For all **60** IDs, `isForSale=true`, returned index equalled the requested ID, seller equalled owner, and `onlySellTo` was the unrestricted zero value. No seller/owner address is published. These are comparisons necessary to check public orders, not holder profiling. `allPunksAssigned()` at P, calldata `0x8126c38a`, additionally returned the 32-byte value **1** at H (read at **03:53:04 UTC**). These tests follow the relevant checks in `buyPunk`. [Market ABI/source][marketS08], [trait ABI/source][marketS09].

The exact-label predicate `Knitted Cap` matched IDs **7932, 7226, 2086, 9186**. Adding `Nerd Glasses` left these two actual results:

| Candidate | Decoded trait answer | Decoded sale answer, with identity fields suppressed | Check scope |
|---|---|---|---|
| [CryptoPunk #7932](https://www.cryptopunks.app/cryptopunks/details/7932) | `Female 2, Purple Lipstick, Knitted Cap, Nerd Glasses` | `(true,7932,owner,28000000000000000000,unrestricted)` = **28 ETH** | Native public ask at H; seller=owner. |
| [CryptoPunk #9186](https://www.cryptopunks.app/cryptopunks/details/9186) | `Female 4, Purple Lipstick, Knitted Cap, Nerd Glasses` | `(true,9186,owner,33000000000000000000,unrestricted)` = **33 ETH** | Native public ask at H; seller=owner. |

No gas estimate, purchase simulation or transaction was made. These prices exclude any unmeasured acquisition costs. A production reader can remove dependence on the sale page by enumerating the collection's valid IDs, or maintaining its native offer/transfer/sale events and rechecking the getters. That is a method supported by the native contract, not a full enumeration performed here. [marketS08].

**D. Marketplace requests and answers.** All requests below were ordinary HTTPS requests with no login cookies or wallet identity. Successful OpenSea data requests used only the newly issued free API key. Keys were retained only in process memory and omitted from evidence.

| UTC on 2026-12-19 | Request | HTTP and answer |
|---|---|---|
| 03:48:37 | `GET https://api.opensea.io/api/v2/listings/collection/boredapeyachtclub/best?limit=1`, no key | **401**; `{"errors":["Missing an API Key, which is required for this request."],"codes":["UNAUTHORIZED"]}`. |
| 03:49:49 | `POST https://api.opensea.io/api/v2/auth/keys`, empty body | **201**, key returned; `rate_limits={"read":"600/h","write":"30/h","fulfillment":"5/m"}`; expiry `2026-12-26T03:49:49.523401295Z`. Key-issuance header limit **2**, remaining **1**; no interval inferred from those two header values. |
| 03:49:49 | `GET /api/v2/listings/collection/boredapeyachtclub/best?limit=2&traits=` + URL-encoded `[{"traitType":"Background","value":"Gold"}]`, on `api.opensea.io`, free key | **200**; `listings=[]`, no next page. This is an empty query answer, not evidence that BAYC has no listings. |
| 03:51:22 | Same instant-key POST for the second probe process | **201**; same advertised rates; expiry `2026-12-26T03:51:23.174602602Z`; issuance remaining **0**. Two keys total were issued; neither was used to exceed a data quota. |
| 03:51:23 | `GET https://api.opensea.io/api/v2/traits/boredapeyachtclub`, second free key | **200**; `categories.Background="string"`; Background keys: `Gray,Aquamarine,Yellow,Purple,Blue,New Punk Blue,Army Green,Orange`. `counts.Background.Aquamarine=1265`; `counts.Fur["Solid Gold"]=46`. These are indexer counts from this request, not independently enumerated collection base rates. |
| 03:51:23 | `GET /api/v2/listings/collection/boredapeyachtclub/best?limit=2&traits=` + URL-encoded `[{"traitType":"Background","value":"Aquamarine"}]`, same host and key | **200**, two listings below, nonempty `next`; read-limit header **600**, remaining **598**. No other page fetched. |
| 03:48:37 | `GET https://api.rarible.org/v0.1/orders/sell?blockchains=ETHEREUM&size=1`, no key | **403**; `{"code":"UNAUTHORIZED","message":"Api Key is required. Get your free key at https://api.rarible.org/dashboard in less than a minute"}`. |
| 03:48:37 | `GET https://api.looksrare.org/api/v2/orders?isOrderAsk=true&pagination%5Bfirst%5D=1`, no key | **404**, HTML `404 Not Found`; neither a successful listing response nor a reliable test of whether a different route/key would work. |

Endpoint/authentication interpretation: [OpenSea keys][marketS03], [traits][marketS04], [best listings][marketS05], [Rarible sell orders][marketS12], [LooksRare mainnet policy][marketS13]. Rates above are returned/documented limits, with no saturation experiment.

The Aquamarine results both specified chain `ethereum`, collection B, protocol S, `itemType=2`, quantity 1 and API status `ACTIVE`:

| Token | `price.current` | Order hash | Returned timing |
|---|---|---|---|
| BAYC **6531** | `currency=ETH`, `decimals=18`, `value=6660000000000000000` | `0xe4550c96e4adb1acf138c76e929c3b3cb210afdb3d786647fae25abe672a8c95` | `startTime=1797547098`, `endTime=1798151898` |
| BAYC **4560** | `currency=ETH`, `decimals=18`, `value=6868000000000000000` | `0x6966e43f3b9c42fcd5f7b27494c6335bcf880f927189a6ad7b116200752788bd` | `startTime=1794496619`, `endTime=1810048619` |

At **03:53:04 UTC**, for each hash `h`, `eth_call([{to:S,data:"0x46423aa7"+h_without_0x},H])` (`getOrderStatus(bytes32)`) returned **128 zero bytes**, decoded `(isValidated=false,isCancelled=false,totalFilled=0,totalSize=0)`. This does **not** mean the offchain order is invalid or executable; it says those four status fields were unset at the earlier pinned block. Ownership, approvals, maker counter, complete authorization, restrictions and a buyer-specific fulfillment simulation were not checked. [Interface][marketS07], [order management][marketS06].

## What nobody could verify

The observations end on the access date. Source rechecks failed for 8 references in the 2021 survey, 7 in the later survey and 8 in metadata retrieval. The rights, generation, market and population studies reported 5, 3, 2 and 1 respectively. The rarity review gives its own warning above. These are reported checks by subject, with no URL breakdown. A failed check could mean inaccessible text or an unsupported passage. Do not infer that any specific page passed.

The registry lacks a systematic launch survey for 2018–2019 and 2024–2026. Wrapper deployment dates and Avastars chronology remain open. The early survey omitted Etheremon, CryptoCelebrities, Axie, Chibi Fighters and Wrapped V1 Punks. No verified Ethereum entry for Hashmasks or Sproto Gremlins was supplied. The generation check resolves Chain Runners code and supply but leaves its launch year and license open.

- GET [D.S.I. collector reference][a] returned 119,555 bytes. SHA-256 matched the supplied `45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50`. I read the purpose rules, registry, settlement and consent sections. GET [free-source report at the supplied commit][b] returned 63,462 bytes. Its Ethereum table records a 100-block free range at dRPC in that probe and differing results elsewhere. Treat these as dated observations and log actual provider failures.

- **Holder prevalence remains open.** For a future consented cohort, define the denominator as distinct eligible wallets holding a registry PFP at block B. Count each once if its address-linked ENS selection verifies to a held PFP. Report confirmed matches M, unresolved U and total N, with bounds M/N to (M+U)/N for that criterion when N is positive. Track image-only matches and Snapshot separately. Missing consent excludes a wallet from the cohort. This design yields no population estimate without a sampling frame.
- **Coverage changed.** The [deployment list][dep] and [ENSv2 resolver docs][ur] describe multiple resolution paths. P alone misses other emitters, other event versions, offchain records and names with no edits. December's avatar activity was concentrated in one slice. These observations cannot support a trend from 2017 through December 2026 or a forecast beyond B. I found no comparable full-period series for verified PFP use.
- **Keyless does not mean unlimited.** Pocket returned intermittent range/size errors. Retrying yielded all slices and both topic filters agreed. A smaller 2,500-block split also reproduced December. Further calls hit a budget limit. [PublicNode](https://ethereum-rpc.publicnode.com) returned an archive-token error for historical log queries and [Tenderly](https://mainnet.gateway.tenderly.co) rate-limited a smaller-range cross-check. No second-provider replication. These are observations on the check date, consistent with the need to re-probe limits in the [free-data survey][b].
- **Image and identity gaps.** The ipfs.io and dweb.link paths for the BAYC metadata returned gateway transition notices here. [Pinata][gateway.pinata.cloud] returned JSON. A gateway response alone cannot demonstrate historical rendering. I did not verify a positive DAO-owned PFP profile, signed control of any external handle, or a Snapshot-wide adoption rate. Profile selection does not establish the right to reuse the artwork.

- Larva Labs’ archive returned a Cloudflare block. The Pudgy Penguins story and November recap pages returned browser challenges. I used the steward timeline and attributable releases instead. The directory review dates and undated project pages cannot establish first use of a meme. The 2019 entry is adjacent art history. I found no independent 2019 PFP adoption breakpoint in the checked material.

Creator dates include [Meebits, May 2021][s4] and [mfers, 2021-11-30][s6]. These date projects only.

- Style checks used fixed examples. No collection-wide style distribution follows. IPFS metadata for BAYC, Pudgy, Azuki and mfers failed with HTTP 403 on ipfs.io and dweb.link before Pinata succeeded. CrypToadz and CloneX Arweave JSON retries required decoding a data envelope. Culture's archive block and successful style file reads concern different requests.

- Broad population reconstruction probes B [T,Z] 12000000–13000000, A [T,Z] 13500000–14500000 and N [T] 12985438–H exceeded the log response limit. The bounded mint queries and creation-minus-burn check above recovered populations. The short trading slice is a separate measurement.
- ipfs.io returned 429 on B 4781 and A 0. The successful gateway and cache checks do not prove historical reveal timing or that all Azuki traits stayed unchanged. Recount against the relevant metadata version before treating a small difference as meaningful. N’s surviving distribution mixes issuance dates and trait inventories.

Chain Runners CC0 was unconfirmed by issuer terms. Neither renderer control nor Nouns parts locks were verified at a pinned block.

No validated taste cutoff, complete historical listing book or comprehensive reveal and custody record was established. Deliver the holder a dated summary of chosen collections, comparable traits, retention, exits and verified display with contradictory evidence and unknowns alongside. Pass only approved visual preferences into the design brief.

[a]: https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50
[b]: https://raw.githubusercontent.com/Identity-md/research/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md
[r]: https://www.cryptopunks.app/cryptopunks/attributes
[e]: https://eips.ethereum.org/EIPS/eip-721
[o]: https://docs.opensea.io/docs/seaport-models
[f]: https://support.opensea.io/en/articles/8867081-what-are-the-key-terms-to-know-in-nfts-and-web3
[h]: https://stat.ethz.ch/R-manual/R-devel/library/stats/html/Hypergeometric.html
[k]: https://stat.ethz.ch/R-manual/R-devel/library/survival/html/survfit.formula.html
[g]: https://www.nature.com/articles/s41598-022-17922-5
[j]: https://stat.ethz.ch/R-manual/R-devel/library/stats/html/p.adjust.html
[d]: https://docs.opensea.io/docs/drops-faq
[n]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsSeeder.sol
[t]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsToken.sol
[v]: https://docs.opensea.io/docs/seaport-events-and-errors
[z]: https://ideas.repec.org/a/eee/ecolet/v235y2024ics0165176524000557.html
[l]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsAuctionHouse.sol
[w]: https://raw.githubusercontent.com/cran/adehabitatHS/master/vignettes/adehabitatHS.Rnw
[i]: https://docs.opensea.io/docs/seaport-interface

[spec]: https://docs.ens.domains/ensip/12/
[ip23]: https://docs.ens.domains/ensip/23/
[ip18]: https://docs.ens.domains/ensip/18/
[dep]: https://docs.ens.domains/learn/deployments/
[prop]: https://docs.ens.domains/dao/proposals/7.14/
[stats]: https://discuss.ens.domains/t/ens-dao-newsletter-67-08-13-24/19493
[itext]: https://raw.githubusercontent.com/ensdomains/ens-contracts/staging/contracts/resolvers/profiles/ITextResolver.sol
[schema]: https://raw.githubusercontent.com/snapshot-labs/snapshot-hub/master/src/graphql/schema.gql

[1155]: https://eips.ethereum.org/EIPS/eip-1155
[ur]: https://docs.ens.domains/ensv2/universal-resolver-v2/
[snap]: https://docs.snapshot.box/tools/api
[records]: https://docs.ens.domains/web/records/
[gateway.pinata.cloud]: https://gateway.pinata.cloud/ipfs/QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/0

[s3]: https://www.larvalabs.com/cryptopunks
[s4]: https://www.larvalabs.com/meebits
[s5]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/2213eea1c15f331f786784c2621d53bdecf907e2/packages/nouns-contracts/README.md
[s6]: https://paragraph.com/@sartoshi/what-are-mfers
[s7]: https://raw.githubusercontent.com/0xmons/0xmons-blog/de43ac509be85361c349ec23b96d121970eeaf31/contents/azathoth.md
[s8]: https://arxiv.org/abs/2103.00020
[s9]: https://docs.opensea.io/docs/media-and-traits
[s10]: https://gateway.pinata.cloud/ipfs/QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/1
[s11]: https://api.coolcatsnft.com/cat/1
[s12]: https://gateway.pinata.cloud/ipfs/bafybeibc5sgo2plmjkq2tzmhrn54bk3crhnc23zd2msg4ea7a4pxrkgfna/1
[s13]: https://arweave.net/OVAmf1xgB6atP0uZg1U0fMd0Lw6DlsVqdvab-WTXZ1Q/1
[s14]: https://gateway.pinata.cloud/ipfs/QmZcH4YvBVVRJtdn4RdbaqgspFU8gH6P9vomDpBVpAL3u4/1
[s15]: https://meebits.larvalabs.com/meebit/1
[s16]: https://arweave.net/NGdLvqHyCPyfGzcODgHhOjenXajH--m6mpkp1JLY8M0/1
[s17]: https://gateway.pinata.cloud/ipfs/QmWiQE65tmpYzcokCheQmng2DCM33DEhjXcPB6PanwpAZo/1
[s18]: https://xmons.herokuapp.com/1
[s19]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/2213eea1c15f331f786784c2621d53bdecf907e2/packages/nouns-assets/src/image-data.json
[s20]: https://www.chroma.london/clonex
[c1]: https://etherscan.io/address/0xb47e3cd837ddf8e4c57f05d70ab865de6e193bbb#code
[c2]: https://etherscan.io/address/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d#code
[c3]: https://etherscan.io/address/0x1a92f7381b9f03921564a437210bb9396471050c#code
[c4]: https://etherscan.io/address/0xbd3531da5cf5857e7cfaa92426877b022e612cf8#code
[c5]: https://etherscan.io/address/0x1cb1a5e65610aeff2551a50f76a87a7d3fb649c6#code
[c6]: https://etherscan.io/address/0xed5af388653567af2f388e6224dc7c4b3241c544#code
[c7]: https://etherscan.io/address/0x7bd29408f11d2bfc23c34f18275bbf23bb716bc7#code
[c8]: https://etherscan.io/address/0x49cf6f5d44e70224e2e23fdcdd2c053f30ada28b#code
[c9]: https://etherscan.io/address/0x9c8ff314c9bc7f6e59a9d9225fb22946427edc03#code
[c10]: https://etherscan.io/address/0x79fcdef22feed20eddacbb2587640e45491b757f#code
[c11]: https://etherscan.io/address/0x0427743df720801825a5c82e0582b1e915e0f750#code

[3]: https://yuga.com/about/

[12]: https://nodefoundation.com/cryptopunks
[13]: https://www.christies.com/en/stories/10-things-to-know-about-cryptopunks-94347afeea234209a7739c240149f769
[14]: https://www.prnewswire.com/news-releases/pudgy-penguins-debuts-toyline-in-major-retail-stores-across-us-301939099.html
[15]: https://www.prnewswire.com/news-releases/pudgy-penguins-expands-pudgy-toys-to-second-major-nationwide-retailer-302143026.html
[16]: https://tcg.azuki.com/blog/azuki-tcg-is-headed-to-anime-expo-2026
[17]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-webapp/src/components/Documentation/index.tsx
[20]: https://tcg.azuki.com/blog/azuki-tcg-2027-roadmap
[21]: https://www.prnewswire.com/news-releases/pudgy-penguins-x-itsugar-bring-an-igloo-of-sweets-to-itsugar-stores-nationwide-302946154.html
[22]: https://www.prnewswire.com/news-releases/former-overwatch-character-art-director-arnold-tsang-unveils-azuki-a-new-original-manga-series-302802800.html
[23]: https://ethereum.org/en/apps/pudgy-penguins/
[24]: https://ethereum.org/en/apps/azuki/
[28]: https://www.prnewswire.com/news-releases/meet-your-new-boba-date-pudgy-penguins-waddles-into-kung-fu-tea-for-a-limited-time-collaboration-302894672.html

[ref]: https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50
[free]: https://raw.githubusercontent.com/Identity-md/research/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md
[erc]: https://eips.ethereum.org/EIPS/eip-721
[bc4]: https://media.githubusercontent.com/media/nazariyv/nft-metadata/ffdfc311a3c5f27c9e348b54e29716c1c56a99ea/ethereum/0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d.json
[ed5]: https://media.githubusercontent.com/media/nazariyv/nft-metadata/ffdfc311a3c5f27c9e348b54e29716c1c56a99ea/ethereum/0xed5af388653567af2f388e6224dc7c4b3241c544.json
[ape0]: https://gateway.pinata.cloud/ipfs/QmeSjSinHpPnmXmspMjwiXyN6zS4E9zccariGR3jxcaWtq/4781
[az0]: https://gateway.pinata.cloud/ipfs/QmZcH4YvBVVRJtdn4RdbaqgspFU8gH6P9vomDpBVpAL3u4/0
[brand]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-webapp/src/pages/BrandAssets/BrandAssetsPage.tsx
[mou]: https://raw.githubusercontent.com/NounsFoundation/Governance-Docs/main/agreements/DUNA-501c3-MOU.md
[noun]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/README.md
[seed]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/interfaces/INounsSeeder.sol
[token]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/NounsToken.sol
[auction]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-contracts/contracts/interfaces/INounsAuctionHouse.sol
[assets]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/master/packages/nouns-assets/src/image-data.json
[event]: https://raw.githubusercontent.com/ProjectOpenSea/seaport-types/main/src/interfaces/ConsiderationEventsAndErrors.sol
[deploy]: https://raw.githubusercontent.com/ProjectOpenSea/seaport/main/docs/Deployments.md
[types]: https://raw.githubusercontent.com/ProjectOpenSea/seaport-types/main/src/lib/ConsiderationEnums.sol
[models]: https://raw.githubusercontent.com/ProjectOpenSea/seaport-types/main/src/lib/ConsiderationStructs.sol
[commit]: https://api.github.com/repos/nazariyv/nft-metadata/commits/ffdfc311a3c5f27c9e348b54e29716c1c56a99ea
[marketS03]: https://docs.opensea.io/reference/api-keys
[marketS04]: https://docs.opensea.io/docs/search-and-discovery
[marketS05]: https://docs.opensea.io/reference/get_best_listings_collection
[marketS06]: https://docs.opensea.io/docs/collection-offers-and-advanced-trading
[marketS07]: https://docs.opensea.io/docs/seaport-interface
[marketS08]: https://etherscan.io/address/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB#code
[marketS09]: https://sourcify.dev/server/v2/contract/1/0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2?fields=all
[marketS10]: https://www.cryptopunks.app/cryptopunks/forsale
[marketS11]: https://rarible.org/pricing
[marketS12]: https://docs.rarible.org/reference/getsellorders
[marketS13]: https://docs.looksrare.org/developers/public-api-documentation
[marketS14]: https://paragraph.com/@x2y2/the-sunset-of-x2y2
[marketS15]: https://help.magiceden.io/en/articles/13885504-magic-eden-marketplace-updates-service-changes
[marketS16]: https://blur.io/assets/index-C-FAa-bg.js
[marketS17]: https://teapaw.org/reservoir0x/status/1912207186941313091
[marketS18]: https://www.alchemy.com/blog/migrating-from-simplehash-to-alchemy
[marketS19]: https://docs.sudoswap.xyz/reference/pair-creation/
[marketS20]: https://docs.sudoswap.xyz/reference/pricing/
