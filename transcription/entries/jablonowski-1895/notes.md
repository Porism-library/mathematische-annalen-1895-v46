# Notes: jablonowski-1895

Preisaufgabe der Fürstlich Jablonowski'schen Gesellschaft. Printed pages 319–320 (PDF 323–324).

## What was done

- Pass 1: I read both page images, and the manifest is written.
- Pass 2: I took the prose from `./scan pagetext` and read every line against zooms of the page images. The two fractions were read at 600 dpi.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Counts: 0 displays, 0 figures, 1 footnote, 2 inline formulas, 1 `paragraphs` block, 1 blockquote.

## OCR errors corrected (read on the image)

- "soleher" → "solcher" (PDF 323).
- "Eleetrie" → "Electric" (PDF 323).
- "genaunten" → "genannten" (PDF 323).
- "richten," → "richten." (PDF 324): the page prints a full stop.
- The OCR read the fractions as "=" and "5". They are 1/r² and 1/rⁿ.

## Judgments for the reviewer

- **The small-type line under the title** (PDF 323), "(Bekannt gemacht … März 1895).", is a plain paragraph. PreTeXt has no subtitle for a chapter.
- **"Für das Jahr 1898."** (PDF 323) is a centred bold heading in the original. Here it is the title of a `paragraphs` block that runs to "Preis 1000 Mark.", so PreTeXt sets it as a run-in heading. I did not use a section because PreTeXt would number it. The rules before and after it are recorded in comments.
- **The prize question** (PDF 323) is set indented, in spaced-out type. Here it is a `blockquote` holding one `em` paragraph.
- **Other spaced-out words** (PDF 324) are `em`, as in hilbert-1895: "deutscher", "lateinischer", "französischer", "paginirt", the first "Motto", "versiegelten Umschlage", and "November des angegebenen Jahres". The second "Motto" is not spaced.
- **Titles:**
  - Green's paper title (PDF 323), printed in roman, is an `articletitle`. PreTeXt adds quotation marks to it.
  - In the footnote, "Transactions of the Cambridge Philos. Society" and "Mathematical Papers of G. Green" are `pubtitle`.
  - "Leipziger Zeitung" (PDF 324) is also a `pubtitle`, as the title of a newspaper.
- **Line-end hyphens removed:** aufmerk-sam, fran-zösischer, ver-siegelten, an-gegebenen and Bewerbungs-schriften.
- **Apostrophes:** written as ' throughout (Newton'schen, Jablonowski'schen).
- **Byline:** none is printed. The `<author>` is the one from the survey, with a comment saying so.

## Looks wrong in the original

Nothing. "repräsentirt", "paginirt", "Vertheilung" and "angiebt" are the spellings of the time, and are kept as printed.

## Renumbered divisions

None.

## Conventions to add

- An indented prize question or quotation set in spaced-out type is a `blockquote` with `em`.
