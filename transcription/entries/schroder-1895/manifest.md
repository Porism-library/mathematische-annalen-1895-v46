# Manifest: schroder-1895

Ernst Schröder, *Note über die Algebra der binären Relative*, Math. Ann. 46, printed pages
144–158 (PDF 148–162). Root element `chapter`, id `schroder-1895`.

## 1. Front matter

- Title as printed: "Note über die Algebra der binären Relative." (PDF 148).
- Byline: "Von Ernst Schröder in Karlsruhe." → `<author>Ernst Schröder</author>`, byline in a comment.
- No abstract, no footnotes. Closing line "Karlsruhe in Baden, September 1894." (PDF 162), kept as a paragraph.

## 2. Divisions

None. The article is continuous prose; one wider space after "Etc. …" (PDF 154) is recorded in a comment.

## 3. Numbered items

| printed | page (PDF) | class | id |
|---|---|---|---|
| (1)–(15) | 149 | `md number="yes"` (first run, matches the article's run) | `schroder-1895-eq-1` … `-eq-15` |
| 1) | 155 | `md`, `\tag*{1)}` | `schroder-1895-eq-ii-1` |
| 2)–10) | 156 | `md`, hand tags | `schroder-1895-eq-ii-2` … `-ii-10` |
| 11), 12) | 157 | `md`, hand tags | `-ii-11`, `-ii-12` |
| 13)–18) | 158 | `md`, hand tags | `-ii-13` … `-ii-18` |
| 19)–22) | 159 | `md`, hand tags | `-ii-19` … `-ii-22` |
| 23)–26) | 162 | `md`, hand tags | `-ii-23` … `-ii-26` |
| figure (no caption, no number) | 153 | `figure` | `schroder-1895-fig-1` |

Unnumbered displays: PDF 148 (2), 152 (1), 159 (1), 160 (the Dedekind table, one `md` of 17 rows), 161 (1).

## 4. Numbering

Journal volume, `porism.numbering="article"`: (1)–(15) numbered by PreTeXt; the second run 1)–26)
restarts at 1 and is printed without an opening parenthesis, so it is hand-labelled with `\tag*{n)}`.

## 5. Macros and notation

- `\subsumed` = `\mathrel{\isinE}` (book convention) for Schröder's subsumption ⋹; `\not\subsumed` for its negation.
- `\relsum` = `\mathbin{\jmath\mkern-7mu{\scriptscriptstyle -}\mkern1mu}` for the sign of relative addition (ɟ, "piu").
- Relative product `;`, conversion `\breve{}` (wide over `a;b`: `\overset{\smile}{a;b}`), negation `\bar{}` / `\overline{}`,
  negation-then-conversion `\breve{\bar{x}}` (the breve is printed above the bar), relative moduls `1'`, `0'`.
- Π, Σ (bold slanted in print) → `\Pi`, `\Sigma`; with an index set under them → `\mathop{\Sigma}\limits_u`.
- =|= (not equal) → `\neq`; ‖ → `\Vert`.

## 6. Bibliography

None. In-text citations: Schröder's *Vorlesungen über die Algebra der Logik* (Bd. 2, S. 325), Dedekind's
*Was sind und was sollen die Zahlen* (2. Aufl. 1893), *Rivista di Mat.* 1 — all outside the book.

## 7. Figures

One full-page figure set sideways on PDF 153 (printed p. 149): the matrix of "Teiler von -", rows 0–33, columns 0–60.
Cropped as `assets/schroder-1895-figure-1` (box 58, 86, 256 × 450 pt), printed orientation kept.

## 8. Render risks

- `\isinE` (convention) is not a standard LaTeX/MathJax command: check it renders in both outputs.
- `\relsum` is a constructed glyph: check its look in both outputs.
- `\overset{\smile}{a;b}` for the wide conversion arc.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept)

- "gewesnen" (PDF 148), "fähig." without a verb (PDF 152), "Wer ist Teiler von wem??" (PDF 152), no full stop after
  "Faktoren" (PDF 158), "(Es kommen …)" capital after an open parenthesis (PDF 159) — all as printed.

## 11. Judgments

See notes.md.

## 12. Advice for the authors

None (historical text).
