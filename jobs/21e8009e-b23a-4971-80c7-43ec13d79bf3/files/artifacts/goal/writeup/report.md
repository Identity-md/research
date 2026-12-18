# D.S.I — Reference for profiling one consenting wallet's NFT collecting on Ethereum and Base

**Scope.** Ethereum mainnet (chain 1) and Base (chain 8453), 2017 to the evidence cutoff of **2026-12-18 UTC**. 19–31 December 2026 was not observed. Other chains appear only as blind spots (§8). This reference describes method and vocabulary. It does not profile anyone. Only public collections, platforms, contracts and the published Nouns DAO executor address are used as examples.

**How to read citations.** Every claim carries a source in one of three forms:

- a link in square brackets, for example [ERC-721]. These resolve in the source list at the end;
- **(measured …)** or **(merge 0N)** for a read-only chain request made on 2026-12-18 by this goal's workers (recorded in merge results 01–06) or by this write-up (§6.1–6.2), with its request and answer;
- **(review: …)** for an onchain check made on 2026-12-18 by the independent reviewer of the previous version of this report and quoted from that review. This report did not repeat those checks (see §9).

Each contract has one descriptive name across the whole document, for example "Art Blocks core V0" or "Nouns token". No single-letter keys are used.

**Snapshots used by the measurements (finalized blocks, 2026-12-18).** Ethereum block 26,660,188, hash `0x15db8d6c24a5fd71af57d3648dae7e58acb081361e673812b261fb31c280934c`, 22:21:11 UTC. Base block 72,210,372, hash `0x04fbb53325c27a248f2b54d6060b64bab6e2ab0ef4d659bfe2c48bf4cabfcea5`, 22:20:50 UTC. Some address checks used Ethereum 26,660,124 (hash `0x2119850b…c523`) and Base 72,206,542. All are 2026-12-18 snapshots.

---

## 1. Category tree

Labels can overlap. A token can be art and a PFP at once (CryptoPunks: the publisher calls them avatars, collectibles and generative art [CryptoPunks site]). Record every label that has evidence, a status for each (`evidenced`, `candidate`, `conflicting`, `unknown`), and the evidence. Mint price, edition form, supply, traits and token standard never settle a label [OpenSea PFP definition, 2023-04-13]. Pick one *primary* category only when a share has to add up to 100%, and give the reason.

```text
NFT position (chain_id, contract, token_id [, quantity for ERC-1155])
├─ ART — artist/curator/publisher statement tied to the work + the token's media
│  ├─ generative / long-form algorithmic      (script + per-token seed)
│  ├─ browser / interactive generative        (HTML/JS generator)
│  ├─ adaptive / wallet-responsive            (output depends on wallet or chain state)
│  ├─ collaborative / participatory canvas    (many contributors, daily output)
│  ├─ pixel                                   (visible grid cells)
│  ├─ text: semantic words / drawing score    (characters carry the work)
│  ├─ photography                             (camera capture, editing allowed)
│  ├─ AI-assisted / AI-generated              (disclosed model process)
│  ├─ music / audio, audiovisual              (listening release)
│  └─ 1/1 and edition "crypto art" by medium: 3D/rendered, illustration,
│     painting/digital painting, glitch, animation/time-based
├─ PFP / COLLECTIBLE
│  ├─ PFP: stated avatar / profile-identity purpose
│  └─ set collectible: series, cards, themed sets, editions to collect
├─ OTHER (functional; needs evidence of the use)
│  ├─ naming (ENS registrar, ENS Name Wrapper)
│  ├─ DeFi position (Uniswap v3/v4 position NFTs), loan/lien, staking/nesting
│  ├─ attendance badge, pass/membership, ticket, credential/soulbound badge
│  ├─ game item, redemption output
│  └─ representations: wrapper, fractional vault, delegation, bridge receipt
├─ SPAM / SUSPECTED PHISHING (quarantined; kept outside taste and trade totals)
└─ UNCLASSIFIED (why: no documentation, media unavailable, unknown contract, conflict)
```

### 1.1 Art scenes and how their works are made

A *scene* here is the production practice plus the public works, artists, platforms and dates that anchor it. Tag the work, not the holder. Unsupported scenes are marked as gaps.

| Scene value | How the works are made (what a judge must see) | Public anchor (checked contract where available) | Platforms / period / source |
|---|---|---|---|
| `generative_long_form` | The artist writes one algorithm. Each token is a new output from a per-token seed or hash at mint. Keep script, dependencies, seed and storage. A preview image is not the program. | Chromie Squiggle by Snowfro, project 0 on Art Blocks core V0 `0x059edd72cd353df5106d2b9cc5ab83a52287ac3a`, 10,000 of 10,000 invocations (measured: `projectTokenInfo(0)`); Fidenza by Tyler Hobbs (flow fields, non-overlapping rectangles) | Art Blocks from 2020-11-27; fxhash EVM (Genomes on Ethereum, buso on Base). [Art Blocks storage] [Squiggle page] [Fidenza essay, 2021-06-11] [fxhash Ethereum config] |
| `browser_generative` | HTML/JavaScript generator stored on IPFS or onchain. Keep generator URL, code hash and payload. | Verse generative projects (zancan, qubibi, Jonathan Chomko examples); Verse "Exhibition" ERC-1155 `0xafd2239205bf277925556a55d072c18be5c7db00` | Verse [Verse generative docs]. No date established. |
| `algorithm_as_artwork` / `text_score` | The algorithm stores a seed and draws a character grid that serves as a drawing score. Autoglyphs `draw(1)` returned 64 rows of 64 characters (measured). | Autoglyphs `0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782`, deployed 2019-04-05 | Larva Labs [Autoglyphs page] [Autoglyphs source] |
| `text_semantic` | The words are the work. Decode the displayed text; it is not an incidental caption. | Loot `0xFF9C1b15B16263C61d017ee9F65C50e4AE0113D7`, deployed 2021-08-27; token 1 has eight lines starting `"Grim Shout" Grave Wand of Skill +1` (measured) | [Loot project] [Loot source] |
| `pixel` | Visible unscaled cells shape the image. Cite the grid or part encoding and one decoded feature. | CryptoPunks `0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB` (2017-06-22) with CryptopunksData `0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2` (24×24 SVG); Nouns token `0x9C8fF314C9Bc7F6e59A9d9225Fb22946427eDC03` (320×320 viewBox, `crispEdges`); NegaPunks on Base `0xec2C2f7217b51dEFD9eb95cc1EC9B24e9eb8535F` (2025-12-15) | [CryptopunksData source] [Nouns README] [NegaPunks source] |
| `collaborative_canvas` | Many painters fill a shared daily pixel canvas. Each day's output is then sold as an open edition for one 86,400-second window. | BasePaint `0xba5e05cb26b78eda3a2f8e3b3814726305dcac83` (Base). Day 1: 2,044 mint logs, 5,658 units (measured) | [BasePaint source] [BasePaint site] |
| `adaptive_wallet_responsive` | The output is derived from the holding wallet's history or state. Treat it as an artwork, not a psychological reading. | 3FACE by Ian Cheng / Outland, THREEFACE `0xd20969460645add745f3f490d0f7aee1be60b741`, totalSupply 3,711 (measured) | [3FACE collection] [3FACE explorer] |
| `participatory_land` | The renderer uses state, seed and decay. Owners can authorize a "dreamer" to draw (`Daydreaming`/`Terraformed`). | Terraforms `0x4E1f41613c9084FdB9E34E11fAE9412427480e56`, 2021-12-17 | [Terraforms source] |
| `in_person_generative` | Generative works minted at live events. Owning one does not prove attendance. | CryptoCitizens `0xbDdE08BD57e5C9fD563eE7aC61618CB2ECdc0ce0`, totalSupply 8,000 (measured), against "10,000" stated by Bright Moments | Bright Moments 2021–2024 [Bright Moments] [CryptoCitizens docs] |
| `edition_cards` | Many units share one ERC-1155 ID. Count IDs and units separately. | The Memes by 6529 `0x33fd426905f149f8376e227d0c9d3340aad17af1`, card 589 "BUILD ON BELIEF" | [The Memes explorer] [Meme 589 JSON] |
| `photography` | A camera-derived work, editing or compositing allowed. Cite creator or curator capture evidence. Synthetic photorealism is not photography. | FOTO/TIMEPieces photographer community, announced 2021-10-28. **No contract checked.** | [TIME, 2021-10-28] |
| `ai` | A disclosed model process covering generation, prompting, selection and editing roles. Pixels alone cannot establish AI authorship. | Botto (Period 9 remixing change 2025-01-07; BIP-37 cites 1,050 fragments, current engine docs 512 per period). **No contract checked.** | [Botto engine] [Botto BIP-37] |
| `music_audio` | The intended experience is listening. Fetch the actual audio. A cover image alone is not enough. | Sound (shutdown announced for 2026-01-16). **No contract checked.** | [Sound launch] [Sound shutdown] |
| `3d_rendered`, `illustration`, `painting`, `glitch`, `animation_time_based` | 3D: a modeled scene and its render. Illustration: drawn forms. Painting: construction of a painted surface. Glitch: deliberate disruption of a signal or image. Time-based: changing frames or state. | **None of the six results gives a sourced public example or contract for these five values.** They stay judgement-only labels, and the judge must cite the creator's process statement and the media. | SuperRare and KnownOrigin host 1/1 and edition works generally [SuperRare help] [KnownOrigin site]. No per-medium source. See §9. |

**PFPs and collectibles.** A PFP label needs the publisher's avatar-purpose statement or an attributed marketplace PFP listing, with date and exact scope. Examples: BAYC `0xbc4ca0eda7647a8ab7c2061c2e118a18a936f13d`, totalSupply 10,000 (measured); Based Fellas on Base `0x217ec1ac929a17481446a76ff9b95b9a64f298cf`, 9,998 minted against `MAX_SUPPLY` 9,999 with a strict bound, while the collection page says "10,000" (measured, both kept) [Based Fellas page]; CryptoPunks. Discovery lists: [OpenSea PFP discovery] and [NFT Price Floor PFP category]. Neither is a complete historical export. Character trait keys (`Eyes`, `Mouth`, `Fur`, `Clothes`, `Earring` on BAYC #0) only queue a token for review. Art Blocks project 0 also reaches 10,000 and is art, so **never use supply or "has traits" as a PFP cutoff** (merge 01 counterexamples).

**Other NFTs (functional).** Checked emitters: ENS Base Registrar `0x57f1887a8BF19b14fC0dF6Fd9B2acc9Af147eA85` and ENS NameWrapper `0xD4416b13d2b3a9aBae7AcD5D6C2BbDBE25686401` [ENS deployments]; Uniswap V3 Positions NFT `0xC36442b4a4522E871399CD717aBDD847Ab11FE88` [Uniswap v3 deployments]; Uniswap v4 Positions NFT on Ethereum `0xbd216513d74c8cf14cf4747e6aaa6420ff64ee9e` and on Base `0x7c5f5a4bbd8fd63184577525326123b519429bdc` [Uniswap v4 deployments]; NFTfi DirectLoanFixedOffer v2.3 `0xd0a40eB7FD94eE97102BA8e9342243A2b2E22207` [NFTfi artifact]; Moonbirds nesting `0x23581767a106ae21c074b2276D25e5C3e136a68b` [Moonbirds ABI]; delegate.xyz v1 `0x00000000000076A84feF008CDAbe6409d2FE638B` and v2 `0x00000000000000447e69651d841bD8D104Bed493` (both chains) [delegate v2 README]. A soulbound badge needs `supportsInterface(0xb45a3c0e)` and `locked(id)=true` plus issuer terms [ERC-5192]. Attendance (POAP), passes (Unlock, `expiresAt(id)` per [ERC-5643]), tickets and game items need the issuer's dated record that ties the token to the use. No deployment of these was tested.

**Spam and suspected phishing.** Rule: an incoming receipt the holder did not pay for, from a sender with no documented distribution, whose metadata carries promotional copy or a "claim/redeem" lure with a URL or QR destination. Quarantine it, redact the destination, keep it in an audit ledger, and exclude it from taste, scene and trade counts. Never load its media actively, follow links, sign or approve [MetaMask airdrop scams]. A normal project link alone fails the lure test. No accuracy figure exists for this rule (§9).

---

## 2. Trait schema

One JSON block. `kind` is `rule` (computable from the keyless recipe in §6), `judgement` (a person or agent must cite the stated evidence), or `rule_needs_external_input` (computable only with an input the keyless recipe does not supply; output `null` with reason `external_input_missing` unless that input is obtained and cited). `threshold_status` is `semantic` (follows from a standard or contract), `published` (from a cited publication), `adopted_convention` (a sourced band adopted here so profiles are comparable, uncalibrated for art), `measured_fixture` (measured on a named public collection, not a population cutoff), or `none`. Counts, IDs and wei amounts are decimal strings in profile output. `null` means unknown, never zero.

