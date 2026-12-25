# IMD PICKS visual redesign: delivery for approval

**Status: ready for the owner's review. Nothing was merged into the original repository and nothing was deployed. imdpicks.com is untouched. Production waits for explicit approval.**

The redesign is finished as a reviewable commit with screenshots and test evidence. One requested item is missing: **no hosted preview URL exists** (details in section 1). The canvas-drawn PDF download was deliberately not restyled (section 9).

## 1. What was asked for, and where it is

| Asked for | Delivered |
| --- | --- |
| Preview URL | **None.** The preview job finished without a hosted address. It delivered a repository holding a ready-built static copy instead: [launch-3894-publish-isolated-review-preview](https://github.com/identity-md-launches/launch-3894-publish-isolated-review-preview), commit `93418a48a6db4c233ac5d7a79b498d2af76f6896`, folder `dist/`. That copy was built from `c7f8eb9`, one wave behind the final commit (section 2). |
| Branch and commit | Repository [identity-md-launches/goal-3893-imd-picks-visual](https://github.com/identity-md-launches/goal-3893-imd-picks-visual), branch `main`, commit **`ba0ddc7eaa44b14ea83191722240dbafa9327da7`**. This is a separate, isolated repository, not a branch of the original. |
| Comparison base | `AgentStewLC/launch-3500-imd-picks-complete` at `b2e82a918815eb99d7a93784fee0af4e02c189f2`, still that repository's HEAD when this was written. It was imported unchanged as commit `716b41baf0590ab0860000371592cd702157fcf3`. |
| Screenshots | 347 images in [docs/redesign/screenshots/](https://github.com/identity-md-launches/goal-3893-imd-picks-visual/tree/ba0ddc7eaa44b14ea83191722240dbafa9327da7/docs/redesign/screenshots) and 225 before/after QA images in [docs/redesign/qa/](https://github.com/identity-md-launches/goal-3893-imd-picks-visual/tree/ba0ddc7eaa44b14ea83191722240dbafa9327da7/docs/redesign/qa). Index in section 7. |
| Change and test summary | Sections 3 to 6. |
| No merge, no deployment | Confirmed. No branch was created in the original repository; nothing there changed. |

## 2. The preview, plainly

- The network's record of the preview job (`565970a9-4154-46ed-896d-f11b53546f84`) reads: state completed, site none, host false. It lists the repository above and a pull request inside that same preview repository. No address was issued, so none is given here.
- The preview repository's `dist/preview-commit.txt` contains `c7f8eb93ba6a5561b787c2ac3f876039e353f4cf`. Its stylesheet is `assets/index-BK8Y1ztg.css`, 285,337 bytes, which is what `c7f8eb9` builds. The final commit builds `assets/index-ClTLLCHj.css`, 292,275 bytes.
- **What the final commit adds over that preview copy:** seven stylesheet corrections from the last wave. The important one is that printed reports were white text on white paper at `c7f8eb9`; this is fixed at `ba0ddc7`. The others are in section 3 under "Last-wave corrections".
- To see the final look, build it (about one minute):

```sh
git clone https://github.com/identity-md-launches/goal-3893-imd-picks-visual
cd goal-3893-imd-picks-visual && git checkout ba0ddc7eaa44b14ea83191722240dbafa9327da7
cd web && npm ci && npx vite build && npx vite preview
```

Use `npx vite build`, not `npm run build`: the latter runs tests first that need `contracts/` files the isolated repository does not carry. A static copy has no `/api/` routes, so some schedules show the app's own "could not load" message; that is the app's real behaviour off its production host, not a mock-up.

## 3. What changed on screen

**Direction.** Premium broadcast sports media first, with restrained Swarm detail. Midnight navy surfaces (`#060B14`, `#0F1A2B`, `#182740`), mint for actions, blue (`#6CB4FF`) for figures, one accent colour per sport, and gold (`#F5B83D`) reserved for the first pick. Headings use Archivo (open licence, self-hosted, 34,928 bytes). No mascot: the existing small "Pepe Run" link and "Powered by IMD Swarm" line stay as they were, secondary. No decorative gradients were added, and no dependency.

**How it is built.** One additive layer, `web/src/redesign/` (custom properties, base rules and twelve surface sheets), loaded after the existing stylesheets. The existing CSS files are untouched.

| Surface | What changed | Sheet |
| --- | --- | --- |
| Header, menus, dock, footer | Dark masthead, clearer current-page mark, language and account controls, notification panel, selection dock, footer aligned with page content. Ten shell defects found in the browser were fixed (panel off-screen on tablets, dock covering the footer, controls under 44 px, and others). | `chrome.css` |
| Homepage | Real hockey photograph behind a diagonal scrim, large headline, "Next up" strip, sport gallery with whole photos above captions, ruled pricing, three-step explainer. | `homepage.css` |
| Sport pages | Angled photo banner per sport, sport accent on banner, chips and finder; 317 sport names and aliases mapped to accents. | `sports.css` |
| Calendars, event lists, live scores | Cards separate league, time, teams and bookmaker lines; tabular figures; day headings; selected state with sport rail; steady loading placeholders. | `events.css` |
| Selection builder, Stake slip | Ticket-style slip with sport edge, count pill, 44 px remove targets, highlighted price tier, one full-width action. | `builder.css` |
| Swarm research screens | Request form, progress stages, waiting, refusal and recovery notes in navy panels; one restrained pulse while researching. | `swarm.css` |
| Checkout, funding, swap | Amount prominent, numbered panels, warnings at full contrast with distinct symbols, wallet chooser and swap layout. Appearance only. | `checkout.css` |
| Dashboard, account, history | Disconnected dashboard, saved selections, history rows, receipts, status pills. | `account.css` |
| Track Record, admin | Metric figures, calibration chart, bars, backtest table, admin gate. | `record.css` |
| Reports on screen | Sport-coloured cards. Gold BEST PICK label and large selection first; then probability (blue, boxed, with bar), confidence chip, risk chip, odds (boxed), explanation under a rule, alternative in a sport-edged inset. | `report.css` |
| Reports on paper | White-paper print sheet for A4 and Letter: dark text, boxed first pick, separate probability, risk, odds, explanation, alternative; controls hidden; cards kept whole where they fit. | `report-print.css` |
| How It Works, empty, error and loading states, private-report gate | Numbered tutorial, unified notices with state symbols, 44 px link targets. | `info.css` |

**Photography.** 17 image files were replaced in place with real, licensed photographs (same file names, so no markup changed). The AI-generated hockey cover used as the home hero and NHL banner is now a photograph. 8 files in the same groups were kept because nothing clearly better was found. `hero.webp` and `og.jpg` were not touched. No logo was replaced.

| File | Photograph | Author | Licence |
| --- | --- | --- | --- |
| `swarm-ice`, `swarm-ice-mobile` | [Men Playing Ice Hockey](https://www.pexels.com/photo/men-playing-ice-hockey-19909823/) | Vadim Braydov | Pexels |
| `nhl` | [OvechkinKuba2010WinterOlympics](https://commons.wikimedia.org/wiki/File:OvechkinKuba2010WinterOlympics.jpg) | s.yume | CC BY 2.0 |
| `nba` | [Basketball Game Dunk in Action](https://www.pexels.com/photo/exciting-basketball-game-dunk-in-action-30555529/) | Rodolphe Asensi | Pexels |
| `nfl` | [American Football Game Under Stadium Lights](https://www.pexels.com/photo/american-football-game-under-stadium-lights-41026902/) | Caleb Lamb | Pexels |
| `football` | [World Cup 2014 final](https://commons.wikimedia.org/wiki/File:Germany_and_Argentina_face_off_in_the_final_of_the_World_Cup_2014_-2014-07-13_(5).jpg) | Danilo Borges / copa2014.gov.br | CC BY 3.0 |
| `rugby` | [NZL lineout, 2017](https://commons.wikimedia.org/wiki/File:2017.08.19.20.42.05-NZL_lineout-0001_(35901653713).jpg) | davidmolloyphotography.com | CC BY 2.0 |
| `ufc` | [USMC-111210-M-GL246-016](https://commons.wikimedia.org/wiki/File:USMC-111210-M-GL246-016.jpg) | United States Marine Corps | Public domain |
| `motorsports` | [Williams FW44, 2022 British Grand Prix](https://commons.wikimedia.org/wiki/File:Nicholas_Latifi_drives_the_Williams_FW44_during_the_2022_British_Grand_Prix.jpg) | Timfilbert | CC BY-SA 4.0 |
| `volleyball` | [Rio 2016 men's final](https://commons.wikimedia.org/wiki/File:Final_do_v%C3%B4lei_masculino_no_Maracan%C3%A3zinho_1039338-21082016-_mg_002.jpg) | Fernando Frazão / Agência Brasil | CC BY 3.0 BR |
| `handball` | [Poland v Croatia, Rio 2016](https://commons.wikimedia.org/wiki/File:Quartas_de_final%2C_Pol%C3%B4nia_x_Cro%C3%A1cia.jpg) | Cristiana Giustino | CC BY-SA 4.0 |
| `water-polo` | [Bernardo Gomes, Rio 2016](https://commons.wikimedia.org/wiki/File:Bernardo_Gomes_Rio_2016.jpg) | Fernando Frazão / Agência Brasil | CC BY 3.0 BR |
| `golf` | [2019 Military World Games](https://commons.wikimedia.org/wiki/File:Women%E2%80%99s_golf_tournament_2019_Military_World_Games.jpg) | EJ Hersom, DOD | Public domain |
| `darts` | [Ian White, 2017 German Darts Grand Prix](https://commons.wikimedia.org/wiki/File:Ian_White_-_2017253190625_2017-09-10_PDC_German_Darts_Grand_Prix_(GDGP)_-_Sven_-_1D_X_MK_II_-_0020_-_B70I6496.jpg) | Sven Mandel | CC BY-SA 4.0 |
| `snooker` | [Shaun Murphy, 2013 German Masters](https://commons.wikimedia.org/wiki/File:Shaun_Murphy_at_Snooker_German_Masters_(DerHexer)_2013-01-31_03.jpg) | DerHexer | CC BY-SA 4.0 |
| `table-tennis` | [Mondial Ping, men's doubles](https://commons.wikimedia.org/wiki/File:Mondial_Ping_-_Men%27s_Doubles_-_Semifinals_-_35.jpg) | Pierre-Yves Beaudouin | CC BY-SA 3.0 |
| `badminton` | [Misha Zilberman, 2018 European Team Championships](https://commons.wikimedia.org/wiki/File:Misha_Zilberman_-_2018_European_Men%27s_and_Women%27s_Team_Badminton_Championships.jpg) | Ministry of Sport of Tatarstan | CC BY 4.0 |

Kept: `mlb`, `tennis`, `cricket`, `ufc-octagon`, `boxing`, `horse-racing`, `floorball`, `esports`. Crops, sizes and licence addresses are in `docs/redesign/credits/photos-*.md`; the public page `web/public/photo-credits.html` and `docs/PHOTO_CREDITS.md` were rewritten to match (all 26 image files are referenced). Share-alike photographs keep their licence on the cropped copies. The item that chose the precision-sport photographs flagged that personality rights are separate from copyright (the snooker and darts images show named players); that is the owner's call before any commercial launch.

**Last-wave corrections (in `ba0ddc7`, not in the preview copy).** Sources: look-v3 results `report-print`, `report`, `homepage`, `events`, `checkout`, `info`, `record`.

- **Print:** paper text, header rule and BEST PICK border now use `#060B14` instead of a property that turns white on paper. Navigation, footer, price tiers and error text darkened; page breaks tightened. 24 PDFs, 371 sheets, no empty sheet.
- **Report:** league colours now follow the app's own sport mapping (LaLiga, Premier League, IPL were neutral); odds became a labelled box; the selection is larger than the page title at every width; "Risks and uncertainty" no longer reads as a second gold; Download PDF stays beside the title on phones.
- **Homepage:** ten fixes, including the goaltender crop at tablet width, legacy lime leftovers in "Next up", sport names splitting mid-word, and UFC and Volleyball tiles no longer looking gold.
- **Events:** loading placeholders match real card height (316 px against 314 to 318), live "Retry" raised to 44 px, baseball stat headings tightened.
- **Checkout:** a five-event sheet trapped keyboard focus (Close, list, Close); fixed in CSS by removing the nested scroll area. Nested notices now draw their state symbol.
- **Info:** six small links in How It Works raised to 44 px targets.
- **Record:** seven fixes, including an alert icon that covered the first word of the failed-read message.

## 4. Proof that only appearance changed

Checked for this write-up with `git diff` between the imported original (`716b41b`) and the final commit (`ba0ddc7`).

- In `web/`: 39 files differ. 17 are the new `web/src/redesign/` folder (14 stylesheets, `index.ts`, the font and its licence). 17 are photographs in `web/public/img/`. 1 is `web/public/photo-credits.html`. The remaining 4 are TypeScript files, changed by **six lines in total**:

| File | Change |
| --- | --- |
| `web/src/main.tsx` | `import "./redesign/index";` and a `data-page` attribute on `<main>` (the route's first segment) |
| `web/src/sportBanner.tsx` | `data-sport` attribute on the banner (the sport name, lower-cased) |
| `web/src/forecastCardsView.tsx` | `data-league` on each forecast card; `data-confidence` and `data-risk` on its meta row |
| `web/src/pages.tsx` | `data-league` on the pick card |

  Every attribute exposes a value the component already had. No prop, state, handler, text, sort order or import of logic changed.
- Unchanged, byte for byte: `package.json`, `package-lock.json`, `vite.config.ts`, `index.html`, `web/src/styles.css` and the other existing stylesheets, `web/tests/`, `web/worker/`, `web/server/`, `web/research/`, `web/scripts/`, and the PDF code `reportpdf.ts` and `dashboardPdf.ts`.
- Outside `web/`: `docs/PHOTO_CREDITS.md` rewritten, `docs/redesign/` added (documents and screenshots).
- Between the preview's commit and the final one (`c7f8eb9..ba0ddc7`): only the seven stylesheets named above, plus documents and screenshots. Nothing else.
- Generated files were compared before and after at `c7f8eb9` (look-v3 `qa-research`): the full research PDF, Markdown and JSON downloads are byte-identical; the compact PDF's text is identical.

## 5. Build and tests on the final commit

Run for this write-up on a fresh clone at `ba0ddc7`, in `web/`.

| Command | Exit | Result |
| --- | ---: | --- |
| `npm ci` | 0 | Installed from the unchanged lockfile |
| `npx tsc --noEmit` | 0 | No type errors |
| `npx vite build` | 0 | 2,258 modules. CSS `index-ClTLLCHj.css` 292,275 bytes (Vite: 57.04 kB gzip). Main script `index-CLWW3q9U.js` 2,623,176 bytes. 55 files, 14,058,431 bytes in all |
| `node --test tests/*.test.mjs` (with the build present) | 1 | **601 tests: 549 pass, 52 fail, 0 skipped** |

**No test fails that did not fail before.** The 52 failing names are identical, name for name, to the list recorded on the unchanged original (compared by script, 52 of 52, none added, none removed). They are:

- 12 whole files that cannot start: `checkout`, `deployed`, `reportdoc`, `revision-v15-1`, `scoreboard`, `solana-funding`, `v16`, `v161-reports`, `v161`, `v162`, `v1621`, `v1622`. Causes: `contracts/` files the isolated repository does not carry, or imports without file extensions that plain Node cannot resolve.
- 40 assertions in `engine`, `v166`, `v168-revision`, `v17`, `v171-revision`, `v18-bestbet`, `v181-revision`, `v182-revision`, `v19-picks`, `v191-revision` to `v195-revision`. These are older expectations about report rules, order text and PDF content that the current original no longer meets. None concerns styling.

The original repository itself fails 49 of the 52; the other 3 come from the missing `contracts/` folder. Every earlier item that ran the suite on its own change made the same comparison and found no new failure. **Not run:** `npm run build` (its pre-build test step stops on the missing contracts file). It must be run on a real branch of the original before any release.

For comparison, the original builds CSS of 132,780 bytes and a main script of 2,622,951 bytes. The script grew by 225 bytes (the import and the attributes).

## 6. Regression and quality checks

### Checked on the final commit, for this write-up

Headless Chromium 158, the production build of `ba0ddc7`, files served straight from `dist/`, all outside hosts blocked.

- **42 page loads** (14 routes at 390, 768 and 1440 px: home, sports, NHL, UFC, Tennis, live, picks, stake, request, mine, record, swap, how, and the bundled recovered report): no script error, no sideways scroll, no broken local image, one stylesheet loaded, headings in Archivo, page background `#060B14`, `data-page` set on every route.
- **Sport accents** computed on the page: NHL `#38BDF8`, UFC `#FACC15`, Tennis `#E879F9`, default mint.
- **Report:** the first pick's label reads "BEST PICK #1", gold `#F5B83D` with dark text, 382 / 341 / 305 px from the top at 390 / 768 / 1440.
- **Print (the earlier HIGH defect):** under print emulation at 390 and 1440, title, selection, explanation, confidence, risk and odds compute to `#060B14` on white; the BEST PICK label to `#00664F` on white; the probability to `#164E84` on white. An A4 PDF of the compact report came out at 3 pages. **Fixed.**
- **Record:** the failed-read notice has a 44 px gutter and its icon sits at 18 to 32 px, clear of the text. **Fixed.**

This pass did not click through flows; the walks below did, one commit earlier.

### Walks made on `c7f8eb9`, each against the original look

| Area | What was exercised | Result | Source |
| --- | --- | --- | --- |
| Navigation | Every header, strip, dock and footer link; three external links; all 12 languages | Same destinations in both looks at 390, 768, 1440 | look-v3 `qa-discovery` |
| Sports pages | 15 home tiles and all 92 sport-picker entries | Same routes, headings and image files in both looks | look-v3 `qa-discovery` |
| Event selection | Two live Polish PlusLiga volleyball games: compare, add, edit, save, remove, clear | Counts 0, 1, 2, 1, 0 in both looks | look-v3 `qa-discovery` |
| Swarm research | Empty request form, validation, Add-event dialog, bundled recovered report; retry states | No difference in behaviour. No research order placed | look-v3 `qa-research`, look-v2 `swarm` |
| Report viewing | Recovered NHL report plus two real report fixtures and one layout fixture: filters, expand, jump, downloads, share card | All controls responded; downloads delivered | look-v3 `report`, `qa-research` |
| Checkout | Preview sheet from slip, dock and Stake; fee breakdown; wallet chooser; swap form | Reached the wallet chooser in all six runs. **No wallet selected, nothing signed, nothing sent** | look-v3 `checkout`, `qa-research` |
| Desktop and mobile | 320, 390, 768, 1440 px and a 200% zoom stand-in | No sideways page scroll on any route | look-v3 `qa-access`, `homepage`, `events` |

### Accessibility (look-v3 `qa-access`, at `c7f8eb9`)

- axe, WCAG 2.1 A and AA: **0 violations** on 11 routes at three widths (68 page states).
- Lowest text contrast in the redesign is 4.97:1. The original had sport names over photographs at 2.84:1; the redesign fixes that.
- Every control is reachable by Tab with a visible outline; reduced-motion switches every transition off.
- Thirteen findings remain, three of them medium (section 8).

### Loading speed (look-v3 `qa-performance`, at `c7f8eb9`, like for like on a local server)

| Measure | Original | Redesign |
| --- | ---: | ---: |
| Phone Home, first load | 1,347,194 bytes | 1,592,346 (+245,152, +18%) |
| Phone NHL, first load | 1,355,143 | 1,373,802 (+18,659) |
| Desktop NHL, first load | 1,634,562 | 1,564,554 (−70,008) |
| Phone Home first paint, median | 6,596 ms | 6,656 ms |
| Phone NHL first paint, median | 6,068 ms | 6,452 ms |
| Phone NHL layout shift | 0.118 | 0.005 |
| Report layout shift, phone / desktop | 0.49 / 0.33 | 0.56 / 0.34 |

The 829 KB (gzip) main script sets the pace in both looks and was not touched. The redesign adds 152,557 bytes of CSS at `c7f8eb9` (159,495 at the final commit), 34,928 bytes of font and 739,590 bytes of photographs across all files. Lighthouse was not run and no real phone or network was used.

## 7. Screenshots

All paths are in the goal repository at `ba0ddc7`, under `docs/redesign/`. "Full layer" means the capture came from a build with every redesign sheet loaded.

| Folder | Files | Shows | Full layer |
| --- | ---: | --- | --- |
| `screenshots/homepage/` | 7 | Home at 390, 768, 1000, 1440; error states and replayed events | Yes (last wave) |
| `screenshots/sports/` | 14 | Sport banners, finder, home gallery | 10 yes; 4 older isolated captures |
| `screenshots/events/` | 36 | NHL, MLB, UFC, Tennis lists; compare; selected; closed; loading; live scores | Yes (last wave) |
| `screenshots/builder/` | 16 | My Picks and Stake, empty and with four historical NHL events | Yes |
| `screenshots/swarm/` | 12 | Request form, dialog, recovered report details | Yes |
| `screenshots/checkout/` | 60 | Preview sheet, fees, warnings, wallet chooser, swap; before and after | Yes |
| `screenshots/account/` | 14 | Dashboard, saved selection, history states | Yes |
| `screenshots/record/` | 14 | Track Record live and failed, admin gate, tier chart, Hindi | Yes (last wave) |
| `screenshots/report/` | 15 | Recovered, NHL, tennis and 14-event reports at three widths | Yes (last wave) |
| `screenshots/report-print/` | 60 | A4 and Letter pages and contact sheets, compact and expanded; one "before" page | Yes (last wave), except 2 older PNG |
| `screenshots/info/` | 56 | How It Works in four languages, private gate, empty, loading and error states | Yes (last wave) |
| `screenshots/chrome/` | 19 | Header, menus, bell, dock, footer; some signed-in views forced for layout | Yes |
| `screenshots/system/` | 13 | Cross-page type and controls, Hindi | Yes |
| `screenshots/credits/` | 3 | Photo credits page | Separate static page |
| `screenshots/design-system/` | 8 | Early foundation previews | No, stale |
| `qa/qa-discovery/` | 69 | Old and new, home, sports and selection walk | Compared at `c7f8eb9` |
| `qa/qa-research/` | 88 | Old left, new right: research, report, checkout | Compared at `c7f8eb9` |
| `qa/qa-access/` | 50 | Each finding, original and redesign | Compared at `c7f8eb9` |
| `qa/qa-performance/` | 18 | First screen of three routes, both looks | Compared at `c7f8eb9` |

Good places to start: `screenshots/homepage/1440.png`, `screenshots/report/recovered-390.png`, `screenshots/report/nhl-1440.png`, `screenshots/report-print/nhl-compact-A4-p1.webp`, `qa/qa-discovery/new1440-NHL.jpg` beside `old1440-NHL.jpg`.

**Read captions with care.** Populated event lists and reports use the repository's own bundled records (a recovered four-game NHL report and saved report fixtures), replayed with their original dates, or live public feeds where they answered. `report/mixed14-*.png` uses the repository's test layout fixture and is labelled TEST FIXTURE on screen. No customer data was invented. Two documents in the repository, `docs/redesign/SCREENSHOTS.md` and `docs/redesign/CHANGES.md`, were written during the last wave and still describe `c7f8eb9`; the table above is the current index.

## 8. Open findings

Measured at `c7f8eb9` unless marked. Nothing ran after the last wave to act on them, so they stand as found.

**High**

- The recovered report jumps as it loads: layout shift 0.56 on phones, 0.34 on desktop (over 0.25 counts as poor). The original already had 0.49 and 0.33. A one-line trial fix in `info.css` (minimum page height while loading) brought it to 0.003; it was not applied. (`qa-performance`)

**Medium**

- Home hero text and its main button are cut off when text size is doubled at 390 px, and in Russian at 320 px (`homepage.css:80`, `:521`). (`qa-access` F1)
- The language menu border is fainter than before (1.43:1, was 2.67:1); sport search and date fields are 2.17:1; 3:1 is the target (`chrome.css:133`). (`qa-access` F3)
- In forced-colours mode a selected sport chip looks like the others; the original had this too. (`qa-access` F2)
- On multi-event reports the first gold label can open below the first screen (905 to 1,064 px down on the 14-event report), because the markup puts the summary panels first. Reordering in CSS would break reading order, so it was left. (`report`)
- Distinct imagery is incomplete: the 92 sport-picker entries resolve to 23 photographs and 23 accents. 33 entries show the general arena photo and 33 share the esports photo. That mapping is existing application data and was not changed. (`qa-discovery`)
- Team logos were never seen loading: every feed that answered supplied none, so cards showed the app's initials fallback. No logo was replaced. (`qa-discovery`)
- Phone Home is 245 KB heavier, 182 KB of it photographs. Re-encoding 15 photographs at quality 75 would save about 590 KB; tried in scratch, not applied. (`qa-performance`)
- Two selectors in `swarm.css` (lines 253 and 265) never match, so the recovered page's loading and error cards do not get their intended treatment. They are styled by the shared rules instead. (`handoff`, `report`)
- Escape closes the Add-event dialog but drops keyboard focus; the bell and account menus close only from their own button. Existing behaviour in the components, outside a visual change. (look-v2 `system`, `chrome`)
- Populated live scoreboards, long team names, inline scores and tennis set rows were never seen with real data. (`events`)
- A 24 px help target on the NHL page; the header overflows at 195 px wide (the original too). (`info`, look-v2 `sports`)

**Low**

- UFC and Volleyball page accents (`#FACC15`, `#FDE047`) and the amber "moderate" chip sit close to the BEST PICK gold. (`homepage`, `report`)
- At doubled text size "Connect" and "Swarm probability" break mid-word; the dock label loses its count in Russian. (`qa-access` F4, F5, F10)
- Checkout's main action starts below the first screen of the sheet at 768 and 1440 px. (`qa-research`)
- Phone NHL first paint is 384 ms later; desktop Home shifts 0.036 when Archivo arrives. (`qa-performance`)
- Dense research tables can wrap short headings in print. (`report-print`)
- Eight banners still use 640×400 photographs and look soft on wide screens. The new `ufc.webp` appears only on the credits page; the UFC tile and banner use the kept `ufc-octagon.webp`. (`qa-performance`)
- Unused rules: `.cmp` in `record.css`, `.hero-line` in `base.css`. (`record`, `qa-performance`)
- Content quirks seen but not touched because they are report text, not CSS: an unrounded odds value (`1.7407407407407407`) and literal `**` in one reason. (`report`)
- Credits for `hero`, `mlb` and `tennis` (Unsplash) have no photographer page, as in the original.

The preview job's own reviewer raised three design opinions on Home (hero wording, repeated small labels, too many text sizes) and one wording point in checkout. Wording was out of scope; the type-size point is open. Its record-icon finding is fixed in `ba0ddc7`.

## 9. What was not done

- **No hosted preview URL** (section 1).
- **No branch in the original repository.** The goal repository's `main` is the review branch; section 10 gives the commands to turn it into one.
- **The downloaded PDF and the share-card image are not restyled.** They are drawn in code (`reportpdf.ts`, `dashboardPdf.ts`) that existing tests pin, and changing it risked report content. "Printable" is delivered through the browser's print sheet; "shareable" is unchanged.
- **Never exercised end to end:** a signed-in account with real history, a paid Swarm research order, a completed checkout, wallet connection, live ESPN schedules on the production host. No wallet, no signature, no transaction, by instruction.
- **Only Chromium** was used. Firefox, Safari, real phones, screen readers and Windows high-contrast were not tested.
- `hero.webp`, `og.jpg` and 8 sport photographs were kept as they were.
- Performance tuning stopped at measurement; the savings found were not applied.
- 3 of the goal's 50 work items were left unspent.

## 10. How to apply it, once approved

Nothing below has been done. In a clean clone of the original repository, with `GOAL` pointing at a checkout of the goal repository:

```sh
set -euo pipefail
git switch -c review/imd-picks-visual b2e82a918815eb99d7a93784fee0af4e02c189f2
files=(
  web/src/redesign
  web/src/{main,sportBanner,pages,forecastCardsView}.tsx
  web/public/photo-credits.html
  web/public/img/{badminton,darts,football,golf,handball,motorsports,nba,nfl,nhl,rugby,snooker,swarm-ice-mobile,swarm-ice,table-tennis,ufc,volleyball,water-polo}.webp
  docs/redesign docs/PHOTO_CREDITS.md
)
git -C "$GOAL" archive ba0ddc7eaa44b14ea83191722240dbafa9327da7 -- "${files[@]}" | tar -xf -
git add -- "${files[@]}" && git diff --cached --stat && git diff --cached -- 'web/src/*.tsx'
```

Copy only these paths. The goal repository lacks `contracts/`, the committed `dist/` and other original files, so a whole-tree copy would delete them. Then run the original's full `npm run build` there, with its contracts present, before any release. `docs/redesign/` is about 68 MB, nearly all screenshots, and can be left out of the branch.

## 11. Sources

- The goal repository at the commits named above, read and built for this write-up.
- Batch results: `baseline/import-web`; the 18 `look-v1` and 16 `look-v2` items as merged in root results 1-01 and 1-02; and the 12 `look-v3` items `report-print`, `report`, `homepage`, `events`, `checkout`, `info`, `record`, `handoff`, `qa-discovery`, `qa-research`, `qa-access`, `qa-performance`. All 47 items were accepted; none failed.
- The preview job's repository (`README.md`, `docs/VALIDATION.md`, `dist/preview-commit.txt`) and its job record on the network.
- The original repository's HEAD, read with `git ls-remote`.
