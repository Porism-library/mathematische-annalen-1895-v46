# Notes: krazer-1895

A. Krazer, *Die quadratische Transformation der Thetafunctionen*, printed pages 442–461,
PDF 446–465. The whole entry, from the title on PDF 446 to "Strassburg i. E., im Juni 1894." on
PDF 465, is in `source/entries/krazer-1895.ptx`. `./scan validate` is clean and every reference
has its target.

## What was done

- Pass 1: I read the OCR of PDF 446–465 next to each page image and wrote `manifest.md`
  (divisions, labels, notation, macros).
- Pass 2: The prose comes from the OCR, checked against the page images. The mathematics was read
  from 300-dpi zooms of every display, and from 600–1200-dpi zooms wherever an accent, prime,
  bar, tilde or subscript was in doubt. The zooms are in `zoom/`.
- Structure: the three centred headings ("Ableitung …", "Aufstellung …", "Beispiele.") are
  `section`s. The articles 1–7, which are numbered straight through all three parts, are
  `paragraphs` titled with the printed number. This is the Enriques entry's pattern. The intro
  text is the chapter's `introduction`.
- Every display label is a hand `\tag`, since the labels are letters, Roman numerals, or
  (1)–(6) three times over. Labelled multi-line formulas are one `mrow` with `aligned` or
  `gathered`, so that the label is not on a single line. Ids are on the `mrow`s, because an `md`
  with an `xml:id` may not contain `mrow`.
- The displays per page match the scan: 447: 7, 448: 2, 449: 4, 450: 4, 451: 6, 452: 5, 453: 3,
  454: 5, 455: 2, 456: 6, 457: 4, 458: 4, 459: 7, 460: 4, 461: 8, 462: 4, 463: 5, 464: 5, 465: 2.