```json
{
  "schema": "dsi-nft-collector-profile/2.0",
  "asset_key": ["chain_id", "contract_lowercase", "token_id"],
  "chains": [1, 8453],
  "window": {"from": "2017-01-01T00:00:00Z", "through": "2026-12-18T22:21:11Z"},
  "required_per_profile": ["consent_reference", "snapshot_block_and_hash_per_chain", "coverage_ledger", "blind_spots_printed"],
  "traits": [
    {"name": "category", "values": ["art", "pfp", "collectible", "other_functional", "spam_quarantined", "unclassified"], "multi": true, "kind": "judgement", "rule": "Each label needs a dated publisher/artist/curator statement tied to the exact chain+contract+token or project scope; art also needs the token's media. Overlap allowed; status per label evidenced/candidate/conflicting/unknown.", "threshold": "none; supply, traits, standard, price never decide", "threshold_status": "none", "source": "https://learn.opensea.io/learn/nft/what-are-profile-picture-nfts ; https://www.cryptopunks.app/"},
    {"name": "scene", "values": ["generative_long_form", "browser_generative", "algorithm_as_artwork", "text_semantic", "text_score", "pixel", "collaborative_canvas", "adaptive_wallet_responsive", "participatory_land", "in_person_generative", "edition_cards", "photography", "ai", "music_audio", "3d_rendered", "illustration", "painting", "glitch", "animation_time_based", "unknown"], "multi": true, "kind": "judgement", "rule": "Cite the work's media plus the creator/platform process statement matching section 1.1 of this report; registry project mapping (section 5) suffices for generative_long_form on authenticated Art Blocks/fxhash projects.", "threshold": "none", "threshold_status": "none", "source": "https://docs.artblocks.io/protocol/on-chain-storage/ ; https://docs.verse.works/projects/generative-verse/"},
    {"name": "standard", "values": ["ERC-721", "ERC-1155", "CryptoPunks_native", "legacy_pre_standard", "other", "unknown"], "kind": "rule", "rule": "Event shape (ERC-721 Transfer has 4 topics; ERC-20 has 3 topics with amount in data) plus supportsInterface(0x80ac58cd) or (0xd9b67a26); contract-specific adapters for CryptoPunks, CryptoKitties, SuperRare v1 (section 6.4).", "threshold": "semantic", "threshold_status": "semantic", "source": "https://eips.ethereum.org/EIPS/eip-721 ; https://eips.ethereum.org/EIPS/eip-1155"},
    {"name": "platform", "values": ["art_blocks_curated", "art_blocks_factory", "art_blocks_playground", "art_blocks_presents", "art_blocks_engine", "fxhash", "superrare", "foundation", "knownorigin", "makersplace", "async_art", "nifty_gateway", "verse", "manifold", "zora", "highlight", "transient_labs", "basepaint", "other", "unknown"], "kind": "rule", "rule": "Emitter (chain, address) equals a registry contract in section 5, or the emitter is a child proven by the factory event/mapping in section 5; shared cores need the project mapping.", "threshold": "semantic", "threshold_status": "semantic", "source": "section 5 rows, each with its own link"},
    {"name": "artist", "values": ["free text from registry"], "kind": "rule", "rule": "Art Blocks: projectDetails(projectId) second string; SuperRare v2: tokenCreator(id); otherwise the platform's work record.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://docs.artblocks.io/developer/core-contract/"},
    {"name": "community", "values": ["nouns", "cryptopunks", "the_memes_6529", "bright_moments", "art_blocks", "basepaint", "other", "unknown"], "kind": "rule", "rule": "Current positive holding in the community's verified contract (ownerOf=W, balanceOf(W,id)>0, punkIndexToAddress=W). Participation (votes, claims, painting) is a separate trait.", "threshold": "positive holding at snapshot", "threshold_status": "semantic", "source": "https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/2213eea1c15f331f786784c2621d53bdecf907e2/packages/nouns-contracts/README.md"},
    {"name": "community_activity", "values": ["true", "false", "unknown"], "kind": "rule", "rule": "At least one qualifying program action by W: Nouns DAO vote cast, BasePaint Painted event with W as painter, Terraforms Daydreaming/Terraformed with W as actor, documented claim/opt-in. Vote power (getCurrentVotes>0) recorded separately.", "threshold": ">=1 action; recurrent if >=2 on distinct UTC dates", "threshold_status": "adopted_convention", "source": "https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/2213eea1c15f331f786784c2621d53bdecf907e2/packages/nouns-contracts/README.md ; https://www.nature.com/articles/s41598-021-00053-8"},
    {"name": "purchase_era", "values": ["2017_experiments", "2018_2019_infrastructure", "2020_generative_minting", "2021_expansion", "2022_reversal", "2023_base_royalties", "2024_mixed_markets", "2025_format_divergence", "2026_continuity"], "kind": "rule", "rule": "UTC block timestamp of each voluntary acquisition mapped to the section 7 bins (lower bound inclusive).", "threshold": "bin edges at 1 January 00:00 UTC", "threshold_status": "adopted_convention", "source": "section 7 of this report"},
    {"name": "work_vintage", "values": ["same bins as purchase_era"], "kind": "rule", "rule": "Token mint block time (or documented release date) mapped to the section 7 bins, independently of purchase_era.", "threshold": "as purchase_era", "threshold_status": "adopted_convention", "source": "https://www.artblocks.io/collection/chromie-squiggle-by-snowfro"},
    {"name": "acquisition_type", "values": ["paid_primary_mint", "free_mint", "secondary_purchase", "accepted_offer_as_buyer", "auction_win", "airdrop_or_gift_candidate", "unsolicited_spam", "burn_redeem_output", "custody_return", "unknown"], "kind": "rule", "rule": "Mint = from zero address to W with W (or W-funded caller) paying; purchase = decoded marketplace fill in the same transaction naming W as recipient (section 6.5); otherwise receipt with no observed consideration = gift/airdrop candidate.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://docs.opensea.io/docs/seaport-events-and-errors"},
    {"name": "voluntary_acquisitions", "values": ["count"], "kind": "rule", "rule": "Count of distinct (chain, tx, asset) with acquisition_type in paid_primary_mint, free_mint called by W, secondary_purchase, accepted_offer_as_buyer, auction_win.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://eips.ethereum.org/EIPS/eip-721"},
    {"name": "confirmed_sales", "values": ["count"], "kind": "rule", "rule": "Exits of W's asset matched to a decoded marketplace fill (section 6.5) paying W. Listings, bids, transfers, burns are not sales.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://docs.opensea.io/docs/seaport-events-and-errors"},
    {"name": "holding_interval_days", "values": ["number"], "kind": "rule", "rule": "Closed: exit block time minus acquisition block time. Open: snapshot time minus acquisition time (right-censored lower bound). ERC-1155: FIFO lots, disclosed.", "threshold": "display bands <=3, (3,30], (30,180], >180 days", "threshold_status": "adopted_convention", "source": "https://walkingbetweenworlds.medium.com/the-power-of-transparent-data-2-a1f9a7016fdd"},
    {"name": "flip_share_3d", "values": ["ratio with numerator and denominator"], "kind": "rule", "rule": "Sale-confirmed dispositions within <=3 days of acquisition / all sale-confirmed dispositions.", "threshold": "flipper if >=3 dispositions and share >=0.5", "threshold_status": "adopted_convention", "source": "https://walkingbetweenworlds.medium.com/the-power-of-transparent-data-2-a1f9a7016fdd"},
    {"name": "short_resale_share_30d", "values": ["two ratios"], "kind": "rule", "rule": "Numerator: sale-confirmed dispositions within <=30 days. Denominator A: sale-confirmed dispositions. Denominator B: all observed dispositions including transfer-only exits. Report both.", "threshold": "trader if >=3 sale-confirmed dispositions and ratio A >=0.5", "threshold_status": "adopted_convention", "source": "merge 02 (item hold-vs-flip proposal) with https://walkingbetweenworlds.medium.com/the-power-of-transparent-data-2-a1f9a7016fdd"},
    {"name": "resold_within_6m_share", "values": ["ratio"], "kind": "rule", "rule": "Voluntary acquisitions resold (sale-confirmed) within 183 days / voluntary acquisitions older than 183 days at snapshot.", "threshold": "compare with published CryptoPunks benchmark: about 60% of collectors resold within six months; about 30% held over one year", "threshold_status": "published", "source": "https://acfr.aut.ac.nz/__data/assets/pdf_file/0010/690409/Draft-20220829-NFTs.pdf#page=15"},
    {"name": "median_hold_days", "values": ["number"], "kind": "rule", "rule": "Median of closed and open holding intervals of voluntary acquisitions (open intervals as lower bounds; report how many are open).", "threshold": "holder if >=30 days (Lea collector band starts at 1 month); compare with published mean first-purchase-to-resale of about 397 days", "threshold_status": "adopted_convention", "source": "https://walkingbetweenworlds.medium.com/the-power-of-transparent-data-2-a1f9a7016fdd ; https://acfr.aut.ac.nz/__data/assets/pdf_file/0010/690409/Draft-20220829-NFTs.pdf#page=15"},
    {"name": "retained_share", "values": ["ratio"], "kind": "rule", "rule": "Voluntarily acquired units still held at snapshot / voluntarily acquired units.", "threshold": "none; reported with denominator", "threshold_status": "none", "source": "https://eips.ethereum.org/EIPS/eip-1155"},
    {"name": "recurrence", "values": ["occasions", "distinct_utc_dates", "distinct_projects"], "kind": "rule", "rule": "Collapse fills/mints within one transaction; count distinct transactions and distinct UTC dates of voluntary acquisitions.", "threshold": "recurrent if >=2 distinct UTC dates", "threshold_status": "adopted_convention", "source": "merge 05 (item d-collector-typologies proposal); not established by https://www.nature.com/articles/s41598-021-00053-8"},
    {"name": "concentration_top1", "values": ["ratio"], "kind": "rule", "rule": "Largest collection's share of confirmed traded NFT legs; also top-2.", "threshold": "benchmark only: Nadini et al. top-1 >=73%, top-2 >=82% pooled; Ethereum top-1 91%, WAX 70%, categories 59-98%", "threshold_status": "published", "source": "https://www.nature.com/articles/s41598-021-00053-8"},
    {"name": "affinity_share", "values": ["per tag: numerator, denominator"], "kind": "rule", "rule": "Distinct voluntarily acquired works carrying a sourced scene/artist/platform/community/era tag / distinct voluntarily acquired works with resolvable tags. Shares may sum above 1.", "threshold": "leaning if a single tag >=0.5 with >=3 works", "threshold_status": "adopted_convention", "source": "this report section 4 (convention mirroring the >=50% rule of the hold-vs-flip proposal)"},
    {"name": "cross_collection_breadth", "values": ["count"], "kind": "rule", "rule": "Distinct (chain, contract) with voluntary acquisitions; spam excluded and counted separately.", "threshold": "explorer if >=2", "threshold_status": "adopted_convention", "source": "merge 06 (recipe item rule)"},
    {"name": "net_acquirer", "values": ["true", "false"], "kind": "rule", "rule": "Distinct ERC-721 assets received minus sent > 0; ERC-1155 units separately; self-transfers excluded.", "threshold": ">0", "threshold_status": "adopted_convention", "source": "merge 06 (recipe item rule)"},
    {"name": "mint_day", "values": ["true", "false", "unknown"], "kind": "rule", "rule": "Paid acquisition UTC date equals the documented public-opening date.", "threshold": "same UTC date", "threshold_status": "semantic", "source": "merge 03 behaviour table"},
    {"name": "documented_launch_entry", "values": ["true", "false", "unknown"], "kind": "rule", "rule": "Voluntary entry inside an issuer-defined launch phase (cite phase rules).", "threshold": "early_adopter if true for >=2 distinct projects on >=2 distinct UTC dates", "threshold_status": "adopted_convention", "source": "merge 05 (item d-collector-typologies)"},
    {"name": "multi_item_purchase", "values": ["count"], "kind": "rule", "rule": "Transactions where W receives >1 NFT through >=2 decoded fills.", "threshold": ">1 NFT", "threshold_status": "semantic", "source": "https://support.opensea.io/en/articles/8866969-how-do-i-sweep-a-collection"},
    {"name": "floor_sweep", "values": ["true", "false", null], "kind": "rule_needs_external_input", "rule": "Purchase consumed the lowest-priced executable listings at that moment.", "threshold": "needs a historical listing book; listings are offchain signed orders and no keyless historical book was found", "threshold_status": "none", "source": "https://support.opensea.io/en/articles/8866969-how-do-i-sweep-a-collection"},
    {"name": "retained_through_decline", "values": ["depth", null], "kind": "rule_needs_external_input", "rule": "Continuous hold across a decline in a declared collection price statistic; depth = 1 - end/start.", "threshold": "needs a collection price series; can be built only by decoding all fills of that collection (section 6.5), which no result has done", "threshold_status": "none", "source": "merge 03 behaviour table"},
    {"name": "set_completion", "values": ["held/declared", "ever_complete", "current_complete"], "kind": "rule", "rule": "Simultaneous positive normalized balance for every member of a frozen roster; originals and wrappers normalized.", "threshold": "Curio Cards 1-30 and alternate 1-30 plus 17b; Art Blocks 500 roster not frozen", "threshold_status": "published", "source": "https://docs.curio.cards/ ; https://www.artblocks.io/articles/art-blocks-500-complete-collection"},
    {"name": "artist_return", "values": ["count of artists"], "kind": "rule", "rule": "Earlier and later voluntary acquisitions of different releases by the same evidenced artist.", "threshold": ">=2 releases", "threshold_status": "semantic", "source": "merge 03 behaviour table"},
    {"name": "primary_funding", "values": ["count", "amount_by_currency"], "kind": "rule", "rule": "Paid primary mint with reconstructed creator-directed payment (minter split/fee).", "threshold": ">0 wei to creator", "threshold_status": "semantic", "source": "https://raw.githubusercontent.com/ArtBlocks/artblocks-contracts/7b2590827baf24d6c590a9b602df2a2d49040a53/packages/contracts/contracts/minter-suite/Minters/MinterSetPriceV5.sol"},
    {"name": "secondary_royalty_paid", "values": ["count", "amount_by_currency"], "kind": "rule", "rule": "Decoded consideration leg paid to the documented royalty recipient in a purchase by W.", "threshold": ">0", "threshold_status": "semantic", "source": "https://opensea.io/blog/articles/creator-earnings-erc721-c-compatibility-on-opensea"},
    {"name": "burn_redeem", "values": ["count"], "kind": "rule", "rule": "Manifold Burn Redeem call satisfies burnSet, requiredCount, IDs and amount, and mints the output to W.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://raw.githubusercontent.com/manifoldxyz/manifold-contract-addresses/71953ee726dca6ad2845fce49e8b3161b6dabf60/README.md"},
    {"name": "custody_and_delegation", "values": ["owner", "delegate", "escrow", "loan_collateral", "staked"], "kind": "rule", "rule": "Replay delegate.xyz v1/v2 grants, NFTfi LoanStarted lifecycle, Moonbirds Nested/Unnested, escrow moves; keep owner, payer, delegate and beneficial owner separate.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://raw.githubusercontent.com/delegatexyz/delegate-registry/acc2674c185e8588d924a88ba91be38d79ad9e6d/src/IDelegateRegistry.sol"},
    {"name": "realized_pnl", "values": ["amount_by_currency", null], "kind": "rule", "rule": "Matched sale proceeds minus matched lot cost, same currency only, fees stated. Private analysis only; never published (section 8).", "threshold": "none", "threshold_status": "none", "source": "https://nansen.ai/post/wallet-labels-emojis-what-do-they-mean"},
    {"name": "wash_rapid_near_flat", "values": ["flag", "untestable"], "kind": "rule_needs_external_input", "rule": "Same-token path first-to-last <12 hours and max absolute USD price deviation <=5% of initial price.", "threshold": "<12 h and <=5% in USD; needs a dated ETH/USD conversion, which no result evaluated; output untestable otherwise; do not substitute raw ETH", "threshold_status": "published", "source": "https://arxiv.org/pdf/2202.03866"},
    {"name": "wash_self_sale_or_cycle", "values": ["direct", "strong", "context", "none"], "kind": "rule", "rule": "Self-sale (economic buyer = seller) or same-token strongly connected cycle, plus common funder/exit (external source funds >=2 members, internal funds >=1).", "threshold": "as stated; review tier, not an accusation", "threshold_status": "published", "source": "https://arxiv.org/pdf/2212.01225"},
    {"name": "stated_investment_objective", "values": ["true", "unknown"], "kind": "judgement", "rule": "Cite a dated, consented holder statement or public institutional mandate.", "threshold": "none", "threshold_status": "none", "source": "https://doi.org/10.36234/kace.2024.27.3.115"},
    {"name": "curatorial_selection", "values": ["true", "unknown"], "kind": "judgement", "rule": "Cite distinct voluntary works plus a rationale linking creator, technique, theme or scene.", "threshold": "none", "threshold_status": "none", "source": "https://doi.org/10.36234/kace.2024.27.3.115"},
    {"name": "stewardship", "values": ["true", "unknown"], "kind": "judgement", "rule": "Cite an accession, exhibition, loan or preservation record naming the work.", "threshold": "none", "threshold_status": "none", "source": "https://www.centrepompidou.fr/en/ressources/oeuvre/nkPyaSj"},
    {"name": "visual_palette", "values": ["raw colour counts", "limited (needs sourced cutoff)"], "kind": "rule", "rule": "Decode the served raster, count RGBA tuples; state colour space and quantisation.", "threshold": "none established; BasePaint Day 1 has 4 colours, Squiggle #0 6,315 (measured fixtures)", "threshold_status": "measured_fixture", "source": "https://scikit-image.org/docs/stable/api/skimage.color.html"},
    {"name": "visual_form_figuration_texture_motion", "values": ["geometric/organic/mixed/unclear", "nonrepresentational/figurative/mixed/unclear", "flat/pixelated/gradient/textured/mixed/unclear", "static/animated/interactive/unknown"], "kind": "judgement", "rule": "Cite image region or sampled frame; record render conditions and media digest.", "threshold": "none", "threshold_status": "none", "source": "https://www.getty.edu/education/teachers/building_lessons/formal_analysis.html"},
    {"name": "storage", "values": ["chain_complete", "external", "unresolved"], "kind": "rule", "rule": "All bytes of the declared rendition recoverable through contract calls at the snapshot, with nested dependencies resolved.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://docs.artblocks.io/protocol/on-chain-storage/"},
    {"name": "issuance", "values": ["unique", "capped_edition", "open_edition", "unknown"], "kind": "rule", "rule": "Read the mint path at the mint block: quantity cap comparison and time window. Final supply does not prove the original policy.", "threshold": "semantic", "threshold_status": "semantic", "source": "https://basescan.org/address/0xba5e05cb26b78eda3a2f8e3b3814726305dcac83#code"},
    {"name": "history_completeness", "values": ["complete_in_scope", "partial", "unknown"], "kind": "rule", "rule": "complete_in_scope only if the coverage ledger (section 6) has every window x filter answered, every adapter run, and ownerOf/balanceOf reconciliation passed.", "threshold": "zero unresolved windows", "threshold_status": "semantic", "source": "section 6 of this report"}
  ]
}
```

