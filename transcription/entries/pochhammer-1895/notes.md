# Notes: pochhammer-1895

L. Pochhammer, "Ueber die Differentialgleichungen der F-Reihen dritter Ordnung",
printed pages 584-605, PDF 588-609. File: `source/entries/pochhammer-1895.ptx`.

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), the conventions and the survey.
- Pass 1: manifest in `manifest.md`.
- Pass 2: every page read from 300-dpi zooms (two per page), with 600-dpi zooms for every
  doubtful symbol (about 40 of them); prose from the OCR checked line by line against the
  zooms. The OCR of the mathematics is useless here (all of it was read from the images).
- Three figures cropped (`./scan crop`), crops checked on zooms so that no caption or text
  line is inside.
- One macro added to `source/main.ptx`: `\barint` (`\mathop{\overline{\int}}\nolimits`), the
  author's closed-path integral sign.
- Pass 3: `./scan validate` is clean; every reference has its target.
- Display count checked page by page against the scan: every page's displays are in the file
  (the footnote displays are inline; see below).

## Structure

- Four sections § 1-§ 4 with empty titles, `pochhammer-1895-s1` ... `-s4`. No renumbering.
- Equations (1)-(54) numbered by PreTeXt in printed order; (12a) by `\tag{12a}`.
- Multi-line displays that carry one printed number (with or without the printed brace) are
  one `mrow` holding `aligned`, numbered once, like the original.
- Three figures, `pochhammer-1895-fig-1` to `-fig-3`, empty captions (printed "Fig. N." only).
- Nine footnotes, `pochhammer-1895-fn-1` to `-fn-9`.

## Judgments a reviewer should check

1. **Displays inside footnotes** (PDF 599-600 fn **), PDF 601-602 fn *), PDF 607 fn *)):
   PreTeXt's `fn` holds no `md` (checked: validation refuses it), so these displays are inline
   `<m>\displaystyle ...</m>`, and the labels (38a), (38b), (38c) are written as text before
   their formulas. The main text's references to (38a)-(38c) (PDF 602) are xrefs with the printed
   label to the footnote `pochhammer-1895-fn-7`; inside that footnote they are plain text.
2. **Two-paragraph footnote** (PDF 594, fn-5) joined into one `fn`, with a comment.
3. **Fraktur c against italic c** as a lower limit: settled one by one at 600 dpi (PDF 590,
   592, 594, 596, 597, 600, 605). Fraktur 𝔠 where formula (7) or the infinitesimal constant is
   meant, italic c for the point c of the u-plane. See the manifest, section 5.
4. **Summation index v**: the glyph is the same as the Latin v of PDF 605 that the conventions
   call Latin (zoomed on PDF 590, 598, compared with PDF 605); written `v` everywhere, so
   expressions like `v^{-\sigma-v}` (PDF 598) and `\frac{v^v}{u^v}` (PDF 606) have the variable
   and the index in the same letter, as in print.
5. **Turned and missing parentheses** in upper indices, supplied as sensible readings with a
   comment: (19) first integral printed "𝔅, 0, 𝔅−, 0−)" without "(" (PDF 592); the index
   printed ")𝔄)" with a turned first parenthesis (PDF 598); a broken ")" in "(1)" in the
   footnote of PDF 602.
6. **Specks**: a comma-like speck between (2−ϱ) and (3−ϱ) in (23) (PDF 593); a speck under
   v in (38c) (PDF 599); the raised comma after l_0 (PDF 589); the broken σ in the first exponent
   of the second integral of (49) (PDF 605). All read at their sensible value, with comments.
7. **"Fall"** in "auf den Fall n = 3" (PDF 589) and "der Fall n = 3, m = 1 ... der Fall n = 3,
   m = 2" (PDF 594) is set in italic: `<em>Fall</em>`; the third "Fall" on PDF 594 is roman.
8. Spaced type: no name in this article is clearly set spaced (N. Sonine, PDF 594, looks roman);
   no `em` given to names.
9. The title's italic F is written as a plain letter in the `title` (a title with `m` makes
   PreTeXt ask for a shorttitle); recorded in a comment.
10. "(cfr. 3)" (PDF 603) is printed without the parentheses of the equation number; the "3" is an
    xref to (3).
11. Article titles cited in the footnotes and text are `articletitle`; "Crelle's Journal (für
    Math.)" is `pubtitle`. "dieser Annalen" is left as plain words.

## Looks wrong in the original (kept as printed, each confirmed on a 600-dpi zoom)

- PDF 589: "L_1, ., . L_{n-1}": the dots of the ellipsis are separated by a comma.
- PDF 592, (16): the denominator of the first fraction reads "a x²" for "dx²" (the letter has no
  ascender: maybe a d that did not print).
- PDF 592, (18): the first F has the parameter italic "a" where α is expected: "F(a, β; ϱ; x)".
- PDF 598: the series for v^{-α}(1 − x/v)^{-α} has u²/v² in its third term, for x²/v².
- PDF 598: the integral "∫^v (e^{2√u} + e^{−2√u}) ..." has no lower limit.
- PDF 599: in the second display, E(ϱ − 1/1, σ − ϱ + 1/2) for ϱ − 1/2.
- PDF 603, (45): a comma before the equals sign, "F(α, β; ϱ, σ; x), = 1 + ...".
- PDF 604: "mod. (u_1 v)" after "mod. (u_1 v_1 x)" (sense: mod. (u_1 v)).
- PDF 606: "der Differentialgleichung (43)" where the equation is (44).
- PDF 608: the integral put for V_2 has u^{β−σ}, while (53), the double integral built from it,
  has u^{β−ϱ}.

## Conventions to add

- **Pochhammer's closed-path integral**: an integral sign with a short bar over its top is
  `\barint` (macro in main.ptx: `\mathop{\overline{\int}}\nolimits`), with the path list as the
  upper index: `\barint_c^{(x, 0, x-, 0-)}`. Barred letters Ē, Γ̄ are `\overline{E}`,
  `\overline{\Gamma}`.
- **Small Fraktur c** (`\mathfrak{c}`) is distinct from italic c in Pochhammer; read each at 600 dpi.
- **Displays in footnotes**: inline `<m>\displaystyle ...</m>`, a printed label as text before
  the formula, references to it an xref to the footnote with the printed label.

## Renumbered divisions

None.

## Unreadable

Nothing.

## Not done (by the job's terms)

No HTML or PDF build; the `\barint` macro and the Fraktur letters should be looked at in the
build by the worker or reviewer.
