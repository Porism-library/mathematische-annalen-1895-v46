# Manifest: klein-1895

Felix Klein, *Autographirte Vorlesungshefte, II.*, Mathematische Annalen 46, printed pages
77–90 (PDF 81–94). The entry fills its pages: it begins at the top of PDF 81 and ends on
PDF 94 with the dateline and a footnote; hilbert-1895 begins on PDF 95.

## 1. Front matter

- Title (PDF 81): "Autographirte Vorlesungshefte, II." (stored without the final period).
- Byline: "Von Felix Klein in Göttingen." (name in small capitals) → `<author>Felix Klein</author>`,
  the whole byline kept in a comment.
- Subtitle, centred, small type, in square brackets: "[Ueber lineare homogene gewöhnliche
  Differentialgleichungen der zweiten Ordnung, Sommer 1894]*)." with footnote *). A chapter
  has no subtitle element; kept as the first paragraph of the introduction (as hilbert-1895
  does with its subtitle).
- Dateline (PDF 94): "Göttingen, den 16. September 1894."

## 2. Divisions

| printed | page | PreTeXt | xml:id |
|---|---|---|---|
| (untitled opening, items 1), 2) a), b)) | 77–78 | `introduction` | — |
| I. Algebraische Normirung der Differentialgleichungen*) | 78 (PDF 82) | section 1 | `klein-1895-I` |
| II_a. Lösung der Differentialgleichung durch niedere Functionen | 80 (PDF 84) | section 2 | `klein-1895-IIa` |
| II_b. Allgemeine Inbetrachtnahme der Periodicitätssubstitutionen der linearen Differentialgleichungen | 83 (PDF 87) | section 3 | `klein-1895-IIb` |
| 1. Von dem Fundamentaltheoreme der automorphen Functionen | 85 (PDF 89) | subsection 3.1 | `klein-1895-IIb-1` |
| 2. Das Oscillationstheorem | 85 (PDF 89) | subsection 3.2 | `klein-1895-IIb-2` |

The labels I, II_a, II_b echo the opening's items 1), 2a), 2b). Section II_b has text before
its first subsection: an `introduction`.

## 3. Numbered items

| label | page | class | id |
|---|---|---|---|
| (1) | 79 (PDF 83) | md, number="yes" | `klein-1895-eq-1` |
| (2) | 79 (PDF 83) | md, number="yes" | `klein-1895-eq-2` |
| (3) | 80 (PDF 84) | md, number="yes" | `klein-1895-eq-3` |
| unnumbered d/dx₁ display | 80 (PDF 84) | md | — |
| (4) | 80 (PDF 84) | md, number="yes" | `klein-1895-eq-4` |
| (5) | 85 (PDF 89) | md, number="yes" | `klein-1895-eq-5` |
| figure (no label, no caption) | 88 (PDF 92) | figure | `klein-1895-fig-felder` |

Labelled paragraphs, cited in the text ("ad 1)", "ad 2a)", "Ansätze a), b), c)"): intro 1), 2),
a), b) (`klein-1895-intro-1`, `-intro-2`, `-intro-2a`, `-intro-2b`); II_a's 1), 2)
(`klein-1895-IIa-1`, `-IIa-2`); 2.'s a), b), c) (`klein-1895-osc-a`, `-osc-b`, `-osc-c`).

No theorem-like blocks: the italic statements are emphasis within running sentences.

## 4. Numbering

Journal volume, `porism.numbering="article"`. Equations (1)–(5) run consecutively: `number="yes"`.
Sections become 1, 2, 3 (printed I, II_a, II_b) and subsections 3.1, 3.2 (printed 1., 2.).

## 5. Macros and notation

No macros. Π upright capital (`\Pi`), Σ (slanted, `\Sigma`), Ω, φ (`\varphi`), ψ, χ, η, σ, δ;
overlined arcs `\overline{ab}`; Ueberschiebung `(\Pi, \varphi)_2`.

## 6. Bibliography

None; references are in footnotes and the text (Annalen volumes 12, 18, 21, 36, 38, 41, 42,
44, 45; Acta Math. VI; Liouville's Journal; American Journal; Göttinger Nachrichten; Böcher's
book). Schilling's "Theil II, Bd. 46 (1894)" is probably schilling-1895.

## 7. Figures

One figure, PDF 92: the (x, B)-plane cut by horizontal lines B₁…B₇ and verticals x = a, b, c
into fields, hyperbolic fields hatched, amplitudes written in the fields and on the lines.
Cropped as `klein-1895-figure-1` (box 90, 193, 314 × 250 pt).

## 8. Render risks

None beyond ordinary LaTeX.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original

- PDF 92: "durch die fünf horizontalen Geraden B = B₁, … B₇" — the figure has seven lines.
- PDF 85: "ausführlich be" / "handelt" with no hyphen at the line end.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None.