---

## 3. Collector archetypes

Archetypes are shared words assigned by the traits in §2 and the rules in §4. They can overlap and are stated per chain and per window. They describe behaviour on the chain, never a person's motive or personality. Each profile prints the archetype, the trait values behind it, the denominators, and the coverage status. If `history_completeness` is not `complete_in_scope`, the archetype is printed as **provisional** and names the missing windows.

**Collect or trade: one mandatory answer.** Every profile assigns exactly one *disposition archetype* from the first block below (B0–B4), using the decision order in §4.1. The other archetypes are optional overlays.

| # | Archetype | Assigned when (traits from §2) | Threshold source |
|---|---|---|---|
| B0 | **Insufficient evidence** | `voluntary_acquisitions` < 3, or the coverage gaps could change the result | Minimum of 3 from the hold-vs-flip proposal (merge 02) |
| B1 | **Flipper** | ≥3 sale-confirmed dispositions and `flip_share_3d` ≥ 0.5 | Lea essay band "flipper 0–3 days" [Lea essay]; ≥3 / ≥50% structure from the hold-vs-flip proposal (merge 02) |
| B2 | **Trader** | Not B1; ≥3 sale-confirmed dispositions and `short_resale_share_30d` (denominator A) ≥ 0.5 | Lea "trader 1–30 days" [Lea essay]; ≥3 / ≥50% within 30 days from the hold-vs-flip proposal (merge 02) |
| B3 | **Holder (collector)** | Not B1/B2; ≥3 voluntary acquisitions, `median_hold_days` ≥ 30 (open holdings count as lower bounds), and `short_resale_share_30d` (denominator B) < 0.5 | Lea "collector 1 month–5 years" [Lea essay] |
| B4 | **Mixed** | ≥3 voluntary acquisitions and none of B1–B3 applies (for example median hold under 30 days without enough confirmed sales) | Residual class |

Parallel published benchmark, printed next to the disposition and never replacing it: `resold_within_6m_share` against the CryptoPunks working paper (about **60%** of collectors resold within six months, about **30%** held over one year, **18.58%** over three years, mean first purchase to resale about **397 days**; **55.30%** of CryptoPunks never resold after primary sale, **16.67%** resold more than five times) [CryptoPunks working paper, §3.1 p.12]. Print it as "resold-within-six-months share X (benchmark ≈60%, CryptoPunks 2017–2022 sample)". The paper's unit is collectors and the profile's unit is acquisitions, so say so when printing.

**Overlay archetypes (zero or more).**

| Archetype | Assigned when | Source of rule / threshold |
|---|---|---|
| **Primary supporter / patron** | `primary_funding` ≥ 1 with a reconstructed creator payment. Prefix **recurrent** if on ≥2 distinct UTC dates | Art Blocks minter split source [Art Blocks set-price minter]; two-date recurrence (merge 05 proposal, adopted convention) |
| **Mint participant** | ≥3 voluntary mints, or `mint_day` true ≥1 time | merge 03 definitions |
| **Early adopter** | `documented_launch_entry` true for ≥2 distinct projects on ≥2 distinct UTC dates | merge 05 proposal, adopted convention |
| **Batch / sweep buyer** | `multi_item_purchase` ≥ 1. "Floor sweeper" only with an external listing book (§2 `floor_sweep`) | [OpenSea sweep help] |
| **Completist** | `set_completion` ever_complete or current_complete for a frozen roster (Curio Cards 1–30, plus the alternate including 17b) | [Curio Cards docs] [Curio 17b] |
| **Scene-leaning / artist-focused / platform-focused holder** | `affinity_share` ≥ 0.5 for one tag with ≥3 works (scene, artist or platform respectively). **Platform-spanning** if ≥3 platforms each have ≥1 work | Adopted convention (§4.3) |
| **Returning artist supporter** | `artist_return` ≥ 1 | merge 03 |
| **Community participant** | `community_activity` true. **Recurrent** at ≥2 distinct UTC dates | Nouns DAO README; merge 05 proposal |
| **Cross-collection explorer** | `cross_collection_breadth` ≥ 2 | merge 06 recipe rule |
| **Protocol participant** | Any NFT loan, staking/nesting, delegation or burn-redeem trait > 0 | merge 03 |
| **Scene holders by medium** (photographic-art, AI-art, music, pixel, text, chain-complete holder) | ≥1 currently held work with that scene/storage label and its evidence | merge 04 (existence rule; one work proves presence, not predominance) |
| **Investor** (judgement) | `stated_investment_objective` true | [UBS survey page] [Frieze/Kiaf study] |
| **Connoisseur** (judgement) | `curatorial_selection` true with ≥3 distinct works | [Frieze/Kiaf study] |
| **Steward** (judgement) | `stewardship` record, for example the Centre Pompidou accession of CryptoPunk 110 (2023) | [Pompidou record] |

**Worked check (synthetic, complete coverage).** Wallet X makes 40 voluntary purchases and resells 30 through decoded fills within 7 days, on 12 UTC dates, in 6 collections. Then `short_resale_share_30d` A = 30/30 = 1.0, `flip_share_3d` is at most 1.0 depending on days, so the result is **Flipper** if ≥15 of the 30 were within 3 days, otherwise **Trader**. Overlays: recurrent, cross-collection explorer. Wallet Y makes 40 voluntary purchases over three years with no exits. Its median hold is at least about 1.5 years (open intervals) and `short_resale_share_30d` B = 0/0 is treated as 0 for this test, so the result is **Holder (collector)**. The benchmark line prints resold-within-six-months 0% against ≈60%.

**Not decided by archetypes.** Taste quality, generosity, wealth, sophistication and motive. An archetype word is a summary of counted events.

---

## 4. Behaviour rules with thresholds

### 4.1 Decision order for collect versus trade

1. Build the custody ledger (§6). Remove spam/quarantined receipts, self-transfers and confirmed same-holder moves. Keep wash-review episodes (§4.4) in the gross series and drop them from the adjusted series. Assign archetypes on the **adjusted** series and print both.
2. Mark each exit as `sale_confirmed` (decoded fill paying W), `transfer_only`, `burn`, `escrow/loan/stake` (not an exit) or `unknown`.
3. Compute `holding_interval_days` per lot. ERC-1155 uses FIFO lots, stated in the output.
4. Apply B0 → B1 → B2 → B3 → B4 in that order.
5. Print the thresholds with their sources, both denominators of the 30-day share, and the count of unresolved ages. If changing the unresolved items could move the result across a threshold, print `provisional`.

### 4.2 Thresholds and where they come from (all kept side by side)

| Rule | Threshold | Status | Source |
|---|---|---|---|
| Flipper horizon | 0–3 days; doubling described as the aim (aim not tested) | Published essay band, adopted | [Lea essay], c. 2021. The flipper timeframe was recovered by the hold-vs-flip item; its other details were not re-read (merge 02) |
| Trader horizon | 1–30 days (overlaps the flipper band) | Published essay band, adopted | [Lea essay] |
| Collector horizon | 1 month – 5 years | Published essay band, adopted as ≥30 days | [Lea essay] |
| Short-hold resale pattern | ≥3 sale-confirmed dispositions and ≥50% resold within ≤30 days | Item proposal (hold-vs-flip), adopted as B2 | merge 02 |
| Display bands | ≤3, (3,30], (30,180], >180 days, plus exact elapsed time | Item proposal, adopted for display | merge 02. Six calendar months in the paper is not a measured 180-day boundary |
| Six-month resale benchmark | ≈60% of collectors resold within six months; ≈30% held >1 year; 18.58% >3 years; mean ≈397 days | Published, benchmark only | [CryptoPunks working paper, §3.1 p.12] |
| Never-resold share (token unit) | 55.30% of CryptoPunks never resold after primary; 16.67% resold >5 times | Published, benchmark only | same |
| Recurrence | ≥2 qualifying transactions on distinct UTC dates | Item proposal (collector typologies), adopted | merge 05. Nadini et al. do not establish it |
| Concentration | Top-1 collection ≥73%, top-2 ≥82% (pooled); Ethereum top-1 91%, WAX 70%, categories 59–98% | Published, benchmark only; data 23 Jun 2017 – 27 Apr 2021, Ethereum and WAX, not Base | [Nadini et al., 2021-10-22] |
| Affinity "leaning" | One tag on ≥50% of tagged works, with ≥3 works | Adopted convention, mirrors the 50% structure above; **no published calibration** | this report |
| Episode duration context | More than half of detected wash episodes lasted <10 days (51.67%) | Published, context only | [La Morgia et al.] |
| Rapid near-flat path | <12 hours and ≤5% USD deviation | Published, flagged 0.3% of sales as mildly suspicious | [von Wachter et al.] |
| Holding/positive state | ERC-1155 balance >0; ERC-721 owner equality; Nouns votes >0 | Semantic | [ERC-1155] [ERC-721] |
| Open edition window (BasePaint) | 86,400 s per day | Measured fixture (`epochDuration()`), not a general definition | [BasePaint source] |

