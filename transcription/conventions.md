# Transcription conventions: Mathematische Annalen, Volume 46

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/mathematische-annalen-1895-v46-glyphs.png`.

## Glyphs

- **κ / x**: Greek kappa is printed in the ϰ form: small, x-height, its arms curl at the ends with no long crossing diagonals. Italic x has two straight crossing strokes. Cantor uses κ for finite cardinals in Reihen ({κ}, κ₁). Write: `\varkappa, x`. (see PDF 496, 605)
- **v / ν**: Italic v is narrow and comes to a point at the bottom. Greek ν is rounder, with a hooked left stroke and a curved base. Pochhammer uses Latin v as a variable beside Greek σ, ϱ; Cantor and Schilling use ν. Write: `v, \nu`. (see PDF 605, 496, 71)
- **a / α**: Italic a has a closed bowl and a short upright stem with a tail. α is a rounded open loop that crosses into a short tail at the right, with no stem; it is slightly wider and lower. Write: `a, \alpha`. (see PDF 447)
- **o / σ, p / ϱ**: σ is a round o with a flat tail at the upper right; italic o has none. Rho is the open-tailed ϱ (round bowl with a curved descender), unlike italic p, which has a straight descender and serif. Write: `\sigma, \varrho`. (see PDF 605)
- **w / ω**: ω is two rounded bowls with no serifs at the top. Italic w (Réthy's w-plane) has pointed vertices and serifed tops. Write: `\omega, w`. (see PDF 514)
- **< / ≺**: Cantor's order sign has concave, curved arms and is set wider (≺, ≻). The ordinary < has straight arms. Write \prec / \succ only for Cantor's Rangordnung (from § 7 on, PDF 500 ff.); elsewhere < >. Write: `<, \prec, \succ`. (see PDF 496, 500) The two signs cannot be told apart by shape in the scan; the choice rests on the text: § 7 introduces the order relation as a sign of its own. (Settled 2026-12-30 from the list of open questions.)
- **ℵ**: Cantor's Alef: a Hebrew letter, always with subscript 0 here. Write: `\aleph_0`. (see PDF 496)
- **𝔊 (Fraktur)**: Hölder's group of the modular equation is a Fraktur G with long subscripts. His other groups are italic G, H, K (PDF 325) or upright Δ, Γ (PDF 349). Write: `\mathfrak{G}_{p(p^2-1)}`. (see PDF 352)
- **Schröder's subsumption ⋹**: An ∈-shape whose middle horizontal stroke runs through it and out to the left (rendered U+22F9); the negated form has a slash through it. It is not ≤ or ⊆. Define one macro for the book, \subsumed, as \mathrel{\isinE} (renders ⋹), with \not\subsumed for the negation. Write: `\subsumed`. (see PDF 149)
- **Krazer's ϑ and (( ))**: Theta is the curly ϑ. Its argument is set in doubled round parentheses, distinct from single ones, with the characteristic as a two-row bracket in front. Write: `\vartheta\begin{bmatrix} g\\ h\end{bmatrix}(\!(u)\!)_a`. (see PDF 447)
- **≧ / ≦**: Where an article prints the angle with two full bars (Cantor's does), write `\geqq, \leqq`. (see PDF 492) (Settled 2026-12-30 from the list of open questions.)

## Corrected misprints

- An apparent misprint is corrected in the text, with a footnote at the spot (`xml:id="…-corrected-k"`,
  shown as "corrected") that gives what the original prints (the library's transcription policy). This is
  done only where the page is clear, only one correction works, the surrounding text or mathematics forces
  it and nothing else has to change, and only when a second reviewer who is not shown the correction
  arrives at it too.
- Everything else stays as printed, with a comment: unusual or inconsistent notation, old spelling, slips
  of punctuation, and anything that may be an error of the author's mathematics rather than of the printing.
