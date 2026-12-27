# Notes: netto-1895

Eugen Netto, "Ueber einen Lüroth-Gordan'schen Satz", printed pages 310-318 (PDF 314-322).
The whole article is transcribed, from its title (top of PDF 314) to the dateline
"Giessen, den 9. Februar 1895." (PDF 322). Below it on PDF 322 is only a closing rule, and the
next entry (jablonowski-1895) begins on PDF 323.

## What was done

- Pass 1: read every page image beside the OCR, and wrote `manifest.md`.
- Pass 2: wrote `source/entries/netto-1895.ptx`. The prose comes from the OCR, checked against
  300-dpi zooms paragraph by paragraph. Every formula was read from zooms, at 450-900 dpi
  where it was small.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays checked page by page against the scan: 4, 9, 9, 7, 8, 13, 8, 10, 5
  (PDF 314-322), 73 in all. The file has the same number.

## Structure and markup decisions

- The article has no divisions, so none is added. Two short centred rules split it into parts:
  one after the introductory paragraph (PDF 314), one before "Wir wollen nun annehmen" (PDF 321).
  Each is marked by a comment.
- Display labels: (1)-(17), with (E₁), (E₂) and (8a) in between, and (16) printed twice
  (PDF 320 and PDF 321). Every label is written by hand with `\tag`, as in weber-1895.
  References to them are `xref text="custom"`. The second (16) has the id `netto-1895-eq-16b`.
  "nach (16)" on PDF 320 points to the first (16), since the second has not yet been printed.
- Gordan's statement, quoted on PDF 314, contains a display, so the quotation marks are
  `<lq/>` and `<rq/>`, not `<q>`.
- There are two italic statements without a heading (PDF 321 "Man kann also, ...", and
  PDF 322 "Wenn also die Functionen ..."). Both are `theorem` blocks, by the standing rule.
  On PDF 321 the statement begins in the middle of the paragraph that ends "Damit ist die
  ausgesprochene Behauptung bewiesen."; that sentence closes the paragraph before the theorem.
- Spaced-out (gesperrt) names (Lüroth, Gordan, Euklid, Giessen) are `<em>`, following
  hilbert-1895.
- Two-line displays with one centred label ((5), (8), (13), the second (16), and (E₁), (E₂))
  are a single `mrow` holding `aligned` and a `\tag`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 315, scheme (E₁), second line: "f₂ = f₃Q₃ + f₃". f₄ is expected; (E₂) and PDF 319 have
  f₄ in this place.
- PDF 319, (15): both denominators inside the bracket are φ(x), where ψ(x′) is expected (as in
  (14)).
- PDF 319: in the display "Q_α(x, x′), f^{α+1}(x, x′)/ψ(x′)", the index α+1 is set raised, as a
  superscript. Kept as `f^{\alpha+1}`.
- PDF 320, Lüroth's example: the resultant is printed (γ₁² + γ₁ − γ₂²)² and Φ as
  (γ₁² + γ₁ − γ₂²)¹. Worked out from the printed g₁ and g₂, the relation is
  g₂² = g₁ − g₁², which has the opposite sign for γ₁. The signs are clear on the zoom, so they
  are kept as printed. A reviewer may want to compare this with Lüroth's paper.

## Judgments for a reviewer (with PDF pages)

- PDF 320: in Lüroth's example, the exponent in the numerator of g₂, x(x²+1), is tiny and
  blurred. It is read as 2, the same glyph as the x² in the denominator; 2 also agrees with
  g₂ = g₁·x/(x²+1). The denominators' exponents are a worn 4 (x⁴ + 3x² + 1).
- PDF 316-317: the index of c_ϰ, d_ϰ, e_ϰ is the ϰ-form kappa (`\varkappa`, per conventions).
  λ (c_λ) is a different glyph.
- PDF 321-322: the Fraktur 𝔤₁, 𝔤₂ (arbitrary values) are distinct from the italic g₁, g₂:
  `\mathfrak{g}`.
- φ is the curly form throughout: `\varphi`. ϖ on PDF 314: `\varpi`.

## Faint marks (kept at their sensible reading, each with a comment in the file)

- PDF 314: a speck between "rein" and "arithmetischen". Read as a space; the OCR had a hyphen.
- PDF 314 and throughout: broken n's print like u ("Aunalen", "rationaleu"). Read as n.
- PDF 320: a speck inside "f₁(x;·ξ)". Read as a semicolon, as printed; the next line has
  "f₂(x, ξ)" with a comma. Both are kept as printed.
- PDF 322: a speck after "liefert" at the line end. No punctuation was read there, since the
  sentence goes on ("Ψ(𝔤₁, 𝔤₂), und da ...").

## References outside the book

- Lüroth, Mathematische Annalen vol. 9, pp. 163-165, and Gordan, vol. 29, p. 318 (PDF 314):
  both are written as printed, each with an XREF comment saying it is not in this book.

## Renumbered divisions

None.

## Conventions to add

- Gordan's statement contains a display, so its quotation marks are `<lq/>`/`<rq/>`, because
  `<q>` cannot hold a display.
- Spaced-out (gesperrt) proper names are written as `<em>`. This follows hilbert-1895, and the
  book should settle it once.
- In articles with irregular labels (lettered, suffixed or repeated), every display label is
  written by hand with `\tag`.

## Not done

- No HTML or PDF build was made, as the job asks; the worker and the reviewer do those. No
  macros were added to `main.ptx`, and there are no figures.