No measured holding-period distribution on a public collection was produced by any result. The hold-vs-flip item's attempt to read all BAYC Transfer logs was refused by its provider at more than 10 blocks per request (merge 02). Measuring one is the first calibration task (§9). Until then the adopted bands above are the operative words. They are labelled `adopted_convention`, so a later calibration can replace them without renaming the archetypes.

### 4.3 Taste and recurrence rules

| Rule | Computation | Threshold |
|---|---|---|
| Scene / artist / platform / community / era affinity | Distinct voluntarily acquired works with a sourced tag ÷ works with resolvable tags. Unknown tags are reported in the denominator note | "leaning" ≥0.5 with ≥3 works (adopted) |
| Era mix | `purchase_era` counts per bin (§7). `work_vintage` kept separately | none; tied maxima all reported |
| Purchase activity by year | P_y = distinct (chain, tx) qualified purchases in UTC year y; D_y = distinct purchase dates | none |
| First art purchase | Earliest qualified art purchase with positive consideration | "first observed" if earlier coverage is missing |
| Returning artist | ≥2 releases by the same evidenced artist acquired at different times | semantic |
| Mint-day participation | Paid acquisition date = documented opening date | semantic |
| Primary support | Paid primary mint with reconstructed creator payment | >0 |
| Royalty context | OpenSea policy at purchase time (Operator Filter sunset 2023-08-31, cohort exceptions to 2024-02-29; ERC721-C with Seaport 1.6 from 2024-04-02) next to the actual royalty leg paid | context, no moral label [OpenSea digest 2023-08-18] [OpenSea ERC721-C 2024-04-02] |

### 4.4 Wash and incentive review (keeps gross and adjusted series)

| Signal | Test | Source |
|---|---|---|
| Self-sale | Economic seller = economic buyer in a decoded fill | [La Morgia et al.] |
| Same-token cycle | Strongly connected component of size ≥2 on the token's sale graph, in time order | [von Wachter et al.] [La Morgia et al.] |
| Common funder | Before the first movement, an external source funds ≥2 members or an internal source funds ≥1 other member | [La Morgia et al. §IV-C] |
| Common exit | After the last movement, an external destination receives from ≥2 members or an internal one from ≥1 | same |
| Rapid near-flat path | <12 h and ≤5% USD deviation (needs USD feed; else `untestable`) | [von Wachter et al. §3] |
| Reward-period context | LooksRare trading rewards (95% sellers / 5% buyers from 2022-10-27; discontinued September 2023); Blur Season 2 points (2023-05-01) and bidding rules (2023-02-28) | [LooksRare rewards archive] [LooksRare 2022-10-27] [Blur Season 2] [Blur bidding rules] |

Tiers: **direct** (verified self-sale, or a cycle with direct funding corroboration) and **strong** (a cycle plus one independent cooperation signal) are removed from adjusted totals. **Context** (speed, price repetition, reward period) stays in both series. Published detector outputs are for comparison only: von Wachter et al. flagged 36,385 of 1,779,380 sales (2.04%), USD 149.5m, in 52 collections, January 2018 – 21 November 2021. La Morgia et al. report more than 84% of LooksRare volume to 18 January 2022. Niu et al. report 94.5% for LooksRare and Blur 83,436 / 924,386 trades (9.0%), 222,395.5 / 743,557.1 ETH (29.9%) across 25.1M transactions in four markets, 2022–2023. The windows differ: keep the figures separate and do not average them [von Wachter et al.] [La Morgia et al.] [Niu et al.]. None of these is a probability that a holder did wrong.

---

## 5. Registry of art platforms, contracts and detection rules

**Admission rule.** An entry is *admitted* when (a) the address comes from the platform's own docs/repository or a verified explorer or Sourcify record, and (b) `eth_getCode(address, snapshot)` returned code. Each check used `eth_getCode` plus `eth_call {data: 0x06fdde03}` (`name()`). "reverted" means RPC error 3 (the contract has no `name()`), not missing code. Bytes are runtime code length. Code shows only that a contract is deployed. It does not prove platform affiliation or a historical implementation.

### 5.1 Admitted art platforms and collections

| Platform / contract (unique name) | Chain | Address | Code bytes; `name()` | Detection rule | Address source |
|---|---|---|---|---|---|
| Art Blocks core V0 (projects 0–2) | Eth | `0x059edd72cd353df5106d2b9cc5ab83a52287ac3a` | 24,342; Art Blocks | `tokenIdToProjectId(id)` then `projectDetails(p)` (title, artist). Deployed 2020-11-27 05:59:43 UTC, block 11,338,811; token #0 minted 16:12:02 UTC for 0.035 ETH (`Mint` topic `0x94c792774c59479f7bd68442f3af3691c02123a5aabee8b6f9116d8af8aa6669`; `_value` is the configured price, not `msg.value`) | [Art Blocks core V0 explorer] [Art Blocks contracts README] |
| Art Blocks core V1 (projects 3–373) | Eth | `0xa7d8d9ef8d8ce8992df33d8b8cf4aebabd5bd270` | 24,451; Art Blocks | project = floor(id / 1,000,000). Token 227001019 → project 227 "Kai-Gen"; 371 "JPEG" (Factory), 362 "Erratic" (Playground) | [Art Blocks contracts README] [Art Blocks Factory] [Art Blocks Playground] |
| Art Blocks core V3 (projects 374–493) | Eth | `0x99a9b7c1116f9ceeb1652de04d5969cce509b069` | 23,743; Art Blocks | same; project 489 "Balance" (Presents) | [Art Blocks contracts README] [Art Blocks Presents] |
| Art Blocks core V3.2 (projects 494–504) | Eth | `0xAB0000000000aa06f89B268D604a9c1C41524Ac6` | 20,941; Art Blocks | same; project 494 "Bokeh (murals)" | [Art Blocks contracts README] |
| Art Blocks core V3.2 Flex Onchain (projects 505+) | Eth | `0xab00000000002ade39f58f9d8278a31574ffbe77` | 24,092; Art Blocks | same; project 506 "Quine" (Curated), 505 "Gas Wars" | [Art Blocks contracts README] [Art Blocks Curated] |
| Art Blocks program membership | Eth | — | — | Join (chain, core, project) to the Curated / Factory / Playground / Presents directory. One core can hold several programs, so a one-program-per-address rule fails. Factory and Playground closed in October 2022; Presents was established in November 2022 | [Art Blocks Curated] [Art Blocks Factory] [Art Blocks Playground] [Art Blocks Presents] |
| Art Blocks Engine factory V0 | Base | `0x000000003baa376c3d7b7e757e89b195815d8006` | 11,024; reverted | `EngineContractCreated(address indexed engineContract)`: topic 1 gives the child, then require mints on the child. **No child tested** | [Art Blocks Engine factory Sourcify] |
| Art Blocks set-price minter V5 / holder minter V5 | Eth | `0x0635E2f2926b306356b5B3F5CB6489107796b085` / `0x69f04FDDF0c4c32642B22E68b867282d5074A98a` | 6,032 / 8,691; reverted | Minters, not artwork registries. Used for primary-payment reconstruction | [Art Blocks minter suite] |
| fxhash issuer factory (Ethereum) | Eth | `0x442295de8a31d65026dbc09c29d469f6854f188a` | 7,637; reverted | `ProjectCreated(uint96,address,address)`: topic 2 is the art contract; or `projects(uint96)`. Project 1 → "Genomes" (44-byte clone) | [fxhash Ethereum config] |
| fxhash issuer factory (Base) | Base | `0xf05636d65c7a10df989ec2411d4f3230d3a02f3d` | 7,637; reverted | same; project 1 → "buso". Project IDs are per chain | [fxhash Base config] |
| SuperRare V2 token | Eth | `0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0` | 6,611; SuperRare | Emitter match; `tokenCreator(id)` gives the artist | [SuperRare V2 Sourcify] |
| SuperRare Bazaar (sales) | Eth / Base | `0x6D7c44773C52D396F43c2D511B81aa168E9a7a42` / `0x51c36ffb05e17ed80ee5c02fa83d7677c5613de2` | 14,509 / 8,942 | Sale decoder §6.5 | [SuperRare rare-sdk addresses] |
| Foundation FND token (proxy) | Eth | `0x3b3ee1931dc30c1957379fac9aba94d1c48a5405` | 2,261; Foundation | Emitter match; symbol FND. Site offline since the 2026-04-27 notice, contracts remain | [Foundation token Sourcify] [Foundation notice] |
| Foundation NFTMarket / NFTDropMarket / FETH | Eth | `0xcDA72070E455bb31C7690a170224Ce43623d0B6f` / `0x53F451165Ba6fdbe39A134673d13948261B2334A` / `0x49128CF8ABE9071ee24540a296b5DED3F9D50443` | 2,261 / 2,141 / 2,141 | Sale and drop decoders §6.5 | [Foundation addresses.js] |
| KnownOrigin V3 | Eth | `0xabb3738f04dc2ec20f4ae4462c3d069d02ae045b` | 24,567; KnownOriginDigitalAsset | `getEditionIdOfToken(id)`: token 25129005 → edition 25129000 | [KnownOrigin V3 Sourcify] |
| MakersPlace MakersTokenV2 | Eth | `0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756` | 16,701; MakersTokenV2 | Emitter match. Returns **false** for ERC-721 `supportsInterface`, so inspect logs anyway. Brand link provisional | [MakersPlace Sourcify] |
| Async Art V2 (proxy) | Eth | `0xb6dae651468e9593e4581705a09c10a76ac1e0c8` | 2,240; Async Art | Emitter match; symbol ASYNC-V2 | [Async Art Sourcify] |
| Nifty Gateway drop (one instance) | Eth | `0xe234fe15674d7e98313b2ed2c7bcf723540ab43c` | 9,509; "Neon Future by Steve Aoki x Maciej Kuciara" | This drop only. Each NiftyBuilderInstance must be checked on its own. Nifty Gateway omnibus custody hides purchases until withdrawal | [Nifty Gateway drop Sourcify] |
| Verse Exhibition | Eth | `0xafd2239205bf277925556a55d072c18be5c7db00` | 20,831; Exhibition | ERC-1155 `uri(id)` per work, for example ID 3026427935 | [Verse Exhibition Sourcify] |
| Zora 1155 factory (legacy creator) | Eth and Base | `0x777777c338d93e2c7adf08d102d45ca7cc4ed021` | 209; reverted (`contractName()` = "ZORA 1155 Contract Factory") | `SetupNewContract` topic `0xa45800684f65ae010ceb4385eceaed88dec7f6a6bcbe11f7ffd8bd24dd2653f4`; topic 1 = child. Base fixtures "Lion" and "Moxie" mints | [Zora deployments Ethereum] [Zora deployments Base] |
| Highlight factory | Base | `0x1e67e1632a6a53e0cb37987792cf16fe55df84d0` | 7,030; reverted | Decode deploy call, `predictContractAddress(impl, salt)` must equal the first log emitter ("Black Holes On-chain") | [Highlight Sourcify] |
| Transient Labs ERC721TL / ERC1155TL 4.1.2 implementations | Eth and Base | `0xea573d90cfd624bed1344a7a7eb44785ae1ad540` / `0x079e23352721084561fb241593d16a4e6f548a97` | 20,998 / 20,879; empty string | Clone target equals implementation. **No creator instance tested** | [Transient Labs deployments.json] |
| Manifold creator core | Eth / Base | (per-creator contracts) | — | `supportsInterface(0x28f10a21)` plus verified code, then ExtensionRegistered history. **No positive deployment tested**; 11 non-Manifold controls returned false | [Manifold CreatorCore.sol] |
| Manifold ERC1155 Burn Redeem V5 | Eth and Base | `0xFc29813Beeb3c7395C7A5f8dfC3352491D5ea0E2` | 20,853; reverted | Burn-redeem trait | [Manifold contract addresses] |
| BasePaint | Base | `0xba5e05cb26b78eda3a2f8e3b3814726305dcac83` | 10,398; reverted | ERC-1155, ID = day; `Painted` events for painters | [BasePaint source] |
| Curio Cards wrapper / 17b wrapper | Eth | `0x73DA73EF3a6982109c4d5BDb0dB9dd3E3783f313` / `0x04AfA589E2b933f9463C5639f412b183Ec062505` | 14,904 / 6,587 | Wrappers (2021+). The original 2017 per-card contracts are listed in the docs but **were not code-checked**; normalise originals and wrappers for set completion | [Curio card contracts] |
| CryptoPunks market / CryptopunksData | Eth | `0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB` / `0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2` | 6,969; CRYPTOPUNKS / 9,587; reverted | Native adapter §6.4. Data contract is rendering, not inventory | [CryptoPunks Sourcify] [CryptopunksData source] |
| Autoglyphs, Nouns token, Loot, Terraforms, NegaPunks (Base), The Memes, CryptoCitizens, THREEFACE, BAYC, Based Fellas (Base) | — | see §1.1 | Autoglyphs 6,638; Nouns 17,520; Loot 12,812; Terraforms 22,069; NegaPunks 15,645; The Memes 807; CryptoCitizens 20,665; THREEFACE 22,389; BAYC 16,790; Based Fellas 5,568 | Direct emitter match | links in §1.1 and source list |
| Wrapped CryptoKitties (Nifty Gateway doc address) | Eth | `0x09fE5f0236F0Ea5D930197DCE254d77B04128075` | 9,229; Sourcify name WrappedCK | Wrapper; not an omnibus custody address | merge 02 (A open question 1) |

