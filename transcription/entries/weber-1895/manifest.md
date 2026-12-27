# Manifest: weber-1895

Eduard v. Weber, "Die singulären Lösungen der partiellen Differentialgleichungen mit 3 Variabeln",
Mathematische Annalen 46 (1895), printed pages 1–30, PDF pages 5–34.

## 1. Front matter

- Title (PDF 5): "Die singulären Lösungen der partiellen Differentialgleichungen mit 3 Variabeln."
- Byline: "Von Eduard v. Weber in München." → `<author>Eduard v. Weber</author>`.
- No abstract, date line at the end: "München, den 10. März 1894." (PDF 34), kept as the closing paragraph.
- Two paragraphs of introduction before the first heading (PDF 5), with a footnote (Darboux).

## 2. Divisions

| printed | PreTeXt | xml:id | PDF |
|---|---|---|---|
| (introduction) | `introduction` | — | 5 |
| I. Theil. Vollständige und allgemeinere Lösungen. | a `p` at the end of the introduction (see Judgments) | weber-1895-theil-1 | 6 |
| § 1. Die Charakteristiken des vollständigen Integrals. | section 1 | weber-1895-s1 | 6 |
| § 2. Die singulären Lösungen der partiellen Differentialgleichungen I. O. | section 2 | weber-1895-s2 | 14 |
| § 3. Die singulären Elemente I. Art. | section 3 | weber-1895-s3 | 20 |
| § 4. Die derivirten Elementenschaaren. | section 4 | weber-1895-s4 | 28 |
| § 5. Die singulären Elemente II. Art. | section 5 | weber-1895-s5 | 31 |
| Articles 1.–31. (numbered straight through) | `paragraphs` titled 1 … 31 | weber-1895-nr-1 … weber-1895-nr-31 | 6–34 |

## 3. Numbered and unnumbered items

Equations restart in each §, so all are hand-labelled with `\tag{}` (ids `weber-1895-sN-eq-M`):

- § 1: (1)–(25), plus (2a); (6), (7), (17), (19), (20), (24) are multi-line displays with the id on the tagged `mrow`.
- § 2: (1)–(17), plus (3a).
- § 3: (1)–(32); (24), (25) are two tagged rows of one display; (26) and (32) tagged rows.
- § 4: (1)–(3).
- § 5: (1)–(5).

Unnumbered Sätze (italic in the original, no heading) marked as `theorem`:

| id | PDF | content |
|---|---|---|
| weber-1895-thm-stationaer | 11 | every E^(n) touches n neighbours stationarily; eq. (16) |
| weber-1895-thm-beruehrung | 13 | surface touched (n−1)-fold along each characteristic curve |
| weber-1895-thm-doppelpunkt | 17 | curve K has a double point |
| weber-1895-thm-zerfaellt | 19 | surface splits into U and W; eq. (17) |
| weber-1895-thm-singulaere-schaar | 21 | special subfamily; eq. (5) |
| weber-1895-thm-theilbar | 23 | first-order terms divisible by y'(x−x₀)−(y−y₀) |
| weber-1895-thm-charakteristik | 23 | ∞¹ neighbouring surfaces along a characteristic |
| weber-1895-thm-genuegt | 23 | E^(n) "genügt" the singular F^(n−1) |
| weber-1895-thm-kennzeichen | 25 | eqs. (24), (25) |
| weber-1895-thm-nicht-flaechen | 26 | singular elements do not form surfaces |
| weber-1895-thm-elementenschaaren | 27–28 | only "singuläre Elementenschaaren" |
| weber-1895-thm-zerfaellt-polynom | 29 | polynomial splits into 2 factors |
| weber-1895-thm-derivirte | 30–31 | (n−k−1)th derived = first derived of (n−k)th |
| weber-1895-thm-schluss | 34 | final theorem |

One italic definition (PDF 20): weber-1895-def-singulaer-1.

Footnotes (marks *), **), ***), restarting on each page): weber-1895-fn-darboux (p. 1), -fn-flaechenelemente (p. 4), -fn-oben-citirt (p. 8), -fn-gl6 (p. 9), -fn-darboux-theil (p. 10), -fn-darboux-67, -fn-darboux-153, -fn-schmiegung (p. 11), -fn-poincare (p. 14), -fn-daselbst (p. 15), -fn-darboux-68 (p. 21).

## 4. Numbering

Journal volume, article numbering (no prefix). Sections print 1–5 as the §§ do. Articles are titled
`paragraphs`, so their printed numbers are the titles. Equations hand-tagged throughout.

## 5. Macros and notation

No macros added. Forms used throughout:

- α_i^{(k)} (Greek alpha) for derivatives of z; a_i (Latin) for parameters.
- (f)_i^k, (V)_i^k, (V_{a_j})_i^k for the total derivatives.
- ϖ = `\varpi`; Λ = `\Lambda`; overbars `\bar{x}`, `\overline{E}`, `\overline{F}`.
- Determinants `vmatrix`, matrices with double bars `Vmatrix`; braces `\left\{\begin{aligned}…\end{aligned}\right.`.
- ∞^{½ n·overline(n+3)} as `\infty^{\frac{1}{2} n\overline{n+3}}` (vinculum as printed).
- "n + 1. O." (order n+1) written `<m>n + 1</m>. O.`; superscript ordinals `n^{\text{te}}`.

## 6. Bibliography

No reference list; citations are in footnotes (Darboux, Savants Étrangers XXVII 1883; Weber, Math. Ann. 44; Poincaré, Liouville's J.). None is in this book.

## 7. Figures and tables

None.

## 8. Render risks

Large determinants (PDF 10, 21, 22, 24, 26–30) may be wide; (13) uses `\hphantom` for the alignment of the printed gaps.

## 9. Unreadable

Nothing unreadable. Faint or damaged glyphs are listed in the notes.

## 10. Looks wrong in the original (kept)

See notes.md, "What looks wrong in the original".

## 11. Judgments

See notes.md.
