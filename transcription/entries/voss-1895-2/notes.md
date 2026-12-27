# Notes: voss-1895-2, "Ueber conforme Abbildung" (A. Voss)

PDF pages 137–147 (printed 133–143). The article fills these pages: it starts at the top of PDF 137 and ends on PDF 147 with the dateline. Nothing from the neighbouring entries is included.

## What was done

- Pass 1: I read every page image beside the OCR (`./scan pagetext 137 147`) and wrote the manifest (`manifest.md`).
- Pass 2: The prose comes from the OCR, checked line by line against the page and corrected (hyphenation joined, OCR errors such as "Lüngenelemente", "su", "Differene", "Alsdaun" read from the image). Every formula was read from zooms (300–600 dpi). A page comment marks the start of each printed page; the comment for p. 136 sits between two `mrow`s of the display group (1), which runs across the page break.
- Pass 3: `./scan validate` is clean and every reference has its target.
- I counted the displays on each page against the file: 137: 3, 138: 0, 139–140: 6 (group (1) begins on 139), 141: 9, 142: 6, 143: 4, 144: 3, 145: 4, 146: 2, 147: 3. Every count matches.

## Structure and numbering

- The opening text before § 1 is an `introduction`. The three sections have empty titles (`<title/>`): the printed heading is only the § label.
- Equation numbers restart in each section, so every printed label is written by hand with `\tag{...}`, and every reference is an `xref text="custom"`. In multi-line displays the tag sits on the `mrow` where the label is printed, and the `xml:id` is on that `mrow`.
- Labels printed twice:
  - (5a) and (6a) appear on PDF 141 and again on PDF 142, for new forms of the same formulas. The second pair has ids `-s1-eq-5a-2` and `-s1-eq-6a-2`. The one reference, "den Formeln (5a), (6a)" on PDF 141, points to the first pair.
  - § III labels two different displays "(1)" on PDF 146 (the PQ² expansion, then P'Q' − PQ). Both keep "(1)". The second has id `-s3-eq-1-2`, and nothing cites it.
- References of the form "§ I, (2)" are two `xref`s: one to the section, one to the equation. "§ 1, (2)" on PDF 143 is printed with an Arabic 1 and is kept so.
- The unheaded italic statement after "Alsdann hat man den Satz:" (PDF 145) is a `theorem`, following the standing rule. The other italic passages are marked `<em>` inside their paragraphs (PDF 141, 142, 144, 145, 147). They are emphasis run into the prose, not announced statements.
- The figure (PDF 143) is printed in the middle of a sentence ("… bezeichnet sind — [figure] die Curvenelemente …"). The paragraph is divided around the figure, and a comment records this. The figure has no caption or number in the original, so it gets `<caption/>`. The `description` is in German, as other entries do.
- "der vorhergehenden Note über isometrische Flächen" (PDF 147) is an `xref` to the entry `voss-1895`.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| § 1. (cited in the text as § I, once as § 1) | 1 | voss-1895-2-s1 |
| § II. | 2 | voss-1895-2-s2 |
| § III. | 3 | voss-1895-2-s3 |

## Looks wrong in the original (kept as printed; each confirmed on a 600-dpi zoom)

- PDF 140, group (1), second line of that page: "Σ x_u x_uvv = f_uv − ½ g_uu − Σ x_uu x_vv = ½ e_vv **=** Σ x_uv²". The identities suggest "−" before the last sum, but the page prints "=".
- PDF 140, formula § I (2), seventh line: "+ ¼ [e_v − f_u)(δu − du) + …]". The round bracket is closed but never opened.
- PDF 140, formula § I (2), eighth line: "(du δu − dv δu)", where (du δv − dv δu) would be expected.
- PDF 141, PQ/PR display: the opening "[" is never closed, and the last fraction is 𝖡 over *ds*², where δ*s*² would be expected.
- PDF 141: "Formelu" (a turned n) for "Formeln".
- PDF 142, the C formula: "cos Θ₀ [du² de + 2du dv df + dv² dg)". The bracket opens square and closes round.
- PDF 143, first display: "+ q δv d²v", an italic q where g is expected. The q has a straight descender, unlike this font's g.
- PDF 144: "d²u = δ²u, dv = δ²v", where d²v is expected in the second equation.
- PDF 146: the second "(1)" label (see above).
- PDF 147, first display: "+ q dv δv", again an italic q for g.
- PDF 141, PQ expansion: "… + ½ B/ds² ⋯]", with no "+" before the dots.

## Judgments for the reviewer

- **δ-quantities in sans-serif** (PDF 140–144). The quantities for the second direction are printed upright in a sans-like face: 𝖠, 𝖡 (beside italic *A*, *B*), and Γ, Π (beside *C*, *R*). I wrote them as `\mathsf{A}`, `\mathsf{B}`, `\Gamma`, `\Pi`. They may be Greek capitals of the same font (Alpha, Beta, Gamma, Pi?); the Π is clearly a Pi. Either way the distinction from the italic letters is kept.
- **The § II (1) determinant** (PDF 142) is printed as a tall bar-delimited block of four lines. Each row's second entry is printed below its first because the entries are too wide to set side by side. I set it as a 2×2 `vmatrix`. A comment records the printed layout.
- **a / α** (PDF 142, 145): italic *a* (the angle of the direction *d*) and α (the angle of the direction δ) were told apart on zooms, using the conventions' description.
- **ε** in the figure and on PDF 143 is written `\varepsilon`, the form printed.
- **Radicals**: √k is printed with a short bar and covers k only. √(eg − f²) and √Δ₁(k) have overlines matching the extent written.
- **Faint marks, kept at the sensible reading**: a speck before "dann" (PDF 138, line 2); a low broken comma after "Beziehung" (PDF 138); a dot under the "+" in "+ 2du dv df" (PDF 142); a speck over the "i" of "Juli" (PDF 147).
- The dateline "Würzburg im Juli 1894." is a final plain paragraph. "Würzburg" is letterspaced in print; the letterspacing is not reproduced.

## Conventions to add

- δ-companions printed in upright sans-serif are written `\mathsf{A}`, `\mathsf{B}` (and the Greek-looking Γ, Π as `\Gamma`, `\Pi`).
- A label printed twice in one section: keep the printed label on both displays, give the second an id with the suffix `-2`, and point references to the first unless the text says otherwise.

## Macros

None added.
