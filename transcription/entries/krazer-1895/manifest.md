# Manifest: krazer-1895

A. Krazer, *Die quadratische Transformation der Thetafunctionen*, Mathematische Annalen 46,
printed pages 442–461 (PDF 446–465). The article begins at the top of PDF 446 and ends on
PDF 465 with "Strassburg i. E., im Juni 1894." and a rule; Noether's "Arthur Cayley" begins on
PDF 466.

## 1. Front matter

- Title (PDF 446): "Die quadratische Transformation der Thetafunctionen."
- Byline: "Von A. Krazer in Strassburg i. E." → `<author>A. Krazer</author>`, the place in a comment.
- No abstract, date line at the end ("Strassburg i. E., im Juni 1894."), kept as the last paragraph.

## 2. Divisions

| printed | page | PreTeXt | xml:id |
|---|---|---|---|
| (untitled introduction) | 442–445 | `introduction` | — |
| centred heading "Ableitung der Formel für die allgemeinste quadratische Transformation der Thetafunctionen beliebig vieler Variablen." | 445 | `section` (PreTeXt no. 1, unnumbered in print) | krazer-1895-ableitung |
| 1. | 445 | `paragraphs` titled 1 | krazer-1895-art-1 |
| 2. | 449 | `paragraphs` titled 2 | krazer-1895-art-2 |
| 3. | 451 | `paragraphs` titled 3 | krazer-1895-art-3 |
| centred heading "Aufstellung der Formel für die allgemeinste quadratische Transformation der Thetafunctionen einer Variable." | 456 | `section` (no. 2) | krazer-1895-aufstellung |
| 4. | 456 | `paragraphs` titled 4 | krazer-1895-art-4 |
| centred heading "Beispiele." | 458 | `section` (no. 3) | krazer-1895-beispiele |
| 5., 6., 7. | 458–460 | `paragraphs` titled 5, 6, 7 | krazer-1895-art-5 … -7 |

The articles are numbered 1–7 straight through the three headed parts, which is the book's
Enriques pattern (parts as sections, numbered articles as `paragraphs` titled with the number).

## 3. Numbered items (all hand-labelled, `\tag`)

| label | page (PDF) | xml:id |
|---|---|---|
| (T₁) | 445 (449) | krazer-1895-eq-T1 |
| (T₂) | 445 (449) | krazer-1895-eq-T2 |
| (𝔏) | 446 (450) | krazer-1895-eq-L |
| (Ẽ) | 447 (451) | krazer-1895-eq-E |
| (C̃) | 447 (451) | krazer-1895-eq-C |
| (η) | 448 (452) | krazer-1895-eq-eta |
| (𝔏₀) | 449 (453) | krazer-1895-eq-L0 |
| (I) | 449 (453) | krazer-1895-eq-I |
| (𝔓) | 450 (454) | krazer-1895-eq-P |
| (II) | 450 (454) | krazer-1895-eq-II |
| (III) | 451 (455) | krazer-1895-eq-III |
| (τ) | 452 (456) | krazer-1895-eq-tau |
| (IV) | 453 (457) | krazer-1895-eq-IV |
| (Q) | 455 (459) | krazer-1895-eq-Q |
| (τ) again | 456 (460) | krazer-1895-eq-tau-2 |
| (Q₁) | 456 (460) | krazer-1895-eq-Q1 |
| (τ) for p = 1 | 457 (461) | krazer-1895-eq-tau-3 |
| (Q₁′) | 458 (462) | krazer-1895-eq-Q1p |
| (1)–(6) | 459 (463) | krazer-1895-eq-5-1 … -6 |
| (Q₁″) | 459 (463) | krazer-1895-eq-Q1pp |
| (1)–(6) | 460 (464) | krazer-1895-eq-6-1 … -6 |
| (Q₁‴) | 460 (464) | krazer-1895-eq-Q1ppp |
| (1)–(6) | 461 (465) | krazer-1895-eq-7-1 … -6 |

No theorems, figures or tables.

## 4. Numbering

All display labels are letters, Roman numerals or restart (1)–(6) three times: every label is a
hand `\tag`, nothing has `number="yes"`.

## 5. Macros and notation

Added to `docinfo/macros`:
- `\kzch{g}{h}` = `\begin{bmatrix} g\\ h\end{bmatrix}` (the characteristic, as conventions.md writes it)
- `\kzpp{u}` = `(\!(u)\!)` (doubled parentheses, conventions.md)
- `\kzo{\sigma}` = `\overset{0}{\sigma}` (a small 0 set over a letter: σ̊, τ̊)

Notation: ϑ curly (`\vartheta`); κ printed as ϰ (`\varkappa`); ϱ (`\varrho`); ε (`\varepsilon`);
sans-serif A, B (`\mathsf{A}`, `\mathsf{B}`); Fraktur 𝔏, 𝔓, 𝔤, 𝔥 (`\mathfrak`); hat ĝ, ĥ, ϰ̂, λ̂, η̂;
tilde α̃ … δ̃, φ̃, G̃; overline Δ̄, ϱ̄, ϰ̄, λ̄, η̄; ≷ (`\gtrless`); transformation tableaux as
`\left|\begin{array}{c|c} … \hline … \end{array}\right|`.

## 6. Bibliography

None; references are footnotes (N. G. = Krazer, Neue Grundlagen, 1892; Königsberger 1868;
Weber, Crelle 74 and Elliptische Functionen 1891; Krazer, Math. Ann. 43). None is in this book.

## 7. Figures and tables

None.

## 8. Render risks

`\mathfrak`, `\mathsf`, `\gtrless`, `\varkappa`, `\overset`, arrays with `\hline` — all standard
in MathJax and amsmath/amssymb.

## 9. Unreadable

Nothing unreadable. Blurred places read at their sensible reading, with comments (see notes).

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (historical article).
