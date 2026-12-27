# Notes: schroder-1895

Ernst Schröder, *Note über die Algebra der binären Relative*, printed pages 144–158, PDF 148–162.

## What was done

- Pass 1: read every page of the entry; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked line by line against 300-dpi zooms (italics, gesperrt names, quotation marks);
  every formula read from zooms, the dense ones (1)–(15), 1), 2), 14)–18), 19)–22), 23), and the Dedekind table
  at 330–900 dpi. Line-end hyphens joined (Teubner'schen, unabhängig, Aussagennegat, …); "Faktor-aussagen"
  (PDF 150) is hyphenated mid-line and kept.
- The figure (PDF 153) is cropped, not redrawn.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Display count per page checked against the file: PDF 148: 2; 149: 15; 152: 1; 155: 1; 156: 9; 157: 2; 158: 6;
  159: 5; 160: 1 (table, 17 rows); 161: 1; 162: 4.

## Macros added to `source/main.ptx`

- `\subsumed` = `\mathrel{\isinE}`, which is what the book's conventions prescribe for Schröder's ⋹. **Render risk:**
  `\isinE` is not a command of standard LaTeX or, as far as I know, of MathJax. The build should be checked for it.
  If it fails, the conventions need a different definition. I did not change it on my own authority.
- `\relsum` = `\mathbin{\jmath\mkern-7mu{\scriptscriptstyle -}\mkern1mu}`, for Schröder's sign of relative addition
  (a dotless j with a short cross-stroke, ɟ, "ich lese: a piu b", PDF 154). It is built from commands that MathJax
  and LaTeX share. The bar is centred over the glyph's width, not exactly on the stem. Check it in the build.

## Conventions to add

- Schröder's relative-addition sign ɟ: `\relsum` (as above).
- Conversion (˘) of a single letter is `\breve{x}`. Over a compound such as `a;b` it is `\overset{\smile}{a;b}` (PDF 155).
  Negation and conversion together are printed with the breve above the bar: `\breve{\bar{x}}`.
- Schröder's relative moduls are written `1'`, `0'`. The print shows a small turned-comma mark, set as a prime.
- Π and Σ, printed bold and slanted, are `\Pi`, `\Sigma`. With an index set beneath them they are `\mathop{\Sigma}\limits_u`.
- Gesperrt names (Peirce, Dedekind, De Amicis, Vailati) are `<em>`, as in hilbert-1895.
- A second run of display labels printed "1)", "2)", … (without an opening parenthesis) is hand-tagged `\tag*{1)}`.

## Renumbered divisions

None.

## Judgments for the reviewer

1. **Figure placement (PDF 153).** The figure fills printed page 149. It stands between "mit demjenigen" (end of
   p. 148) and "eines binären Relativs" (start of p. 150). It is placed after that paragraph. So the comment for page
   150 comes before the comment for page 149, and a comment explains this. The figure has no printed caption, so it
   has `<caption/>`. The crop keeps the sideways orientation. The description is in German, like the text.
2. **2), PDF 156:** `i:j = i\breve{\jmath} = i;\breve{\jmath}`. A small mark like an apostrophe stands above the second
   "=". I read it as a stray mark, recorded in a comment, and did not transcribe it. A reviewer may want to look.
3. **PDF 158, "aus der Subsumtion a ⋹ x;x̄":** this is a bar (negation), not a breve. Confirmed at 800 dpi.
4. **18) and 19), PDF 158–159:** the letter is Greek μ (descender with a left tail), not u. The OCR reads "u".
5. **16), PDF 158:** printed `x = c[u + …]` with no `;` after `c`. Kept as printed.
6. **22), PDF 159:** `…\}1'` with no `;` before the final `1'`. Kept as printed.
7. **Inequality signs (7) and 11):** printed as "=" with a vertical stroke. Written `\neq`.
8. **Two-column displays** ((3), (4), (6), (7), (10), (12), (15), 1), 8)) have a thin vertical rule between the columns.
   This is written as `\vert`, or as the column rule of an `array` where a display has two lines. The double rule ‖
   in the Dedekind table and on PDF 161 is `\Vert`.
9. **Dedekind table (PDF 160).** It is one `md` with one `mrow` per printed line. The first label of each line goes
   in an aligned left column; a second label on the same line stays inside the row. D 42/D 43 is a two-line array
   in braces, as printed. Prose references to Dedekind's numbers ("D 59", "D 51", "D 44", "D 23, 24") are left as
   plain text: they cite Dedekind's numbering, and the table rows are unnumbered.
10. **Page references outside the book:** "Bd. 2, S. 325" (Schröder's *Vorlesungen*, PDF 156) and "Rivista di Mat. 1"
    (PDF 157). Each has an `XREF` comment marking it as outside the book.
11. **"(a_{ij} = 1), = (i ist ein a von j)" (PDF 152):** "von" is italic in the print and written `\textit{von}`.
    The comma before "=" is printed.

## Faint or broken marks (kept at their sensible reading)

- "vakant" (PDF 151): there is a speck over the n.
- "dargestellt" (PDF 152): printed "dargestel t", with the second l broken.
- "bestimmt" (PDF 148): the type is damaged but the word is legible.

## Looks wrong in the original (kept as printed)

- "gewesnen" (PDF 148). This is the period spelling, not a misprint.
- "… einer geometrischen Deutung fähig." has no verb (PDF 152).
- "Wer ist Teiler von wem??" has a double question mark (PDF 152).
- "„solvirende“ Faktoren So z. B." has no full stop (PDF 158).
- "(Es kommen in ihm …)" starts with a capital after the parenthesis (PDF 159).

## Not done here

No HTML or PDF build was made (per the job). The render risks above (`\isinE`, `\relsum`, `\overset{\smile}`) need
to be checked in the build.
