# Notes: rethy-1895

Réthy, "Strahlformen incompressibler reibungsloser Flüssigkeiten", printed pp. 249–272,
PDF 253–276. The entry fills its pages alone: it starts at the head of p. 249 and ends with
"Budapest, December 1893." and a rule on p. 272.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext`, `./scan lines`). Manifest in
  `manifest.md`.
- Pass 2: prose from the OCR checked against 300 dpi zooms of every paragraph. The OCR of the
  mathematics was useless, so every formula was read from zooms, at 600–1000 dpi wherever
  a subscript, exponent or sign was in doubt. Zooms are in `zoom/`.
- Figures: 15 crops (`assets/rethy-1895-figure-1` … `-15`), one for each printed group of panels,
  boxes taken from `./scan lines` coordinates and checked on low-dpi zooms. All are cropped, none redrawn.
- Pass 3: `./scan validate` is clean and every reference has its target. I counted the
  displays on each page against the file and the numbers match (3, 6, 4, 5, 3, 4, 6, 1, 6, 2, 2, 8, 9, 11, 4,
  3, 3, 5, 1, 1 on the pages that have displays).

## Structure

- Introduction (subtitle line + opening paragraph), then §§ 1–4 as sections 1–4 (titles as
  printed, final periods dropped).
- The run-in Roman articles are `paragraphs` titled with the bare numeral (as Kohn's entry does
  for its numbered articles): I–IV, V–IX, X–XII, XIII, XVII, ids `rethy-1895-art-1` … `-art-13`,
  `-art-17`. **The print jumps from XIII (p. 266) to XVII (p. 271)**; there is no XIV–XVI. Kept.
- The examples "1.", "2.", "3." inside XIII are plain paragraphs beginning with their number
  (ids `rethy-1895-ex-1/2/3`).
- Figures that are printed in the middle of a sentence are placed after the article they
  interrupt (Figs. 1, 3, 4, 7, 10–13), each with a comment naming where it is printed. Figs.
  2, 2c, 5, 6, 8, 9 sit between paragraphs, near where they are printed.

## Renumbered divisions

None. §§ 1–4 are sections 1–4. The Roman articles are `paragraphs` whose titles are the printed numerals, cited by `xref text="custom"`.

## Judgments for the reviewer

- **Subtitle** (PDF 253): "Auszüglich mitgetheilt aus den Abhandlungen der ung. Akad. der
  Wissenschaften". A chapter has no `subtitle` element in the schema, so I made it the first
  paragraph of the introduction, with a comment.
- **Byline footnote** (PDF 253): the *) on "Dr. M. Réthy in Budapest." is hung on "Im Anschluss" at
  the start of the introduction.
- **Equation numbers**: (1)–(7) use `number="yes"`. The print skips (8): (7) is on p. 252 and the next
  label, (9), is on p. 254, with no (8) anywhere in the article. So every label from (9) on is a `\tag`.
  (20a) is printed twice (PDF 266 and 268). The second gets id `rethy-1895-eq-20a-2`.
- **One label for several lines** ((4), (12), (13), (14), (15), (16), (17), (24)): each line is an
  `mrow`, and the label sits on one of them (the first, or the middle one for the three-line (13)
  and (14), as printed).
- **Letter-spaced names** (Kirchhoff on pp. 249, 253, 254, Auerbach, Josef Beke, Budapest at
  the end) are `em`. The second "Kirchhoff" on p. 253 (PDF 257) is not spaced and is plain.
- **Corner sign in the § 3 title** (PDF 264): a bottom stroke joined to a right vertical stroke
  ("Winkelform ⌋"), written `\rfloor`.
- **ζ / ξ** (PDF 253, 264): following Kirchhoff, ζ = ξ + iη. On p. 260 (PDF 264) "auf der ξ-Axe" is
  read as ξ, since its glyph has more curls than the ζ of "ζ-Gebietes" in the same line.
- **ω in f_j(ω)** (PDF 270): the glyph is round with no serifs, so by the conventions' w/ω rule it is ω.
  Elsewhere the variable is w. Kept as ω.
- **Page references** made into links: "(pag. 250, 257)" (PDF 273) → Fig. 1 and Fig. 4;
  "(pag. 267)" → example 1; "(Art. XIII, pag. 266)" → the display ζ = ∏ U_j^{n_j};
  "(pag. 266)" on PDF 276 → the paragraph that fixes the strip width h.
- **"sub XI, pag. 15"** (PDF 256): XI is linked to art. XI. "pag. 15" is not a page of this volume
  (probably the pagination of another printing), so it is kept as text, with a comment.
- **Figure captions**: the parameter lines printed under or inside Figs. 1, 2, 2c, 3, 4 are
  written into the captions. The crops for Figs. 3 and 4 also contain them.
- **Fig. 7** (PDF 267) is printed sideways. The crop keeps the page's orientation.
- **Decimal point** "0·34" is written `0{\cdot}34`. ≦ and ≧ (PDF 268, 273) are written `\leq`, `\geq`.
  "arc tg", "arc cos", "arc sin", "l." (logarithm) and "lim." are `\operatorname{...}`.

## Unreadable

- PDF 266, (19a): the letter after "1 +" in the numerator is broken (it looks like "!"). I supplied "a",
  which β = 1 + a in case a) requires, and kept an `UNREADABLE` comment. The punctuation after the
  fraction looks like a colon; I read it as a semicolon.

## Faint or worn marks (sensible reading kept, comment in the file)

- PDF 265: the exponent in u²/k² is worn and could be taken for a 3. Read as 2.
- PDF 260, (13): a speck before dw/du on the middle line. It is not a sign.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 255, (4): ζ₁ = −i((1+k)/(1−k))^{1/2}, but a few lines later the text has −i((k+1)/(k−1))^{1/2}.
- PDF 256: the free-boundary equations print "x = z₄ + …" and "(1 + z²)^{1/2}", and the next
  display "z₄ = …", where x₄ and v² are expected (600 dpi).
- PDF 254, caption of Fig. 1: "s = 1", where the text gives the jet width at infinity as π. Probably relative units. Kept.
- PDF 260, (12): the first sum's index is printed "i = 0, 1" while its terms have j, and the second
  line begins "g =" where y is expected (compared with the y of (11) at 800 dpi).
- PDF 260: ζ = −i((k₁+1)/(k₁−1))^{1/3}. **The exponent reads 1/3** at 1000 dpi, where every
  parallel place has 1/2. It could be a worn 2. This changes the mathematics: **a reviewer
  should look** (zoom `p260l.png`).
- PDF 261, caption of Fig. 4: "x₂ = 0 332 π", with a space and no decimal point, and no comma before y₃.
  The figure labels the dam length x₁.
- PDF 262, (16): "v₁²" (with subscript 1) in the terms with k₁², in both lines, where v² is expected.
- PDF 266: "Im ersten Falle ist β/γ = +1", where β/δ = +1 follows from a), b) (1000 dpi).
- PDF 270–271: "keines der e_j kleiner als 0" (twice), where φ_j is expected.
- PDF 271: "u_j = 1, d. i. e^w = e^{φ_j} = 1/k_j²". The second sign is "=", where "−" follows from
  u_j = 1 (900 dpi).
- PDF 272: ∂ζ/∂u = −(ζ/2)(…), kept as printed.
- PDF 273: "u = e^w" in the substitution, kept as printed.
- PDF 276: the denominator "u_j − k_j c_j", where the numerator has k_j v_j.
- The jump from art. XIII to XVII (PDF 270 → 275), and the missing equation (8).

## Conventions to add

- Letter-spaced (gesperrt) personal names: this entry writes them `em`, as Hurwitz's entry
  does. Kohn's entry writes them plain. The book should choose one.
- ≦ / ≧ are written `\leq` / `\geq`.
- A printed decimal point (raised dot) is written `{\cdot}`: `0{\cdot}34`.
- Run-in Roman article numerals ("I.", "II.") are `paragraphs` titled with the bare numeral,
  like Kohn's arabic articles.
- Where a figure interrupts a sentence, it is placed after the article (division) it interrupts, with a comment.