### 5.2 Legacy and missing contracts: code reported, documentation link still needed (not admitted)

These contracts hold large amounts of 2017–2022 art. The independent review checked their code. No result supplies the platform's own document for them, so they are **candidates**. A profile may use them for discovery and must print "candidate registry entry" against any work attributed through them.

| Candidate | Address | Reported check | Why it matters / rule |
|---|---|---|---|
| CryptoKitties core | `0x06012c8cf97BEaD5deAe237070F9587f8E7A266d` | Transfer logs have **1 topic and 96 bytes of data** (from, to, tokenId all unindexed) (review: tx `0x5421b1ef…3654`) | A wallet-topic filter cannot match it. Use the §6.4 adapter. CryptoKitties is the December 2017 era marker (§7) |
| SuperRare V1 ("SupeRare") | `0x41A322b28D0fF354040e2CbC676F0320d8c8850d` | 6,493 bytes, `name()` "SupeRare"; Transfer has **3 topics and token ID in data** (review) | The ERC-20-shaped test would drop it. Use the §6.4 adapter. Live at the 2018-04-02 SuperRare launch. The SuperRare V2 source references old contracts (merge 01) |
| KnownOrigin earlier token | `0xFBeef911Dc5821886e1dda71586d90eD28174B7d` | 20,475 bytes, "KnownOriginDigitalAsset" (review) | Pre-V3 KnownOrigin works |
| OpenSea Shared Storefront | `0x495f947276749Ce646f68AC8c248420045cb7b5e` | 17,141 bytes, "OpenSea Shared Storefront" (review) | Shared ERC-1155 for lazily minted works. Platform = OpenSea storefront, artist from token metadata only |
| Zora media (first) | `0xabEFBc9fD2F806065b4f3C237d4b59D9A97Bcac7` | 15,214 bytes, "Zora" (review) | 2021-era Zora 1/1s |
| Rarible token | `0xc9154424B823b10579895cCBE442d41b9Abd96Ed` | 2,141 bytes, "Rarible" (review) | Shared Rarible minting |

### 5.3 Platform families with a detection rule but no checked contract

| Family | Detection rule (what must be shown before attribution) | Status |
|---|---|---|
| Zora ERC-721 editions | Official chain-specific deployment record, then the factory, then the edition. Read the sale configuration at the mint block | No address, event signature or cap checked [Zora nft-editions] |
| Zora Coins | ERC-20 on Base, not NFTs: keep them in a separate ledger. 2025-02-21–2025-05-01 reward cohort | [Zora Coins SDK] [Zora rewards] |
| Botto | Official work record for the period, then the deployed collection. Manifold minting is described; BIP-37 proposes Transient Labs | No contract mapping [Botto engine] [Botto BIP-37] |
| Sound | Official release, then the edition contract, then audio | No contract checked [Sound launch] |
| FOTO / TIMEPieces | Official artist/work record plus token provenance | No contract checked [TIME, 2021-10-28] |
| Farcaster mint frames | Transaction linked to an archived cast, then the actual NFT contract | Specification fetch failed; candidate channel only |

### 5.4 Marketplace and settlement contracts (for prices, §6.5)

| Venue | Chain | Address | Code bytes | Address source |
|---|---|---|---|---|
| Wyvern (OpenSea 2018 – mid-2022), v1 | Eth | `0x7Be8076f4EA4A4AD08075C2508e481d6C946D12b` | 19,702; verified name WyvernExchange; `name()` "Project Wyvern Exchange" (review) | Verified explorer source (merge 02); no OpenSea deployment doc found |
| Wyvern v2 | Eth | `0x7f268357A8c2552623316e2562D90e642bB538E5` | 21,740; WyvernExchangeWithBulkCancellations; `name()` "Wyvern Exchange Contract" (review) | same |
| Seaport 1.1 | Eth | `0x00000000006c3852cbEf3e08E8dF289169EdE581` | 24,446 | [Seaport deployments] |
| Seaport 1.2 (candidate) | Eth | `0x00000000000006c7676171937C444f6BDe3D6282` | 23,553; "Seaport" (review) | Needs the Seaport deployments doc entry checked |
| Seaport 1.4 (candidate) | Eth | `0x00000000000001ad428e4906aE43D8F9852d0dD6` | 24,389; "Seaport" (review) | same |
| Seaport 1.5 | Eth and Base | `0x00000000000000ADc04C56Bf30aC9d3c0aAF14dC` | 24,367 | [Seaport deployments] |
| Seaport 1.6 | Eth and Base | `0x0000000000000068F116a894984e2DB1123eB395` | 23,981 | [Seaport deployments] |
| Seaport ConduitController / OpenSea conduit | Eth | `0x00000000F9490004C11Cef243f5400493c00Ad63` / `0x1E0049783F008A0085193E00003D00cd54003c71` | 8,820 / 3,190 | [Seaport deployments]; conduit from Blockscout name only |
| Blur v1 (proxy) / v2 / Blend / Blur Pool | Eth | `0x000000000000Ad05Ccc4F10045630fb830B95127` / `0xb2ecfE4E4D61f8790bbb9DE2D1259B9e2410CEA5` / `0x29469395eAf6f95920E59F858042f0e28D98a20B` / `0x0000000000A39bb272e79075ade125fd351887Ac` | 676 / 792 / 658 / 676 | Verified explorer source only; no Blur deployment doc found |
| LooksRare v1 / v2 | Eth | `0x59728544B08AB483533076417FbBB2fD0B17CE3a` / `0x0000000000E655fAe4d56241588680F86E3b2377` | 16,808 / 22,809 | [LooksRare deployed addresses] |
| X2Y2 | Eth | `0x74312363e45DCaBA76c59ec49a7Aa8A65a67EeD3` | 2,141 | [X2Y2 SDK] |
| GemSwap / GenieSwap aggregators | Eth | `0x83C8F28c26bF6aaca652Df1DbBE0e1b56F8baBa2` / `0x0a267cF51EF038fC00E71801F5a524aec06e4f07` | 17,308 / 14,165 | Verified explorer source only |
| RelayRouter | Base | `0x0729e2a4716d9f7dd17858d5d504426d228697f7` | 7,185 | Sourcify name only |
| WETH | Eth / Base | `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2` / `0x4200000000000000000000000000000000000006` | 3,124 / 2,041 | [Base contracts docs] |

---

## 6. Recipe: reading one wallet's full NFT history without paid keys

General provider limits are in the D.S.I goal-2 report [Goal 2 report] (measured 4–5 December 2026), which already recorded that old PublicNode history was refused. This section adds only what is specific to NFTs: the wallet-topic log scan, its routes and their cost, legacy adapters, metadata, and sale prices.

**Status, stated plainly.** No result and no measurement for this report completed an end-to-end, reconciled scan of any wallet's full history. The closest attempts: the recipe item paged Blockscout for the Nouns DAO executor and hit intermittent HTTP 500 (merge 06); this report started a Tenderly scan of the same executor and could not finish it (§6.2). So "reads a wallet without paid keys" is **shown possible per request and not shown complete end to end**. §9 lists it as unverified.

### 6.1 Measured keyless routes for the wallet-topic request (2026-12-18, about 23:30–23:45 UTC)

Request shape, exactly as step 3 below uses it, with W = the Nouns DAO executor `0x0BC3807Ec262cB779b38D65b38158acC3bfedE10` (published by the project [Nouns protocol addresses]), and no `address` field:

```json
{"jsonrpc":"2.0","id":1,"method":"eth_getLogs","params":[{"fromBlock":"0x…","toBlock":"0x…",
 "topics":["0xddf252ad1be2c89b69c2b068fc378daa952ba7f163c4a11628f55a4df523b3ef",null,
           "0x0000000000000000000000000bc3807ec262cb779b38d65b38158acc3bfede10"]}]}
```

| Endpoint | Answer (measured) | Use |
|---|---|---|
| `https://mainnet.gateway.tenderly.co` | Wider ranges refused with "Block range too large: **maximum 1500 blocks** without an access key". The review got 1 log for 20,867,000–20,867,999 (review) | **Primary Ethereum route.** Windows ≤1,500 blocks |
| `https://base.gateway.tenderly.co` | Blocks 5,000,000–5,009,999: `result: []` (answered). 20,000 blocks: "**maximum 10000 blocks** without an access key" | **Primary Base route.** Windows ≤10,000 blocks |
| `https://eth.api.pocket.network` | One 2,817-block window answered `[]`; other calls refused with different caps: "narrow your filter: **1000**", "maximum **50000**", "max block range **100000**" | Fallback only; caps vary between backends behind one URL, so use ≤1,000 blocks and re-split on error |
| `https://base.api.pocket.network` | 10,000 blocks: "missing required field 'address'"; 20,000 blocks: `[]`; 1,000,000: "max block range 100000" | Unreliable for wallet-topic scans; cross-check only |
| `https://ethereum-rpc.publicnode.com`, `https://ethereum.publicnode.com`, `https://base-rpc.publicnode.com` | Old blocks: "**Archive requests require a personal token**". Recent blocks without `address`: -32701 "Please specify an address" (review) | **Do not use for discovery** |
| `https://mainnet.base.org` | -32011 "request limit reached" | Not for scans |
| `https://eth.drpc.org`, `https://base.drpc.org` | "ranges over **100** blocks are not supported on free plan" | Too small for full history |
| `https://1rpc.io/eth`, `https://1rpc.io/base` | "limited to 0 - **50** blocks range" | Too small |
| `https://cloudflare-eth.com` | "Max range: **800**", then rate-limited | Too small and throttled |
| `https://rpc.ankr.com/eth` | "must authenticate … API key" | Needs a (free) key: not keyless |
| `https://eth.llamarpc.com`, `https://base.llamarpc.com` | HTTP error 525 | Unavailable |
| Blockscout `eth.blockscout.com/api/v2/addresses/{W}/token-transfers?type=ERC-721%2CERC-1155` | First page HTTP 200, 50 rows; continuation worked; traversal hit intermittent HTTP 500 (merge 06); the review got HTTP 500 on the first page | Discovery seed only; never proof of completeness |
| Blockscout Base `base.blockscout.com` / central `api.blockscout.com/8453` | HTTP 403 Cloudflare / HTTP 402 "Proceed with API key or make a X402 payment" (merge 06, review) | **No keyless Base indexer found** |
| Etherscan V2 `tokennfttx` / `token1155tx` | Needs a free key; Ethereum "Free tier available", Base "**Paid tier only**" (merge 06) | Outside the keyless baseline |

### 6.2 Request budget and what a full scan costs

Three filters per window cover all directions of ERC-721, ERC-1155 and ERC-2309 (topic 0 given as an OR-list):

| Filter | Topics | Catches |
|---|---|---|
| F1 | `[[Transfer, TransferSingle, TransferBatch, ConsecutiveTransfer], W]` | ERC-721 out; ERC-1155 where W is operator (discard unless from/to = W) |
| F2 | `[[Transfer, TransferSingle, TransferBatch, ConsecutiveTransfer], null, W]` | ERC-721 in; ERC-1155 out; ERC-2309 out |
| F3 | `[[TransferSingle, TransferBatch, ConsecutiveTransfer], null, null, W]` | ERC-1155 in; ERC-2309 in |

The OR-list form follows the standard `eth_getLogs` topic semantics. This report measured only the single-topic-0 form on these routes, so if a route rejects OR-lists, use six single-topic filters (doubling the count below).

| Chain | Blocks to scan | Window | Windows | Requests (×3 filters) |
|---|---|---|---|---|
| Ethereum, genesis to snapshot block 26,660,188 (upper bound) | 26,660,188 | 1,500 | 17,774 | 53,322 |
| Ethereum, 2017 onward (review estimate of about 22.75M blocks) | ≈22,750,000 | 1,500 | ≈15,200 | ≈45,600 |
| Base, genesis to snapshot block 72,210,372 | 72,210,372 | 10,000 | 7,222 | 21,666 |
| Ethereum for a wallet first funded at block B | 26,660,188 − B | 1,500 | (26,660,188 − B) / 1,500 | ×3 |

Start each chain at the wallet's first transaction where known, to cut the count. Without a keyless indexer, the first-activity block has to be found from a Blockscout first page (Ethereum) or by scanning.

**Measured throughput.** A scan of 300,000 Ethereum blocks (200 windows × 3 = 600 requests, concurrency 16) against Tenderly for the Nouns executor did not finish within 120 seconds, so the effective rate was **under 5 requests per second**. Then the measuring machine's network bridge failed, so no exact rate was obtained. At ≤5 requests/s a full Ethereum scan takes **≥3 hours** (53,322 / 5 ≈ 10,700 s) and Base **≥72 minutes**. Plan for hours per wallet, checkpoint each window, and resume.

### 6.3 Steps

