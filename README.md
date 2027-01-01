# STILL HERE for TRMNL

**Unexpected survivors, every refresh.**

A quiet museum of species, technologies, and places people assume have disappeared—but which still exist or function. Each exhibit explains what survives, why, and where. Survival is not a claim of popularity, safety from extinction, or unchanged identity.

Adapted from [Michael Kurath’s GOODBYE](https://github.com/michaelkurath/TRMNL-Goodbye) at commit `63f7b5d59b2be6b096d42b41b78929d9d8e20621`. The established Framework 3.3.1 layouts, catalogue structure, Saved State rotation, candidate review system, and companion website are reused.

## The museum collection

[Install STILL HERE on TRMNL](https://trmnl.com/recipes/still-here-498915) · [Explore the companion website](https://michaelkurath.github.io/TRMNL-Still-Here/)

Discover the other independently installable recipes in the same illustrated museum collection:

- [GOODBYE](https://trmnl.com/recipes/goodbye-467205) — Things we have lost.
- [NEVER BUILT](https://trmnl.com/recipes/never-built-498879) — Futures that never happened.
- [BUILT](https://trmnl.com/recipes/built-543792) — How engineering made landmarks real.

## Choose exhibits

Set **Exhibit rotation** to **My Selection** and open **Choose exhibits**. Copy your selection from the catalogue picker and paste it into **My exhibits**. A single title stays on screen. Several titles use the normal refresh and rotation rules. Your selection can span categories. **Full Collection** is the default, and it also applies when no selected titles are available. Choose **Frame** under **Display edition** to use **My Frame exhibits**, which lists exhibits with both colour orientations. The companion website marks those titles as Frame-ready.

## Starter collection

| Live exhibit | Survival evidence |
| --- | --- |
| African coelacanth | NOAA Fisheries: rediscovered in 1938; living populations persist |
| COBOL | IBM: ongoing financial and administrative applications |
| The last Blockbuster | Bend store’s own site: physical rentals remain available |
| London gas lamps | Historic England: working gas lamps protected as heritage |
| Wollemi pine | Kew: rediscovery in 1994 and continuing conservation collections |
| Solent hovercraft | Hovertravel: passenger crossings between Southsea and Ryde |
| Morse code | ARRL W1AW: on-air code practice and bulletins |
| Hospital pneumatic tubes | Swisslog Healthcare: current specimen transport systems |
| Brienz Rothorn Bahn | Operator: seasonal steam railway and 2026 tickets |
| Vinyl records | RIAA: records remain a current physical-music market |
| Zeppelin NT flights | Operator: active 2026 passenger-flight booking |
| Dot-matrix printers | Epson: current impact-printer product and purchase listing |
| Photographic film | ILFORD: current 35mm, roll and sheet-film product listing |
| PS Waverley | Operator: dated October 2026 sailings and booking instructions |

**43 live exhibits and 14 candidates.** Orkney Chair Making is exhibit 043. New candidate: Wooden Cask Coopering (23/25). Candidates remain outside production until all review gates pass. Sources and qualifications are stored with each entry.

## Install / GitHub sync

Repository: https://github.com/michaelkurath/TRMNL-Still-Here

The existing Still Here plugin (`498915`) can sync this repository’s `src` folder through GitHub import/sync. Import the new polling URL, transform and shared markup before testing Force Refresh; GitHub changes do not automatically update TRMNL. Select Polling and the Node serverless transform. The newly created Still Here ID is preserved; GOODBYE’s ID is not used.

- Polling source: `https://raw.githubusercontent.com/michaelkurath/TRMNL-Still-Here/main/data/poll.json` (small trigger; Serverless fetches the full catalogue)
- Transform: `src/transform.js`, exposing `run(input)`
- Markup: shared plus Full, Half Horizontal, Half Vertical, and Quadrant
- Category: `all`, `technology`, `internet`, `transport`, `nature`, `everyday`
- Refresh: 15 minutes

The published [STILL HERE recipe](https://trmnl.com/recipes/still-here-498915) can be installed directly from the TRMNL catalogue.

## Selection

GOODBYE’s per-installation, per-category no-repeat Saved State rotation is retained. A deterministic 15-minute UTC slot seed selects from unseen entries; history prevents repeats within each category cycle. Different installation histories may show different exhibits. Category cycles are independent. One-entry pools necessarily repeat. Removed IDs, duplicate history and invalid settings are normalized. Clear Saved State in TRMNL to restart the rotation.

The polling response is a tiny JSON manifest, `data/poll.json`.
The Node Serverless transform separately fetches `data/trmnl.json`,
checks the `items` array, then sends only the chosen exhibit and
compact category-specific Saved State to Liquid. Malformed catalogue
data or network failures stop the refresh instead of corrupting
rotation history. There is no Liquid fallback to a full catalogue;
Serverless must be enabled. The companion website continues to read
the full catalogue directly and selects its daily exhibit by UTC date.

## Data and review

`data/trmnl.json` is the full production catalogue, now fetched inside Serverless rather than through TRMNL Polling. Entries contain `timeline`, `verified_on`, `verified_year`, `headline`, `why_survives`, `where_now`, source, scope note, and monochrome image URLs. `timeline` can be a rediscovery milestone rather than an invented lifespan. `verified_on` is an editorial check date, not an automated availability guarantee.

`data/candidates.json` contains provisional editorial scores for recognition, visual strength, story strength, survival evidence, and catalogue fit (each 1–5). See [ROADMAP.md](ROADMAP.md) for the promotion gate.

```sh
node scripts/validate-data.js
node scripts/validate-candidates.js
node scripts/test-transform.js
gem install trmnl_preview --version 0.34.0
trmnlp lint
trmnlp serve
```

CI validates and renders all four layouts at OG 800×480, X 1872×1404, and X portrait 1404×1872. Rendered output must also be visually reviewed. See [docs/VALIDATION.md](docs/VALIDATION.md).

## Images, icon, and website

Original interpretive monochrome illustrations, not documentary photographs. Coelacanth and COBOL are new; the video-store illustration is reused from GOODBYE with attribution. Every exhibit has a 2:1 master and 4:3 crop. Prompts, asset paths, and crop rules: [docs/IMAGE_WORKFLOW.md](docs/IMAGE_WORKFLOW.md).

The vector icon extends GOODBYE’s frame into a complete frame with a living sprout: `assets/icon/still-here-icon.svg` and `assets/icon/still-here-icon.png`.

The [companion website](https://michaelkurath.github.io/TRMNL-Still-Here/) presents today’s exhibit, a random exhibit, category filters, the full live collection and source links. It uses the same production catalogue as the plugin.

`website/` contains the source. Build locally with `node scripts/build-website.js`, then serve `_site/`. The Website workflow builds and previews desktop/mobile views on pull requests, and publishes `_site/` to GitHub Pages on changes to the live catalogue, artwork or website on `main`. In repository Settings → Pages, select GitHub Actions as the publishing source.

## License

[TRMNL Community Plugin terms](https://trmnl.com/plugin-license), with CC BY 4.0 attribution as described in [LICENSE.md](LICENSE.md). Copyright 2026 Michael Kurath.

Latest collection update: **43 live exhibits and 14 candidates**. Orkney Chair Making is exhibit 043; new candidate Wooden Cask Coopering scored 23/25. See [15 November review](docs/PROMOTION_2026-11-15.md).


30 October update: THE TAKAHĒ (028) promoted; new candidate MECHANICAL METRONOMES (22/25). Source and artwork record: [review](docs/PROMOTION_2026-10-30.md).

31 October update: BRITISH SEMAPHORE SIGNALS (029) promoted; new candidate MECHANICAL MUSIC BOXES (23/25). Source and artwork record: [review](docs/PROMOTION_2026-10-31.md).
