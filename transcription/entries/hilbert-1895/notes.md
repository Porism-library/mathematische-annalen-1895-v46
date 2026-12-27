# Notes: hilbert-1895

## What was done

- Pass 1: I read PDF 95–100 (printed 91–96) as page images beside the OCR, and wrote the manifest.
- Pass 2: I transcribed the whole letter into `source/entries/hilbert-1895.ptx`.
  - The prose comes from the OCR, checked against zooms of every paragraph.
  - All mathematics was read from 300-dpi zooms, and the point row on PDF 99 at 600 dpi.
  - Page comments mark printed pages 91–96.
  - The one figure is cropped as `assets/hilbert-1895-figure-1` and has a German `description`.
- Pass 3: `./scan validate` is clean, and every reference has a target.
- No macros were added to `main.ptx`.

## Counts

- Displays: 7 (PDF 97: 2, PDF 98: 1, PDF 99: 4). The file has 7 `md`.
- Footnotes: 3. Figures: 1. Theorem blocks: 2. No numbered displays.

## Looks wrong in the original (kept as printed)

- PDF 99: in "der beiden Punktreihen Y', B, D, X und T, B, C, Z", the X has no prime. I checked this at 600 dpi. The display that follows uses X'. The X is kept as printed, with a comment.
- PDF 96: "Jede Gerade a, welche in einer Ebene α liegt trennt …" has no comma after "liegt". It is kept as printed, with a comment.

## Judgments for the reviewer

- **Small-type line under the title** (PDF 95): "(Aus einem an Herrn F. Klein gerichteten Briefe)." The schema has no `subtitle` for a chapter, so the line is the first paragraph, with the parentheses and the full stop as printed.
- **Byline** (PDF 95): `<author>David Hilbert</author>`, with "Von David Hilbert in Königsberg i. Pr." in a comment, as weber-1895 and beke-1895 do.
- **Theorem blocks**, under the standing rule for unheaded statements:
  - PDF 96: the "Satz" introduced by "so gelangen wir zu folgendem Satze:" is printed in roman, with only its last clause in italic. It is a `theorem`, and that clause is kept as `em`.
  - PDF 99: the italic statement "In jedem Dreieck ist die Summe zweier Seiten grösser oder gleich der dritten Seite." is a `theorem`.
  - PreTeXt prints a "Satz" heading for both, which the original does not.
- **The axiom groups "1.", "2.", "3."** (PDF 95–96): these are ordinary paragraphs, with the number kept as text and the spaced-out (gesperrt) heading as `em`.
  - In group 1 the heading ends before the semicolon, and in group 3 before the comma.
  - In group 2 the spaced-out text runs to "eingeführt wird", and the full stop sits inside the `em`.
- **Other spaced-out words** are `em`: "gerade" (PDF 99) and "Kleinteich" in the place line (PDF 100).
- **Arc notation**: the arc over AB, AC, BC (meaning the length) is written `\overset{\frown}{AB}`, and the double arc on PDF 99 is written `\overset{\frown}{\overset{\frown}{AB}}`. The PDF build should check how the nested arc renders.
- **The l in the length formula** (PDF 97) is the italic l the page prints, written as `l` (the logarithm). It is not changed to `\log`.
- **Dots**: "A_1, A_2, A_3,..." (printed close) and "A_2, A_3, A_4, . . ." (printed spaced) are both written `\ldots`.
- **The figure** (PDF 98) is set in mid-sentence on the page, between "bezeichnen" and "wir mit X'". It is placed after that paragraph, and it has no caption (`<caption/>`).
- **Cross-references inside the entry**:
  - "Der obige Satz" (PDF 97) links to the first theorem.
  - "anfangs aufgestellten Axiomen" (PDF 97) and "zu Anfang meines Briefes aufgezählten Axiome" (PDF 99) link to axiom group 1.
  - "Die aufgestellte Formel" (PDF 98) links to the length display.
  - All of these are custom-text `xref`s that keep the printed words.
- **Hyphenated line ends** were joined, following the entry's own spellings: Gesammtlänge (also printed whole on PDF 100), Abänderungen, ausschneidet, diejenigen, gehenden, allgemeinen.
- **Faint marks**: after "H." in "H. Minkowski" (PDF 97) there is a speck; it is read as the full stop.

## Renumbered divisions

None.

## Conventions to add

- Arc over a segment (a length in Hilbert's geometry): `\overset{\frown}{AB}`; doubled for a second length.
- Spaced-out (gesperrt) text in prose: `em`. weber-1895 seems to do the same.

## Unreadable

Nothing.