1. **Consent and scope first** (§8). Record account(s), chains, purpose, audience and withdrawal route before any address-specific request.
2. **Pin snapshots.** For each chain, `eth_getBlockByNumber(["finalized", false])`. Record number, hash and timestamp, and use that literal block for every later state read, never `latest`.
3. **Discover.** For each window `[a, a+N−1]` (N = 1,500 Ethereum / 10,000 Base on Tenderly) send F1, F2 and F3. On any error, split the window and retry, then try the Pocket fallback at ≤1,000 blocks. Record each window × filter as `ok(n logs)` or `failed(error)` in a coverage ledger. A failed window is a gap, never zero activity. Do **not** add an emitter allowlist at this stage, because unknown contracts must be found.
4. **Classify each log by shape.** Transfer with 4 topics = ERC-721 (ID in topic 3). With 3 topics and a 32-byte data word, it is ERC-20 **or** SuperRare V1 style: keep it if the emitter is in the §6.4 legacy list or `supportsInterface(0x80ac58cd)` is true at the snapshot; otherwise drop it as fungible. TransferSingle/Batch: topic 1 operator, 2 from, 3 to; data holds (id, value) or paired arrays, and the array lengths must match. ConsecutiveTransfer(fromTokenId indexed, toTokenId, from indexed, to indexed): expand the inclusive ID range.
5. **Run the legacy adapters** (§6.4). They are not reachable by wallet-topic filters.
6. **Normalise.** Deduplicate by (chain, block hash, tx hash, log index, batch position). Sort by block, tx index, log index, batch position. Net out self-transfers. Treat zero `from` as mint and zero `to` as burn. Zero-quantity ERC-1155 events change nothing. Keep ERC-721 constructor allocations without logs as a known gap.
7. **Reconcile.** At the snapshot: `ownerOf(id)` for every ERC-721 ID the ledger says is held, `balanceOf(W)` per ERC-721 contract, and `balanceOf(W, id)` or `balanceOfBatch` per ERC-1155 ID. Record a mismatch as `irreconcilable`. A revert is not zero. `history_completeness = complete_in_scope` only with zero failed windows, all adapters run, and every reconciliation matched.
8. **Metadata and media** (§6.6). **Sales and prices** (§6.5). **Custody context**: delegate.xyz, NFTfi, Moonbirds nesting, Blend liens and escrow.
9. **Publish** the coverage ledger summary (windows ok/failed per chain and filter), adapters run, reconciliation counts, and the §8 blind-spot block.

**Fixture for a later complete run.** The Nouns DAO executor on Ethereum (4,721 bytes of code; Blockscout first pages show LilNoun, XNouns, Nouns Vision Glasses, Builder and Public Nouns among its tokens, and a transfer cursor down to block 18,046,110) (merge 06). A run is complete when steps 3–7 pass for it. **Not yet done** (§9).

### 6.4 Legacy adapters (pre-standard and non-standard contracts)

| Contract | Event layout | Adapter |
|---|---|---|
| CryptoPunks market `0xb47e…BBB` | `Assign(address indexed to, uint256 punkIndex)`; `PunkTransfer(address indexed from, address indexed to, uint256 punkIndex)`; `PunkBought(uint256 indexed punkIndex, uint256 value, address indexed from, address indexed to)`. Its generic `Transfer` carries quantity 1, not an ID | Filter by address plus W in the indexed positions. In `acceptBidForPunk` the bid is cleared before the event, so `to`/`value` can be zero: pair it with the preceding Transfer in log order. Reconcile `punkIndexToAddress(i)`. In Ethereum blocks 26,650,368–26,660,188 (`0x196a700`–`0x196cd5c`), `PunkBought` returned 4 logs, which shows the event layout is still emitted (merge 05). Per-sale amounts are withheld (§8) |
| CryptoKitties core `0x06012c…266d` (candidate, §5.2) | `Transfer(address from, address to, uint256 tokenId)` with **no indexed arguments** (1 topic, 96 data bytes) (review) | Scan by address and topic 0 only, decode the data, keep logs with from or to = W. This is an all-collection scan of the contract: tens of thousands of windows on its own unless an indexer seed narrows it. Mark it `gap` if not run |
| SuperRare V1 `0x41A3…850d` (candidate) | Transfer with 3 topics, token ID in data (review) | Wallet-topic filter catches it. Keep it despite the ERC-20 shape because the emitter is on this list |
| Curio Cards originals (2017) | Per-card contracts listed in the docs (not code-checked here) | Address-filtered scan; normalise to the wrapper IDs for set completion [Curio card contracts] |
| Wrapped CryptoKitties `0x09fE…8075` and other wrappers | ERC-721 | Link the wrap to the underlying deposit; count one asset |
| ERC-721A / ERC-2309 batch mints | ConsecutiveTransfer `0xdeaa91b6123d068f5821d0fb0678463d1a8a6079fe8af5de3ce5e896dcf9133d` (review) | Included in F1–F3 |

### 6.5 Sale prices across marketplaces

Rules for every venue: match the fill to the exact NFT (contract, ID, quantity) and to W's role. Sum consideration per currency (0 = ETH, else the ERC-20). Keep fees, royalties and bundle totals separate. Never divide a bundle evenly. `tx.value` is not a price: on Base an aggregator purchase had 34,060,000,000,000,000 wei of `tx.value` left unexplained by the decoded order (merge 02).

| Venue (years) | Event and full topic 0 | Price field rule |
|---|---|---|
| Seaport 1.1–1.6 (2022→) | `OrderFulfilled(bytes32,address indexed offerer,address indexed zone,address recipient,SpentItem[] offer,ReceivedItem[] consideration)` `0x9d9af8e38d66c62e2c12f0225249fd9d721c54b83f48d9352c97c6cacdcb6f31` | NFT in `offer`: price = sum of `consideration` amounts of the payment item type (0 native, 1 ERC-20), including fee and royalty legs. NFT in `consideration` (accepted bid): price = the fungible `offer`. Reconcile matched orders [Seaport events] |
| Wyvern v1/v2 (OpenSea 2018 – mid-2022) | `OrdersMatched(bytes32 buyHash, bytes32 sellHash, address indexed maker, address indexed taker, uint256 price, bytes32 indexed metadata)` `0xc4109843e0b7d514e4c093114b863f8e7d8d9a458c372cd51bfe526b588006c9` (review) | 4 topics; `price` is the **third data word**, in the order's payment token (zero = ETH). The NFT leg is the Transfer in the same tx. The review counted 223 logs on Wyvern v1 in Ethereum blocks 13,000,000–13,000,020; the first had price 130,000,000,000,000,000 wei (review) |
| Blur v1 (2022–2023) | `OrdersMatched(address indexed maker, address indexed taker, Order sell, bytes32 sellHash, Order buy, bytes32 buyHash)` `0x61cbb2a3dee0b6064c2e681aadd61677fb4ef319f0b547508d495626f5a62f64` | `sell.price` and `sell.paymentToken` (zero = ETH, or Blur Pool). Use verified named fields |
| Blur v2 | `Execution721Packed(bytes32,uint256,uint256)` `0x1d5e12b51dee5e4d34434576c3fb99714a85f57b0fd546ada4b0bddd736d12b2` (review). `Execution721TakerFeePacked` (0x0fcf17fa…81ab), `Execution721MakerFeePacked` (0x7dc5c069…686e) and the full `Execution` (0xf2f66294…c559): **only prefix/suffix known**; derive the topic from the verified Blur v2 ABI | `collectionPriceSide`: bits 248–255 side (0 = listing bought, 1 = bid accepted), bits 160–247 price in wei, low 160 bits collection. `tokenIdListingIndexTrader`: ID = value >> 168, low 160 bits trader |
| Blend (Blur lending) | `BuyLocked(uint256,address,address,address,uint256)` `0x7ffb5bd9cdc79a6f9bc6e00c82f43836e0afbb204d47972001f6e853764a8ef1` (review); `LoanOfferTaken` (0x06a333c2…1255) and `Seize` (0xb71caf41…75de) prefix/suffix only | BuyLocked has no price: pair it with the Blur sale and `LoanOfferTaken.loanAmount`; don't add the loan to the price. Seize = lender takes the NFT, no purchase price |
| LooksRare v1 (2022) | `TakerBid` (buys listing) 0x95fb6205…f2be, `TakerAsk` (accepts bid) 0x68cd251d…1330: prefix/suffix only; derive from the v1 ABI | `price` field [LooksRare v1 source] |
| LooksRare v2 | Event names from the v2 interface | Sum `feeAmounts[0..2]` (proceeds, creator, protocol) [LooksRare v2 interface] |
| X2Y2 | `EvInventory` `0x3cbb63f144840e5b1b0a38a7c19211d2e89de4d7c5faf8b2d3c1776c302d1d33` | `item.price` with `currency`, checked against the actual payment [X2Y2 SDK] |
| SuperRare Bazaar | `Sold` (0x6f9e7bc8…2472), `AcceptOffer` (0x97c3d206…3f7b), `AuctionSettled` (0xef4e2262…f086): prefix/suffix only; derive from [SuperRare Bazaar ABI] | `_amount` and `_currencyAddress` (zero = ETH). In one sampled sale, buyer `tx.value` was 1.03 × `_amount`, implying a 3% buyer-side fee on top (merge 02). That is one sample, not a rule |
| Foundation NFTMarket | `ReserveAuctionFinalized(uint256,address,address,uint256,uint256,uint256)` `0x2edb0e99c6ac35be6731dab554c1d1fa1b7beb675090dbb09fb14e615aca1c4a` (review); `BuyPriceAccepted` (0xd28c0a7d…9930) and `OfferAccepted` (0x1cb8adb3…744b): prefix/suffix only | Price = totalFees + creatorRev + sellerRev (inferred from source, not validated live) [Foundation market source] |
| Foundation drops | `MintFromFixedPriceDrop(nftContract, buyer, firstTokenId, count, totalFees, creatorRev)` | Match minted range and buyer [Foundation drop source] |
| Art Blocks primary | `Mint` (topic in §5.1); `_value` is the configured price | Check `tx.value` separately |
| CryptoPunks | `PunkBought.value` (`buyPunk` uses `msg.value`; accepted bid needs pairing) | §6.4 |

Where only a prefix and suffix are printed, the full topic was not available in the results, and this report could not recompute it. Recompute it as keccak-256 of the canonical signature from the venue's verified ABI before filtering.

**Observed venue activity (counts only).** Seaport 1.6 on Ethereum, blocks 26,660,215–26,660,265: 201 `OrderFulfilled` logs in 78 transactions. In the decoded fills, consideration summed exactly to `tx.value` and the OpenSea fee leg was 1.000%. SuperRare Bazaar on Ethereum, blocks 26,651,268–26,660,268: 127 logs, including `Sold` 22 and `AuctionSettled` 5. Blur v1/v2, X2Y2 and LooksRare v2 had 0 logs in 26,651,267–26,660,267 (merge 02). Transaction hashes and amounts of these fills are withheld because the parties are unidentified individuals (§8). Zero recent activity says nothing about 2021–2023.

**Currency.** Prices stay in raw base units per currency. No keyless dated ETH/USD source was evaluated, so USD-based rules output `untestable`.

### 6.6 Metadata and images

