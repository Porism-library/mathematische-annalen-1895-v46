# Notes: runge-1895

C. Runge, *Ueber die numerische Auflösung von Differentialgleichungen*, printed pp. 167–178,
PDF 171–182. Transcribed into `source/entries/runge-1895.ptx`.

## What was done

- Pass 1: read every page image with the OCR beside it. Manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and checked line by line against the page images. All mathematics
  and every table number read from zooms (300 dpi; 600–1200 dpi for doubtful signs and digits).
  Page comments for pp. 167–178. No divisions, no footnotes, no figures, no bibliography.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF build
  (left to the worker and reviewer).
- No macros added to `main.ptx`. No conventions file rule applied except the general ones (φ is
  `\varphi`; no Latin/Greek letters in doubt in this article).

## Counts

- Numbered displays: (1), (2), (3), (4) are PreTeXt's run (`number="yes"`); (3a) is `\tag{3a}`.
  The expansions on p. 169 (PDF 173) carry the labels (1), (2), (3) again; written as `\tag{1}`,
  `\tag{2}`, `\tag{3}` on the mrows `runge-1895-exp-1..3`. References to "(2)" and "(3)" on
  pp. 169–170 point to the expansion (exp-2/exp-3) when the text compares expansions, and to the
  procedure (eq-3) for "An die Stelle des Näherungswerthes (3)".
- Displays per page (counted against the scan): PDF 172: 6, 173: 4, 174: 8, 175: 5 (+ 2 tables),
  176: 4, 177: 5, 178: 9, 179: 3, 180: table only, 181: 5 (+ table), 171 and 182: none.
- Tables: PDF 175 (2 tabulars), PDF 180 (2 tabulars = the two halves), PDF 181 (2 tabulars = the
  two halves). The step sums in every table were checked against the arithmetic (each sum,
  half, third, product); all agree with the readings, except the printed misprint 2.339 below.

## Tables: how they are rendered (reviewer please check)

- Underlined numbers (increments added to the value above) are cell bottom rules; in the first table
  of PDF 175, where only the number after "Δx =" is underlined, `\underline{}` inside the math.
- The brackets with arrowheads that join two values to be averaged (PDF 175 right halves; PDF 180
  and 181 right halves) are shown by `\leftarrow` after each of the two values; the connecting
  line is described in a comment.
- PDF 180 and 181 are printed sideways, each with two halves side by side; here the halves
  follow one another as two tabulars (a typographic change). PDF 181 prints no half headings; the
  bottom half on the page (read sideways: the left) is the tangent-trapezium step, the top half the
  chord-trapezium step (it has the arrows and its halved values 0.1349, −0.2262 are the ones added in
  the left half's "Sehnentrapez" row 0.7349, 0.5238). On PDF 181 the table stands to the right of a
  narrow text column; it is placed after "zu Grunde zu legen:", before the paragraph "Man kann auch
  cos φ ...".
- Reader's pencil marks in the first table on PDF 175 (K', K'', K''' and a formula in the left
  margin) are not transcribed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 174: the difference of (3a) and (2) prints `\frac18(f_1 + 2f_{12}f + f_{22}f^2)`; f₁ where
  (3a) and (2) have f₁₁.
- PDF 175: second step table, right-hand column, first value printed 2.339 (the start value is
  1.339; the sums 1.567, 1.449, 1.499 below are computed from 1.339).
- PDF 178: "f(x + Δx, y + Δ''y. z + Δ''z)": a full stop where a comma is meant.
- PDF 178: the integral ∫₀^{Δx} f(...) Δx has no d before the Δx of the integrand.
- PDF 179: "dz/ds = sin φ ist Es lässt": no full stop after "ist".
- PDF 177: "mit den Entwicklungen, der wahren Werthe": the comma is printed.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 171: "bemerkt" with the second e displaced upward.
- PDF 174: the difference display ends "+ ⋯." with a faint speck beside the dots.
- PDF 175: "1 341" (decimal point not printed) → 1.341; "0,160" (comma) → 0.160.
- PDF 177: a small broken mark after the f in "Δ''y = f(x + Δx, ...)" → f.
- PDF 178: a speck after the last "+ ⋯." of the Δ''z line, ignored.
- PDF 181: "vierte Stelle" with a hairline between the words, read as a speck, not a hyphen;
  "Rechnung" with a broken u.

## Question for the reviewer (changes the mathematics)

- PDF 176, "Bei allen drei Schritten ist dy/dx ≤ 1": the sign is a clear < with a thinner,
  fainter bar under it (zooms at 300 and 600 dpi). Transcribed `\leq`. If the bar is a stray
  mark, it is `<` (`\lt`). The next sentence has "Wird dy/dx > 1".

## Other judgments

- The decimal points in the tables and in "1 . 498" are printed spaced and low; written `0.2`.
  The denominators "2 . 3" in the integral display (PDF 178) are a multiplication: written
  `2 \cdot 3`.
- The small aligned groups "r z sin φ tan φ / 0.6 1.2145 ..." (PDF 181) are displays in the
  sentence, written as `array`s inside `md`.
- The system with the brace and "oder" (PDF 179) is one display with `aligned` blocks.
- Parentheses printed larger around long arguments are written `\bigl( \bigr)`; on PDF 178 the
  tangent-trapezium display opens with a large parenthesis and closes with an ordinary one, kept
  so (`\bigl(` ... `)`).
- "Potsdam" in the dateline is letter-spaced: written as `em`, as other entries do for spaced type.
- Byline "Von C. Runge in Hannover." kept in a comment; `<author>C. Runge</author>`.
- "Symmetrieachse" and "Symmetrieaxe" both occur (PDF 179) and are kept.
- Hyphenated line ends joined (Quadra-turen, Näherungs-werth, Ditt-mann, ...); "Tangenten-Tafeln"
  is hyphenated mid-line and kept.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- Bracket-and-arrow marks in computing schemes: `\leftarrow` after each joined value, with a comment.
- Sideways tables with halves side by side: halves as successive tabulars.
