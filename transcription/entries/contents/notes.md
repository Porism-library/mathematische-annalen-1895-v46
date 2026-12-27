# Notes: contents (Inhalt des sechsundvierzigsten Bandes), PDF 3–4

## What was done

- Read both page images, then every line of the list from 300-dpi zooms (PDF 3: four
  strips; PDF 4: three strips). The OCR text of these pages is very poor (dot leaders read
  as garbage, many titles lost), so every word was taken from the zooms, not the OCR.
- Wrote `source/entries/contents.ptx`: title without its final period, the line
  "(In alphabetischer Ordnung.)" as a paragraph, then one `tabular` per printed page
  (two columns: entry, page), each headed "Seite" as the original. Page comments
  `<!-- page III (PDF 3) -->`, `<!-- page IV (PDF 4) -->`.
- Each page number is an `xref text="custom"` to the article's entry, with the printed
  number as link text. `./scan validate`: clean; every reference has its target.

## Judgments for the reviewer

1. **Layout as tables** (PDF 3–4). Chosen to keep the right-hand "Seite" column. Split at
   the printed page break into two tables, so neither has to break across a PDF page
   (a `tabular` does not break). The dot leaders are not reproduced (typography).
2. **Bold author names** are `<alert>` (the bold run includes the comma after the name,
   as printed: "Baur, Ludwig,"). For the prize notice, only "Preisaufgabe" is bold
   (PDF 4), and so only it is in `alert`. For Ritter the bold is "Ritter, Ernst." and the
   "†." follows in roman (PDF 4). If the book prefers no `alert` for typographic bold, it
   can simply be removed.
3. **Ditto rules.** A second article by the same author begins with two short rules
   (for surname and forename) in place of the name (Noether, Picard on PDF 3; Schilling,
   Voss on PDF 4). Kept as `<mdash/><mdash/> <mdash/><mdash/>`. An alternative would be
   to repeat the author's name; I did not, since the page does not print it.
4. **Line-end hyphens joined**: Differential-/gleichungen (Gordan, Runge), Ver-/bindung
   (Hilbert), Theta-/functionen (Krazer), Flüssig-/keiten (Réthy), Trans-/formation
   (Taber), hyper-/geometrischen (Winston). Each word is printed unhyphenated in the
   article headings or elsewhere in the list ("Differentialgleichungen" in Beke, Weber).
5. **"Sätze"** (Hoyer, PDF 3): the z is broken in the print; read as "Sätze".
6. **Italic letters**: <m>F</m>-Reihen (PDF 3) and <m>s</m>-Function (PDF 4, twice) are
   italic on the page and set as mathematics.
7. "Klein ... Autographirte Vorlesungshefte, II." keeps its final full stop before the
   leaders, as printed (the other titles have none). Apostrophes in "Jablonowski'schen",
   "Gordan'schen", "Schwarz'schen" are elisions, not quotation marks, typed as `'`.
8. "Halle a./S." for both Cantor (PDF 3) and Stäckel (PDF 4). Checked on a zoom: both
   print "a./S.", though Stäckel's is set tighter (no space after "Halle a.").

## Looks wrong in the original

Nothing that is not already in the survey (contents list's affiliations differ from the
article headings for Schilling I and Hilbert; Ritter marked †).

## Renumbered divisions

None.

## Conventions to add

- Contents list markup: bold names as `alert`, ditto rules as `<mdash/><mdash/> <mdash/><mdash/>`
  (only relevant if another volume's contents uses the same book conventions).
