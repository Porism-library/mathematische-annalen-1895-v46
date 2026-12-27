# Notes: stackel-1895

Paul Stäckel, *Ueber arithmetische Eigenschaften analytischer Functionen*, printed pages
513–520, PDF 517–524. The whole article, from its heading (head of PDF 517) to the date
line and footnote on PDF 524; Picard's article begins on PDF 525.

## What was done

- Pass 1: read the OCR of PDF 516–525 and every page image; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images in zooms; all mathematics read
  from zooms (300 dpi, 600 dpi for doubtful glyphs). Page comments at each printed page.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays counted per page against the file: 517: 5, 518: 8, 519: 5, 520: 3, 521: 10,
  522: 7, 523: 2, 524: 2 (42). Footnotes: 5. No figures, no numbered equations, no macros added.

## Structure

- Two sections with empty titles for the centred "1." and "2." (`stackel-1895-s1`,
  `stackel-1895-s2`), as hurwitz-1895 does. No renumbered divisions.
- "Theorem." (PDF 517) → `theorem` without title (PreTeXt prints its own heading);
  "Beweis." → `proof`, running to "… verhüten." (PDF 519); "Zusatz." → `corollary` titled
  "Zusatz" (as holder-1895 does).
- Two unheaded italic statements → `theorem` by the standing rule: PDF 519–520 ("Es giebt
  unendlich viele transcendente Functionen der complexen Veränderlichen x …") and PDF 524
  ("… für alle algebraischen Werthe des Argumentes selbst lauter rationale Werthe …").
- Not blocks: Hilbert's Satz (PDF 520), quoted in „ “ and roman → a paragraph with `q`;
  Weierstrass's "Es existiren transcendente ganze Functionen …" (PDF 522), roman inside the
  quoted letter → a plain paragraph.
- The Weierstrass letter (PDF 520–522) is set indented → `blockquote`. It opens with „ and
  closes with “ across several paragraphs, so the marks are `<lq/>` and `<rq/>` (a `q`
  cannot span paragraphs). Paragraph breaks follow the indents (checked on PDF 520).
- The row "— — — — —." in the letter (PDF 522, an omission mark) is a paragraph of five
  `mdash` and a full stop.
- "Anwendungen." (PDF 519), a spaced run-in word that is not a block name, stays a word of
  the paragraph, as `em`.
- Spaced-out (gesperrt) words and names, and italics, are `em`. Journal titles in the
  footnotes are `pubtitle`.

## Judgments for the reviewer

- ν, λ, μ, α read as Greek by glyph shape (ν rounded with a hooked left stroke, unlike the
  pointed italic v of the text), throughout; φ printed curly → `\varphi`.
- PDF 519: the relation in both inequalities is printed ≦ → `\leq` (plain form).
- PDF 522: "n ⋝ λ + μ − 1", "=" set over ">" (zoomed at 600 dpi) → `\geq`.
- Baseline multiplication points "u_ν . x_ν" (PDF 518), "1 . 2", "2 . 3" (PDF 520),
  "(h−2) . λ_2", "2 . λ_{h−1}", "1 . λ_h" (PDF 522) kept as `\,.\,`.
- PDF 522: the condition "(h = 1, 2, 3, ⋯, ∞)," of the μ_h equation is printed in small type
  on its own line under it → a second `mrow`. The conditions "(α = 0, 1, 2, ⋯, ν − 1)"
  (PDF 519) and "(ν = 1, 2, …, ∞)" (PDF 520) stand at the right of their lines → `\qquad`.
- PDF 523: the exponent of x^{μ_{h−1}} g_{h−1}(x) has "h−1" all at subscript level → `\mu_{h-1}`.
- Rows of dots in the φ and m tables (PDF 517, 520) as `\cdot\;\;\cdot …` rows (as beke-1895).

## Damaged print (kept at the sensible reading, with a comment)

- PDF 518, f(x_2) display: the second x_1 of the denominator x_1(x_1 − x_0) is broken;
  u_1 above forces x_1.
- PDF 518, y_ν display: the second ν of the exponent ½ν(ν+1) is faint.
- PDF 518: "sich" with a broken h (OCR "sick"); PDF 524 "allen" (OCR "allep"); PDF 523
  "Function" (OCR "Kunetion"). OCR errors, not misprints.

## Looks wrong in the original (kept as printed)

- PDF 518 and 519: upper limit ν − 1 of α (inner sum, and the conditions of two
  inequalities), although φ_ν has degree ν, so α should run to ν.
- PDF 522: "die mit f_n(x) bezeichnet werde": the Höhe is h, and g_h = ∏ f_λ, so f_h is
  meant; the page prints n (600 dpi, compared with the h of "Höhe h").
- The theorem (PDF 517) names "der Menge P" without having introduced P (the countable
  set of the first sentence). Kept.

## References

All footnote citations (Crelle 110, Crelle 77, Hochstift Berichte, Math. Ann. 20) are
outside the book; no XREF comments needed. No references to other entries.

## Conventions to add

- ≦ written `\leq`, ≧ and its variant "=" over ">" written `\geq` (other entries mostly use
  `\leq`; holder-1895 uses `\leqq`, so the book should fix one).
- A quotation that spans several paragraphs (a quoted letter): `blockquote` with `<lq/>` at
  its start and `<rq/>` at its end.