- Read `tokenURI(id)` (ERC-721) or `uri(id)` (ERC-1155) at the snapshot block. In ERC-1155 `{id}`, substitute 64 lowercase hex digits without `0x`. Some deployments use a decimal route; BasePaint's served route is `/api/art/1`.
- Retrieve JSON and media separately. Record raw URI, read block, retrieval time, HTTP status, MIME type and SHA-256. On IPFS, try at least two gateways: for BAYC #0 `ipfs.io` returned 403 and Pinata 200; for Based Fellas #0 `ipfs.io` returned 403 and Pinata timed out after 25 s (merge 01). Retrieval failure is not evidence of non-art.
- Art Blocks metadata keeps traits in `features`, not `attributes` (Squiggle #0 has nine). Generic readers must not read a missing `attributes` as no traits [Art Blocks features].
- Decode `data:` URIs as inert text. Never execute token HTML/JS in a wallet session, follow embedded links, or load active SVG from unknown issuers.
- Current metadata is not historical metadata. Art Blocks `projectDetails(0)` returned 960 bytes at the snapshot and 512 bytes at the mint block (merge 04).

---

## 7. Era timeline

**Reporting bins** (UTC, lower bound inclusive, upper exclusive). Each acquisition gets a `purchase_era` and each work a `work_vintage`, separately. The bins are an editorial calendar for comparable reporting, not discovered boom or crash points (merge 04, era item).

| Key | Interval | Label |
|---|---|---|
| `2017_experiments` | 2017-01-01 – 2018-01-01 | Historic collectibles and experiments |
| `2018_2019_infrastructure` | 2018-01-01 – 2020-01-01 | Early crypto-art infrastructure |
| `2020_generative_minting` | 2020-01-01 – 2021-01-01 | Generative minting infrastructure |
| `2021_expansion` | 2021-01-01 – 2022-01-01 | Auction and marketplace expansion |
| `2022_reversal` | 2022-01-01 – 2023-01-01 | Volatile marketplace contraction |
| `2023_base_royalties` | 2023-01-01 – 2024-01-01 | Base expansion and royalty transition |
| `2024_mixed_markets` | 2024-01-01 – 2025-01-01 | Changing costs and uneven markets |
| `2025_format_divergence` | 2025-01-01 – 2026-01-01 | NFT and media-coin divergence |
| `2026_continuity` | 2026-01-01 – 2027-01-01, clipped at 2026-12-18 | Platform continuity and closures (partial year) |

**Dated markers.**

| Date | Marker | Source |
|---|---|---|
| June 2017; 2017-06-22 19:40:00 UTC | CryptoPunks released; market contract deployed at block 3,914,495 | [CryptoPunks site]; deployment (merge 04) |
| 2017-12-01 / 2017-12-02 – 2018-01-15 | CryptoKitties growth, peak 10 Dec, retreat after 15 Jan. The figure divides at 1 Dec and the prose says growth from 2 Dec: both kept | [CryptoKitties paper, 2021-03-03] |
| 2018-01-24; 2018-06-17 | ERC-721 and ERC-1155 created (document dates, not adoption) | [ERC-721] [ERC-1155] |
| 2018-04-02 | SuperRare launch (V1 contract era, §5.2) | [SuperRare turns two] |
| 2019; 2019-04-05 21:13:34 UTC | Autoglyphs (year from the project); deployment block 7,510,386 | [Autoglyphs page]; (merge 04) |
| 2020-11-27 | Art Blocks core V0 deployed 05:59:43 UTC; Chromie Squiggle #0 minted 16:12:02 UTC | [Squiggle page]; (merge 04) |
| 2021-03-11 | Christie's sale of Beeple's *Everydays: The First 5000 Days*, USD 69,346,250 including premium | [Christie's Beeple] |
| 2021-06-11 | Fidenza essay | [Fidenza essay, 2021-06-11] |
| 2021-08-08 / 08-18 / 08-27 | Nouns token, CryptopunksData and Loot deployed | (merge 04) |
| 2021-10-20 | fxhash Tezos generative-token description | [fxhash about] |
| 2021-10-28 | TIMEPieces × FOTO photography collaboration | [TIME, 2021-10-28] |
| 2021-12-17 | Terraforms deployed | (merge 04) |
| 2022-02-13 → 2022-03-13 | Weekly marketplace value USD 3.9bn → USD 964m; recovery mid-April | [Chainalysis 2022] |
| Aug 2022 | 3FACE (date from marketplace page, not revalidated) | [3FACE collection] |
| 2022-10-27 | LooksRare 95%/5% reward split | [LooksRare 2022-10-27] |
| 2023-02-28; 2023-05-01 | Blur bidding rules; Blur Season 2 | [Blur bidding rules] [Blur Season 2] |
| 2023 | CryptoPunk 110 gifted to the Centre Pompidou | [Pompidou record] |
| 2023-08-09 | Base opens to the public; Onchain Summer | [Base launch] |
| 2023-08-31 (exceptions to 2024-02-29) | OpenSea Operator Filter sunset, optional creator fees | [OpenSea digest 2023-08-18] |
| September 2023 | LooksRare trading rewards discontinued | [LooksRare rewards archive] |
| 2023-12-05 | OpenSea API V1 shutdown (reported by the recipe item; changelog replay blocked) | [OpenSea changelog] |
| 2024-03-13 | Dencun (epoch 269,568, 13:55 UTC) | [Dencun] |
| 2024-04-02 | OpenSea ERC721-C with Seaport 1.6 | [OpenSea ERC721-C 2024-04-02] |
| 2024 (year) | Trading volume −19%, sales count −18% vs 2023 | [DappRadar 2024] |
| 2025-01-07 | Botto Period 9 remixing | [Botto engine] |
| 2025-02-21 – 2025-05-01 | Zora coin reward cohort (ERC-20 on Base) | [Zora rewards] |
| 2025-08-06 | Art Blocks 500 announced (2020–2025 set) | [Art Blocks 500] |
| 2025-12-15 01:53:49 UTC | NegaPunks deployed on Base | (merge 04) |
| 2026-01-16 | Sound shutdown announced | [Sound shutdown] |
| 2026-03-04 | SuperRare Liquid Editions (ERC-20 art, kept out of NFT counts) | [Liquid Editions] |
| 2026-04-27 | Foundation will not resume; gateway promised to 2027-04-27 | [Foundation notice] |
| 2026-08-18 / 2026-09-30 | Alchemy NFT method retirement notice / sunset | [Alchemy notice] |
| 2026-10-26 | ERC-8495 metadata draft created | [ERC-8495 draft] |
| 2026-12-18 | Evidence cutoff | snapshots above |

No result established the first photography, AI or music NFT date, nor a Farcaster/Base mint-era boundary.

---

## 8. Blind spots and ethical limits

### 8.1 Blind spots every profile must print

Print this block verbatim, filled in:

> **Not observed:** (1) the same address on other EVM networks: Zora Network, Arbitrum, Optimism, Polygon and others. The registry's own factories are deployed beyond Ethereum/Base (the Zora 1155 factory address string is the same across chains); (2) Tezos (example: over 1.2 million generative works collected on fxhash in under a year, reported 2022-11-22 [Tezos Spotlight]); (3) Solana (750+ artwork claims at Artists in Residence, Miami Beach, 6–10 Dec 2023 [Solana AIR]); (4) Bitcoin Ordinals (TwelveFold, 300 pieces, March 2023 [TwelveFold]); (5) other accounts of the same holder unless separately consented; (6) custodial and omnibus holdings (Nifty Gateway, exchanges) until withdrawal; (7) offchain and private sales, unsold listings and bids; (8) windows that failed in the coverage ledger: [list]; (9) legacy adapters not run: [list]; (10) media that could not be retrieved: [n of N]; (11) unpriced fills: [n]. **None of these means the holder did not collect there.**

Other distortions: gifts and spam look like acquisitions. Wrappers, bridges, escrow, staking, loans and delegation look like exits. Bundles hide unit prices. Mutable metadata hides what a buyer saw. Lazy-minted works (OpenSea Shared Storefront) appear only at first transfer.

### 8.2 Ethical limits (gates, not findings)

| Gate | Rule | Source |
|---|---|---|
| Consent | Documented, specific, informed, affirmative and withdrawable, captured before any address-specific request. Separate opt-ins for private analysis, publication and address disclosure. Linking another wallet needs new consent plus control proof (ERC-4361 signature, or ERC-1271 `isValidSignature` returning `0x1626ba7e` for contract accounts) | [GDPR] [EDPB consent] [ERC-4361] [ERC-1271] |
| Personal data | Treat an address and its history as personal data when a person is identifiable or reasonably linkable | [GDPR] Recitals 26, 30; [Breyer] (analogy only) |
| No identity enrichment | No reverse identification, ENS/social joins for identity, naming private persons, or disclosing counterparties. Public examples are limited to institutions/DAOs that publish their address and to collections and contracts. **This is why fill hashes and amounts of unidentified accounts are withheld here** | [ACM Code] [NYDFS] |
| No wealth | No net worth, "whale" label, portfolio value or exact prices in a released profile. Prices are used privately to verify trades | [CCPA] |
| No location or sensitive traits | No home, time zone or movements inferred from timestamps. No health, religion, politics, sexuality or ethnicity, including from a work's subject matter | [GDPR] Art. 9; [CCPA] |
| No motive from behaviour | Archetypes describe counted events. Ownership is not taste, attendance, listening, voting or authorship | merges 03–06 |
| Wash flags | Review tiers, never an accusation; keep gross and adjusted series | [La Morgia et al.] |
| Accuracy and correction | Every label carries evidence, date and method; provide a correction route | [ACM Code] |
| Withdrawal | Stop processing; delete or anonymise offchain profile data; keep nothing onchain | [GDPR] Arts. 7, 17; [EDPB blockchain guidelines] (final, 7 July 2026) |
| Copying art | Link works; don't reproduce them without a licence | [Copyright Office FAQ] |

---

## 9. What nobody could verify

- **End-to-end keyless history.** No complete, reconciled scan of any wallet exists. This report's Tenderly scan of the Nouns DAO executor stopped when the measuring machine lost network access. The Blockscout traversal hit HTTP 500. No keyless Base indexer worked (HTTP 403 / 402). The request budget in §6.2 is arithmetic from measured caps, not a completed run. Whether Tenderly accepts OR-listed topic 0 was not tested.
- **Calibrated behaviour cutoffs.** No holding-period, resale-share, recurrence or affinity distribution was measured on any public collection. The hold-vs-flip item's BAYC log read was refused at more than 10 blocks per request. The adopted bands in §4 are sourced (Lea essay; hold-vs-flip proposal; collector-typology proposal) but not calibrated for art. The Lea essay and the CryptoPunks working paper returned HTTP 403 to the independent review; the hold-vs-flip item recovered the flipper band and the paper passage.
- **Prices before Seaport.** The Wyvern event layout and addresses come from verified explorer source names and the independent review, not from an OpenSea deployment document. Seaport 1.2 and 1.4 addresses come from the review only. Several venue topics are known only by prefix and suffix (§6.5).
- **Legacy contracts.** CryptoKitties, SuperRare V1, the earlier KnownOrigin token, OpenSea Shared Storefront, Zora media and Rarible have reported code checks but no platform-document link (§5.2). Curio Cards' 2017 originals were not code-checked. No CryptoKitties full-contract scan cost was measured.
- **Platform children.** No Art Blocks Engine child, Manifold creator contract or Transient Labs creator clone was tested. No contract was checked for Zora ERC-721 editions, Botto, Sound, FOTO/TIMEPieces or Farcaster mints.
- **Scenes.** 3D/rendered, illustration, painting, glitch and animation/time-based have no sourced public example in the results. Photography, AI and audio have one document each and no contract.
- **USD, listings and price series.** No keyless dated ETH/USD feed, historical listing book or collection price series was evaluated. `floor_sweep`, `retained_through_decline` and `wash_rapid_near_flat` therefore output null or `untestable`.
- **Spam accuracy.** No labelled corpus exists, so precision and recall are unknown.
- **Conflicts kept, not resolved.** Based Fellas "10,000" vs `MAX_SUPPLY` 9,999 (9,998 minted). Bright Moments "10,000" vs CryptoCitizens `totalSupply` 8,000. Botto 1,050 vs 512 fragments. CryptoKitties onset 1 vs 2 December 2017. LooksRare wash share >84% vs 94.5%. The 942 self-transfer events in La Morgia et al. are not limited to LooksRare. Art Blocks Factory/Playground closing in October 2022 vs Presents established in November 2022. Nifty Gateway custody: a documented `WrappedCK` address vs an explorer-suggested `0xE052113bd7D7700d623414a0a4585BCaE754E9d5` with no code.
- **Flagged sources.** The merges report that unidentified sources failed later re-reads (8 for hold-vs-flip, 8 for wash-farming, 20 for communities, 1 for visual vocabulary, 13 for wallet history, 1 for blind spots, 10 for ethics, 1 for eras, and five behaviour, one generative and three 1/1 sources). Claims from those items are kept with their item attribution.
- **Etherscan V2 limits** (3 calls/s, 100,000/day, 10,000-row warning), **OpenSea V2 account events** and the 2023-12-05 OpenSea V1 date are item-reported. The documentation returned HTTP 403 on replay.

---

## Sources

[Goal 2 report]: https://github.com/Identity-md/research/blob/b26305dd1dfbf89a90118812f09fdbabb73a8c6e/jobs/d6e3aaf9-b4e8-49c1-9722-aa74c6e1a8a2/files/artifacts/goal/writeup/report.md
[ERC-721]: https://eips.ethereum.org/EIPS/eip-721
[ERC-1155]: https://eips.ethereum.org/EIPS/eip-1155
[ERC-5192]: https://eips.ethereum.org/EIPS/eip-5192
[ERC-5643]: https://eips.ethereum.org/EIPS/eip-5643
[ERC-4361]: https://eips.ethereum.org/EIPS/eip-4361
[ERC-1271]: https://eips.ethereum.org/EIPS/eip-1271
[ERC-8495 draft]: https://raw.githubusercontent.com/ethereum/ERCs/52c82d21ff407085eb2c626d3183d2feed502d5e/ERCS/erc-8495.md
[CryptoPunks site]: https://www.cryptopunks.app/
[OpenSea PFP definition, 2023-04-13]: https://learn.opensea.io/learn/nft/what-are-profile-picture-nfts
[OpenSea PFP discovery]: https://opensea.io/discover/pfps
[NFT Price Floor PFP category]: https://nftpricefloor.com/categories/pfp
[Based Fellas page]: https://opensea.io/collection/based-fellas/overview
[Art Blocks storage]: https://docs.artblocks.io/protocol/on-chain-storage/
[Art Blocks features]: https://docs.artblocks.io/legacy/features-script/
[Squiggle page]: https://www.artblocks.io/collection/chromie-squiggle-by-snowfro
[Fidenza essay, 2021-06-11]: https://www.tylerxhobbs.com/words/fidenza
[fxhash Ethereum config]: https://raw.githubusercontent.com/fxhash/fxhash-package/8130189f1fdcc28656bc27302dbdac2a24e49b61/packages/config/src/contracts/eth.ts
[fxhash Base config]: https://raw.githubusercontent.com/fxhash/fxhash-package/8130189f1fdcc28656bc27302dbdac2a24e49b61/packages/config/src/contracts/base.ts
[fxhash about]: https://raw.githubusercontent.com/fxhash/fxhash-website/3e1c567ed21c682b21ba6a43b78706d3feef2896/src/articles/about-fxhash.md
[Verse generative docs]: https://docs.verse.works/projects/generative-verse/
[Autoglyphs page]: https://www.larvalabs.com/autoglyphs
[Autoglyphs source]: https://sourcify.dev/server/v2/contract/1/0xd4e4078ca3495DE5B1d4dB434BEbc5a986197782?fields=all
[Loot project]: https://www.lootproject.com/
[Loot source]: https://sourcify.dev/server/v2/contract/1/0xFF9C1b15B16263C61d017ee9F65C50e4AE0113D7?fields=all
[Terraforms source]: https://sourcify.dev/server/v2/contract/1/0x4E1f41613c9084FdB9E34E11fAE9412427480e56?fields=all
[CryptopunksData source]: https://sourcify.dev/server/v2/contract/1/0x16F5A35647D6F03D5D3da7b35409D65ba03aF3B2?fields=all
[CryptoPunks Sourcify]: https://sourcify.dev/server/v2/contract/1/0xb47e3cd837dDF8e4c57F05d70Ab865de6e193BBB?fields=all
[Nouns README]: https://raw.githubusercontent.com/nounsDAO/nouns-monorepo/2213eea1c15f331f786784c2621d53bdecf907e2/packages/nouns-contracts/README.md
[Nouns protocol addresses]: https://nouns.center/dev/nouns-protocol
[NegaPunks source]: https://sourcify.dev/server/v2/contract/8453/0xec2C2f7217b51dEFD9eb95cc1EC9B24e9eb8535F?fields=all
[BasePaint source]: https://basescan.org/address/0xba5e05cb26b78eda3a2f8e3b3814726305dcac83#code
[BasePaint site]: https://basepaint.xyz/
[3FACE collection]: https://opensea.io/collection/3face-by-ian-cheng
[3FACE explorer]: https://etherscan.io/address/0xd20969460645add745f3f490d0f7aee1be60b741
[Bright Moments]: https://www.brightmoments.io
[CryptoCitizens docs]: https://docs.brightmoments.io/cryptocitizens
[The Memes explorer]: https://etherscan.io/address/0x33fd426905f149f8376e227d0c9d3340aad17af1
[Meme 589 JSON]: https://arweave.net/sfcsX9tCuNG3ApY0BRfo1EX9e1fsv8kit59_Mw9j0iY
[TIME, 2021-10-28]: https://time.com/6111415/timepieces-joins-forces-with-foto/
[Botto engine]: https://docs.botto.com/details/bottos-art-engine
[Botto BIP-37]: https://forum.botto.com/d/62-bip-37-period-standardization
[Sound launch]: https://paragraph.com/%40soundxyz/sound-xyz-music-without-the-middleman
[Sound shutdown]: https://paragraph.com/%40soundxyz/sunsetting-sound
[SuperRare help]: https://help.superrare.com/en/articles/10607134-new-to-superrare-start-here
[KnownOrigin site]: https://www.knownorigin.io/
[ENS deployments]: https://docs.ens.domains/learn/deployments/
[Uniswap v3 deployments]: https://docs.uniswap.org/contracts/v3/reference/deployments/ethereum-deployments
[Uniswap v4 deployments]: https://docs.uniswap.org/contracts/v4/deployments
[NFTfi artifact]: https://raw.githubusercontent.com/NFTfi-Genesis/nftfi.eth/d7cc68966a894004734895752c85c9ae44066fa6/V2-3/deployments/mainnet/DirectLoanFixedOffer.json
[Moonbirds ABI]: https://eth.blockscout.com/api/v2/smart-contracts/0x23581767a106ae21c074b2276D25e5C3e136a68b
[delegate v2 README]: https://raw.githubusercontent.com/delegatexyz/delegate-registry/acc2674c185e8588d924a88ba91be38d79ad9e6d/README.md
[MetaMask airdrop scams]: https://support.metamask.com/stay-safe/protect-yourself/nfts/nft-airdrop-scams/
[Lea essay]: https://walkingbetweenworlds.medium.com/the-power-of-transparent-data-2-a1f9a7016fdd
[CryptoPunks working paper, §3.1 p.12]: https://acfr.aut.ac.nz/__data/assets/pdf_file/0010/690409/Draft-20220829-NFTs.pdf#page=15
[Nadini et al., 2021-10-22]: https://www.nature.com/articles/s41598-021-00053-8
[La Morgia et al.]: https://arxiv.org/pdf/2212.01225
[La Morgia et al. §IV-C]: https://arxiv.org/pdf/2212.01225
[von Wachter et al.]: https://arxiv.org/pdf/2202.03866
[von Wachter et al. §3]: https://arxiv.org/pdf/2202.03866
[Niu et al.]: https://arxiv.org/pdf/2403.10361
[Art Blocks set-price minter]: https://raw.githubusercontent.com/ArtBlocks/artblocks-contracts/7b2590827baf24d6c590a9b602df2a2d49040a53/packages/contracts/contracts/minter-suite/Minters/MinterSetPriceV5.sol
[Art Blocks minter suite]: https://raw.githubusercontent.com/ArtBlocks/artblocks-contracts/7b2590827baf24d6c590a9b602df2a2d49040a53/packages/contracts/MINTER_SUITE.md
[OpenSea sweep help]: https://support.opensea.io/en/articles/8866969-how-do-i-sweep-a-collection
[Curio Cards docs]: https://docs.curio.cards/
[Curio 17b]: https://docs.curio.cards/the-cards/17b-uasf-misprint
[Curio card contracts]: https://docs.curio.cards/info/card-contracts
[UBS survey page]: https://www.ubs.com/global/en/our-firm/art/art-market-research/survey-global-collecting-2026.html
[Frieze/Kiaf study]: https://doi.org/10.36234/kace.2024.27.3.115
[Pompidou record]: https://www.centrepompidou.fr/en/ressources/oeuvre/nkPyaSj
[OpenSea digest 2023-08-18]: https://opensea.io/blog/articles/opensea-digest-aug-18-2023
[OpenSea ERC721-C 2024-04-02]: https://opensea.io/blog/articles/creator-earnings-erc721-c-compatibility-on-opensea
[OpenSea changelog]: https://docs.opensea.io/changelog/api-v2-fully-supported
[LooksRare rewards archive]: https://docs.looksrare.org/about/rewards/trading-rewards
[LooksRare 2022-10-27]: https://docs.looksrare.org/blog/looksrare-offers-zero-royalty-trading-shares-protocol-fees-with-creators-instead
[LooksRare deployed addresses]: https://docs.looksrare.org/developers/deployed-contract-addresses
[LooksRare v1 source]: https://github.com/LooksRare/contracts-exchange-v1/blob/HEAD/contracts/LooksRareExchange.sol
[LooksRare v2 interface]: https://github.com/LooksRare/contracts-exchange-v2/blob/HEAD/contracts/interfaces/ILooksRareProtocol.sol
[Blur Season 2]: https://paragraph.com/%40blurdao/season-2-rewards-loyalty
[Blur bidding rules]: https://paragraph.com/%40blurdao/blur-bidding-rules
[Art Blocks core V0 explorer]: https://etherscan.io/address/0x059edd72cd353df5106d2b9cc5ab83a52287ac3a#code
[Art Blocks contracts README]: https://raw.githubusercontent.com/ArtBlocks/artblocks-contracts/7b2590827baf24d6c590a9b602df2a2d49040a53/packages/contracts/README.md
[Art Blocks Curated]: https://www.artblocks.io/discover/curated
[Art Blocks Factory]: https://www.artblocks.io/discover/factory
[Art Blocks Playground]: https://www.artblocks.io/discover/playground
[Art Blocks Presents]: https://www.artblocks.io/discover/presents
[Art Blocks 500]: https://www.artblocks.io/articles/art-blocks-500-complete-collection
[Art Blocks Engine factory Sourcify]: https://sourcify.dev/server/v2/contract/8453/0x000000003baa376c3d7b7e757e89b195815d8006?fields=compilation,abi,sources
[SuperRare V2 Sourcify]: https://sourcify.dev/server/v2/contract/1/0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0?fields=compilation,abi,sources
[SuperRare rare-sdk addresses]: https://github.com/superrare/rare-sdk/blob/HEAD/src/contracts/addresses.ts
[SuperRare Bazaar ABI]: https://github.com/superrare/core/blob/HEAD/abis/SuperRareBazaar.json
[SuperRare turns two]: https://medium.com/superrare/superrare-turns-two-6e4226a094ad
[Liquid Editions]: https://superrarelabs.substack.com/p/market-as-medium-liquid-editions
[Foundation token Sourcify]: https://sourcify.dev/server/v2/contract/1/0x3b3ee1931dc30c1957379fac9aba94d1c48a5405?fields=compilation,abi,sources
[Foundation notice]: https://www.foundation.app/
[Foundation addresses.js]: https://github.com/f8n/fnd-protocol/blob/HEAD/addresses.js
[Foundation market source]: https://github.com/f8n/fnd-protocol/tree/HEAD/contracts/mixins/nftMarket
[Foundation drop source]: https://github.com/f8n/fnd-protocol/blob/HEAD/contracts/mixins/nftDropMarket/NFTDropMarketFixedPriceSale.sol
[KnownOrigin V3 Sourcify]: https://sourcify.dev/server/v2/contract/1/0xabb3738f04dc2ec20f4ae4462c3d069d02ae045b?fields=compilation,abi,sources
[MakersPlace Sourcify]: https://sourcify.dev/server/v2/contract/1/0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756?fields=compilation,abi,sources
[Async Art Sourcify]: https://sourcify.dev/server/v2/contract/1/0xb6dae651468e9593e4581705a09c10a76ac1e0c8?fields=compilation,abi,sources
[Nifty Gateway drop Sourcify]: https://sourcify.dev/server/v2/contract/1/0xe234fe15674d7e98313b2ed2c7bcf723540ab43c?fields=compilation,abi,sources
[Verse Exhibition Sourcify]: https://sourcify.dev/server/v2/contract/1/0xafd2239205bf277925556a55d072c18be5c7db00?fields=compilation,abi,sources
[Zora deployments Ethereum]: https://raw.githubusercontent.com/ourzora/zora-protocol/32c2931a444b4405b107a49016dff0059b05b06f/legacy/1155-contracts/addresses/1.json
[Zora deployments Base]: https://raw.githubusercontent.com/ourzora/zora-protocol/32c2931a444b4405b107a49016dff0059b05b06f/legacy/1155-contracts/addresses/8453.json
[Zora nft-editions]: https://github.com/ourzora/nft-editions
[Zora Coins SDK]: https://docs.zora.co/coins/sdk/create-coin
[Zora rewards]: https://support.zora.co/en/articles/2509953
[Highlight Sourcify]: https://sourcify.dev/server/v2/contract/8453/0x1e67e1632a6a53e0cb37987792cf16fe55df84d0?fields=compilation,abi,sources
[Transient Labs deployments.json]: https://raw.githubusercontent.com/Transient-Labs/tl-creator-contracts/258bbf4fdc2c8c15399eb1f352669263c6be399e/deployments.json
[Manifold CreatorCore.sol]: https://raw.githubusercontent.com/manifoldxyz/creator-core-solidity/95a7f95e7fa432f9fff9f302f4b58d2303dd111a/contracts/core/CreatorCore.sol
[Manifold contract addresses]: https://raw.githubusercontent.com/manifoldxyz/manifold-contract-addresses/71953ee726dca6ad2845fce49e8b3161b6dabf60/README.md
[Seaport deployments]: https://github.com/ProjectOpenSea/seaport/blob/HEAD/docs/Deployments.md
[Seaport events]: https://docs.opensea.io/docs/seaport-events-and-errors
[X2Y2 SDK]: https://github.com/X2Y2-io/x2y2-sdk
[Base contracts docs]: https://docs.base.org/specifications/reference/base-contracts
[CryptoKitties paper, 2021-03-03]: https://www.frontiersin.org/journals/physics/articles/10.3389/fphy.2021.631665/full
[Christie's Beeple]: https://onlineonly.christies.com/s/beeple-first-5000days/lots/2020
[Chainalysis 2022]: https://www.chainalysis.com/blog/chainalysis-web3-report-preview-nfts/
[Base launch]: https://www.base.org/blog/base-is-open-for-everyone
[Dencun]: https://blog.ethereum.org/2024/02/27/dencun-mainnet-announcement
[DappRadar 2024]: https://dappradar.com/blog/dapp-industry-report-2024-overview
[Alchemy notice]: https://www.alchemy.com/docs/changelog/2026/8/18
[Tezos Spotlight]: https://spotlight.tezos.com/looking-ahead-to-tezos-at-art-basel-miami-beach-opening-december-1st/
[Solana AIR]: https://solana.com/news/solana-creator-art-basel-miami-beach
[TwelveFold]: https://twelvefold.io/
[GDPR]: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679
[Breyer]: https://juris.curia.europa.eu/juris/document/document_print.jsf?docid=184668&doclang=EN
[EDPB consent]: https://www.edpb.europa.eu/sme/be-compliant/process-personal-data-lawfully_en
[EDPB blockchain guidelines]: https://www.edpb.europa.eu/documents/guideline/guidelines-022025-on-processing-of-personal-data-through-blockchain_en
[CCPA]: https://cppa.ca.gov/pdf/20260101_ccpa_statute.pdf
[ACM Code]: https://acm.org/binaries/content/assets/about/acm-code-of-ethics-and-professional-conduct.pdf#page=2
[NYDFS]: https://www.dfs.ny.gov/industry_guidance/industry_letters/il20220428_guidance_use_blockchain_analytics
[Copyright Office FAQ]: https://www.copyright.gov/help/faq/faq-protect.html

Source URLs not printed inline above but used through the merges: [Nansen labels](https://nansen.ai/post/wallet-labels-emojis-what-do-they-mean), [Getty formal analysis](https://www.getty.edu/education/teachers/building_lessons/formal_analysis.html), [scikit-image color](https://scikit-image.org/docs/stable/api/skimage.color.html).

