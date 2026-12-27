# Notes: holder-1895, "Bildung zusammengesetzter Gruppen" (O. Hölder)

Printed pages 321–422, PDF 325–426. Written to `source/entries/holder-1895.ptx`.

## What was done

- Pass 1: read the OCR of every page and checked the layout; manifest in `manifest.md`.
- Pass 2: every page transcribed from 300-dpi zooms (top and bottom halves), with 600-dpi zooms where a glyph was doubtful. The prose comes from the OCR, corrected against the image. All mathematics was read from the image.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF was built.
- Counts: 64 sections, 12 Abschnitt-heading paragraphs, 24 Sätze plus 1 Zusatz, 1 definition, 9 unheaded statements, 103 numbered displays plus (50a) and (57a), 451 `md` in all, 31 footnotes, 1 table, 102 page comments (pages 321–422, each once).

## Structure (for the reviewer)

- **§§ as sections, Abschnitte as paragraphs.** The §§ are numbered 1–64 straight through the twelve Abschnitte, so each § is a `section` and keeps its printed number. Each Abschnitt heading ("Erster Abschnitt. Allgemeine Hilfsmittel." …) is a paragraph `holder-1895-abschnitt-N` placed where the page prints it: in the introduction, or at the end of the preceding §. A reader therefore sees the heading just before the § it opens, but it is not a division. The alternative, Abschnitte as sections with §§ as subsections, would have renumbered every § (1.1, 2.1, …).
- **Sätze I–XXIV** are `theorem` blocks titled with the bare numeral. The page varies between "Lehrsatz", "Satz" and the numeral alone; each `Original` comment says which.
- Statements set in italics with no heading are `theorem`/`corollary` blocks, per the standing rule. Two on PDF 388 and 415 are set upright but introduced as "folgenden Satz"; they are marked up the same way. PreTeXt therefore adds a "Theorem" heading the page does not print.
- References to Sätze, §§ ("des 13ten Paragraphen", "§ 13") and equations are `xref`s with the printed words as custom text. References to equations use the automatic number, which matches the printed one.

## Renumbered divisions

None. §§ 1–64 keep their numbers. The Abschnitte are not divisions (see above); their ids are `holder-1895-abschnitt-1` … `-12`.

## Unreadable or supplied

- **PDF 409, display (90), first line.** In `U^{-1}SU = STS^2TS^?` the last exponent looks like a "1" at 600 dpi. The superscript 4 of this font loses its thin diagonal in the same way elsewhere, and the isomorphism J′ of § 49, which (90) applies, requires `S^4`. Supplied as 4, with an `UNREADABLE` comment. **A person should confirm.**

## What looks wrong in the original (kept as printed, each with a comment)

- PDF 329 (§ 2): "da J und T Substitutionen …", where C (the cogredient isomorphism) is meant.
- PDF 332 (Satz III): "Cruppe" for "Gruppe".
- PDF 334 (§ 4): "zu den Operationen C," with no prime (C′ meant); checked at 600 dpi.
- PDF 353 (§ 12): "In G_120" is printed with an italic G, not the Fraktur used everywhere else for this group.
- PDF 360 (§ 19): "Wir setzen jezt".
- PDF 380 (§ 36 heading): the "e" of "240ter" is broken ("tor"); written "ter".
- PDF 385 (50a): "U′T′U′ = T′Θ′", with no inverse on the first U′.
- PDF 403 (§ 48 heading): "Ordnuug" (a turned n), kept.
- PDF 407 (82): the range is printed "β = 1, 2, … p − 1", where the surrounding formulas have 0, 1, … p − 1.
- PDF 407: "Jede Operation U" with the U printed upright.
- PDF 411 (§ 54 heading): "Andero Herleitung" for "Andere".
- PDF 415: the theorem on Δ ends with a comma at the foot of the page, before § 58. Written with a full stop, with a comment.
- PDF 422 (§ 62, factors 168, 2, 2, group 3): "(S⁴T)³ = Θ" is printed with exponent 3, where (69) has (S⁴T)⁴; checked at 600 dpi.
- PDF 369: "Jnd" (italic J) for the index symbol, kept as `\mathit{Jnd}`.

## Judgments a reviewer should check

- PDF 327 (footnote): the relations displayed inside the footnote are kept inline, because a footnote cannot hold a display.
- PDF 338: the alternating-group letters α, β, γ, … ω are read as Greek. ε is the curly `\varepsilon`, ϑ the curly `\vartheta`, ϱ the open-tailed `\varrho` (conventions).
- PDF 342–343: the six sextic functions α … ζ, each split over two lines as printed. Each factor was read at 300 dpi; worth a second look by eye.
- PDF 343, 346: the transposition table and the tables for J₁, J₂, J₃ are set as `array`s with a vertical rule.
- PDF 362–363: "§ 16" and "§ 20" are cited for the groups (19) and (28); they are linked to those sections.
- PDF 366: in 𝔖_μ𝔗_ν the subscript is read as ν (Greek), not v.
- PDF 393: 𝔘 (Fraktur U) for the substitution of determinant −1.
- PDF 397 ff.: Hölder's "Z_60^(2)" is a Fraktur Z (looks like a script 3), written `\mathfrak{Z}_{60}^{(2)}`.
- PDF 421–422 (§ 62), 425–426 (§ 64): the summary is kept as italic run-in labels in paragraphs. The numbered group lists are `ol` with marker "1)" (§ 62) and "1." (§ 64), matching the page. The short centred rules between the blocks are not reproduced.
- PDF 424: the table is a bare `tabular` (no caption or number is printed). The vertical rules between columns and the rule under the first row are kept as `minor` rules.
- References to Math. Ann. 20, 34, 40 and 43 are marked `<!-- XREF: Mathematische Annalen Bd. N, not in this book -->`.

## Conventions to add

- Hölder's Fraktur letters other than 𝔊: `\mathfrak{K}`, `\mathfrak{L}`, `\mathfrak{H}`, `\mathfrak{Z}`, `\mathfrak{S}`, `\mathfrak{T}`, `\mathfrak{U}`, `\mathfrak{V}`, `\mathfrak{W}`, `\mathfrak{R}`.
- Ordinal superscript endings ("60ter Ordnung", "mten") as `60^{\text{ter}}`, `m^{\text{ten}}`.
- A journal article whose numbered §§ run straight through higher-level parts (Abschnitte): §§ as sections, the part headings as paragraphs with ids. Reviewers may prefer another form for the book.
