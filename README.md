<div align="center">

<img src="assets/berolix-icon.png" width="88" height="88" alt="Berolix">

<h1>Berolix</h1>

<p><strong>Every bearing. Every brand. One page.</strong></p>

<p>A cross-manufacturer bearing reference: boundary dimensions, load ratings and speed limits<br>
from SKF, NSK, Schaeffler (FAG), NTN and Timken — side by side, with the catalogue each figure came from.</p>

<p>
  <a href="https://www.berolix.com"><img src="https://img.shields.io/badge/bearings-8%2C303-172c51?style=flat-square" alt="8,303 bearings"></a>
  <a href="#coverage"><img src="https://img.shields.io/badge/brands-5-0d7680?style=flat-square" alt="5 manufacturers"></a>
  <a href="#coverage"><img src="https://img.shields.io/badge/types-8-9a0e3d?style=flat-square" alt="8 bearing types"></a>
  <a href="https://www.berolix.com/about/"><img src="https://img.shields.io/badge/data-manufacturer%20catalogues-555555?style=flat-square" alt="Data from manufacturer catalogues"></a>
</p>

<p>
  <a href="https://www.berolix.com"><strong>Open berolix.com →</strong></a>
  &nbsp;·&nbsp; <a href="https://www.berolix.com/catalog/">Catalog</a>
  &nbsp;·&nbsp; <a href="https://www.berolix.com/blog/">Blog</a>
  &nbsp;·&nbsp; <a href="README.zh-CN.md">中文说明</a>
</p>

</div>

