# Notes: winston-1895

## What was done

- Read PDF 163-164 (printed 159-160) from the OCR text and page images. All mathematics
  and the doubtful words were checked on zooms (300-600 dpi).
- Wrote `source/entries/winston-1895.ptx`: the article, from the heading on PDF 163 to the
  date line on PDF 164, then the volume's errata on the lower half of PDF 164.
- `./scan validate`: clean, every reference has its target.
- Displays counted: PDF 163 has 4 ((1), the ± differences, (2), (3)), PDF 164 has 4. The file has the same.

## Judgments for the reviewer

- **Errata kept in the entry** (PDF 164): the survey says they stay in the Winston entry.
  They are two titled `paragraphs` after the date line, one `p` per printed line. A
  maintainer may want them as their own entry (survey's open question).
- **Unheaded theorem** (PDF 164): the italic "Die Functionen (3) werden nun ... gleichfalls
  positiv ist." is a `theorem` without title, so PreTeXt prints a heading the original lacks.
  The words before it ("Findet eine Relation ... voraussetzen.") are an ordinary paragraph,
  though the author introduces the whole as "Mein Resultat ist dieses:". "Der Beweis ist sehr
  einfach." stays a plain paragraph, not a `proof`, since no "Beweis." heading is printed.
- **Italic phrase** "verwandte Functionen dieselbe Monodromiegruppe haben sollen" (PDF 163) is `em`.
- **Gesperrt** "Riemann" (first word, PDF 163) and "Göttingen" (date line) are `em`, as in
  the Hurwitz and Krazer entries. Later occurrences of "Riemann's" are not spaced and stay plain.
- **The x in the P-symbol (3)** (PDF 163) is printed in a heavy, blotted italic; read as `x`,
  in the middle row to the right, as the page sets it.
- **"wegen (1)"** (PDF 164): the parentheses around it are printed larger than the ones of
  "(1)"; written `\bigl( ... \bigr)` around the xref.
- **Footnote**: "pag. 151" (the OCR read 161; the page shows 151).
- **Errata, vol. 45** (PDF 164): the subscript of `a_{iϰ}` read as kappa in the ϰ form
  (conventions); "Z. 4 v. o. statt r lies z." begins with a ditto mark „ (standing for
  "S. 599"), kept as the character „ with a comment, not as a quotation.
- **Errata, vol. 46**: "ist das Zeichen — zu streichen": the sign is printed as a dash and
  written `<mdash/>`; it probably means a minus sign in Weber's page 24. "Seite 16" has a
  slightly odd 6, but reads 16.
- Page references in the errata carry `XREF` comments: S. 9, 15, 23, 24 → weber-1895
  (printed pp. 1-30); S. 47, 55 → baur-1895 (pp. 31-61). Vol. 45 pages are outside the book.

## Looks wrong in the original

Nothing found.

## Unreadable

Nothing.

## Renumbered divisions

None.

## Conventions to add

- Gesperrt (spaced) names and place names in date lines → `em` (already the practice in
  Hurwitz and Krazer).
- A ditto mark („) in a list (errata) → the character „ kept, with a comment.
