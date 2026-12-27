# Notes: noether-1895-2

M. Noether, "Note über die Siebensysteme von Kegelschnitten …", printed pages 545–556, PDF 549–560.
The entry begins with the article's heading at the top of PDF 549 and ends with the dateline
"Erlangen, Februar 1895." on PDF 560, followed by a closing rule (Beke's article starts on PDF 561).

## What was done

- Pass 1: read all twelve page images with the OCR text; manifest in `manifest.md`.
- Pass 2: transcribed into `source/entries/noether-1895-2.ptx`. Prose from the OCR checked line by
  line against 300-dpi zooms; all mathematics, the conic lists and the whole table read from zooms
  (450–800 dpi where dense).
- Pass 3: `./scan validate` clean; every reference has its target.
- Displays: 33 on the pages (550: 4, 551: 2, 552: 3, 553: 4, 554: 7, 556: 5, 557: 2, 558: 3, 559: 3)
  and 33 `md` in the file.
- Table (PDF 555): 21 rows. Each row checked for internal consistency: the conjugate conic
  K_{l,m} shares exactly two double tangents with the conic K_n in the last column, for all 21 rows,
  and the brace schema on PDF 556 agrees with the table everywhere. This only supports the reading; the
  values are the page's.

## Structure and markup

- Introduction (the unnumbered opening paragraph) + sections 1–6 for the printed "1."–"6." with run-in
  italic headings; PreTeXt's numbers equal the printed ones, so no renumbering. Ids
  `noether-1895-2-s1` … `-s6`. "Nr. 2" etc. in the text are xrefs with custom text.
- Footnote `*)` on the title hung on the first words of the introduction ("Für die 315 Kegelschnitte").
- Two indented statements in quotation marks (PDF 553 "Einem Tripelkegelschnittsystem …", PDF 557
  "dass von den charakterisirten Systemen …") marked as `theorem` per the standing rule; PreTeXt adds a
  heading the original does not print. The quoted characterization on PDF 551 ("Zwei Kegelschnitte 𝔎 und
  𝔎₁ …") is an ordinary indented paragraph in the original, so it is kept as a `p` with `q`.
  **Reviewer: check that choice.**
- Cases a)–e) of Nr. 5 and α)–ζ₃) of Nr. 6 are paragraphs with ids (`noether-1895-2-nr5-a`, …,
  `noether-1895-2-nr6-zeta1`, …) so the text's references to them ("in a) und b)", "Fall α)",
  "Nr. 6, ζ₁") are xrefs. The sub-cases (β₁ …) are indented one more step in the original; that
  indentation is not reproduced.
- The table is a bare `tabular` (no caption printed); the schema allows no `xml:id` on a bare tabular.
  Its single printed head row is split into two header rows (words, then symbols), with "Ausgez. St. G.
  in" spanning two columns as printed. A stray dot after K_{l,m} in the head (a speck) is not transcribed.
- Letter-spaced words (Galois'sche, Aronhold'sches) are `em`; book and journal titles `pubtitle`; the
  Math. Ann. 15 article title in footnote **) an `articletitle` (printed in quotes, comma inside).
- References to Crelle's Journal and Math. Ann. Bd. 15 are outside this book (XREF comments).

## Notation choices

- Fraktur 𝔎 → `\mathfrak{K}`; italic K → `K`. Told apart on each zoom; the OCR renders the Fraktur K as
  &, $, 8, ® or K.
- Dot between pairs of a conic's indices and in products of numbers (12 . 34 . 56 . 78, 315 . 6):
  `\cdot` throughout. The page mostly prints a spaced baseline dot, now and then a raised one
  (K₄ on PDF 554, K' on PDF 552, B₁ on PDF 559), with no difference in meaning.
- ≡ → `\equiv`; =|= (PDF 550, k ≠ i) → `\neq`; ordinals 7ᵗᵉⁿ, 3ᵗᵉʳ → `7^{\text{ten}}`.
- Brace schema (PDF 556) → `\left.\begin{matrix}…\end{matrix}\right\}`.
- ε in Nr. 6 → `\varepsilon` (the page's curly form).
- Greek letters in xref link text are written as math (`<m>\alpha</m>`), not as text characters.

## Conventions to add

- The separator/product dot in Noether's conic notation and in products of numbers → `\cdot`
  (Hurwitz's entry kept a baseline period for "R(z) . Θ(z)"; the book may want one rule).
- Fraktur capitals for a generic object beside italic capitals for particular ones → `\mathfrak{K}` vs `K`.

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 550: "gegegenseitig" (doubled syllable), 300 dpi.
- PDF 551: "Zwei Kegelschnitte 𝔎 und 𝔎₁, welche eine Dt. gemeinsam haben, …". Since the two kinds were
  just defined for conics with *no* common double tangent, the sense seems to want "keine". The page
  clearly prints "eine" (zoomed). Raises a question of sense: **reviewer**.
- PDF 552: "… in den Zerlegungen der beiden St. Gn von 𝔎'', aus denen 𝔎₁'' genommen ist": the double
  prime is clearly printed (450 dpi); the sense suggests 𝔎. **Reviewer**.
- PDF 553: "des Quadrupel der vier übrigen Kegelschnitte" (for "das Quadrupel"?).
- PDF 553 top: "𝔎₁'𝔎₂' sich gleichmässig verhalten" with no comma between them, unlike "𝔎₁, 𝔎₂" in the
  line before. Kept.
- PDF 554: K₃ = 16 . 24 . 57 , 38 (a comma for the dot), 480 dpi.
- PDF 554: the substitutions are named s, t, u, v, w (lower case) just after "S, T, U, V, W".
- PDF 558: the second case of Nr. 5 is labelled "c)" (800 dpi); the text calls it "b)" ("In a) und b)",
  and Nr. 6 α) "Nr. 5, a), b)"). Kept "c)"; its id is `noether-1895-2-nr5-b` and the references "b)"
  point to it.
- PDF 558: "(A₁A₂B₁B₂)," with no subscript after the parenthesis, where the other quadruples have one.
- PDF 559: "A₃ = 16 . 37 . 28 . 45." with a full stop before A₄ (464 dpi).

## Judgments for the reviewer

- PDF 556 and 560: the cases α … ζ are Greek (α beside β, γ, δ on the same page); `\alpha` in
  "(l | αl + β)" read as alpha by shape (open loop, no stem), against italic a on the same page.
- PDF 557: "Dtn-Indices 1, 2, … 5" is as printed (5! = 120 permutations, consistent with the text).
- The dateline is a plain paragraph; "Erlangen" is letter-spaced in the original, not marked.
- Running heads, page numbers ("35", "35*") and signature marks were left out.

## Unreadable

Nothing.
