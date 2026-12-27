# Notes: reye-1895

Th. Reye, *Ueber die focalen Eigenschaften collinearer Gebilde*, printed pages 423–441, PDF 427–445. The whole page range belongs to this entry: it begins at the top of PDF 427 and ends on PDF 445 with the date line and a footnote. Krazer begins on PDF 446.

## What was done
- Pass 1: read every page image beside the OCR text (`./scan pagetext 427 445`), and wrote manifest.md.
- Pass 2: wrote `source/entries/reye-1895.ptx`: an introduction, three sections (§ 1–3), 3 figures, 11 footnotes, 8 displays and one blockquote. Prose comes from the OCR, checked against the page images. Every passage with mathematics was checked on a 300-dpi zoom, except a few prose paragraphs (parts of PDF 431, 438, 443), which were read at 150 dpi; they are clear at that size. There is a page comment at each of the 19 page starts.
- Figures were cropped with `./scan crop`, and each crop was checked by eye. None was redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page: 433: 3, 434: 2, 439: 1, 443: 2. The file has the same counts.

## Looks wrong in the original (kept as printed; each was checked on a zoom)
- PDF 434: "jedem Poldreikant von S₁ entspricht ein rechtwinkliges Dreikant von S₁". The argument needs "von S" first, since S is the polar bundle. Kept, with a comment.
- PDF 441/442: "die Pole … liegen allemal auf dem conjugirten Normalstrahle e und η". One would expect "e von η". Kept, with a comment.
- PDF 444: "zu keiner der der beiden Hauptebenen": the word is doubled. Kept, with a comment.
- PDF 445: the Fluchtebene is called η three times ("in der Fluchtebene η liegen", "aa′ oder η", "der Fluchtebene η"), though it is μ everywhere else, including the paragraph just before. Kept as η, with a comment. **A reviewer may want to confirm** that the η is the printer's, not a broken μ. On the zoom it is clearly η: it has the long right descender and no left tail.

## Faint or variant marks (no question for a person)
- PDF 434, first display: a speck over the d of the second "ds₁". It is not a sign, and a comment says so.
- PDF 434: "Normalebene in S₁" has an upright S. Written as an ordinary math S₁, with a comment.
- PDF 440: the centre M is set twice in an upright sans-serif letter. On PDF 441 it is italic M. Written as italic M throughout, with a comment.

## Judgments for the reviewer
- ε is written `\varepsilon`, since the printed glyph is the rounded epsilon (PDF 434–437). φ is `\varphi`. ϰ is `\varkappa` (conventions.md).
- α against a: on PDF 441 and 445 the Hauptebene α and the Focalkreisaxe a appear side by side. They were told apart by the glyph (a has a stem) and agree with the sense throughout.
- `\overline{\varepsilon\varepsilon'}` (PDF 437): the bar is printed over both letters, for the line of intersection.
- The quotation from Smith (PDF 432) puts an opening „ at the start of every line, as German typesetting did. It is written as one `<q>` in a `blockquote`, closing before the final full stop, as printed.
- Smith's title "On the focal properties of homographic figures" (PDF 427) is printed in quotation marks and is written as `articletitle`. "Geometrie der Lage" (PDF 434) is also in quotation marks and is written as `pubtitle`. Each has a comment.
- Gesperrt (spaced) names are `em`: "Henry J. S. Smith" (427), "Smith" (429), "Henry Smith" and "Kilbinger" (444), "Kilbinger" in the footnote on 441, and "Strassburg" in the date line. Every other "Smith" is in ordinary type and stays plain. "eindeutig" (PDF 437) is italic, so it is `em`.
- Fig. 2 is set in the middle of a sentence on PDF 431. It was moved to after that paragraph, with a comment. Figs. 1 and 3 stand between paragraphs, where the page has them.
- The canonical equations (PDF 433, 443) are aligned in two column pairs, with "oder" inside the first pair. That is a typographic choice.
- "α < β" (PDF 432) is an ordinary < (its arms are straight).
- The figure descriptions are in German, as in the other entries of the book.

## Renumbered divisions
None: § 1–3 are PreTeXt sections 1–3.

## Conventions to add
- None needed. If the book wants one: `\operatorname{tg}` for the tangent function, printed "tg" (PDF 439).

## References to other entries
None. The footnote on PDF 442 cites Sturm, Math. Annalen Bd. 28, which is outside this volume.
