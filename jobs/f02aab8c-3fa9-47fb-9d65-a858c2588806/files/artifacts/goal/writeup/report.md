# The art taste of nfthek.eth

**Scope.** Every NFT that reached nfthek.eth on Ethereum mainnet, from the first (block 15112513, 2022-07-10) to 2026-12-19 00:00 UTC (last block 26660682). The holder asked for this profile and agrees that it is public. No artwork and no brief for one is included.

**How to read the sources.** M1–M4 are the four merged results this report is written from; "M1 §3" means section 3 of the first. **Derived** marks arithmetic done for this report on their rows. No chain call was made and no image was opened for this write-up. 

## 1. Portrait

The vault is the art shelf of a collector who follows makers and series across platforms. The early shelf is Nifty Gateway video and 3D editions of 2021–22. From late 2022 it fills with small editions and burn-redeems sold by digital artists on their own contracts. Gavin Shapiro's looping animations are the clearest thread: 9 tokens came in, all 9 are held, and 6 of the 8 found in the hub screen were vaulted. Jonathan Wolfe, Nahiko, Alotta Money and three on-chain drawings credited to dievardump also recur. Crypto itself is a steady subject: memes, scams, mining, "life, death and cryptoart". The holder takes themed series whole or nearly whole: five Life Death & Cryptoart works, five Asimovian Visions, seven La Haye Gallery works. Measured on the 94 hub-sent works that could be counted, the pictures spread widely: mid-range colour, with a few very vivid and a few almost colourless. They include both flat, quiet images and dense, sharply broken ones, not one house style. Whether these looks were *preferred* cannot be said, because the art left in the hub was never measured.

## 2. How the vault was filled

**The wallets.** The vault is `0x7eca4f3d197da34c5761fc707326ef29935bc4d3`. The hub, hisdudeness.eth, is `0x887b86b6b6957f7bbea88b8cefd392f39236a88c`. The holder supplied the link between them, and no other wallet is linked.

| Measure | Count | Source |
|---|---|---|
| Collections (contracts) that reached the vault | 151; 101 still had something there at the cutoff | M3 §7.1; second figure derived |
| Distinct NFTs in | 245: 149 single tokens (ERC-721) + 96 edition IDs (ERC-1155) | M3 §3 |
| Edition units in, counted separately | 159 | M3 §3; see section 10 |
| Held at cutoff | 173 distinct: 98 single tokens + 75 edition IDs | M3 §1 |
| Edition units held at cutoff | 133 (derived); M3 states 115 | section 10 |
| Hub to vault | 169 transfers, 164 distinct NFTs (84 + 80), 81 edition units, 46 days | M3 §3 |
| Vault back to hub | 28 transfers, 26 distinct NFTs, 9 units; 19 of the 26 had first come from the hub | M3 §1 |
| All departures | 77 transfers, 73 distinct NFTs, 26 units | M3 §7.6 |
| Share of everything the hub received that was vaulted | 164 of 8,975 distinct NFTs, 1.8% | M3 §3 |

The 245 include two ENS names, an event pass, a game chest and three items under spam or phishing review. These are not art.

**Where the 304 arrival transfers came from** (derived):

| Route | Transfers |
|---|---|
| Moved by the hub | 169 |
| Minted or claimed by the vault itself | 76 |
| From Nifty Gateway's custody wallet `0xe052113bd7d7700d623414a0a4585bcae754e9d5` | 45 |
| Delivered at mint in a transaction the vault did not send (one was paid by the hub) | 8 |
| From four other wallets, none linked to the holder | 6 |

The Nifty deliveries came on 2022-07-10 (32) and in June–July 2023 (13). On chain they show a withdrawal, not who chose the work or what was paid. They therefore count as holdings, not as picks.

**Sessions.** The hub sent works on 46 days: 89 transfers in 2022 and 80 in 2023 (derived from M3 §7.7). The last was on 2023-10-29, in block 18452568. The four largest days carried 63 of the 169. Transfers per day:

2022-07-10 (23), 2022-07-15 (4), 2022-08-07 (7), 2022-08-25 (2), 2022-08-27 (2), 2022-09-09 (1), 2022-09-10 (1), 2022-09-16 (3), 2022-09-17 (16), 2022-10-04 (1), 2022-10-26 (1), 2022-10-28 (1), 2022-11-19 (11), 2022-12-03 (1), 2022-12-04 (5), 2022-12-05 (5), 2022-12-10 (1), 2022-12-21 (1), 2022-12-28 (2), 2022-12-30 (1), 2023-01-01 (3), 2023-01-05 (5), 2023-01-07 (7), 2023-01-08 (6), 2023-01-14 (8), 2023-01-25 (2), 2023-01-26 (1), 2023-01-30 (1), 2023-01-31 (4), 2023-02-11 (3), 2023-02-13 (4), 2023-02-15 (1), 2023-02-16 (1), 2023-02-18 (1), 2023-02-26 (2), 2023-02-27 (1), 2023-04-01 (3), 2023-04-06 (1), 2023-04-16 (3), 2023-04-24 (1), 2023-06-08 (13), 2023-06-22 (1), 2023-07-01 (3), 2023-07-04 (2), 2023-07-15 (2), 2023-10-29 (1).

Two habits show in the waiting times. In 15 of 46 sessions the median work had been acquired by the hub no more than one day earlier. In 10 sessions the median wait was 200 days or more (derived). So the vault took both fresh purchases and older works brought in by sweep. Returns and loans shorten some waits.

**How the hub had last acquired each work before vaulting it** (M3 §1; the classes add to 169, although one line of that result says 166):

| Last hub acquisition | Moves |
|---|---|
| Own mint or redemption | 86 |
| Listing or direct purchase | 37 |
| Received, reason unresolved (many are Nifty withdrawals) | 29 |
| Delivered at mint by someone else | 16 |
| Listing bought with a token (250,000,000 PEPE) | 1 |
| Accepted offer | 0 found |

