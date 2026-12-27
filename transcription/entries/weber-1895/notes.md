# Notes: weber-1895

Eduard v. Weber, "Die singulären Lösungen der partiellen Differentialgleichungen mit 3 Variabeln",
printed pages 1–30, PDF 5–34. Written to `source/entries/weber-1895.ptx`.

## What was done

- Pass 1: I read every page image (PDF 5–34) beside the OCR text and wrote `manifest.md`.
- Pass 2: Prose comes from the OCR, checked line by line against the page images. Every formula
  was read from zooms (300–600 dpi), and every page has its page comment. Equations are
  hand-tagged with `\tag{}` because the numbering restarts in each §. Each unheaded italic Satz
  is a `theorem`, and the one italic definition (PDF 20) is a `definition`. Spaced personal
  names (Lie'schen, Pfaff'sche, Darboux, Poisson'schen) are set as plain text.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF build
  was made (left to the worker).
- I counted the displays page by page against the scan and the file. From PDF 6 to PDF 34 the
  counts are 6, 6, 3, 7, 7, 7, 6, 1, 9, 3, 7, 5, 7, 4, 3, 4, 6, 7, 6, 7, 6, 5, 4, 5, 4, 4, 5, 7,
  2; PDF 5 has none.

## Structure: judgments to check

- **"I. Theil. Vollständige und allgemeinere Lösungen."** (PDF 6) is a centred heading over all
  of §§ 1–5. No second Theil is printed. In this book's numbering (divisions level 2) a
  subsection gets no number. Making the Theil a section would therefore have cost the §§ their
  printed numbers. So the §§ are sections (PreTeXt numbers them 1–5, as printed), and the Theil
  heading is a `p` (`weber-1895-theil-1`) at the end of the `introduction`, with a comment. A
  reviewer may prefer a different treatment.
- **Articles 1.–31.** run straight through the §§. Each is a `paragraphs` titled with its number
  (PreTeXt adds the full stop), so the printed numbers are kept. References "Nr. 9" are
  `Nr. <xref text="custom">9</xref>`.
- **Renumbered divisions:** none. (§ N = section N; articles keep their numbers as titles.)

## Conventions to add

- Spaced (gesperrt) personal names are set as plain text, with no `em`.
- A heading that stands over all the §§ of an article (Weber's "I. Theil") is kept as a `p` at
  the end of the article's `introduction`, so that the §§ stay numbered sections.
- An opening „ with no closing mark in the print is written `<lq/>` (PDF 11, 17).
- A numbered article ("1.", "2.", … straight through the §§) is a `paragraphs` whose title is
  the number.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 7: α_i^{(n+1)}, … α_{n+1}^{(n+1)}: the first subscript is i (expected 0; PDF 8 has α_0^{(n+1)}).
- PDF 8: "(i = 0, 1 … k; k = 0, n − 1)", where "0, 1 … n − 1" is expected.
- PDF 10: first element "x … α_{n−1}^{n−1}" has no brackets round the superscript, and "die 2
  zwei aufeinanderfolgende Elemente" repeats the 2.
- PDF 12: "des r-Systems" (italic r, read at 600 dpi); elsewhere the text says "v. System".
- PDF 13: (25) uses Λ_i, where (19)–(24) have Λ_v (see the Latin/Greek item below).
- PDF 13, footnote: "S. die Gl. (6) des § 6." This article has no § 6. I took it to mean
  Weber's earlier paper (Math. Ann. 44), as the comment says.
- PDF 16: (9) has an unclosed bracket, "q̄(y − ȳ + ⋯". The first line of the second system has
  "(p − p₀)" (no bar). The direction equation has "2(s − s₀)" (no bar).
- PDF 17: the U′ equation has "q̄(y = ȳ)" (= for −). In the six-line system, row 5 has "sξ"
  (no bar) and "r₀ξ + s₀η" on the right; row 6 has "s⁰ξ₁" (raised 0).
- PDF 18: "ξ ≡ a₁(x − x₀) + b₁(x − y₀)", and "a₂ = (x₀r₀)" where (15) has (z₀r₀).
- PDF 19, footnote: "Ergebnisse der Nr. 27 und 28" is linked to this article's Nr. 27, 28
  (§ 4). It is probably meant, but a reviewer should confirm.
- PDF 21: "mögen nicht all Determinanten" ("all", at the end of the line).
- PDF 24: (23) has "V₂" in the first column (a subscript 2 at 600 dpi, probably meaning V_z).
  The text has "Matrix (7]".
- PDF 25: "M + Ru + Sv + Tω = 0" (an ω, not w), and "N + Rv + Tw + Tϖ = 0" (a second T).
- PDF 25: "x + dx … α_{n+1}^{(n−1)} + dα_{n−1}^{(n−1)}" (subscript n+1).
- PDF 25: "nach Nr. 37". The article has only Nr. 1–31 (probably Nr. 22 is meant). No link is made.
- PDF 26: in (29) the first relation sign is "=", where (28) has "−".
- PDF 27: in the matrix of the example, row 3 col. 2 reads "a₅ + a₃y".
- PDF 28: in the first −D·∂F/∂p determinant, the first column reads ∂A₁/∂a₁, ∂A₁/∂a₂, ∂A₁/∂a₃.
  The second determinant (−D·∂F/∂q) has only four rows.
- PDF 29: "propotional".
- PDF 30: "q dF^{(1)}/∂z" (an upright d), and "M^{n−k)}" (no opening bracket).
- PDF 31: in (2) of § 5 the second row begins "V_{a₁}" (where V_{a₂} is expected).
- PDF 33: the second product in the fraction runs "k = ν − 1" to "n".

## Faint or damaged marks (sensible reading kept, with a comment)

- PDF 5 "betrachten", PDF 11 "Jedes", PDF 20 "Differentialgleichung": the e is broken and looks like c.
- PDF 19: the final e of "Fläche" is damaged.
- PDF 14 (3): a speck after q in "qV_{az}".
- PDF 26 (28): a speck over the minus sign.

## For the reviewer: readings that change the mathematics

1. **PDF 21, theorem of Nr. 19:** "die singuläre F^{(n−1)}". The superscript letter is damaged
   and looks like "a" at 600 dpi. I read it as n, as in (5) two lines above.
2. **PDF 26, (28) and (29):** the upper limit of all four sums is a faint small glyph. I read it
   as 5 (five parameters), but it could be an s.
3. **PDF 12–13, Λ_v and B_{iv}:** the subscript looks like an italic v (narrow, pointed at the
   bottom; compare the conventions' v / ν rule). I wrote `v`, but a Greek ν is possible.
4. **PDF 33, the ν of "a_1^{(ν)}" and "das ν^{te}":** I wrote Greek ν (beside μ). The glyph is small.
5. **PDF 31, "∂F^{(n−k)}/∂a_i^{(j)}":** the letter looks like Latin a, while the analogous
   display on PDF 30 has α. I kept a.
6. **PDF 25, "Tω":** a round ω glyph, kept as `\omega`, though w is probably meant.

## References out of the entry

- Footnotes cite Darboux (Savants Étrangers XXVII, 1883), Weber's "Theorie der Flächenelemente"
  (Math. Ann. 44, p. 458 ff.) and Poincaré (Liouville's J.). None is in this book, and each has
  an `XREF` comment where it applies.
- "meine p. 4 citirte Arbeit" (PDF 15) is an `xref` with the text "p. 4" to the footnote on p. 4
  (`weber-1895-fn-flaechenelemente`).
