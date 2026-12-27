# Manifest: pochhammer-1895

L. Pochhammer, "Ueber die Differentialgleichungen der F-Reihen dritter Ordnung",
Mathematische Annalen 46, printed pages 584-605, PDF 588-609 (PDF = printed + 4).

## 1. Front matter

- Title (PDF 588), as printed: "Ueber die Differentialgleichungen der *F*-Reihen dritter Ordnung." (F italic).
- Byline: "Von L. Pochhammer in Kiel." -> `<author>L. Pochhammer</author>`.
- No date, no place-and-date closing line: the article ends with "erhalten." and a rule (PDF 609).
- The article begins at the top of PDF 588 (a page of its own) and ends on PDF 609, which it does not share.

## 2. Divisions

| printed | page (PDF) | id |
|---|---|---|
| § 1. | 584 (588) | pochhammer-1895-s1 |
| § 2. | 590 (594) | pochhammer-1895-s2 |
| § 3. | 596 (600) | pochhammer-1895-s3 |
| § 4. | 598 (602) | pochhammer-1895-s4 |

Centred headings with no titles: sections with `<title/>`. No renumbering (PreTeXt's 1-4 match).

## 3. Numbered items

Equations (1)-(54), one run through the article, left-margin labels; variants (12a) (PDF 591),
(38a), (38b), (38c) (in footnote **) of PDF 599-600). Ids `pochhammer-1895-eq-N`, (12a) is
`pochhammer-1895-eq-12a` with `\tag{12a}`. (38a)-(38c) stand in a footnote (PreTeXt allows no
display there): set as inline `\displaystyle` math with the label as text; cited by an xref to
the footnote `pochhammer-1895-fn-7`.

| eq | PDF | eq | PDF | eq | PDF |
|---|---|---|---|---|---|
| 1-3 | 588 | 20-23 | 593 | 39-42 | 600 |
| 4 | 589 | 24-28 | 594 | 43-44 | 602 |
| 5-8 | 590 | 29-31 | 595 | 45-47 | 603 |
| 9-12a | 591 | 32-33 | 596 | 48 | 604 |
| 13-19 | 592 | 34-37 | 597 | 49-50 | 605 |
| | | 38 | 599 | 51 | 606 |
| | | 38a-c | 599 (fn) | 52-53 | 608 |
| | | | | 54 | 609 |

Figures: Fig. 1 (PDF 591, `pochhammer-1895-fig-1`), Fig. 2 (PDF 596, `-fig-2`), Fig. 3 (PDF 605, `-fig-3`).
Footnotes: fn-1, fn-2 (PDF 588), fn-3, fn-4 (589), fn-5 (594), fn-6, fn-7 (599, fn-7 runs on to 600),
fn-8 (601, runs on to 602), fn-9 (607).

No theorem-like blocks.

## 4. Numbering

Journal volume, `porism.numbering="article"`: equations with `number="yes"` in printed order
(1)-(54); hand tags for (12a). Figures distinct (1-3).

## 5. Macros and notation

- `\barint` = `\mathop{\overline{\int}}\nolimits` (added to main.ptx): Pochhammer's integral sign
  with a short bar over its top, for an integral along a closed path; the upper index lists the
  points/lines encircled, e.g. `\barint_{\mathfrak{c}}^{(x, 0, x-, 0-)}`.
- `\overline{E}`, `\overline{\Gamma}`: the closed integrals Ē, Γ̄ (bar over the letter).
- Fraktur: `\mathfrak{E}` (𝔈), `\mathfrak{A}, \mathfrak{B}, \mathfrak{C}` (lines), `\mathfrak{F}` (series 𝔉),
  `\mathfrak{N}_1, \mathfrak{N}', \mathfrak{N}''`, `\mathfrak{G}_v`, `\mathfrak{H}_v`, `\mathfrak{M}_v`,
  `\mathfrak{P}_v`, `\mathfrak{K}, \mathfrak{K}', \mathfrak{L}` (circles), and small `\mathfrak{c}`.
- Small Fraktur c (`\mathfrak{c}`) vs italic c: settled at 600 dpi each time. Fraktur c: the
  arbitrary limit of (7), (8), (33), (35)-(37); the infinitesimal constant of (11), (12a), (26),
  (41), (42), (46)-(51) etc. Italic c: the point c of the u-plane, (18)-(21), (25), the second
  integral before (41), (42), (49)-(51), Fig. 3.
- Summation index: printed as the book's Latin v (same glyph as the v of PDF 605 that the
  conventions settle as Latin); written v throughout (l_v, t^v, 𝔊_v, ...).
- ϱ as `\varrho` (conventions), σ, α, β.

## 6. Bibliography

None; citations of other papers are in footnotes and running text (Annalen Bd. 35, 36, 38, 41;
Crelle 102, 107, 108, 112), none in this book.

## 7. Figures

Three line drawings, cropped from the scan (`./scan crop`), points:
- Fig. 1: PDF 591, box 224 234 112 104 -> assets/pochhammer-1895-figure-1.
- Fig. 2: PDF 596, box 130 124 210 97 -> assets/pochhammer-1895-figure-2.
- Fig. 3: PDF 605, box 128 364 126 99 -> assets/pochhammer-1895-figure-3.
Captions "Fig. N." only: empty `caption`, PreTeXt numbers them.

## 8. Render risks

Fraktur capitals and small Fraktur c (`\mathfrak`) - standard in MathJax and LaTeX.
`\overline{\int}` inside `\mathop` - to be checked in the build.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1895).
