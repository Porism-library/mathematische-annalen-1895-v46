# Notes: noether-1895, "Arthur Cayley" (M. Noether)

Printed pages 462–480, PDF 466–484. The entry fills these pages exactly: it begins at the top of
PDF 466 and ends on PDF 484 with the dateline and a closing ornament (cantor-1895 begins on PDF 485).

## What was done

- Pass 1: read the OCR (`./scan pagetext 466 484`) and every page image; manifest in
  `manifest.md`. The entry is an obituary in continuous prose: no divisions, no displays,
  no figures, no tables, no numbered items. Six footnotes.
- Pass 2: transcribed the whole entry into `source/entries/noether-1895.ptx`. I took the prose from
  the OCR and corrected it against each page image, zooming at 300 dpi (487 dpi once) where the
  150-dpi image left a doubt. Italic words (which the OCR does not mark) come from the
  images, page by page. There is a page comment at every printed page start; where a page begins in
  the middle of a hyphenated word (PDF 471 "operationen", PDF 472 "chungstheoretischen"), the
  comment comes right after the joined word and says so.
- Pass 3: `./scan validate`: clean, every reference has its target.

## Display count

No displays on any page (PDF 466–484). The only mathematics is inline: Ω, P(u), n², ½n(n−1),
n = 3, p, p = 1, p = 3, (p+2), (n−1), sin am u, and ordinal superscripts.

## Markup choices (for the reviewer)

- Byline "Von M. Noether in Erlangen." → `<author>M. Noether</author>` and a comment, as in
  beke-1895.
- Letter-spaced "Arthur Cayley" at the start of the second paragraph (PDF 466) → `<em>`, with a
  comment. The dateline "Erlangen, Juni 1895." (place letter-spaced) is a plain paragraph with a
  comment, as in hoyer-1895.
- Ordinal superscripts (8ten, 14ten, 2ten, 3ter, 4ter, 5ter, nter, 6tes, 9tes, 4ten, 7ten, 11ten,
  (p+2)ter) → `<m>3^{\text{ter}}</m>` etc., as in hoyer-1895 and beke-1895.
- Number ranges printed with a dash (1843–44, 1844–1849, 1841–1843, 1854–1878, Nr. 473–477) →
  `<ndash/>`. A dash between words → `<mdash/>`.
- Apostrophes ("Cayley's", "Boole'schen", "welch' letztere") are typed `'`, as most entries do.
- Journal abbreviations (Cr. J., Phil. Transact., C. R., American J., ...) → `<pubtitle>`.
  Quoted titles of single papers ("Notizie sulla vita ...", "Mém. sur les Hyperdéterminants",
  "Recherches sur l'élimination ...", Clebsch's "J. Plücker") → `<articletitle>`, which
  supplies the quotation marks. Quoted titles of journals and books ("Nature", "The Cambridge
  Review", "The Guardian", "Collected Mathem. Papers", "Bericht über den gegenwärtigen Stand der
  Invariantentheorie", "Fundamenta", "An elementary treatise on elliptic functions", "Messenger
  of Math.", "Menschen und Werke") → `<q><pubtitle>…</pubtitle></q>`, keeping the printed
  marks. "Memoirs on Quantics" is a series of papers, so it is `<q>` with `<foreign>`.
- Latin, French, English and Italian phrases → `<foreign xml:lang="...">`.
- Footnote 1 (PDF 466) has two paragraphs (the second, in square brackets, was added at
  revision). A `fn` holds no `p`, so they are run together, with a comment.
- The six wider vertical gaps between paragraphs (PDF 468, 473, 475, 479, 480, 482) are
  marked with a comment only. They have no heading, so there are no divisions.
- "Köpfe . . ." (PDF 483) → `<ellipsis/>`.
- "diese Annalen Bd. 30" (PDF 479) → `<!-- XREF: Math. Ann. Bd. 30, not in this book -->`.
  "Vgl. die o. c. Note von Scott" (PDF 476) points back to footnote 1. The text gives no page,
  so I made no link.

## What looks wrong in the original (kept as printed, each zoomed)

- PDF 474: "Auch. die Arbeiten": a full stop is clearly printed after "Auch".
- PDF 479: "im dem Werke" for "in dem".
- PDF 480: "Die Vorlesungen, die er in Baltimore 1862 hielt". The page clearly shows 1862
  (zoomed at 487 dpi), while PDF 468 gives "von Januar bis Mai 1882".
- PDF 468: "John Hopkins Universität" (as printed).

## Faint or damaged marks (sensible reading, with comment)

- PDF 466, footnote 1: "Proc. of the R. Soc , Bd. 58": no full stop after "Soc" is visible.
  I transcribed "Soc.,".
- PDF 467: "dem formentheoretischen": the "dem" is damaged.
- PDF 469: "algebraisch.m": a damaged e. I transcribed "algebraischem".
- PDF 483, footnote: "Nietzsche". The OCR read "Nietzeche"; at 300 dpi the letter after z
  reads as s. I transcribed "Nietzsche" without a comment. A reviewer may want to confirm it.

## OCR errors corrected (examples)

krüftige → kräftige; Nortuer → Noether; 1360 → 1860 (PDF 476); 1393 → 1893 (PDF 477);
Jintdeckung → Entdeckung; füllt → fällt (PDF 481); weiler- → weiter- (PDF 474); iin → in;
neuea → neuen; and many c/e confusions (Funetionen, Publieationen, Seetion, etc.).

## Renumbered divisions

None.

## Conventions to add

- Letter-spaced (gesperrt) emphasis in the prose is written `<em>`. Cantor-1895 already seems
  to do this.
- Ordinal superscripts in the prose are written `<m>14^{\text{ten}}</m>` (as hoyer, beke).
- A journal or book title printed inside quotation marks is `<q><pubtitle>…</pubtitle></q>`.
  The title of a single paper printed in quotation marks is `<articletitle>` alone.

## Macros

None added.
