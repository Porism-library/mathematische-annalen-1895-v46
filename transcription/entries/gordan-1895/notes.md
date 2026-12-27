# Notes: gordan-1895

Gordan, *Ueber unverzweigte lineare Differentialgleichungen der zweiten Ordnung auf ebenen
Curven vierten Grades*, printed pp. 606-608, PDF 610-612.

## What was done

- Pass 1: read all three pages with the OCR beside them; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/gordan-1895.ptx`. Prose from the OCR checked line by line
  against zooms. Every formula read from 300 dpi zooms and again at 600 dpi (1200 dpi where
  a subscript or exponent was in doubt).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted per page: PDF 610: 6, PDF 611: 9, PDF 612: 2. The file has the same
  numbers.

## Structure decisions (please check)

- **Subtitle** "(Auszug aus einem an F. Klein gerichteten Briefe.)" (PDF 610): a `chapter`
  has no `subtitle` element, so it is the entry's first `p` (`gordan-1895-subtitle`), with a comment.
- **Satz I** (PDF 610): the opening statement has no heading. On PDF 611 the text calls it
  "Satz I", so it is a `theorem` (`gordan-1895-satz-1`) and the citation is an `xref` with
  the custom text "Satz I". PreTeXt will print a heading (Satz 1) that the page does not have.
  The second paragraph group ("Zwischen den Covarianten ...") is left as prose: the page
  gives it no name and the text never cites it.
- **Equations (1), (2)** (PDF 611): numbered `mrow`s in one `md`, the first two numbers of
  the article. "nach F(2)" (italic F) and "aus F. (1)" (upright F) keep the printed F, with
  the number as the `xref`.
- **Rules**: the short rule under the byline, the short rule after Satz I and the ornament
  after the letter are recorded as comments only.
- **Closing line** "München, im April 1895." (PDF 612): the place name is letter-spaced in the
  print. It is kept as a plain paragraph, not `em`, since this is the spacing of a date line and
  not emphasis. (The OCR reads "189."; the page has 1895.)
- **Errata** (PDF 612): "Berichtigungen zum 45. Bande" and "zum 46. Bande" are not part of
  the letter, but the survey decided to leave them in this entry (survey.yml, scan_problems,
  PDF 164). They are two titled `paragraphs` (`gordan-1895-errata-45`, `-46`), each holding a
  `tabular` with four columns: S./ditto, page, line, correction. The ditto marks are kept as „.
  The correction for S. 47 Z. 10 runs over two lines in the print, so it is two `line`s in
  one cell. The page references S. 9 Anm. and S. 15 Anm. are `xref`s to Weber's footnotes
  `weber-1895-fn-gl6` (whose "§ 6" the erratum corrects to § 3) and `weber-1895-fn-daselbst`
  (whose "27 und 28" it corrects to 12 u. 13). For S. 23 and 24 (weber-1895) and S. 47, 49
  and 55 (baur-1895), the elements are not yet known, so they carry XREF comments.
  Volume 45 is outside the book.
- **The sign in the S. 24 erratum**: "ist das Zeichen — zu streichen" is set as `<m>-</m>`
  (a minus sign, as the sense requires). The page prints a dash of the length of the formulas' minus signs.

## Glyph readings a reviewer should check

- **Subscripts x and z** (throughout): this typeface's subscript x is a crossed, z-like glyph
  (a_x, u_x, Δ_x, p_x, g_x). The subscript z is a smaller hooked glyph (r_z on PDF 610;
  a_z, p_z, g_z on PDF 611). They were told apart on 600 dpi zooms. The readings agree with
  the mathematics: the variables x_i, their differentials z_i, and r_z = r_1z_1 + r_2z_2 + r_3z_3.
- **PDF 611, d₂Π line**: the subscript of p in "p^{-3/2} p_3" looks like an r at 1200 dpi.
  It is read as x, with a comment in the source. The derivative of p_x^{-1/2} forces x, the
  same factor is p_x everywhere else, and the glyph looks like a broken x. **This changes
  the mathematics if wrong: please confirm.**
- **PDF 611, g_x^5 in d₂g**: the 5 is malformed (it looks like ξ). It is read as 5, which the
  computation (6 g_x^5 · (−3/f_3)) agrees with.
- **PDF 611, big display**: the superscript 3 of the denominator f_3^3 in the first line is
  faint. The denominators read as f_3^2, f_3^3, f_3^3, f_3^4.
- **PDF 612, errata to vol. 45**: the subscript in a_{iϰ} is read as Greek ϰ (`\varkappa`,
  per conventions.md: small and curled, not crossing straight strokes). Please confirm.
- **PDF 610, f_k = a_x^3 a_k**: the subscript k of a_k has a stray mark beside it (a damaged
  sort). It is read as a_k.
- **PDF 612, erratum S. 49**: in "statt F̄(y, x̄)" the y is in a slightly different form,
  without a bar. That is the point of the correction. It is written as plain y.
- Π is upright in the print and written `\Pi`.

## Looks wrong in the original (kept as printed; all confirmed on zooms)

- PDF 611, the (f_3^2 f u)^2 display: the coefficient of u_x^2 Δ_3 inside the bracket is
  1/5, where the relation on PDF 610 has 1/2. This may be correct, since the bracket is a
  different combination. Kept.
- PDF 611, big display, second line: the last factor (abf) has no exponent, where every
  other bracket factor is squared. Kept.

## Unreadable

None.

## Renumbered divisions

None.

## Conventions to add

- Superscript ordinal endings in text ("2^{ten}", "46^{ten}") are written on the line as
  "2ten", "46ten", since PreTeXt has no superscript in text. A comment marks the first
  one.
- Ditto marks in errata lists are written „ (U+201E).
- Subscript x and z in Gordan's symbolic notation: as above. The x is a crossed z-like
  glyph, and the z is smaller and hooked.

## Cross-references left for the linking script

- `klein-1895`, page 80 (PDF 84): the differential equation that Gordan cites ("im 46ten Band der
  Annalen pag. 80"). It is probably Klein's equation (4) at the foot of that page; I did not
  read the page image.
- `weber-1895`, pages 23 and 24; `baur-1895`, pages 47, 49 (equation (36)) and 55: in the
  errata.
