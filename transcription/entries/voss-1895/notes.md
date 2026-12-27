# Notes: voss-1895, "Ueber isometrische Flächen" (A. Voss)

Printed pages 97–132, PDF 101–136. File: `source/entries/voss-1895.ptx`.

## What was done

- Pass 1: read the OCR of PDF 101–136 and every page in three zoomed bands (2×), with
  600-dpi zooms where a glyph was in doubt; manifest in `manifest.md`.
- Pass 2: the whole article transcribed: introduction, §§ 1–4, Nr. 1–6 of § 3, 19
  footnotes, the closing line. Prose from the OCR checked against the zooms; all
  mathematics from the images. Page comments `<!-- page N (PDF M) -->` at every printed
  page break (inside footnotes too, where a footnote runs over a page).
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros added to `main.ptx`. No figures.

## Structure and markup decisions (for the reviewer)

- **Equation labels.** The equations restart in each § (and within § 3 at Nr. 2), so all
  are hand-tagged (`\tag{n}`), none numbered by PreTeXt. Single-line tagged displays carry
  the `xml:id` on the `md`; multi-line ones carry it on the tagged `mrow` (the schema
  refuses an `xml:id` on an `md` that has `mrow`s). The tag of a multi-line display is put
  on its last line, not centred as in the print.
- **Nr. 1–6** (§ 3) are run-in heads → `paragraphs` titled "Nr. 1", …, "Nr. 4. Flächen
  constanter positiver Krümmung", etc. (the italic topic phrases of Nr. 4–6 serve as the
  titles; for Nr. 1 the italic opening sentence is kept as `em` in the text, since it is
  a full sentence). § 3's opening paragraphs are plain `p` before the `paragraphs`
  (an `introduction` would force subsections).
- **Unheaded italic statements** set as their own paragraphs became `theorem` (one
  `definition`, PDF 110, "Die charakteristischen Coordinatensysteme … sind diejenigen …").
  Partly roman statements (PDF 102, 105) are wholly inside the theorem; a comment says
  which words are upright in the print. Italic sentences that begin or end a running
  paragraph (e.g. PDF 109 "Ein charakteristisches Coordinatensystem kann also …", PDF 111
  "Die Aufgabe, …", "Eine Fläche ist …", PDF 122 "Zwei isometrische Flächen mit demselben
  sphärischen Bilde …") were kept as `em` in the paragraph. A reviewer may want some of
  these as theorems too.
- **Footnotes with displays** (PDF 103, 104/108, 107, 117, 118): a `fn` holds no display,
  so their formulas are inline `m` (with `\dfrac`), and two-paragraph footnotes are run
  together; each place has a comment.
- **Footnote mark inside display (10)** (PDF 108): the fn is hung on the next word
  ("wobei"), with a comment.
- **Spaced (gesperrt) names** (Bonnet, Königs, Stäckel, Tissot, Dini, Cosserat, Weingarten,
  Kronecker, Darboux, Stahl, Bour, Liouville, Gauss, Würzburg) are written as `em`,
  as hilbert-1895 does. Inside the italic theorem of PDF 117 this makes "Bonnet" upright.
- **Bour's French quotation** (PDF 135) is a `blockquote xml:lang="fr"`.
- **Page reference** "Schlussbemerkung zu § 4" (footnote, PDF 102) → `xref` to the
  paragraph "Ich schliesse mit der folgenden Betrachtung …" (PDF 135),
  `voss-1895-p-schlussbemerkung`.
- References "§ 2, (2)", "(1) § 2", etc. are `xref`s with custom text to the § and to the
  equation. "Nr. 1 bis 6" is an `xref first/last`.
- References outside the book (Annalen Bd. 19, 39, 44; Comptes Rendus) carry
  `<!-- XREF: …, not in this book -->`.

## Renumbered divisions

None. §§ 1–4 keep their numbers; Nr. 1–6 keep their printed labels as titles.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

- PDF 111/113: equation labels repeat. "(11)" is printed twice for the same equation
  (PDF 109 and 111); "(12)" is printed for two different equations (PDF 109 and 111); no
  "(13)" is printed; "(18)" is printed for two different equations (PDF 112 and 113), and
  the text on PDF 113 cites the second as "(19)" (the xref has text "(19)", with a
  comment). "Ferner folgt aus (18)" (PDF 113) is linked to the first (18).
- PDF 113, (20): the factor before the bracket has denominator "δv" (a δ, not ∂), and the
  last fraction reads ∂k'/∂u (k', where u' would be expected).
- PDF 114, (21'): the last denominator is "du" (upright d), not ∂u.
- PDF 112, (16): the last fraction reads ∂u'/∂v' (the prime on v' seems clear).
- PDF 116: ∂u'/∂v = φV√(Hφ), while the line before gives its reciprocal; then
  u' = U + ∫dv φ√(Hφ) (PDF 117).
- PDF 119: in the first line of the system, the middle factor is printed 1/2, not 1/(2e).
- PDF 122: "LE = L₁E₁, LF = L₁F₁, LG = L₁G₁" and "L² = L₁²" use L₁, E₁ … where L', E' … were
  defined.
- PDF 124: "Eg = Ge … gleich Null sein" — an equals sign where Eg − Ge is meant.
- PDF 126: "Die Functionen u, v, Φ, Ψ" — lower-case u, v for the functions U, V.
- PDF 127: the second of the x-equations ends "+ pE" (pG expected; E = G here).
- PDF 128: "die Coefficienten e', f', q'" — q' for g'.
- PDF 131, (2): second line "BE₁" for BE'.
- PDF 132: ∂/∂v' = (n/α)∂/∂u − (u/β)∂/∂v (u for n); the long display has ∂v₁ in its
  first bracket; "m/β(A+B₁) + m/β(B+C₁)" as printed.
- PDF 101: "E, F, G E', F', G'" with no comma between G and E'.

## Faint or broken marks (sensible reading kept, comment in the source)

- PDF 101: "Ordnung" (the r is broken, OCR "Oıdnung"); "gleicher" in the § 1 heading
  (damaged c-h).
- PDF 105: "der Beziehung" (damaged r).
- PDF 117: a speck between "2B₁ =" and 1/e; not a minus sign.
- PDF 128: "Modelle" (second l broken, looks like "Modeile"); "Katalog" (damaged K).

## Glyph readings

- ξ, η, ζ (PDF 119, 123, 127): the third letter has one upper loop and a tail, unlike ξ's
  two bumps → ζ.
- ϱ (PDF 102–103) → `\varrho` per the conventions. ε (PDF 130–136) → `\varepsilon`.
- α, β in Nr. 3 and § 4 are clearly Greek (round open loop, no stem).
- "∂lφ" in § 4 (1) (PDF 129): the l (logarithm) is kept as printed.
- φ = c/e (PDF 117): c is a lower-case c.

## Conventions to add

- ε (lunate, as this face prints it) → `\varepsilon`.
- Gesperrt words in prose → `em` (as hilbert-1895 already does); the conventions file
  does not yet say this.
- Footnotes that contain displays: inline `m` with `\dfrac`, paragraphs run together.

## Not settled / for a person

- Whether more italic sentences (listed above) should be theorem blocks.
- Nothing unreadable.