The 37 purchases overstate art buying. Two are ENS registrations, and two (Akutar #7712 and Friendship Bracelet #20977) are NFTs returning from loans, so at most 33 are art purchases in ETH or WETH (derived from M1 §2 and §4, M3 §7.1). "Purchase" is read from payment flows; most marketplace orders were not decoded.

**Largest identified hub prices among works that reached the vault** (before gas, M1 §2 and M2 §2): Akutar #7712, 3.33 ETH; Commode #25, 1.69; Extrusion by Pak x Trevor Jones, 1.4; Unfoldrian #12, 1.3; Hong Kong MEME Shop by Dutchtide, 1.195; Project Ghost// #29, a bid of 0.72 with 0.5469 net. From 2023 most entries are 0.1 ETH or less.

**After vaulting.** The 77 departures were 28 returns to the hub, 12 transfers to `0x0d272a15684329d2a812e4a66c6e86a8fcd2d005`, 28 sales through accepted WETH offers, 6 filled listings and 3 burns (M3 §7.7). Leaving does not cancel a pick. Nothing has moved in or out since block 23898438 (2025-11-28).

**Public identity.** The vault set `nfthek.eth` as its own display name on 2023-01-14. No avatar, description, website or verified gallery was found, so there is no holder-curated "favourites" list to weigh (M4 §1–2).

## 3. Scenes, collecting modes, platforms and movements

**Scenes.** These groupings are readings of titles, project text and metadata. They overlap and are not shares.

- **Nifty Gateway editions, 2021–22.** 57 of the 151 collections: 48 among the first 76 (M1 §1) and 9 later (M2 §2, derived). Musicians and entertainers are frequent: Ice Cube, Flying Lotus, Bassjackers, Gramatik, Yung Bae, Justin Roiland, Zach Hadel and Michael Cusack.
- **3D motion and digital sculpture.** Gavin Shapiro, Raf Grassetti, Artifex's sculptures of other artists' work, Perry Cooper, Goldweard.
- **Meme art and crypto talking about itself.** Meme Ltd., Lushsux, bongdoe, Hypno Froge, Shattered Memes, Rey's CLASS OF 2022, Life Death & Cryptoart.
- **Glitch and collage.** ROBNESS, emXart, NessGraphics, La Haye Gallery, Slimesunday, Stickers by louis16art.
- **Code and on-chain work.** [sol]Seedlings, Superglyphs, Entropy, Unfoldrian, Triangulum, Gazettes, Friendship Bracelets, Checks, TenNeighbors.
- **Story worlds.** Aku, Asimovian Visions, Seven Woodland Tales, Ethertales.
- **Paint, ink and photography brought into digital form.** Jonathan Wolfe, Tim Maxwell, Dolce Paganne with DarkMarkArt, Dave Pollot, Diego Rodriguez.

**Collecting modes.** One detection pass sorted the 151 collections by contract type and name (M3 §1):

| Mode | Collections |
|---|---|
| Single-token works | 68 |
| Quantity editions | 48 |
| Open edition, by its name | 21 |
| Box or pack, by its name | 5 |
| Art Blocks long-form | 2 |
| Checks edition | 1 |
| Not art | 4 |
| Under review | 2 |

Reading the individual collections adds:

- **Burn to get.** Slimesunday's SlimeBoy, Gavin Shapiro's two 2023 editions, Saint MG's Burn to Deghell, NessGraphics, La Haye tickets, FVCK_TOKEN// (M2 §2). The detection pass had verified none, so these rest on the per-collection readings.
- **Timed or gated drops.** Ten-minute and five-minute editions, and collector-only releases (M1 §4).
- **Ranked auctions.** Shapiro's zoetrope and Project Ghost//.
- **Box and pack output.** NFTBoxes, Dart Packs.
- **Works tied to objects.** Pollot's print, the zoetrope's 3D-print file, the FEWO sneaker offer.

No one-of-one or subscription was verified. Open editions show that the holder wanted the image, but nothing about choosing among outputs, because every copy is alike.

**Platforms.** Nifty Gateway dominates the first half. Others read from contracts or metadata are Artifex, NFTBoxes, Meme Ltd., MakersPlace, Async, Rarible, Bitski, the OpenSea shared contract, Art Blocks and Art Blocks Explorations. After December 2022 the pattern is artists' own edition contracts, many in the Manifold style (M2 §1).

**Movements, against dated anchors.** The anchors come from the art taste reference (R1) and are not a ranking.

| Anchor | What the wallets show | Source |
|---|---|---|
| Long-form code (Art Blocks line) | Touched: Gazettes #78, pseudomods #229 and three Friendship Bracelets reached the vault. None is held there at cutoff | M1 §2 |
| Checks (January 2023) | Touched: #528 vaulted at block 16522774, returned to the hub at 16540733 | M3 §1 |
| The Memes (June 2022) | Hub only: 60 IDs, none vaulted. This is a different project from Meme Ltd. by name; M3 could not confirm the contract | M3 §1, §4 |
| CryptoPunks, Autoglyphs, Nouns, SuperRare, Botto | None shown. "Punked" is a separate project about corporate violations, not CryptoPunks | M3 §1; M1 §2 |

On this evidence the holder touches the generative-art canon but does not collect it in depth. "Lift" on long-form features such as a Gazette's palette was not computed: no result read the feature traits. One or two outputs per project would not support it anyway.

## 4. Artists and how sure each credit is

Evidence levels:

- **Contract**: the credit was read from the contract's own data.
- **Project**: the contract, collection or project text names the artist.
- **Platform**: only metadata or a marketplace page names the artist.
- **Name only**: the name merely appears in a title.

None proves legal authorship. No artist's wallet was verified, and payment routing was not used as proof.

Counts below are distinct NFTs, derived from the tables in section 9.

| Artist | In | Held | What | Level |
|---|---|---|---|---|
| Gavin Shapiro | 9 | 9 | Something For Everyone ×2, Mass Market Zoetrope, Lazy River ×2 and Afterparty Supreme (both with Yung Bae), Modern Still Life, Museum Zoetrope, an Artifex sculpture | project for Lazy River and the 2023 editions; platform otherwise |
| Jonathan Wolfe | 7 | 7 | two Meme Ltd. works, two Bitski works, a pack, an Artifex sculpture, Afternoon Nap | project (Bitski); platform otherwise |
| Nahiko | 10 | 7 | two #NFTQA works, Entropy, The Price Is Almost Right ×2, Asimovian Visions ×5 (as Nahiko LSB) | project (Entropy, Asimovian); platform otherwise |
| Alotta Money | 11 | 5 | dart pack, Queen Dartaria, Laughing Stock, CRYPTO TV, Just i ×2, Santa Mental, The Dreadnought, Async ×3 | contract (NFTBoxes); platform otherwise; Async weak |
| Micah Johnson's Aku | 13 | 0 | 9 chapter tokens, Genesis.001, Akutars ×2, Mega OG | mostly platform; Akutars project, weak; Mega OG uncredited |
| @dievardump | 3 | 3 | 512Print, Genesis.sol, Superglyphs | contract (Seedlings); project (Superglyphs) |
| Raf Grassetti | 4 | 2 | Greed, Luck, Resonance, an Artifex sculpture | project or platform |
| Aymeric | 5 | 4 | Cinema Cars ×3, MEME of DOOM, START YOUR ENGINES | platform |
| FVCKRENDER | 4 | 1 | LIVE//, Project Ghost//, FVCK_TOKEN//, and GHOST//, which was sent unasked | platform |
| bongdoe | 4 | 1 | archive edition | platform |
| Dutchtide | 4 | 1 | two Hong Kong works, MidnightBreeze ×2 | platform; project |
| Saint MG | 3 | 3 | Evil Game, Burn to Deghell, Kingxz of ETH | platform |
| Dave Pollot | 3 | 2 | The Miner, Circumnavigation ×2 | project |
| Lushsux | 3 | 0 | all sold from the vault | platform |
| Trevor Jones | 3 | 1 | Extrusion (with Pak), Don't Say Sh*t (with Ice Cube), The Oath | project or platform |
| Kevin Abosch | 3 | 0 | BASKET SIZE, open edition #1816, KNDL | platform; name only |

Two collections are tributes to Alotta Money rather than works by the artist: Arthr's London piece (two copies) and Violet P Jones's oil portrait. All three tokens are held.

**Contested or weak credits.**

- *Burn Hollywood Burn*: the title says DotPigeon; the metadata says Whisbe with Jack Maschka.
- *Operation Bellevue*: the on-chain creator string names Nikle Guzijan, whose role is unresolved.
- *STOICS* (Gabe Weis) and *Patience* (@giorgiobalbi) rest on one text each (M1 §5).
- *La Haye Gallery*: the creator field says "rodo", while each title names a different artist.

## 5. How the works were made

This follows project text, metadata or the file itself. Process was not tested, and no percentages are given because many entries are unstated.

- **Rendered 3D and motion.** Shapiro's loops, Grassetti's digital sculptures, Artifex's 3D models, Perry Cooper's video with sound. *Keepers of the New World* names Blender, Sketchbook and Photoshop (M2 §2).
- **Hand-made first, digital after.** Wolfe's ink, acrylic and digitally edited paintings. Tim Maxwell's work is ink on board, 30 × 40 in (M1 §4). *Fvck That Noise* joins a photograph to paint. The zoetrope exists as a 3D-printable design.
- **Code.** p5.js for Gazettes. SVG drawn by contract for the Seedlings, Superglyphs, ✓erified and TenNeighbors. Inline HTML for Entropy, drawn from Ethereum block data.
- **Assembled parts.** MidnightBreeze builds banners from hand-painted elements. Stickers, Dots, Punked and the Async works combine layers or traits.
- **Images that change.** Pollot's Circumnavigation follows BTC and ETH prices. *Keyboard Not Found* later showed a different image, *Your Keys*.
- **AI.** Stated for *MAN VS MACHINE* (AI-assisted animation) and mentioned for Shapiro's *Modern Still Life*; *The Price Is Almost Right* satirises AI valuation. Too few to show a taste either way.

## 6. The measured look

**Settings.** This is the art taste reference's recipe (R1, section 4.1). Take the first frame, place it over white, convert to RGB and resize with LANCZOS so the long side is 512 px. Then:

| Measure | Meaning | Recipe letter |
|---|---|---|
| Largest colour | % of pixels in the fullest colour bin, 3 bits per channel | A |
| Top three | % of pixels in the three fullest bins | B |
| Edges | % of pixels on sharp lightness breaks; Canny 50/100, aperture 3, L2 gradient | E |
| Tones | entropy of 256 grey levels, in bits | H |
| Colourfulness | Hasler–Süsstrunk M3 | C |
| Centre | % of contrast inside the central 25–75% box | K |
| Mirror | mean grey difference from the left-right flip; lower is more symmetrical | L |

The inputs report these seven measures only; the recipe's other letters (D, F, G, I, J) were not reported.

**Which works vote.** 156 distinct NFTs were measured once overlaps are removed (derived from M3 §7.3–7.5). A work votes here if the hub sent it to the vault and the results do not leave its visibility at that moment unresolved. That gives **94 works in 57 collections**. Nine other measured hub-sent works were left out:

- five Nifty or Async collections, seven works, whose image at the time is undated: Splim, Follow the White Rabbit, After The Party, Resonance, Async ×3;
- the SHILLR gallery room, which is a space and not a picture;
- *Keyboard Not Found*, on which two results disagree.

No one proved what the image looked like at the exact block of the move, so every vote is a **candidate** (M2 §4, M3 §8).

**Distribution** (derived; median, with the middle half in brackets):

| Measure | 94 works | Without the 11 Punked | One median per collection (57) | Full range, 94 |
|---|---|---|---|---|
| Largest colour, % | 30.6 (17.6–51.2) | 27.1 (15.2–53.4) | 28.8 (18.5–51.4) | 5.3–95.9 |
| Top three, % | 57.1 (35.2–78.3) | 50.6 (34.8–73.8) | 50.6 (35.6–74.1) | 14.2–97.9 |
| Edges, % | 10.8 (3.8–16.9) | 13.3 (6.4–17.3) | 12.9 (6.7–16.5) | 0.9–33.8 |
| Tones, bits | 6.5 (4.6–7.1) | 6.6 (5.4–7.2) | 6.5 (5.2–7.1) | 1.2–7.8 |
| Colourfulness | 49.8 (31.4–72.7) | 51.6 (27.0–73.9) | 54.2 (38.9–82.6) | 0.0–221.6 |
| Centre, % | 26.7 (23.0–29.7) | 26.8 (23.3–30.7) | 26.8 (23.9–30.8) | 16.3–50.5 |
| Mirror | 32.3 (15.7–52.9) | 39.4 (22.1–56.2) | 40.8 (22.4–52.9) | 2.2–94.9 |

The eleven Punked pixel avatars measure alike and pull the set toward "flat and symmetrical". The second and third columns show the result without that pull. The centre box is a quarter of the picture, so about 27% of contrast there means detail is spread, not centred.

**Plain words, level A (steady ranks).** The reference's colourfulness bands, nearest anchor, across 94 works: not colourful 2, slightly 16, moderately 13, averagely 18, quite 21, highly 14, extremely 10. The anchors were set on natural photographs, and their source failed a recheck (R1, section 5). Treat the words as ranks, not facts of perception.

**Level B (against this set only).** "Busier" or "sparser" means above or below the set's median edge share, 10.8% at 512 px.

- *Busiest*: CLASS OF 2022 (33.8), Max Osiris #44 (28.7), 0009: Posted (27.8).
- *Sparsest*: Night Diamonds (0.9), Finding peace (1.6), Punked #3451 (1.7).
- *Most one-coloured*: 512Print #444 (95.9% in one bin), Checks 528 (94.5), Days Past (90.5).
- *Most colourful*: SENTiENT (221.6), Hypno Froge (161.2), SURROUNDED PRESPECTIVE (132.2).
- *Least colourful*: Max Osiris #44 (0.0), Absolute Zero Block (1.9).

**Level C (interpretation).** Words such as "geometric", "figurative" or "nostalgic" need a named region, a visible cue and a counter-reading. The results supply none, so none is claimed as a measured look. Such words elsewhere in this report describe subject or project text.

**Level D (opinion).** No statement by the holder about beauty or liking was supplied, so none is made.

**Motion.** The figures are for first frames. They can mislead: *Death or Glory* has 4.6% edges as a still and 13.7% in sampled playback (M3 §8). For a taste this rich in loops and video, that is a real limit.

**The 94 voting works:**

|Work|Largest colour|Top three|Edges|Tones|Colourfulness|Centre|Mirror|Words|
|---|---|---|---|---|---|---|---|---|
|Mephistopheles II|66.1|86.7|10.4|5.9|22.6|28.8|21.1|slightly, sparser|
|The Dreadnought|68.3|82.6|8.9|3.8|23.8|25.3|61.6|slightly, sparser|
|Like When We Were Kids|12.5|23.8|24.4|7.7|125.4|28.5|66.1|extremely, busier|
|EL SALVADOR card #1|25.0|37.4|17.3|7.4|62.0|23.6|41.8|quite, busier|
|Unfoldrian #12|48.1|61.1|8.6|5.6|59.9|40.2|22.4|quite, sparser|
|Akutar #660|7.9|20.6|7.4|7.7|83.2|23.5|52.1|highly, sparser|
|Akutar #7712|29.4|50.6|3.5|7.1|27.0|33.3|38.7|moderately, sparser|
|Mega OG Chapter|31.0|39.6|2.9|6.4|38.9|22.9|69.7|moderately, sparser|
|Brian's R34|45.2|78.1|2.9|6.1|18.3|39.2|18.8|slightly, sparser|
|The Mona Lisa|35.7|74.4|3.7|6.4|15.9|36.6|14.0|slightly, sparser|
|The Beast|52.3|84.9|3.0|6.0|18.7|35.1|9.7|slightly, sparser|
|$LONDON 8159, handsomely dog|29.9|73.5|15.8|4.9|131.7|23.3|79.6|extremely, busier|
|512Print.sol #44|95.9|97.8|4.3|1.2|74.0|26.8|6.9|highly, sparser|
|Genesis.sol #9|87.2|93.3|6.2|2.0|21.1|27.0|12.4|slightly, sparser|
|Gazettes #78|24.0|56.4|14.2|5.7|92.9|26.2|44.6|highly, busier|
|Friendship Bracelet #20977|18.5|33.0|12.1|6.8|67.5|20.3|21.8|quite, busier|
|Punked, 11 works (medians)|45.5|81.8|2.5|2.9|47.5|20.8|2.6|averagely, sparser|
|Absolute Zero Block|56.2|75.6|13.3|5.9|1.9|30.8|27.1|not, busier|
|September|19.9|31.8|23.3|6.9|88.8|17.5|42.6|highly, busier|
|The Juice|89.6|96.7|2.7|2.0|47.3|20.2|16.6|averagely, sparser|
|Superglyph|77.9|82.6|18.4|3.6|18.1|25.8|12.1|slightly, busier|
|Keepers of the New World|5.7|14.3|9.0|7.4|68.7|23.3|40.8|quite, sparser|
|Evil Game|13.0|34.8|20.0|7.3|36.1|29.4|42.6|moderately, busier|
|Kingxz of ETH|22.3|43.7|14.0|7.0|33.4|22.7|28.7|moderately, busier|
|Burn to Deghell|13.1|27.9|15.8|7.2|44.3|27.1|42.8|averagely, busier|
|Yokai Tower|10.6|28.8|21.9|7.4|97.3|26.8|56.7|extremely, busier|
|Flesh and Bone|28.8|60.7|15.5|6.5|25.4|34.8|25.5|moderately, busier|
|2FAC3 X|37.8|49.3|12.1|6.5|91.5|30.6|82.6|highly, busier|
|Stickers board #4|12.8|31.7|16.1|6.6|74.0|26.8|66.0|highly, busier|
|Stickers board #5|15.2|35.7|16.5|6.6|60.4|28.5|67.8|quite, busier|
|Stickers board #6|15.0|34.9|17.1|6.8|65.2|27.0|69.9|quite, busier|
|The Only Constant Thing Is Change|29.0|36.4|23.1|6.5|98.3|20.2|35.1|extremely, busier|
|Dots #65|76.6|83.9|15.5|4.5|18.3|33.1|28.1|slightly, busier|
|Finding peace|23.2|50.6|1.6|6.7|22.9|18.9|8.5|slightly, sparser|
|Tranquility|21.4|38.4|13.9|7.0|82.6|23.1|34.2|highly, busier|
|royalties|61.1|71.8|14.3|4.0|63.5|24.5|17.4|quite, busier|
|life of a miner|42.2|58.3|23.1|5.3|69.5|26.7|20.7|quite, busier|
|boredom monke|56.5|72.3|11.5|3.9|88.0|23.0|16.3|highly, busier|
|addiction|69.5|76.2|10.9|3.3|67.9|31.0|17.0|quite, busier|
|Hypno Froge|10.0|26.4|15.5|7.1|161.2|24.5|48.5|extremely, busier|
|SURROUNDED PRESPECTIVE|19.2|37.4|17.3|7.2|132.2|24.4|68.2|extremely, busier|
|Shattered Memes|65.1|72.8|15.2|5.7|40.3|31.7|46.2|averagely, busier|
|Midnight Breeze #426|8.4|22.5|17.8|7.4|40.5|25.9|48.2|averagely, busier|
|Midnight Breeze #2994|12.3|33.7|16.9|7.1|41.3|29.6|40.4|averagely, busier|
|CLASS OF 2022|5.3|14.2|33.8|7.8|69.6|23.1|47.5|quite, busier|
|Checks 528|94.5|95.0|2.1|1.9|28.1|50.5|3.7|moderately, sparser|
|M0N3Y PR1NT3R G0 BURNNNNNN.|7.5|15.8|26.2|7.6|118.2|26.8|48.7|extremely, busier|
|Exhaler|30.2|50.6|7.3|6.8|54.2|39.5|30.3|quite, sparser|
|GRIFT DISTRICT|23.4|56.0|14.9|6.4|49.1|27.2|27.2|averagely, busier|
|Max Osiris #44|56.3|76.1|28.7|6.0|0.0|22.9|74.1|not, busier|
|OPEN EDITION BY KEVIN ABOSCH|73.1|97.9|3.1|1.9|117.4|19.5|23.2|extremely, sparser|
|Shelter|13.1|35.0|3.1|7.2|60.0|20.3|60.1|quite, sparser|
|Road of fear|42.3|66.5|2.1|6.1|40.1|27.5|24.4|averagely, sparser|
|Michelle Viljoen: Days Past|90.5|94.8|4.0|4.8|9.3|40.5|10.1|slightly, sparser|
|RedruM: Dear Old Friend|16.9|42.4|3.7|6.5|85.8|18.9|30.3|highly, sparser|
|alperaym: Battle of Heaven and Earth|37.9|69.1|6.7|6.5|23.0|26.3|26.0|slightly, sparser|
|0009: Posted|20.6|29.5|27.8|7.5|64.0|25.6|77.3|quite, busier|
|DeltaSauce - City Sounds|17.8|40.1|16.8|7.3|43.8|22.8|69.0|averagely, busier|
|SamJ: Night Diamonds|88.8|95.9|0.9|4.8|7.8|27.1|10.8|slightly, sparser|
|Jord Hammond: Mekong Motif|24.8|41.7|20.8|7.0|54.6|21.4|39.4|quite, busier|
|Seven Woodland Tales #3|27.1|48.2|17.8|6.2|68.7|24.8|56.6|quite, busier|
|Fvck That Noise|18.0|41.8|22.9|7.5|16.9|33.2|56.0|slightly, busier|
|Switches #82|54.4|81.7|4.7|6.1|39.0|47.8|15.5|moderately, sparser|
|MAELSTROM|7.0|19.8|9.5|7.4|63.3|19.1|15.3|quite, sparser|
|Windows 95|14.8|33.7|19.5|7.5|57.4|26.6|78.7|quite, busier|
|Afternoon Nap|22.2|43.8|9.7|7.1|51.5|27.1|94.9|averagely, sparser|
|Requiem for Surrealism|10.3|20.7|13.3|7.5|92.7|32.8|25.9|highly, busier|
|Too weird to live, too rare to die!|44.0|54.6|10.7|5.1|103.9|27.2|43.0|extremely, sparser|
|Modern Still Life|55.0|65.6|9.5|4.9|49.5|26.7|44.5|averagely, sparser|
|Counting Down Eternity|17.6|41.4|19.1|7.0|68.6|40.1|56.9|quite, busier|
|WGMI.EXE|20.7|34.7|18.9|7.0|88.0|29.9|52.9|highly, busier|
|Future with CryptoLIFE or DEATH|35.3|57.8|20.6|6.9|57.0|26.9|38.2|quite, busier|
|Death or Glory|24.0|63.2|4.6|5.2|44.9|26.9|26.4|averagely, sparser|
|AV015 RIOT|17.6|32.9|11.6|7.7|27.0|19.8|61.6|moderately, busier|
|AV019 SYNTHESIS|33.6|66.6|4.8|6.6|24.1|42.1|27.6|moderately, sparser|
|AV020 HIGH|15.2|37.4|9.9|7.6|15.8|28.4|42.1|slightly, sparser|
|AV021 TRASH|14.0|38.2|19.5|7.7|12.8|22.4|56.5|slightly, busier|
|AV014 CLASS HOPPER|38.2|58.8|8.0|7.0|32.0|25.3|52.9|moderately, sparser|
|Origin of Existence|38.6|65.7|9.2|6.3|41.4|26.4|24.3|averagely, sparser|
|Museum Zoetrope|13.7|29.9|13.9|7.7|49.8|25.8|68.6|averagely, busier|
|SlimeBoy|12.8|27.8|5.7|7.2|73.7|23.1|36.3|highly, sparser|
|FVCK_TOKEN//|70.2|87.8|5.3|4.6|12.2|37.5|10.9|slightly, sparser|
|SENTiENT|51.4|74.1|15.7|4.5|221.6|30.9|54.9|extremely, busier|
|The Exposition|79.0|83.9|8.6|3.8|31.2|43.2|7.7|moderately, sparser|

Source: M3 §7.3–7.5, shown to one decimal. The words compare each work with the 94-work set, so they can differ from M3's, which used smaller sets.

## 7. The vault against what stayed in the hub

**Screen used.** One result searched hub receipts for art-related names and compared 359 NFTs: 102 that moved to the vault and 257 that never did. Of the 257, 84 were still in the hub at the cutoff (M3 §1). The screen is **provisional**: it misses 62 of the 164 moved NFTs, and a name match is not proof of authorship.

Two ratios are shown. **Lift** follows the reference: the group's share of the moved works, divided by its share of all 359 (derived; the highest possible is 3.52). **Against stock** compares moves with what the hub actually held on each moving day; the bracket is the range when any one day is dropped (M3 §7.6). On both, 1 means no difference.

| Group | Moved / all screened | Expected | Lift | Against stock |
|---|---|---|---|---|
| Gavin Shapiro | 6 / 8 | 2.3 | 2.64 | 6.26 (5.27–7.12) |
| Life Death & Cryptoart | 5 / 5 | 1.4 | 3.52 | 16.39 (11.72–18.34) |
| ASIMOVIAN VISIONS | 5 / 5 | 1.4 | 3.52 | 11.49 (9.42–95.00) |
| La Haye Gallery | 7 / 8 | 2.3 | 3.08 | 22.30 (16.62–40.12) |
| Quantity editions (ERC-1155) | 44 / 77 | 21.9 | 2.01 | 3.76 (3.55–3.94) |
| MakersPlace | 3 / 4 | 1.1 | 2.64 | 2.25 (0.00–5.78) |
| Slimesunday | 2 / 4 | 1.1 | 1.76 | 96.00; too little stock to read |
| Art Blocks | 2 / 9 | 2.6 | 0.78 | 1.41 (0.95–3.93) |
| Alotta Money | 1 / 5 | 1.4 | 0.70 | 0.48 (0.00–0.55) |
| "Edition" in the name | 26 / 203 | 57.7 | 0.45 | 0.68 (0.53–0.76) |
| Async | 3 / 22 | 6.3 | 0.48 | 0.18 (0.05–0.21) |
| "Open Edit…" in the name | 13 / 139 | 39.5 | 0.33 | 0.58 (0.21–0.67) |
| Kevin Abosch | 1 / 64 | 18.2 | 0.05 | 0.37 (0.00–0.54) |
| XCOPY | 0 / 10 | 2.8 | 0 | undefined |

Two cautions. XCOPY-labelled works were not in the hub on any moving day (expected count 0.00), so the zero is **not** a rejection; the same holds for the six Micah Johnson entries. The Abosch figure is dominated by 63 entries that stayed behind, and at least one purchase was a batch of open-edition copies.

**Inside single collections**, what moved out of what the hub had:

| Collection | Vaulted / hub had | Source |
|---|---|---|
| Artifex sculptures | 4 of 5 | M1 §3 |
| La Haye Gallery | 7 of 8 in the screen | M3 §7.6 |
| Superglyphs; Redlion "Keepers" | 1 of 2 each | M2 §1 |
| Entropy; Switches | 1 of 3 each | M1 §3; M2 §2 |
| Triangulum | 1 of 5 | M1 §3 |
| House of Lee | 1 of 6 copies | M2 §2 |
| STOICS | 1 of 7 | M1 §3 |
| Punked | 11 of 175 | M1 §3 |
| Meme Ltd. | 13 of 145 | M3 §7.6, derived |
| Rarible shared contract | 4 of 78 | M3 §7.6, derived |
| OpenSea shared contract | 3 of 247 | M3 §7.6, derived |
| Aku chapters held by the hub | 0 of 7 | M1 §3 |
| Operation Bellevue | 0 of 2; both sold | M1 §3 |

The usual gesture is **one representative, not the whole stack**. The exceptions are themed series and Gavin Shapiro. Shared contracts hold many unrelated works, so their low shares say little about taste. The hub's Aku chapters were traded away, and the vault's came straight from Nifty and left again by September 2022.

**Why this is not proof of liking.** Moving a work can also be for safekeeping. Price, period and artist were not matched in these comparisons. Looks cannot be compared at all, because no hub-only work was measured.

## 8. Profile-to-brief evidence record

This is the record a later piece would be briefed from. Under the reference (R1), a supply comparison alone earns only a "comparison draft". Promotion needs the holder's explicit endorsement, or agreement between independent choices against real alternatives. **Nothing here is promoted.** The holder should confirm or reject each line first.

### Candidate relations (comparison drafts)

**1. Looping 3D animation by one maker is kept and vaulted.**
- *Evidence sentence:* Of 102 screened NFTs vaulted from the hub between July 2022 and October 2023, 6 carried Gavin Shapiro's name, compared with 8 of all 359 screened (2.3 expected, lift 2.64).
- *Comparison set:* the 359 screened hub receipts. The direction survives dropping any single day (5.27–7.12 against stock).
- *For:* purchases, burn-redeems and Nifty withdrawals on separate dates; all 9 Shapiro tokens that reached the vault are still there.
- *Against:* small numbers; the name is the test, not the looping; two copies are of one work.
- *Next test:* measure motion in these works and in hub-only animation.

**2. Themed series are completed, not sampled.**
- *Evidence sentence:* Of the same 102, 17 came from three themed series (Life Death & Cryptoart, Asimovian Visions, La Haye Gallery), compared with 18 of all 359 (5.1 expected, lift 3.32).
- *Comparison set:* the same 359.
- *Against:* the three series were picked out after seeing the data; most moves fell in a few sessions in February and June–July 2023; finishing a set is a collecting habit, not a visual trait.
- *Next test:* list every work each series issued, to see which the holder skipped.

**3. Small quantity editions are favoured over name-labelled open editions.**
- *Evidence sentence:* Of the same 102, 44 were ERC-1155 editions, compared with 77 of 359 (21.9 expected, lift 2.01); 13 had "Open Edit…" in the name, compared with 139 of 359 (39.5 expected, lift 0.33).
- *Comparison set:* the same 359. Both directions survive dropping any one day.
- *Against:* token format follows the period and the minting tool; edition sizes were mostly not read; some ERC-1155 works are themselves open editions.
- *Use:* bears on how a work is issued, never on how it looks.

**4. Async works tend to stay in the hub.**
- *Evidence sentence:* Of the same 102, 3 were Async works, compared with 22 of 359 (6.3 expected, lift 0.48); 15 of the 19 that stayed are still held by the hub.
- *Against:* all three vaulted pieces are from one blueprint and have since left the vault; staying in the hub while being kept is not dislike.

### Descriptive only: no comparison, so no preference

| Observation | Evidence sentence | Why it stays descriptive |
|---|---|---|
| Wide spread between flat and dense images | Of 94 hub-sent works measured at 512 px, the middle half had 3.8–16.9% edge pixels | No hub-only work was measured |
| Mid-range colour with vivid outliers | Of the same 94, 52 fall in the moderately, averagely or quite colourful bands and 10 in the extremely colourful band | Same; bands are provisional |
| Detail spread across the canvas | Median 26.7% of contrast in the central quarter of the area | Same |
| Crypto as subject | Recurs in Life Death & Cryptoart, bongdoe, Rey, Shattered Memes, Hypno Froge, Meme Ltd. | Read from titles and text; no count of the alternatives |
| Small works drawn by contract | All 3 dievardump works that came in are held | Three works; two were received in a drop |
| Painterly or hand-drawn origin | Wolfe's two Bitski works and Afternoon Nap are all held | One artist; no process label for the hub's art |
| One chosen out of many | Punked 11 of 175, STOICS 1 of 7, Triangulum 1 of 5 | Traits of the chosen and passed-over tokens were not compared; the 11 Punked moved in one transaction |
| AI in the process | Two or three works state it | Too few, and no count of AI among the alternatives |
| Aku story world | 13 in, 0 held | Chapters came from custody; no demonstrated pick, and departure is not dislike |

### Fields a later brief must carry

- **Chooser and occasion:** hisdudeness.eth, 46 dated sessions. Punked is one occasion, not 11.
- **What was visible:** unproved at the block of the move, for every work.
- **Media version:** the results hold file identifiers for 43 firm picks from 2022 (M1 §4). Thirteen of those works were never measured.
- **Controls to leave free:** palette, density, symmetry, motion speed and subject, until a hub comparison exists or the holder speaks. A lift must never be turned into a setting such as saturation or speed.
- **Copy boundary:** a later work may use general relations and processes only. It must not start from the held images, trait sheets, scripts, vector paths, prompts, audio, logos or palettes. Artist names, project names and seeds stay out of generation inputs, and real credits stay in this research record. Recolouring someone's composition fails the test.

**Questions for the holder.** Is the vault for art you love, or art you want safe? What do you enjoy in Shapiro's loops? Were the Punked eleven hand-picked? Which five works would you show first?

## 9. Every collection that reached the vault

All 151 are listed by first arrival, with shortened contract addresses.

- **Credit levels** are as in section 4; "unknown" means no usable credit.
- **Acquired:** "Nifty→vault" came straight from Nifty Gateway's custody, though some had passed through the hub before. "Nifty→hub→vault" was withdrawn to the hub first. Nifty prices are unknown. Prices are ETH before gas, and totals for batches are marked.
- **In/held** counts distinct NFTs. For editions held in several copies, units are in brackets.
- **Picture vote:**
  - *yes*: the hub moved it and the results accept the image as visible.
  - *likely*: the same, but the Nifty image link could have changed.
  - *open*: the hub moved it, visibility unresolved.
  - *–*: not shown to be a hub choice.
  - *review*: possible spam or phishing; links not opened.
  - *ticket*: the edition doubles as a membership pass.

**First NFT to 2022-07-10 07:00:17 (merge 1 §2, item w01)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Beef Squasher (0x2197..a59a)|charity drop, numbered #156/171|unknown|Nifty→vault|1/0|–|
|BoardRooms: Alotta Money Dart Packs (0x2539..2a70)|pack output, T69 Classic #50/51|Alotta Money · platform|hub listing 0.05, back to Nifty; Nifty→vault|1/1|–|
|BoardRooms Open Editions (0x6e16..9802)|Queen Dartaria #22/132|Alotta Money · platform|Nifty→vault|1/1|–|
|Ludicrous Face Lifting Exercises (0x2e5e..ba49)|drawing, Laughing Stock #44/55|Alotta Money · platform|Nifty→vault|1/0|–|
|FEWO WORLD (0x2250..cb75)|open edition with sneaker offer, #52/280|FEWOCiOUS x RTFKT · platform|Nifty→vault|1/0|–|
|Growing Up Got Old Packs (0x7a78..3491)|pack output, Blob & Block Chain #25/75|Jonathan Wolfe · platform|Nifty→vault|1/1|–|
|Meme Ltd. (0xe460..a264)|redeemable meme-art editions, caps 5–500|Wolfe ×2, Nahiko ×2, Dutchtide ×2, Odious, Aymeric, Junkyard, McDermott, Doyle, Noorlander, REMO · platform|hub: redemptions 0–0.15; listings 0.35 (#214), 1.195 (#226), 0.3 (#227)|13/12|open|
|JonathanWolfe (Bitski) (0x40a4..7956)|ink and acrylic, digitally edited: #29/100, #34/50|Jonathan Wolfe · project|hub received, price unknown|2/2|open|
|The Collision (0xe498..e775)|video edition, Extrusion #218/457|Pak x Trevor Jones · platform|hub listing 1.4|1/0|likely|
|Three Girls, One Cup (0x23f6..9929)|open video edition, CRYPTO TV #208/287|Alotta Money · platform|Nifty→hub→vault|1/0|likely|
|NFTBoxes (0x6d45..0751)|curated monthly box art, 5 works in 6 copies|Alotta Money ×3, Diego Rodriguez ×2, Tim Maxwell · contract|hub: listings 0.195, 0.395, 0.009; 3 received|6/5|yes|
|NFTBox (0xf876..6af9)|reserved box 158/800, not a single artwork|unknown|hub received|1/1|open|
|Aku: The Moon God (0xe1bd..c67b)|character open edition, Genesis.001 #578/1402|Micah Johnson · platform|Nifty→vault|1/0|–|

**2022-07-10 07:00:17 to 07:24:37 (merge 1 §2, item w02)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Aku: Chapter II (0x4096..4d0f)|animation, #624/706|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku (custom contract) (0x6c93..f7f3)|Chapters III #176/570 and IV #1014/1024|creator string in contract data|Nifty→vault|2/0|–|
|Aku Chapter V: Glitch (0x5e2d..2b32)|#711/1931|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku Chapter VI: Home (0xf9a5..2ca9)|#273/1854|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku Chapter 7: Candle (0x0014..0595)|#486/2042|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku Chapter VIII: Origin (0x1a06..754c)|#404/2316|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku Chapter IX: The Mission (0x6799..9505)|#371/1846|Micah Johnson · platform|Nifty→vault|1/0|–|
|Aku Chapter X: The Finale (0x40f2..5974)|10-minute open edition, #737/1744|Micah Johnson · platform|Nifty→vault|1/0|–|
|My Robben Island (0xec13..8d85)|illustration, The Window #62/62|Nelson Mandela · platform|Nifty→vault|1/1|–|
|Artifex (0x2d82..fd72)|3D sculptures of artists' works, editions of 100|Gavin Shapiro, Jonathan Wolfe, Raf Grassetti, Coldie; maker DurkAtWork · platform|hub listings 0.125, 0.1, 0.3, 0.2|4/3|yes|
|Something For Everyone (0x0974..5e32)|animated open edition, #68 and #346 of 448|Gavin Shapiro · platform|hub received #68; Nifty→hub #346|2/2|likely|
|Two Zoetropes (0xde20..0afd)|animation of a 3D-printed zoetrope, #26/125, ranked auction|Gavin Shapiro · platform|Nifty→hub→vault|1/1|likely|

**2022-07-10 07:24:37 to 07:45:58 (merge 1 §2, item w03)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Milk Monitor (0xb28c..678d)|3D motion with sound, 24/7 #69/83|Perry Cooper · project|Nifty→hub→vault|1/1|yes|
|It's A Party And You're Invited (open) (0x4eb0..8f5a)|3D motion with music, Lazy River #22 and #32 of 140|Gavin Shapiro x Yung Bae · project|#32 hub listing 0.1; #22 Nifty→vault|2/2|yes (#32)|
|14:59 (0x0971..093a)|still with print, The Miner: Proof of Work #22/50|Dave Pollot · project|Nifty→vault|1/1|–|
|MAN VS MACHINE (0x6f0e..4848)|AI-assisted animation, 5-minute gated edition, #438/508|Trevor Jones x Ice Cube · project|Nifty→vault|1/0|–|
|Mad Pups Curated Drop (0x65a5..227b)|still, Same Time, Same Place #24/30|Hola Lou · platform|Nifty→vault|1/1|–|
|Core (0x8149..fa67)|digital sculpture, Greed #100/150|Raf Grassetti · project|Nifty→vault|1/0|–|
|Circumnavigation (0x8574..6a82)|image that changes with BTC/ETH, III – Bronze|Dave Pollot · project|Nifty→vault|1/0|–|
|WHITE CRENSHAW (0x64c6..fa92)|gated video, You Already Know #88/139|Ice Cube & Silly Gabe · project|Nifty→vault|1/1|–|
|Circumnavigation, collectors only (0x58a1..0d6f)|changing image, 4 states, Circumnavigation I|Dave Pollot · project|Nifty→vault|1/1|–|
|The Crystal Crypt (0x42c9..94cd)|time-based, Abundance #11/20|Goldweard · platform|Nifty→vault|1/1|–|
|Waves (0xda44..a912)|gated edition, Luck #80/100|Raf Grassetti · platform|Nifty→vault|1/0|–|
|World War 3 Bunker Fund (0x9e1a..b3b9)|video, It squirt #7/15|Lushsux · platform|Nifty→vault|1/0|–|
|Operation Bellevue (0xe71a..7f6e)|graffiti-linked, Force Multipliers #22/247|Futura 2000, 13thWitness · platform|Nifty→vault|1/1|–|

**2022-07-10 07:45:58 to 2022-07-15 21:41:45 (merge 1 §2, item w04)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Ethertales Second Collection (0xdabe..6ef7)|narrative still, Answers #126/167|BakaArts · platform|Nifty→vault|1/1|–|
|Feel free to screenshot (0xd313..0869)|NFT-joke videos, #66/66 and #9/33|Lushsux · platform|one Nifty→vault; one Nifty→hub→vault|2/0|likely (#9)|
|Token Drops 21 (0xa88b..119a)|Wild Ride #63/140|Deluxx Fluxx · platform|Nifty→vault|1/1|–|
|Burn Hollywood burn 2 (0xe928..873e)|5-minute gated edition, #67/171|Whisbe + Jack Maschka; title says DotPigeon · platform|Nifty→hub→vault|1/0|likely|
|ROBNΞSS (0xe529..f5f3)|glitch painting, SUPERNATIVE CITIES|ROBNESS · platform|hub received in a distribution|1/0|yes|
|lofi beats to contemplate annihilation (0x894c..ae72)|audiovisual, STUDY #20/57|David OReilly x Flying Lotus · platform|Nifty→hub→vault|1/0|likely|
|INSANE CRITTERS (open) (0x6af8..8ce9)|character animation, Liplet #214/269|Zach Hadel, Michael Cusack · platform|Nifty→hub→vault|1/1|likely|
|Birth Of A New Day (0x1262..4d7a)|Distant Lovers #21/71|Kidmograph x Dream Catalogue · platform|Nifty→hub→vault|1/1|likely|
|Les Pays Bass (0xd49c..3d72)|The Calm Before The Storm #36/159|Bassjackers · project|Nifty→hub→vault|1/1|likely|
|The Magic of Moving Images 2 (0x968d..4758)|burn reward, Where Are His Parents? #44/65|Justin Roiland · project|Nifty→hub→vault|1/0|likely|
|THE G DROPS COLLECTION (0x8067..5900)|Dub Drop #9/9|Gramatik x DarkPxl · platform|Nifty→hub→vault|1/0|likely|
|OpenSea Shared Storefront (0x495f..7b5e)|AD: №13; BASKET SIZE; Commode #25|Kevin Abosch (BASKET SIZE) · platform; others unknown|hub purchases 0.05, 0.1111, 1.69|3/1|open|

**2022-07-15 21:41:45 to 2022-09-17 16:08:35 (merge 1 §2, item w05)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|INSANE CRITTERS UNCOMMON (0x244d..1bc5)|character animation, Splim #98/150|Zach Hadel, Michael Cusack · platform|Nifty→hub→vault|1/1|open|
|Rarible (0xd07d..2430)|papercraft, GIF, card, one untyped work|Alotta Money customised The Dreadnought · platform; others unknown|hub listing 0.08; 3 received|4/3|yes|
|Follow the White Rabbit (0x0a2c..5f10)|audiovisual open edition, #4/44|Future Art · platform|Nifty→hub→vault|1/1|open|
|ENS names (0x57f1..ea85)|0xkunst.eth and nfthek.eth: names, not art|none|hub registrations 0.0145, 0.0147|2/2|not art|
|Unfoldrian (0x778e..7ca2)|generative motion, unfolding trees, #12|Adam Swaab · platform|hub listing 1.3|1/1|yes|
|Async Blueprints (0xc143..c1f3)|programmable art, Thousand Headers Coterie|Alotta Money · platform, weak|hub listings 0.2459, 0.435; own mint 0.2|3/0|open|
|Akutars (0xaad3..1fa9)|3D avatars #660, #7712|Micah Johnson · project, weak|hub airdrop; listing 3.33|2/0|yes|
|Mega OG Chapters (0x8a34..6fdd)|Aku chapter animation|unknown|hub airdrop|1/0|yes|
|MakersPlace (0x2963..e6d1)|Cinema Cars dioramas, supply 10 each|Aymeric · platform|hub purchases 0.15 each|3/3|yes|
|$LONDON Gift (0x7645..81af)|commemorative generative tile|unknown|hub mint, 0 ETH (1,559 LONDON)|1/1|yes|
|512Print.sol, [sol]Seedlings (0xea61..9fcf)|on-chain SVG, 10Print variation|@dievardump · contract|hub received from the drop|1/1|yes|
|Genesis.sol, [sol]Seedlings (0x5d46..a110)|on-chain SVG grid|@dievardump · contract|hub received from the drop|1/1|yes|
|Art Blocks (0xa7d8..d270)|long-form code: Gazettes #78, pseudomods #229|Redlioneye Gazette; erin bee · project|hub mint 0.15; listing 0.12, arrived through a third wallet|2/0|yes (Gazettes)|

**2022-09-17 16:08:35 to 2022-12-05 12:43:47 (merge 1 §2, item w06)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|After The Party (0xf6fa..5313)|video, 7/30|Bassjackers · platform|Nifty→hub→vault|1/1|open|
|STOICS (0x1263..5df5)|character trait series, #4454|Gabe Weis · platform, weak|hub mint, 0.2997 for 3|1/0|open|
|It's A Party And You're Invited (0xc7d3..295f)|3D video, Afterparty Supreme 6/10|Gavin Shapiro x Yung Bae · platform|hub listing 0.5; arrived through a third wallet|1/1|–|
|Alotta Money by Arthr (0x3565..6a77)|NFT.London tribute, free timed edition|Arthr · platform|vault mint, free|2/2|–|
|Art Blocks Explorations (0x942b..5c8a)|long-form code, Friendship Bracelets ×3|Alexis André · project|2 vault claims, free; 1 hub received|3/0|yes (1 of 3)|
|Punked (0xbe10..6523)|pixel avatars recording corporate violations|unknown|hub: 5 from a mint of 50 for 0.1; 6 from an admin mint|11/11|yes|
|Transcendent (0xdd5f..584e)|3D video, Resonance 45/50|Raf Grassetti · project|Nifty→hub→vault|1/1|open|
|Entropy (0x01cc..5480)|on-chain HTML drawn from block data|Nahiko · project|hub mint 0.1|1/0|yes|
|September (Post) (0x7c2a..f638)|monthly still edition|Vinnie Hager · platform|hub received|1/0|yes|
|Creation of Time (0xd3da..b50b)|still edition|Muhju Art · platform|hub mint 0.0333|1/1|yes|
|Patience (0x273d..e6f1)|serial release, #6 and #7|@giorgiobalbi · source notice, weak|hub mint, 0.3 for 2|2/2|open|
|Triangulum (0x8c28..14f8)|geometric generative, #103|Farmoore Art · project|hub mint, 0.1 for 5|1/1|open|
|The Juice (0x32c8..4bbb)|still edition|3peace · platform|hub mint 0.069|1/1|yes|

**2022-12-05 12:43:47 to 2023-01-07 04:28:47 (merge 2 §2, item w07)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Superglyphs (0x4d15..91ff)|chain-rendered SVG|dievardump · project|hub free claim, 1 of 2|1/1|yes|
|Redlion Artdrops (0xc88f..7fd0)|3D still, Keepers of the New World|Scott Bateman · platform|hub free claim, 1 of 2|1/1|yes|
|LIVE// (0x9794..fbf2)|open-edition still|FVCKRENDER · platform|1 vault mint, 1 hub claim, free|1 (2)/0|yes|
|Saint MG Editions (0x9f69..4342)|Evil Game, Burn to Deghell, Kingxz of ETH|Saint MG · platform|hub mints 0.1554 (2), 0.00069 + burn, 0.1014 (3)|3/3|yes|
|MABLAB (0x7ec3..8f15)|3D and digital painting, SINGULARITY, supply 100|MABLAB · platform|hub listing 0.074|1/1|yes|
|Capsule House Curated (0xde37..5aaf)|animation with sound, Yokai Tower, supply 496|Camila Nogueira, Catarina Silva, Purrple Cat · platform|hub allowlist mint 0.03|1/1|yes|
|Ava Ghayoumi Editions (0x7e1d..009a)|animated GIF, Flesh and Bone, supply 15|Ava Ghayoumi · platform|hub mint, 0.052 for 2|1 (2)/1 (2)|yes|
|2FAC3 X (0xe1a6..7d05)|glitch GIF, supply 46|emXart · platform|hub mint 0.01|1/1|yes|
|ɅLFIE (0x9efa..114f)|media lost, token later burned|unknown|hub mint 0.1|1/0|open|
|Stickers (Async Blueprints) (0x86c5..8691)|layered collage, street-art tribute|louis16art · platform|hub mints 0.025 + 0.05|3/3|yes|
|CryptoMorph ChainGuardians (0xfa69..699a)|media lost, #484|unknown|hub listing 0.0475|1/1|open|
|CryptoMorphMint (0x9255..e24d)|media lost, ×3|unknown|hub listings 0.075, 0.085, 0.085|3/3|open|

**2023-01-07 04:28:47 to 2023-01-29 14:25:11 (merge 2 §2, item w08)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|The Only Constant Thing Is Change (0xa134..5623)|still edition|Vinnie Hager · platform|hub redemption, 0 ETH|1/1|yes|
|Dots by Arrotu (0x3dd5..ef9e)|layered-trait collectible, #65|Arrotu · project|hub mint 0.02|1/1|yes|
|Baeige Open (0xd43f..6f2b)|reflective still, Finding peace|Baeige · platform|hub mint 0.05|1/1|yes|
|Tranquility (0x1949..5d1a)|still with verse|Leafswan · platform|hub mint 0.02|1/1|yes|
|The Price Is Almost Right (0x9e27..d0ef)|HTML satire of AI valuation, ×2|Nahiko · platform|vault mint, 0.2 for 2|2/0|–|
|archive edition (0x055f..bcca)|crypto-culture GIFs with Morse text, 4 works|bongdoe · platform|hub: mint, redemptions, listing 0.058|4/1|yes|
|The Glitchin 60s (0x89d6..cd31)|frog-meme glitch GIF, Hypno Froge|abfro · platform|hub mint 0.0069|1/1|yes|
|Dislexia (0x4039..d3f6)|GIF, SURROUNDED PRESPECTIVE|Alexafier · platform|hub mint 0.0069|1/1|yes|
|Shattered Memes (0xe5b6..c7e0)|still with poem on crypto safety|Snepsid · platform|hub mint 0.01312|1/1|yes|
|Project Ghost// (0x05dd..6ba7)|ranked auction, staged reveal, #29|FVCKRENDER · platform|hub bid 0.72, net 0.5469|1/0|open|
|TIMEPieces x Deepak Chopra (0xdffa..2a4e)|magazine cover editions ×4|Rachel Stewart, Brobel Design, Dominique Cro, Sarah Richardson · platform|1 delivered; 3 vault mints for 0.231|4/4|–|
|MidnightBreeze (0xd9c0..f05d)|generated banners from hand-painted parts|Dutchtide · project|hub mint batch 0.345; listing 0.08|2/0|yes|
|Rey 1155 (0xcdc7..e731)|community tribute still, CLASS OF 2022|Rey · platform|hub mint 0.069|1/1|yes|

**2023-01-29 14:25:11 to 2023-02-16 20:49:35 (merge 2 §2, item w09)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|NFC 23 Access (0xdc47..fa52)|event pass, #447|none|airdrop|1/1|not art|
|Checks (0x34ee..d6f9)|on-chain generative edition, #528|unknown|hub mint, 0.0198 for 3|1/0|yes|
|NessGraphics Open Editions (0x94d6..7013)|glitch, burn-redeem output|NessGraphics · platform|hub burned 5 copies bought for 0.345|1/0|yes|
|Exhaler (0x6682..8a2f)|still|ThankYouX · platform|hub mint 0.068|1/0|yes|
|GRIFT DISTRICT (0x3f1a..4f63)|sci-fi still|NeonGlitch86 · platform|hub mint 0.086|1/0|yes|
|Max Osiris (0x1041..6700)|animated GIF, #44|Max Osiris · name only|hub mint 0.01337|1/1|yes|
|TIMEPieces: Artist Spotlights (0xfb08..8737)|3D logo edition, 4 copies|Artifex · platform|4 airdrops|1 (4)/1 (4)|–|
|The Mint Memes (0x3820..bb47)|free-mint meme, Free Mint GM|Warrenhimself · platform|vault mint, free|1/1|–|
|OPEN EDITION BY KEVIN ABOSCH (0xd04f..bb2d)|conceptual open edition, #1816|Kevin Abosch · name only|hub mint, 0.12 for 4|1/0|yes, weak|
|La Haye Gallery (0x4254..4d24)|themed gallery series, GIF and glitch, 9 works|alperaym, RedruM, Michelle Viljoen, p4stoboy, 0009, DeltaSauce, SamJ, Dominikus, Jord Hammond · platform|hub: 5 ticket redemptions, listings 0.13, 0.089; 2 received|9/9|yes (7 of 9)|
|v0da (0x8b5e..04d1)|animated horror clips, Shelter, Road of fear|v0da · platform|hub mints 0.01 each|2/2|yes|
|✓erified (0x1218..9820)|on-chain SVG badge from an avatar, #130|none|hub-paid mint 0.0048, straight to vault|1/1|–|

**2023-02-16 20:49:35 to 2023-06-08 10:45:59 (merge 2 §2, item w10)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|KNDL (0x1d38..ba53)|free claim, #858|Kevin Abosch · name only|vault mint, free|1/0|–|
|Seven Woodland Tales (0xbadf..c9ec)|narrative open edition, #3|GilenART · platform|hub mint 0.0205|1/1|yes|
|Fvck That Noise (0x3318..b66d)|photograph plus painting|Dolce Paganne, DarkMarkArt · platform|hub mint 0.0895|1/1|yes|
|GHOST// (0xc05f..72c2)|mass mint sent by the creator|FVCKRENDER · platform|delivered unasked|1/1|review|
|Rendering in Progress (0x2c3a..205e)|retro-game editions with burn steps|Aymeric (one ID) · platform|vault mints 0.01695 in all|4 (12)/3 (7)|–|
|House of Lee: Genesis (0x091f..eaaa)|edition with pass wording|Maciej Kuciara, pplpleasr · platform|hub mint 0.0255, 1 of 6|1/1|ticket|
|Switches (0xc19c..c0cf)|#82, primary auction|unknown|hub purchase 0.2|1/1|yes|
|MAELSTROM (0x3e48..a03a)|claim|Victor Mosquera, ThankYouX · platform|hub redemption 0.00099|1/1|yes|
|Slimesunday Editions (0x8b7f..9039)|time-based collage, Windows 95, SlimeBoy|Slimesunday · platform|hub mint 0.0805; burn-redeem 0.00099|2/0|yes|
|Explorations (0x665d..2253)|#5/101|Ekaitza · name only|Nifty→vault|1/1|–|
|Legends (0x0100..7f09)|The Minotaur #130/212|Paul Reid · name only|Nifty→vault|1/1|–|
|Digital Renaissance (0x5d06..c910)|OG Collector #4/5, Crypto Degen #5/5|unknown|Nifty→vault|2/2|–|
|Jonathan Wolfe Editions (0xeb5e..191a)|digitally edited acrylic, Afternoon Nap|Jonathan Wolfe · platform|hub mint 0.0805|1/1|yes|

**2023-06-08 10:45:59 to 2023-07-01 18:27:23 (merge 2 §2, item w11)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|Keyboard Not Found / Your Keys (0xcaf9..f3d6)|image that changed over time|batz · project|hub mint, 0.0507 for 3|1/0|disputed|
|Requiem for Surrealism (0x009c..2bcd)|digital Surrealism, capped edition|mendezmendez · project|hub listing, 250,000,000 PEPE|1/0|yes|
|Escher Exclusive 5 (0x0fcb..8f98)|Escher-themed, Too weird to live, too rare to die!|Arsonic · project|hub listing, 0.1095 for 3 items|1/0|yes|
|Gavin Shapiro Editions (0xc317..ed86)|Modern Still Life; Museum Zoetrope|Gavin Shapiro · project|hub burn-redeem, 0.00069 each|2/2|yes|
|Life Death & Cryptoart 2 (0xf350..bded)|GIF, Counting Down Eternity|Pop Wonder · project|hub listing 0.099|1/1|yes|
|Life Death & Cryptoart 3 (0x701c..2142)|still with poem, WGMI.EXE|Pixelord · project|hub listing 0.03|1/1|yes|
|Life Death & Cryptoart 4 (0x6ecf..27ac)|Future with CryptoLIFE or DEATH|Nadiia Forkosh · project|hub mint, fee 0.00069|1/1|yes|
|Life Death & Cryptoart 5 (0xbd4d..8a3c)|video, Death or Glory|Reylarsdam · project|hub mint, fee 0.00069|1/1|yes|
|ASIMOVIAN VISIONS (0xb9ce..ef89)|sci-fi story series, 5 works|Nahiko LSB · project|hub mints 0.0205–0.1005|5/5|yes|
|oncyber destinations (0x449f..2489)|3D gallery rooms, #159, #160|unknown; SHILLR · project|1 vault mint, 1 hub mint, free|2/2|space, not art|
|The Capstone Collection (0xf856..5ca0)|video, God's Database #91|unknown|Nifty→vault|1/1|–|
|A smile worth ALOTTAMONEY (0x0158..56e0)|memorial oil portrait, free edition, #1798|Violet P Jones · contract name|Nifty→vault|1/1|–|

**2023-07-01 18:27:23 to cutoff (merge 2 §2, item w12)**

|Collection (contract)|What it is|Credit · level|How it was acquired|In/held|Picture vote|
|---|---|---|---|---|---|
|The Oath (0x65dc..5386)|video edition, #9295|Trevor Jones, Apollo Entertainment · platform|Nifty→vault|1/1|–|
|ALIENQUEEN's 420 (0x516a..134f)|stills, Take Me Higher, Out Of My Mind|AlienQueen · platform|Nifty→vault|2/2|–|
|Lagunak Vol. 1 (0x9fed..2873)|collaboration videos ×3|Muga with Des Lucrece, Van Orton, Bryan Brinkman · platform|Nifty→vault|3/2|–|
|Creeptures (0xe3d6..29c1)|character animation, Dunafu|Marco Mori · name only|Nifty→vault|1/1|–|
|JIVINCI (0x6949..804b)|virtual-space still, Origin of Existence #143|jivinci · platform|hub mint 0.0395|1/1|yes|
|FVCK_TOKEN// (0x47b6..d99d)|video and access pass, #139|FVCKRENDER · platform|hub burned 10 avatars, fee 0.00099|1/0|yes|
|Life Death & Cryptoart 6 (0xee85..f5aa)|GIF, SENTiENT|sauce_k · platform|hub mint, fee 0.00069|1/1|yes|
|AndyMurrayWimbledon77 (0x0feb..0d57)|algorithmic video from sports data, The Exposition|project only|hub mint 0.0775|1/0|yes|
|BlurAirdropPackage (0x538f..8942)|mass distribution, possible spam|unknown|received unasked|1/1|review|
|Unnamed contract (0xe910..7836)|repeated claims titled Wood, Copper, Silver, Gold|unknown|vault mints, free|4 (54)/4 (54)|–|
|Pirate Nation Mystery Chest (0xd2bd..87ca)|game item, #13224|project|vault mint, fee 0.0005|1/1|not art|
|TenNeighbors (0x5f82..e7ed)|on-chain pixel grids, ×4|unknown|vault claims, free|4/4|–|
|genesiseth.net (0xbbd6..0f4d)|domain lure, possible phishing|unknown|received unasked|1/1|review|

In/held: M3 §7.1. The unnamed contract's units are corrected to 54, as explained below. Names and prices: the merge and item in each heading.

## 10. Coverage, conflicts and blind spots

**Conflicts between results, and how they were settled:**

| Question | Reading used here | Basis |
|---|---|---|
| Edition units in: 159 or 141? | 159 | One result removed repeated-looking rows (173 to 155). The 18 missing units are exactly the gap on the unnamed contract `0xe9105b…7836`, 54 against 36. With them restored, all 304 arrivals add up |
| Edition units held: 115 or 133? | 133 | Same 18 units; the window results also add to 133. Not rechecked on chain |
| Held from the February–June 2023 window: 15 or 14? | 14 | 18 came in and 4 are named as gone; 14 also makes the vault total 173 |
| Akutar #7712: 3.33 ETH or 0.318491 WETH? | 3.33 ETH purchase | The WETH figure is a later loan repayment (M1 §2) |
| CryptoMorphMint: two or three payments? | Three: 0.075, 0.085, 0.085 ETH | M2 §2 |
| Nifty tokens on 2022-07-10: 39 or 32? | 32, plus 13 in 2023 | Sum of the collection rows |
| Who is `0xe052113b…`? | Nifty Gateway's custody wallet | Etherscan label cited in M1; M3 left it unidentified |
| Hub history rows: 12,187 and 4,174, or 12,185 and 4,126? | Unresolved | The hub-to-vault counts agree either way |

**What the looks do not cover.**
- **The first vault days.** The visual result for arrivals before 2022-07-15 21:41:45 failed. Twelve firm picks there have no measurements: five NFTBoxes works, four Artifex sculptures, *24/7*, *Lazy River* and *SUPERNATIVE CITIES*. So the measured look **under-represents the Nifty period and Gavin Shapiro**.
- **Lost or unreachable media.** Eleven works in the next window could not be rendered, among them STOICS, Patience ×2, Triangulum, Creation of Time, SINGULARITY, ɅLFIE and the CryptoMorph pieces. Two more failed in the following window.
- **The hub's own art.** None was measured. This is the largest gap for any claim about visual preference.

**What the chain cannot show.** Nifty Gateway purchases, their prices and dates, and who ordered each withdrawal. Why unasked deliveries arrived. The role of `0x0d272a15…` and `0x55df7d6d…`. Motive: taste, safety or housekeeping.

**Source quality.** When sources were read again, some no longer held or did not say what was quoted. The counts are 13 across the 2022 window results (M1 §5), 22 across the later ones (M2), 2 and 11 in two of the visual results (M3 §5), and 2 in the identity result (M4). The results do not say which sources failed, so artist credits, edition descriptions and the June 2023-onward measurements deserve the most caution. Transfers, blocks and transaction values rest on repeatable chain queries.

**Not done.** Feature lift on long-form works, a hub-side visual comparison, edition ceilings, full order decoding, and any check with the holder. Three items stay under review as possible spam or phishing (GHOST//, BlurAirdropPackage, genesiseth.net). That is a caution, not a verdict.

## Sources

**Merged results** (data inputs to this report, identified by SHA-256):
- M1, first arrivals to 2022-12-05: `8f171ba08ce5dc10af9e9ade873114ba6059f343d952a590e405a80b39f0ebac`
- M2, first arrivals from 2022-12-05 to cutoff: `4f08114fb1042696ac1c433a8c31fe9e226dc577b68aa9a28850d7bebccd9028`
- M3, looks, vault against hub, modes and movements: `5939e0c04656632667466018dc9321757f9dab0dffad56a0361c8dedfccb6659`
- M4, public identity: `9a3b5e42039b0a645fb57d946641b2a387e3defad9221f64e1d17b4bb140f5b0`

**Method references** (read in extracts for this report):
- R1, D.S.I art taste reference: https://api.imd.fun/artifacts/e08dd29cbc983d8a1e69247295ab62cbe59ace00a1b84afd2ed25bdf82ffd8ee
- R2, D.S.I collector reference, for the split between art, avatars, names, passes and review items: https://api.imd.fun/artifacts/45d175386d55ac6eb21e93a1ab3ab970885f71f0c83e2b40b35a9b11fed45f50

**Chain data behind the results** (queried by them, not again here):
- Vault single tokens: https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=account&action=tokennfttx&address=0x7eca4f3d197da34c5761fc707326ef29935bc4d3&sort=asc
- Vault editions: https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=account&action=token1155tx&address=0x7eca4f3d197da34c5761fc707326ef29935bc4d3&sort=asc
- Hub: the same calls with the hub address, restarted at the last block every 10,000 rows. Add `contractaddress` for one collection.
- Cutoff block: https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=block&action=getblocknobytime&timestamp=1797638400&closest=before
- Display name: https://api.routescan.io/v2/network/mainnet/evm/1/etherscan/api?module=proxy&action=eth_getTransactionByHash&txhash=0xe0f345c6a3a4d1d04cc2668ff1912d86c479e9229e5628fe18cab7adb0e69682
