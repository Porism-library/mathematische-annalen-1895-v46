# Notes: beke-1895

Beke, "Ueber die allgemeinste Differentialresolvente der homogenen linearen
Differentialgleichungen", printed pp. 557–560, PDF 561–564.

## What was done

- Pass 1: read all four page images beside the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every display read from 300-dpi
  zooms, the dense ones (11, 12, the footnote name on PDF 562) at 430–600 dpi.
  File: `source/entries/beke-1895.ptx`.
- Pass 3: `./scan validate` clean; every reference has its target.

Counts: 13 numbered displays (1)–(13), `number="yes"` (one run, matches the article's
numbering); 12 unnumbered displays; 3 footnotes. Displays per page: PDF 561: 3, 562: 9,
563: 7, 564: 6 — the file has the same.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 562, footnote: "Herrn Versiot" (the author meant is Vessiot) and "Annales de l'École
  normal" (for "normale").
- PDF 563, system (11), last row: the second term is printed `m_{i1} r_{ks}`; the pattern
  of the system would give `r_{k,s-1}`.
- PDF 563: the label of (12) is printed "(12" without its closing parenthesis; numbered
  as (12) by the build.
- PDF 564: "Die Determinante R ist also von 0 verschieden": no determinant is named R
  before this point.

## Judgments for the reviewer

- PDF 561: byline "Von Emanuel Beke in Budapest." → `<author>Emanuel Beke</author>`, the
  place "in Budapest" kept only in a comment.
- PDF 561 fn 1: "Annalen Bd. 46" is an `xref` to `picard-1895` (Picard's article in this
  volume, pp. 161–166), the printed words as link text.
- Letterspaced names (Picard, Galois, Weber, Versiot, Klein, and "Budapest" in the date
  line) are set as plain text: Sperrsatz for proper names treated as typography. Italic
  words (*nur*, *wirklich*, *Differentialresolvente*) are `<em>`.
- PDF 562 (5) and the next display: the sum sign has limits 1 and n, and "i,k" printed
  beside the sign at its upper right; written `\sum_{1}^{n}{}^{i,k}` to keep that layout.
- PDF 562: the bars over x and V are written `\bar{x}_i`, `\bar{\bar{x}}_i`,
  `\overline{V}`, `\overline{\overline{V}}`.
- PDF 563 (11): five lines; the label (11) is printed beside the first row of dots, so
  the number sits on that row (`mrow number="yes"`). The rows of dots are written as
  spaced `\cdot`s.
- PDF 563 (12): the two dots ". ." before the last term are kept as two dots, not `\dots`.
- PDF 563 (13) and the Wronskian: commas between entries kept as printed; the dot rows
  written with `\cdot`.
- PDF 563 / 564: "n^te Potenz" and "n^2ter Ordnung" written `n^{\text{te}}`,
  `n^{2\,\text{ter}}`.
- PDF 564: `V^{IV}` written `V^{\mathrm{IV}}`.
- PDF 562 fn: a speck under the ö of "Fundamentallösungen" is ignored.
- Joined at line ends: algebraischen, Differentialgleichung, Umgebung, ausgenommen,
  einfache, Differentialquotienten (none printed hyphenated mid-line).

## Unreadable

Nothing.

## Renumbered divisions

None (the article has no divisions).

## Conventions to add

- Letterspaced (gesperrt) proper names in German text are plain text, not `<em>`.
- An old Roman-numeral derivative order (V^IV) is `V^{\mathrm{IV}}`.