- Macros added to `source/main.ptx`: `\kzch{g}{h}` (= the conventions' `\begin{bmatrix} g\\ h\end{bmatrix}`),
  `\kzpp{u}` (= the conventions' `(\!(u)\!)`), and `\kzo{x}` (= `\overset{0}{x}`, a small 0 set over σ or τ).

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| (unnumbered) "Ableitung der Formel für die allgemeinste quadratische Transformation der Thetafunctionen beliebig vieler Variablen." | section 1 | krazer-1895-ableitung |
| (unnumbered) "Aufstellung der Formel für die allgemeinste quadratische Transformation der Thetafunctionen einer Variable." | section 2 | krazer-1895-aufstellung |
| (unnumbered) "Beispiele." | section 3 | krazer-1895-beispiele |

The articles keep their printed numbers 1–7 as `paragraphs` titles (krazer-1895-art-1 … -7).
The text cites "Art. 1", "Art. 4" and "Art. 5", and these are xrefs.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 451: G[σ̊] is defined without the tilde that it has everywhere else (G̃ in (𝔏), (𝔏₀), (I), …).
- PDF 451, (C̃): the first ϱ_{μ′} has no bar, but the last ϱ̄_{μ′} does.
- PDF 451, (Ẽ): the σ_ν in the exponent has no 0 over it. This may be intended, since σ is the unknown there.
- PDF 452: "Summationsbuchstaben mit ϰ̄_ν, λ̄_μ (μ = 1, 2, …, p)": the subscript of ϰ̄ is ν (checked at 800 dpi).
- PDF 450 vs 453: the factor e^{−Σ ĝ_ν η′_ν πi} in (𝔏) appears in (I) as the term "+ Σ ĝ_ν η′_ν πi".
  In (III) the corresponding term is "− Σ g_ν η̂′_ν πi" (g without a hat), and in (III) the τ-term
  has "+", where (IV) and (Q) have "−".
- PDF 455, 457, 459: Δ_β̃^{2p−2} in (III), (IV) and (Q) has no overline, but Δ̄ has one in (𝔏), (𝔏₀) and (I).
- PDF 454: "so gebt das auf ihrer linken Seite …" ("gebt" for "geht"; checked at 600 dpi).
- PDF 458: in the congruence, the second factor of the triple sum Σ_ν Σ_μ Σ_{μ′} is printed
  (−γ_{νμ}ϰ_μ + δ_{νμ}λ_μ), with no primes.
- PDF 460: the list "… σ, φ̃[σ̊], G̃[σ̊]" has a plain σ, and φ̃ takes square brackets there.
- PDF 461: "ĥ′ = ½γδ − γg + δh," without primes on g and h (the line for ĝ′ has them).
- PDF 461: φ̃(σ̊) = −δ/(2β̃)(…): no tilde is visible on the δ (800 dpi).
- PDF 463, (Q₁″): the second line begins with Σ, and no "=" is printed.

## Judgments for the reviewer

- PDF 449: the relation sign in "μ′ ≷ μ" (T₁, T₂), and in "β ≷ 0" on PDF 461, is > above <, so
  `\gtrless`. "Ist β ≷ 0" ("β nicht 0") is meant.
- PDF 449: the characteristic is a Fraktur 𝔏 (`\mathfrak{L}`). The labels on PDF 451 are a capital
  E and a capital C, each with a tilde: (Ẽ), (C̃).
- PDF 450 ff.: A_{μν} and B_{μν} are set in a sans-serif face (`\mathsf`). The subscript of Δ_A is a
  small sloped capital A, which I read as the same sans-serif A.
- PDF 451: the Δ in small type (in exponents and upper limits) is sloped, which I take to be typographic, so it is `\Delta`.
- PDF 451, (Ẽ): the subscript of the second ϱ̄^{(i)} is blurred. I read it as μ′, as in G[σ̊].
  The first ϱ in (C̃) has a subscript that looks like "u′", which I read as μ′.
- PDF 454: in "𝔥_ν = ĥ_ν + η′_ν" the subscript of ĥ is blurred and looks like 1 (1200 dpi). I read
  it as ν, by the line below it. In (II) the first hat-letter of the exponent is broken, and I read
  it as ĝ_ν. The separator in "für ν = 1, 2, …, p:" may be a semicolon; I read it as a comma.
- PDF 450, footnote: the sign "unter dem Wurzelzeichen stehende +" is a plain +.
- PDF 454: the footnote mark *) stands inside the first "das System …" display. A display cannot
  hold a footnote, so the footnote is placed right after that display.
- PDF 452: the centred line "m₁ = n₁ = 1, …, m_q = n_q = q" inside the footnote is inline math,
  because a footnote cannot hold a display.
- Superscript "ten" (n′ten, nten, qten, q + 1ten) is written as math, `n'^{\text{ten}}`, because
  PreTeXt has no superscript in text.
- Titles: N. G. ("Neue Grundlagen …", a book, printed in „…“) is a `pubtitle`. This sets it in
  italics without the printed quotation marks. The quoted article titles are `articletitle`s,
  which keep their quotation marks.
- The gesperrt "Strassburg" in the closing line is `em`, following the Hilbert entry.
- Formula labels of N. G. ((A), (B), (L), (Π̄)) are written as printed, with XREF comments
  "not in this book". (Π̄) is a Π with a bar over it: `\overline{\Pi}`.

## Conventions to add

- Sans-serif capitals (Krazer's A_{μν}, B_{μν}): `\mathsf{A}`.
- ≷ (greater over less): `\gtrless`.
- A transformation tableau with an outer bar and inner rules:
  `\left|\begin{array}{c|c} α \amp β\\ \hline γ \amp δ \end{array}\right|`.
- A small 0 set over a letter (Krazer's σ̊, τ̊): `\overset{0}{\sigma}` (macro `\kzo`).
- Krazer's ε under Σ: `\varepsilon`.
- Krazer's macros `\kzch`, `\kzpp` expand to exactly the conventions' forms for the characteristic and the doubled parentheses.

## Not done

There was no HTML or PDF build, as the job says.
