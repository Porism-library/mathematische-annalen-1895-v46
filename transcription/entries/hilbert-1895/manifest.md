# Manifest: hilbert-1895

Hilbert, "Ueber die gerade Linie als kürzeste Verbindung zweier Punkte", printed pp. 91–96, PDF 95–100.
Begins at the head of PDF 95; ends on PDF 100 with the place and date and a rule. Voss's article starts on PDF 101.

## 1. Front matter

- Title (PDF 95): "Ueber die gerade Linie als kürzeste Verbindung zweier Punkte." The title is kept without its final full stop.
- Under the title, in small type: "(Aus einem an Herrn F. Klein gerichteten Briefe)." A chapter cannot have a subtitle, so this line is the first `p`.
- Byline: "Von David Hilbert in Königsberg i. Pr." The markup is `<author>David Hilbert</author>`, with the full printed byline kept in a comment.
- At the end (PDF 100): "Kleinteich bei Ostseebad Rauschen, den 14. August 1894." It is kept as the last paragraph.
- Running heads: "David Hilbert." (even pages) and "Ueber die gerade Linie als kürzeste Linie" (odd pages). Both are left out.

## 2. Divisions

None. The text is one continuous letter.

## 3. Numbered and unnumbered items

| item | page | class | id |
|---|---|---|---|
| Axiom group 1. (gesperrt head) | 91 (PDF 95) | p, numbered "1." as text | hilbert-1895-axiome-1 |
| Axiom group 2. | 91 (PDF 95) | p | hilbert-1895-axiome-2 |
| Axiom group 3. | 92 (PDF 96) | p | hilbert-1895-axiome-3 |
| Satz on the mapping to a convex body (unheaded) | 92 (PDF 96) | theorem | hilbert-1895-satz-abbildung |
| Length formula (display) | 93 (PDF 97) | md, unnumbered | hilbert-1895-eq-laenge |
| inequalities (display) | 93 (PDF 97) | md | – |
| quotients (display) | 94 (PDF 98) | md | – |
| Figure (unlabelled, no caption) | 94 (PDF 98) | figure | hilbert-1895-fig-oval |
| AB = AC + BC (display) | 95 (PDF 99) | md | – |
| 3 cross-ratio displays | 95 (PDF 99) | md | – |
| Triangle inequality (italic, unheaded) | 95 (PDF 99) | theorem | hilbert-1895-satz-dreieck |
| Footnotes *) | 91, 92, 93 | fn | hilbert-1895-fn-pasch, -fn-lindemann, -fn-minkowski |

Displays per page: 93: 2, 94: 1, 95: 4. Total 7.

## 4. Numbering

No displays are numbered. Theorem blocks get PreTeXt's chapter numbers.

## 5. Macros and notation

- Arc over a segment, meaning its length: `\overset{\frown}{AB}`. A double arc (the new length): `\overset{\frown}{\overset{\frown}{AB}}`.
- Euclidean distance: `\overline{PQ}`.
- Logarithm, printed as an italic l: `l\left\{...\right\}`.
- Italic a means a line and α a plane. The two letters were told apart on the PDF 95 zoom.
- No macros were added.

## 6. Bibliography

There is none. Three footnotes cite works: Pasch, Lindemann (Clebsch–Lindemann), and Minkowski. Their titles are marked `pubtitle`.

## 7. Figures

- PDF 98, one figure: crop box (140, 286, 214, 174) pt → assets/hilbert-1895-figure-1. It has no caption.

## 8. Render risks

- `\overset{\frown}{...}` nested twice. The build should check that it renders.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

- PDF 99: the point row "Y', B, D, X" has no prime on X; the following display uses X'.
- PDF 96: there is no comma after "liegt" in "welche in einer Ebene α liegt trennt".

## 11. Judgments

See notes.md.