![Berolix homepage: search by designation, by another manufacturer's writing, or by boundary dimensions](assets/screenshots/home.png)

## Why this exists

A bearing designation is only half a specification. The other half — how much load it carries, how fast it may run, what the suffix actually means — is printed in each manufacturer's catalogue, in that manufacturer's units, rating method and writing conventions.

So the same 6205 arrives as SKF `6205`, Schaeffler `6205-C`, NSK `6205`, NTN `6205` and Timken `6205`, with dynamic ratings from 14.0 to 15.9 kN and two different speed systems that are not interchangeable. Comparing them normally means opening five PDFs and knowing which column is which.

Berolix puts them on one page.

## What you get

- **One page per bearing** — every manufacturer that publishes it, with its own designation, load ratings, speed limits, and the catalogue edition behind each figure.
- **Designation decoded** — prefix, bore code, dimension series, suffix and clearance, explained type by type in the designation guides.
- **Seal and shield variants grouped** — every `2RS`, `2Z`, `DDU`, `LLB` writing for a base model on one page, each writing keeping its own row and its own speed limit.
- **Same-dimension neighbours** — every model that shares the bore, the outside diameter or the width, across bearing types.
- **Three ways in** — search a designation, search another brand's writing (e.g. `6205DDU`), or pick d × D × B when you only have the shaft.
- **A selection wizard** — a preliminary model when you have the application, not the part number.

## The same bearing, five catalogues

6205 — 25 × 52 × 15 mm — as printed by each manufacturer:

| Brand | Designation | C (kN) | C₀ (kN) | Pu (kN) | Speed limits (r/min) |
| --- | --- | ---: | ---: | ---: | --- |
| SKF | 6205 | 14.8 | 7.8 | 0.335 | 28,000 reference · 18,000 limiting |
| NSK | 6205 | 15.4 | 7.85 | — | 15,000 grease · 18,000 oil |
| Schaeffler (FAG) | 6205-C | 15.9 | 7.8 | 0.53 | 16,000 reference · 21,600 limiting |
| NTN | 6205 | 15.5 | 7.85 | 0.55 | 13,000 grease · 15,000 oil |
| Timken | 6205 | 14.0 | 7.9 | — | 14,000 grease · 20,000 oil |

The two speed systems are not interchangeable: SKF and Schaeffler publish a reference speed and a limiting speed, while NSK, NTN and Timken publish grease and oil limits. Berolix keeps them in separate columns instead of forcing them into one number — and shows an em dash wherever a catalogue prints nothing.

![The manufacturer table on the 6205 page, with each brand's catalogue edition cited underneath](assets/screenshots/6205-manufacturer-data.png)

The same bearing is printed with 23 different seal and shield writings across the five catalogues — `6205-2RS`, `6205DDU`, `6205LLB` and so on. They share one boundary dimension, so one fits wherever another does; only the speed limit changes. Each writing keeps its own row:

![Sealed versions of 6205, grouping every seal and shield writing with its own speed limit](assets/screenshots/6205-sealed-variants.png)

**[See the full 6205 page →](https://www.berolix.com/bearings/6205/)** — every value, the bearing schematic, and clearance, cage and material data. **[Compare all 23 seal and shield writings →](https://www.berolix.com/bearings/6205/sealed/)**

## Coverage

Current count, December 2026:

| Type | Bearings |
| --- | ---: |
| Deep groove ball bearings (DGBB) | 1,350 |
| Self-aligning ball bearings (SABB) | 125 |
| Angular contact ball bearings (ACBB) | 201 |
| Super-precision angular contact ball bearings (SP-ACBB) | 5 |
| Cylindrical roller bearings (CRB) | 1,717 |
| Tapered roller bearings (TRB) | 4,258 |
| Spherical roller bearings (SRB) | 572 |
| Four-point contact ball bearings (FPCBB) | 75 |
| **Total** | **8,303** |

Behind those pages: 16,513 brand-specific records, 4,268 distinct boundary-dimension sets, and 914 size/type combinations where all five manufacturers are represented.

Coverage is uneven by design. Timken dominates the inch-series tapered roller bearings; some sizes exist in one catalogue only; and a figure no catalogue prints is shown as `—` rather than guessed.

## How the data is handled

Five rules applied to every value:

1. **Every figure has a source.** Each manufacturer block cites the catalogue and edition it came from, printed under the table.
2. **Missing stays missing.** A value the catalogue does not print is omitted and rendered as `—`. It is never borrowed from another brand.
3. **Speed systems stay separate.** Reference/limiting and grease/oil are different measurements; the site never converts one into the other.
4. **Disagreements stay visible.** Brands are never averaged into one figure: each keeps its own line and its own source, so a discrepancy remains a discrepancy.
5. **Writings stay verbatim.** A shielded 6205 is `6205-2Z` at SKF, `6205ZZ` at NSK and NTN, and `6205-C-2Z` at Schaeffler; each catalogue's own hyphenation is kept instead of normalised into one string.

## About this repository

This is the public front door to Berolix: what the project is, what it covers, how the data is handled, and where to find it. The site itself is a static Astro build; its source and database are not published here, and this repository contains no bearing data.

- **[Press and brand kit](docs/press-kit.md)** — boilerplate, facts, logo files and link guidance for editors, directories and partners.
- **[中文说明](README.zh-CN.md)** — the same introduction in Chinese.

## Sponsorship and partnership

Berolix is independent and self-funded. Sponsorship pays for catalogue access and new editions, the extraction and cross-checking work behind each new type, and the hosting that keeps the reference free to read.

If you make bearings, tools, software or services for the people who look up designations here, and you want to reach them at that moment, [get in touch](https://www.berolix.com/contact/) and mention *sponsorship* in the message. For data licensing — the cross-brand mapping as a dataset — use the same form and mention *licensing*.

Two commitments: a sponsor never changes a value on the site, and no placement affects how a bearing is ranked or presented.

## Corrections

Found a figure that disagrees with the catalogue? [Open an issue](../../issues) with:

- the URL of the bearing page,
- the value you believe is wrong,
- the catalogue and page that shows the correct value.

Corrections are verified against published sources before anything changes.

## Disclaimer

Berolix is an independent reference and is not affiliated with, endorsed by or sponsored by SKF, NSK, Schaeffler, NTN, Timken or any other manufacturer. Brand names and designations are trademarks of their respective owners and are used only to identify products and published data. Catalogue values can differ between editions and configurations; always verify critical values against the manufacturer's current documentation before design, purchase or maintenance decisions. [Full disclaimer](https://www.berolix.com/disclaimer/).

## License

The text and screenshots in this repository are licensed under [Creative Commons Attribution 4.0 International](LICENSE). Reuse is welcome with attribution to Berolix and a link to [berolix.com](https://www.berolix.com). The Berolix name and logo identify this project and are not licensed as trademarks. Bearing data on the site is not part of this repository and is not licensed by it.

---

<sub>Built and maintained independently. Last updated December 2026.</sub>
