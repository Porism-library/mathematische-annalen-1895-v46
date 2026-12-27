# Notes: taber-1895

Henry Taber, "On the Automorphic Linear Transformation of an Alternate Bilinear Form",
printed pages 561-583, PDF 565-587. File: `source/entries/taber-1895.ptx`.

## What was done

- Pass 1: I read every page image alongside the OCR (`./scan pagetext`) and wrote the manifest (`manifest.md`).
- Pass 2: I took the prose from the OCR, checked line by line against the page images, and read the mathematics from 300-dpi zooms, using 600-dpi zooms for doubtful accents, primes and exponents. Each printed page has a page comment and each § has an `Original` comment. Footnote displays are written as `<m>\displaystyle ...</m>` with an "Original: a display" comment, because `fn` cannot hold `md`. This follows picard-1895-2. Where a footnote mark is printed at the end of a display, the `fn` follows the display, with a comment.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- I added no macros to `main.ptx`.

## Judgments for the reviewer

1. **Υ (Upsilon), not Y** (PDF 565 ff.). The arbitrary symmetric matrix is printed as an italic capital whose arms curl outward, unlike a Latin Y. I read it as `\Upsilon` throughout, including Υ_ϱ, Υ_0, Υ_1, Υ_0′ and Υ_1′. On PDF 583 ("in consequence of which Y is symmetric") the letter is printed as an upright roman Y; it is the same matrix, so it is written `\Upsilon`, with a comment.
2. **Cayley's bracket** (PDF 569 ff.). A small ")(" between Ω and the x's, and between the x's and the y's, is written `\between` (≬).
3. **Transverse breve**. A wide breve over a parenthesised group, (φ+ψ), (φψ), (e^Θ) and (Ω⁻¹Υ), is written `\breve{(...)}`, which renders as a small breve over the group. On PDF 568, line 1, a second breve over the parenthesis, `\breve{(\breve{\varphi})}`.
4. **Summation index set at the upper right of Σ** (PDF 568, 569, 572, 579) is written `\sum_{1}^{2n}{}^{i}`.
5. **The italic summary on PDF 585**, run on after "These results may be summarized as follows.", is marked up as a `theorem` (taber-1895-theorem-summary), and its introductory sentence is a paragraph of its own. The four "following theorem" statements (PDF 576, 577-578, 579, 587) are also `theorem`s. PreTeXt adds headings the original does not print.
6. **"see note p. 2"** (footnote, PDF 565) means the article's own second page, printed 562 (PDF 566), whose footnote *) is about Frobenius. It is written as an `xref` to taber-1895-fn-3 with the custom text "p. 2".
7. **Supplied broken marks** (do not change the meaning):
   - PDF 572: in `1 = Φ_0 + Φ_1 + Φ_2 + ⋯ + Φ_i`, the last subscript is broken (only a speck remains). I supplied i.
   - PDF 587: in the theorem's form, the last x is printed with subscript "2" (the n is lost). I supplied 2n.
   - PDF 567: (g1)_{r's}, damaged; read rs.
   - PDF 565: "the" (worn h, looks like "tbe"). PDF 568: the faint second g in "ğ = g". PDF 576: a stray mark before "that". PDF 577: the doubled closing bar of |Ω⁻¹(φ−gΩ)|, read as single.
8. **Displays broken to fit** (typographic): F_r(z) on PDF 572, and the syzygy's second line on PDF 574, are each split over two `mrow`s.

## Looks wrong in the original (kept as printed, each zoomed)

- PDF 566 "congrediant", but "cogrediant" elsewhere; PDF 576 theorem "cogredient".
- PDF 567 `φ(ψ+χ) = (φψ) + (φψ)`: the second term would be expected to be (φχ).
- PDF 568 "Contes Rendus", "tranverse", "substition"; PDF 567 "substancially" (also PDF 571).
- PDF 569 "symmetris"; "y_2, . . , y_{2n}" with two dots.
- PDF 565 vs 570: Cayley's expression is (Ω−Υ)⁻¹(Ω+Υ) in § 1 but φ = (Ω+Υ)⁻¹(Ω−Υ) in § 2.
- PDF 572 `(φ − g^r)^{p_r−1}`, with r raised, in the last line of the expansion of f(φ⁻¹).
- PDF 573 "subtitution".
- PDF 575 `(Ω²+Ω)⁻¹(Φ − 1)`: Φ where Ω would be expected.
- PDF 576 theorem: `Υ_0 = [Ω+1) − 2F(φ)] ...`, with mismatched brackets.
- PDF 577: in the first F(z), the first exponent is p (unprimed; 600 dpi), the rest p′. `Υ_1′ = Ω[(1−ψ)+2ψF(ψ)][(1+ψ)−2ψF(ψ)],` has no exponent −1. In `φ = (Ω+Υ_0′)⁻¹(Ω−Υ_0′)(Ω+Υ_1′)(Ω−Υ_1′)` the third factor has no −1. In the theorem, "the root of the equation" and g′_N with subscript N (not N′).
- PDF 578: `ω⁻¹φω · Ω′ · ωφω⁻¹ = Ω′` and `φΩφ = Ω`, with no breve on the first φ (600 dpi).
- PDF 583 "solution of the equation" (singular), "Proceedings as before", "infinately" (several times).
- PDF 584 `= ψ^m` where ψ^{2m+1} would be expected; `ψΩψ = ...` with no breve on the first ψ (600 dpi).
- PDF 585 "exists is the case"; "preceeding".
- PDF 586: `ψ = Ωψ⁻¹Ω⁻¹` with no breve on the left ψ (600 dpi); "ψ̆ und ψ⁻¹" (German "und"); "the substitutions ψ and ψ⁻¹ are equivalent" with no breve; footnote "Circularo, vol 3".

## Conventions to add

- Cayley's bracket ")(" in (Ω ≬ x_1, … ≬ y_1, …): `\between`.
- Transverse/conjugate breve: `\breve{...}`, and `\breve{(...)}` for a wide breve over a group.
- A summation index printed at the upper right of Σ: `\sum_{a}^{b}{}^{i}`.
- Taber's Υ with curled arms: `\Upsilon`.

## Renumbered divisions

None. The §§ 1–8 keep their numbers as sections 1–8 (`taber-1895-s1` … `taber-1895-s8`). References to them ("as in § 2", "In § 3", "by § 5", "in § 1") are `xref`s with custom text.

## Counts

8 sections, 5 theorems, 20 footnotes, no figures, no numbered equations.
