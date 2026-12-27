# Notes: klein-1895

Felix Klein, *Autographirte Vorlesungshefte, II.*, printed pages 77–90, PDF 81–94.

## What was done

- Pass 1: read the OCR of PDF 81–94 (`./scan pagetext`). Looked at every page image once, then
  checked the prose and every formula on zooms (300 dpi; 600 dpi for single signs).
  Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/klein-1895.ptx`. The prose comes from the OCR, corrected
  against the zooms. The mathematics comes from the zooms. There is a page comment at every
  printed page.
- Figure: cropped from PDF 92 as `assets/klein-1895-figure-1` (box 90, 193, 314 × 250 pt). I
  checked the box with a zoom of the same region: all the B labels on both sides and the
  x = a, b, c labels are inside it.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`.

## Structure

- The opening text (before section I) is the chapter's `introduction`. The subtitle in
  brackets, "[Ueber lineare homogene … Sommer 1894]*)", is its first paragraph, as
  hilbert-1895 does with its subtitle. It keeps its footnote.
- The byline "Von Felix Klein in Göttingen." is `<author>Felix Klein</author>`, with the
  whole printed byline in a comment.
- Section II_b has text before its two numbered subsections. That text is the section's
  `introduction`.
- Labelled paragraphs ("1)", "2)", "a)", "b)", "c)") stay paragraphs, with the label as
  text. The text's references to them are `xref text="custom"`: "ad 1)", "ad 2a)", "zu 2b)"
  (PDF 82), "ad 2)", "Ad 1)", "Ad 2)" (PDF 85), "Ansätze a), b), c)" (PDF 91). "in der
  Einleitung" (PDF 88) refers to the Riemann theorem in paragraph 2b) of the opening, and
  links there (`klein-1895-intro-2b`).
- Equations (1)–(5) run consecutively, so each has `number="yes"`. The d/dx₁ display on
  PDF 84 is unnumbered. Displays per page: PDF 83: 2, PDF 84: 3, PDF 89: 1. The file has the
  same counts.
- The footnote on the heading of section I (PDF 82) is hung on "allgemeine", the second word
  of the section, because PreTeXt allows no footnote in a title.
- Footnote **) on PDF 81 runs onto PDF 82. A comment marks where it continues.
- Spaced-out personal names (Wälsch, Pick, Heine, Stieltjes, Van Vleck, Schilling, Schönflies,
  Poincaré, Sturm, Picard, Bôcher, Picard-Vessiot, and Göttingen in the dateline) are plain
  text, as in weber-1895 and beke-1895. One other spaced-out word, "Amplitude" (PDF 91,
  "die Amplitude der Kreisbogenseite"), is `em`. All italic words and sentences are `em`.
- The italic statements (PDF 86, 89, 90, 91, 93, 94) sit inside running sentences, so they are
  kept as `em`, not as theorem blocks.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | 1 | `klein-1895-I` |
| II_a (II with subscript a) | 2 | `klein-1895-IIa` |
| II_b (II with subscript b) | 3 | `klein-1895-IIb` |
| 1. (in II_b) | 3.1 | `klein-1895-IIb-1` |
| 2. (in II_b) | 3.2 | `klein-1895-IIb-2` |

The text cites none of these divisions by label. The labels echo the opening's items 1), 2a),
2b).

## References outside the entry

- Every reference to an earlier volume of the Annalen (Bd. 12, 18, 21, 36, 38, 41, 42, 44,
  45), to Acta Math. VI, Liouville's Journal, the American Journal and the Göttinger
  Nachrichten has `<!-- XREF: …, not in this book -->`. "das vorige Referat" and "der vorige
  Artikel" mean Klein's first report, in Bd. 45.
- Schilling's "Theil II, Bd. 46 (1894)" (footnote, PDF 88) is marked
  `<!-- XREF: schilling-1895, probably … -->`. Its printed title ("Geometrische Studien zur
  Theorie der Schwarz'schen s-Function") is not the title of schilling-1895, so I did not
  write an `xref`. A reviewer should decide.

## Readings to check

- PDF 82: the quotient σ·du over a denominator between two vertical strokes, `|x\,dx|`. The
  right stroke runs down past the line. It could also be a bracket of some other kind. The
  point in "σ.du" is written `\cdot`.
- Product points (Π·χ, Ω·Π, (…)·Π, a·x, b·x, 1·2) are printed low or raised. All are written
  `\cdot`. This is a convention to add (below).
- PDF 86 and 90: "gleich ±½". The ± is clear at 600 dpi. "+1" (PDF 86, 90) is a plain plus.
  PDF 91: "mπ ± φ₀".
- PDF 90: "> +1" is read as `\gt +1`.
- Σ on PDF 84 is a slanted capital sigma, written `\Sigma`. Π is upright, written `\Pi`.
- PDF 84: the subscript 3 in ∂x₃, dx₃ and H₃ is broken and looks like s. Read as 3.
- Overlines: \overline{ab} and \overline{bc} are printed over the arc sides. "da" and "bc" in
  "Kreisbogenstücke da und bc" (PDF 91) have no bar, and are kept that way.
- Figure, PDF 92: in the right outer strip, between B₁ and B₂, the sign in "π ? φ" is badly
  printed and looks almost like "="; the description calls it π − φ and says so. The
  figure's own labels are only in the crop; this affects only the description.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 81: a low speck after "angekündigte", which is not punctuation.
- PDF 82 and 87: n printed worn or turned, looking like u. The words are read as "eine"
  (OCR "eiue", PDF 82), "bekannt" (PDF 82) and "kann" ("kaun", PDF 87, the clearest of the
  three).
- PDF 83: a speck like an apostrophe after "vom". PDF 84: a speck after the comma in
  (Π, f₃²) of equation (4).
- PDF 89: a point after "worden" ("worden. ist"). PDF 91: a point after "bezeichne".
- PDF 90: the m of "nämlich" is damaged.
- PDF 85: "ausführlich be" at the end of a line, then "handelt", with no hyphen. Joined as
  "behandelt".

## Looks wrong in the original (kept as printed)

- PDF 92: "durch die fünf horizontalen Geraden B = B₁, … B₇ … in 24 Felder zerlegt". The
  figure has seven lines B₁…B₇. Seven lines and three verticals make 32 fields; 24 fields
  would need five lines.
- PDF 81: "Vorlesung über lineare homogene totale Differentialgleichungen", where the
  subtitle says "gewöhnliche". The page prints "totale".
- PDF 93: the parenthesis "{welch' letztere … entsprechen}" is printed in curly braces. They
  are kept as braces.

## Conventions to add

- The product point, printed as a low or raised point between factors (σ.du, Π.χ, a·x), is
  `\cdot`.
- Spaced-out personal names are plain text, and other spaced-out words are `em`. This
  follows weber-1895, beke-1895 and hilbert-1895, but conventions.md does not yet say it.
- An ordinal written with a raised suffix ("n^ten Ordnung", "(2p−2)^ten Grade",
  "k^ten Grades") is `<m>n^{\text{ten}}</m>`.
- Journal names in the prose and footnotes are `pubtitle` (Acta Mathematica, Liouville's
  Journal, American Journal, Göttinger Nachrichten, Schriften der deutschen Prager
  mathematischen Gesellschaft, and "Math. Annalen" when written out). The bare "der
  Annalen" / "dieser Annalen" stays plain text.
