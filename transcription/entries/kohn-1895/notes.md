# Notes: kohn-1895

Gustav Kohn, "Ueber die Erweiterung eines Grundbegriffs der Geometrie der Lage",
printed pages 285-309, PDF 289-313. File: `source/entries/kohn-1895.ptx`.

## What was done

- Pass 1: read every page image (PDF 289-313) with the OCR beside it; manifest in
  `manifest.md`. The article begins at the top of PDF 289 and ends on PDF 313 before Netto's
  article (PDF 314). It has no figures, no bibliography and no references to other entries.
- Pass 2: prose from the OCR, checked against the page images; every display, every
  theorem statement, all footnotes and the dense lines of PDF 297, 301-305, 310 read from
  zooms at 300 dpi, doubtful marks at 600-1200 dpi (zooms in `zoom/`).
- Pass 3: `./scan validate` is clean, and every reference has its target.

Structure: `introduction` (four paragraphs), seven `section`s (§ 1-7, so PreTeXt's numbers
agree with the printed ones), and the articles 1-32 (numbered straight through) as
`paragraphs` titled with the bare number, as in weber-1895. "Art. N" is an `xref` to the
article. There are 41 unheaded italic statements: 39 `theorem`s and 2 `definition`s (Art. 1, Art. 20).
None is numbered in the original. There are 27 displays (per page: 290:1, 291:1, 293:3, 295:1, 297:2,
302:4, 303:3, 304:3, 305:4, 306:1, 307:1, 308:1, 310:2), none numbered, and 13 footnotes.

## Unreadable

- PDF 299 (Art. 18), "ein Dreieck (und damit schon ∞^?) existirt": the exponent is a tiny
  worn figure. At 1200 dpi it is an upright stroke with a flag at the top, so I read it as 1
  (`\infty^1`). A 4 cannot be ruled out, and the OCR gives "?". It is marked UNREADABLE in the
  source. **A reviewer should check this.**

## Kept as printed (they look wrong, but each was confirmed on a zoom)

- PDF 291, footnote *): "Standt" for Staudt (600 dpi: the letter is n).
- PDF 293 (Art. 6): the footnote cites Reye "3. Aufl. II, S. 125". Kept as printed.
- PDF 296 (Art. 12): "auf der Verbindungslinie von P und P′", where the argument needs P_1.
- PDF 297 (Art. 14, theorem): "das er das Centrum" (dass); and "zwischen den Strahlen AP′ und AP_1′".
- PDF 302 (Art. 21): "(Vgl. Art. 8)" after the tetrahedron formula. The planar analogue is
  Art. 7. Linked to Art. 8 as printed.
- PDF 304 (Art. 23): "welche aus R^{(1,2,..k−1)}_{k−3}". The subscript is k−3 (600 dpi). The same
  space is R_{k−2} two lines earlier.
- PDF 304 (Art. 24): "eigentliche Curve n^{ter} Ordnung" (the Normcurve has order n−3), and
  "wobei A_1′A_2′…A_{n−2}" with no prime on the last point (600 dpi).
- PDF 303/304 (Art. 23, theorem): "der R_{n−3}" (elsewhere "des"). The intro on PDF 289 also
  has "der R_{n−3}".
- PDF 310 (Art. 30): "Wenn mit (P)(P′) die Projectionen …", where the rest of the article has (P_1).
  Also "auf die Verbindungslinie der beiden Doppelpunkte B und C" (C and D is meant, judging by
  what follows). Both kept as printed.
- PDF 309/310: (α′β′γ′δ′π_1π) in the theorem but (α′β′γ′δ′ππ_1) in the remark that follows, as printed.
- PDF 312: "der Wurf (DD′PP_1), constant ist" (comma as printed).

## Faint or broken marks read at their sensible reading (comment in the source)

- PDF 290: a speck of ink over "der" in the definition of Art. 1.
- PDF 292: "zieht" in the theorem of Art. 5. The italic e is worn and looks like c ("zicht" in the OCR).
- PDF 303: "Dreiecks DEF". The E's lower bar is broken, so it looks like F.
- PDF 306: a stray dot in "Dreiecks A.BC".
- PDF 310, 312: stray specks in "(ABC.DPP_1)" and "Wir, haben". These are not transcribed.

## Judgments for the reviewer

- Letter-spaced personal names (Möbius, Staudt, Reye, Sturm, Clebsch, Gordan, Pasch,
  Veronese, Schur) are written plain. Spacing out a name is a typographic convention for
  names, not emphasis. Italic words and phrases are `em`.
- The italic clause at the end of the first paragraph of PDF 301 ("wenn wir allgemein zwei
  Systeme … vorhanden ist.") is part of a sentence, so it is `em`, not a theorem.
- The italic statement in Art. 9 ("… ist constant, und soll als der Wurf der Collineation
  bezeichnet werden") and its analogue in Art. 28 both state and define. I marked them
  `theorem`. Only Art. 1 and Art. 20 are `definition`s.
- PDF 295: the footnote mark *) is printed inside the display (ABCPP_1) = (ABCP′P_1′)*). It
  is attached just after the display.
- PDF 290: footnote *) is printed in three paragraphs (two quoted passages). A `fn` holds no
  `p`, so they are run together.
- Ordinal superscripts are set as math text: n^{te} (PDF 299), (n−3)^{ter} (PDF 300),
  (n−k−2)^{ter} (PDF 304), n^{ter} (PDF 304).
- C′³ (PDF 308) is written `{C'}^3` (the prime before the exponent, as printed).
- The plane in Art. 26 (PDF 307) is the curly epsilon, `\varepsilon`.
- The Fraktur 𝔄 (PDF 297, 310) is `\mathfrak{A}`.
- The planes π, π_1 (PDF 309-310): the glyph is π, not ϖ.
- Dots in superscripts printed as "1,2,..,k+1" or "1, 2, . . . k+1" are normalised to
  `1, 2, \ldots k+1`. The doubled dash in "(n−−k−1)" (PDF 303, 305) is written as one minus.
- The `Original` comment before each article and section records its printed label. The
  page comments use the printed page and the PDF page (printed = PDF − 4).

## Renumbered divisions

None. §§ 1-7 are PreTeXt sections 1-7. The articles 1-32 are `paragraphs` and keep their
printed numbers as titles.

## Conventions to add

- Letter-spaced (gesperrt) personal names: plain, not `em` (this entry). Other entries may
  have chosen differently: hilbert-1895 writes spaced words as `em`, though that may cover
  emphasis only.
- The apostrophe in "Staudt'sche" and the like is `<rsq/>`, as in beke-1895.
- Ordinal suffixes on a mathematical symbol ("n^te", "(n−3)^ter") are `^{\text{te}}` inside the `m`.

## Macros

None added.
