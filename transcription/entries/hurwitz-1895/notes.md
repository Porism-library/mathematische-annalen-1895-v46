# Notes: hurwitz-1895

A. Hurwitz, "Ueber die Bedingungen, unter welchen eine Gleichung nur Wurzeln mit negativen
reellen Theilen besitzt", printed pages 273-284, PDF 277-288. The whole article is
transcribed, from the title (PDF 277) to the date line and footnotes (PDF 288). It starts
on a fresh page and ends with a closing rule, so it shares no page with its neighbours.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 277 288`) and wrote
  `manifest.md`.
- Pass 2: wrote `source/entries/hurwitz-1895.ptx`. The prose comes from the OCR, checked
  against the page image. Every display and every dense inline formula was read from zooms
  at 300 dpi, and doubtful marks at 600 dpi (zooms are in `zoom/`).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count on each page, scan against file: 277: 1, 278: 5, 279: 5, 280: 3, 281: 5,
  282: 6, 283: 5, 284: 6, 285: 9, 286: 6, 287: 5, 288: 1. All agree.

## Structure

- Byline "Von A. Hurwitz in Zürich." becomes `<author>A. Hurwitz</author>`, with the byline kept in a comment.
- The eight centred headings "1." to "8." become sections with empty titles
  (`hurwitz-1895-s1` … `-s8`). In journal mode they number 1-8, as printed. "Nr. 2" and the
  like are `xref text="custom"`.
- Equations (1)-(35) run straight through the article: `number="yes"`, ids `hurwitz-1895-eq-N`.
  References to them are `xref text="custom"` with the printed label.
- Four unheaded "Satz" statements are marked up as `theorem`, by the standing rule:
  - Nr. 1, PDF 278, italic in print.
  - Nr. 3, PDF 281-282, italic in print.
  - Nr. 5, PDF 285, **upright** in print.
  - Nr. 6, PDF 285, **upright** in print. This one is the lemma "Es seien (23) … so ist (26)",
    which the text calls "des folgenden Satzes"; equations (23)-(26) are inside its statement.

  PreTeXt sets all four in italic, which is a typographic difference for the last two.
- Footnotes: 8. The note on PDF 284 ("Frobenius. l. c. pag. 410.") has a comment pointing to
  the Frobenius note on PDF 280 (`hurwitz-1895-fn-3`).
- Spaced-out (gesperrt) names (Stodola, Sturm, Liouville, Cauchy, Hermite, Hermite-Jacobi,
  Frobenius, Kronecker in the footnote on PDF 282, Thomson, Tait, Biehler, Laguerre,
  Zürich) are written as `em`, as in hilbert-1895. Journal titles are `pubtitle`, and the
  two article titles (Frobenius, Kronecker) are `articletitle`.
- The date line "Zürich, den 12. December 1894." is the last paragraph of section 8.

## Renumbered divisions

None. Sections 1-8 keep their printed numbers.

## What looks wrong in the original (kept as printed, each checked on a zoom)

- PDF 281, footnote: "An Stelle des Integrales (2)". The integral meant is (12), which the
  same note names a few lines later. Kept as "(2)" with no link, with a comment.
- PDF 282, both two-line displays (λ = 2μ and λ = 2μ+1): the third bracket prints
  "[½ Θ_{μ-1} + ψ_{μ-1})]²" with no opening parenthesis (checked at 600 dpi). Kept.
- PDF 283, section 5, first line: "ergiebt sich nuu folgendes". The page prints "nuu" (a
  turned n), confirmed at 600 dpi. Kept.
- PDF 286, (31): the denominator's second term is printed "a_2 z^{n-1}" (checked at
  600 dpi), although (30) has a_2 z^{n-2}. Kept.
- PDF 285, the last display: there is a full stop, not a comma, between
  "𝔓'_{2λ+1} = z^λ 𝔓_1'" and "𝔓'_{2λ+2} = …". Kept.
- PDF 288: "als Nullstelle von f(x) anzusehen". The f has no subscript (f_1 would be
  expected). Kept.

## Faint or broken marks (kept at their sensible reading, with a comment)

- PDF 282: in the λ = 2μ+1 residue form, the subscript of the second Θ is broken. Read as Θ_1.
- PDF 287, (33): the denominator's second exponent prints as "λ 1", with its minus sign lost.
  Written λ-1, which the mathematics requires.
- PDF 278, (1): a speck after a_{2λ-3} in the third row. Left out.
- PDF 284: a speck over F_m ("der Form F_m stellt sich dar"). Left out.
- PDF 285, (22): the first "+" of the denominator is blotted. Read as +.

## Judgments for the reviewer

- **ν or v** (PDF 285-286): the degree of the denominator in (22), "Grad ν des Nenners",
  "m > ν", "R_1, R_2, … R_ν". The glyph has a hooked left stroke and a fairly pointed foot.
  I wrote Greek `\nu`, but the shape does not settle it against the conventions' Latin v.
  Please check it at PDF 285, the line "Grad ν des Nenners". On PDF 286 the subscript of
  R_ν is partly cut off.
- **ϰ** (PDF 278, "a_ϰ = 0 … der Index ϰ"): the curled form, so `\varkappa`, by the conventions.
- The rows of dots in the determinants (1), (20) and (28) are rows of `\cdot` with the same
  number of columns as the other rows, not the printed number of dots.
- The baseline multiplication point ("R(z) . Θ(z)", "ϱ . e^{iπφ}", "a_0^{2m} . D_m") is written
  `\,.\,`. The centred dot in "c · [Θ(a)]²" and "a_n · Δ_{n-1}" (PDF 278, 281) is `\cdot`.
- Footnote marks "*)" and "**)" are left out entirely, close-parenthesis included, as in
  hilbert-1895; PreTeXt prints its own marks.

## Conventions to add

- German ordinal suffixes set as superscripts after a formula ("n^ten Grades",
  "(n+1)^sten", "(m-1)^ten"): written `n^{\text{ten}}`.
- The multiplication point printed on the baseline: `\,.\,` (the centred dot stays `\cdot`).
- Fraktur P for power series (Hurwitz): `\mathfrak{P}`.

No macros were added to `main.ptx`. There are no figures.
