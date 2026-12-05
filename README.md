# Stelzer

*Four-style text serif in the Plantin tradition, via Splentinex. Version 1.100.*

![Stelzer in Regular, Italic, Bold and Bold Italic](specimen.png)

Full specimen: [Stelzer-Specimen.pdf](Stelzer-Specimen.pdf)

## What it is

Stelzer is a face for ordinary prose with a generous x-height and compact proportions. It is a
measured, structure-preserving modification of Splentinex that tightens the fit, lengthens the
ascenders and descenders, steadies contrast, balances figures and solves pairwise spacing across
all four styles without redrawing outlines by hand.

## Lineage

> Gros Cicero (Granjon, 1569) › Monotype Plantin 110 (Pierpont and Fritz Stelzer, 1913) ›
> Splentino (Ben Byram-Wigfield for Steinberg, 2025) › Splentinex (Daniel Benjamin Miller,
> 2025) › Stelzer (2026)

The name honours Fritz Stelzer, Frank Hinman Pierpont's assistant at Monotype, who cut
Plantin 110 under his direction in 1913.

## What changed from Splentinex

Built by measured, C¹-smooth mathematical transformations of Splentinex's outlines (preserving
every contour point and smooth-node tangent across all four styles).

- **Balanced vertical proportions**: x-height raised from 460 to 480 in Regular, 487 in Italic
  (optically aligned with Regular's round overshoots), 485 in Bold and 492 in Bold Italic, with
  taller ascenders, deeper descenders, a tighter fit and a 192-unit word space.
- **Tuned contrast & figures**: lighter capital stems, steadier hairlines and crossbars
  (including de-slanted Bold Italic contrast), fuller proportional figures with scaled tabular
  widths, and breathing room on en- and em-dashes.
- **Steeper italic**: 16° → 19°, transformed in de-slanted space with tangent-preserving
  anisotropic offsets.
- **Class-based optical kerning & collision guard**: open-side capitals (`T V W Y F P A`),
  baseline punctuation (`. ,`), round-to-round pairs, `f` + accented vowels, and italic
  overhangs (`Qf`, `Qj`, `gf`, `Tb`, `h.`) audited across all ~650,000 glyph pairs and folded
  into clean GPOS kerning classes.
- **Family fixes**: unified 950 / −250 (1.2 em) vertical metrics across all four styles,
  compiled `mark`/`mkmk` positioning, GDEF ligature carets, `Ĳ` (`U+0132`) added to Regular and
  Bold for case-mapping parity, visible `.notdef`, `STAT` table, stray control characters and
  empty Greek mu unmapped, and hinting for both TTF (`ttfautohint`) and CFF (`otfautohint`).

## What you get

|              |                                                                     |
|--------------|---------------------------------------------------------------------|
| Styles       | Regular · Italic · Bold · Bold Italic                               |
| Formats      | otf/ (CFF) · ttf/ (hinted) · woff2/ (web)                           |
| Coverage     | Latin: Western European, and most Central European (see Known gaps) |
| Units per em | 1000                                                                |
| Version      | 1.100                                                               |

## Features by style

| Feature                                            | Regular | Italic | Bold | Bold Italic |
|----------------------------------------------------|---------|--------|------|-------------|
| Kerning (class-based GPOS)                         | ✓       | ✓      | ✓    | ✓           |
| Ligatures — ff fi fl ffi ffl (with carets)         | ✓       | ✓      | ✓    | ✓           |
| Lining, oldstyle, proportional and tabular figures | ✓       | ✓      | ✓    | ✓           |
| Fractions                                          | ✓       | —      | ✓    | —           |
| Ordinals                                           | ✓       | ✓      | ✓    | —           |
| Small caps                                         | ✓       | —      | —    | —           |
| Superior figures, digits 1–3                       | ✓       | —      | —    | —           |
| Swashes — J Q                                      | —       | —      | —    | ✓           |

## Known gaps

- Small caps and superior figures are Regular-only; fractions are Regular and Bold only.
- Missing in every style: ẞ, Ģ ģ (Latvian), Ŋ ŋ, Ŀ ŀ, ĸ, ŉ, ſ and the micro sign µ.
  Italic and Bold Italic lack Ĳ ĳ; Bold also lacks Ľ ľ, Ħ ħ and Ţ ţ.
- Italic, Bold and Bold Italic have a smaller symbol set than Regular (no ¹ ² ³ ¤ ¬, among
  others).
- Combining accents are encoded in the Regular only. Precomposed accented letters are in all
  four styles, and most apps compose decomposed input automatically.
- Greek and Cyrillic are not supported.

## Using it

### Desktop

Download the zip from the latest Release, tagged `v1.100`, and install the OTFs, or the TTFs
on Windows.

### Web

```css
@font-face {
  font-family: "Stelzer";
  src: url("woff2/Stelzer-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
/* then Italic (400 italic), Bold (700), Bold Italic (700 italic) */
```

## Licence and credits

- Licence — SIL Open Font License 1.1, in [OFL.txt](OFL.txt). The licence text is also
  embedded in the fonts.
- Copyright — © 2025 Steinberg Media Technologies GmbH; © 2025 Daniel Benjamin Miller;
  © 2026 The Stelzer Project Authors.
- Credited in the fonts — Ben Byram-Wigfield, Daniel Benjamin Miller, The Stelzer Project
  Authors.
- Reserved names — "Splentino" is a Reserved Font Name and is not used here. "Stelzer" is
  not reserved, so forks may keep the name or rename it as they prefer.

> Not affiliated with, endorsed by or connected to Monotype, Steinberg or any designer named
> above. Plantin is a trademark of Monotype; no trademark rights are claimed in any of those
> names.

## Repository layout

```
otf/                  four styles, CFF outlines
ttf/                  four styles, hinted
woff2/                four styles, for the web
specimen.png          type specimen banner
Stelzer-Specimen.pdf  six-page vector type specimen
OFL.txt               the licence
```
