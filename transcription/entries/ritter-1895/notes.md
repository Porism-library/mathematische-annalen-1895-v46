# Notes: ritter-1895

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md) and `transcription/conventions.md`.
- Pass 1: manifest in `manifest.md` (divisions, statements, figures, footnotes, notation).
- Pass 2: transcribed PDF 204-252 into `source/entries/ritter-1895.ptx`. The prose comes from the
  OCR text layer, checked against the page images. Every display and inline formula was read
  from zooms (300 dpi, and 600 dpi wherever a sign, prime, subscript or exponent was in doubt).
  Page comments mark every printed page from 200 to 248.
- Three figures cropped with `./scan crop` (PDF 238, 239, 242) as `assets/ritter-1895-figure-1..3`.
  They are unnumbered and uncaptioned in print, so they have an empty `caption`, plus a
  `description`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure and markup decisions (for the reviewer)

- Title: kept as the job gives it ("... Fundamentalbereichs. Theil II"). The heading
  "Allgemeine Fundamentalbereiche." is the chapter's `introduction` paragraph (PDF 204).
- §§ 1-12 are sections numbered as printed. No division is renumbered.
- The article numbers no equations. Displays are unnumbered. Three displays get an `xml:id` only
  so that the printed page references can point at them: "Seite 207" / "S. 207"
  (PDF 225, 231) → `ritter-1895-eq-integral-s207`; "S. 211" (PDF 220) →
  `ritter-1895-eq-reihe-s211`; "der vorigen Seite" (PDF 242) → `ritter-1895-eq-delta-s237`.
- Italic unheaded statements are `theorem` (the standing rule). "Ich behaupte, dass ..." (PDF 218)
  is a `claim`. The two theorems labelled "2)" in § 5 and "1)", "2)" in § 7 carry the label as
  their `title`. Two statements set upright but introduced as "den Satz hat:" / "Resultat
  mittheilen:" (PDF 235, 242) are also marked up as `theorem`. Please check that this is acceptable.
- PDF 243: only the first clause of the paragraph "In der Umgebung der Abschnürungsstelle
  jedoch ..." is italic. It is kept as `em` inside an ordinary paragraph, not as a theorem.
- Footnote *) on PDF 221 has its mark inside a display (after g₂). PreTeXt allows no `fn` in
  mathematics, so the footnote is hung right after that display, with a comment.
- The Inhaltsverzeichniss (PDF 252) is a `paragraphs` holding a `tabular`. Its printed page
  numbers are `xref`s to the sections. The Berichtigung is a second titled `paragraphs`. Both
  close § 12, because a chapter of this book has no unnumbered division after its sections.
- Spaced-out (gesperrt) personal names (Klein, Schwarz, Neumann, Poincaré, Castelnuovo) and the
  spaced place name "Göttingen" in the date line are written plain, as in weber-1895 and
  klein-1895 (hurwitz-1895 uses `em`; the book has no rule).
- References to Theil I (Math. Ann. Bd. 45: S. 491-512, 505, 529, 535, § 19, Satz 6 S. 476/77)
  carry `<!-- XREF: Theil I (Math. Ann. Bd. 45), ..., not in this book -->`.

## Glyph readings

- Γ (Green's function) is printed as an upright sans-serif capital and written `\Gamma`. The
  auxiliary function Z (PDF 207 ff.) is a sans-serif capital, written `\mathsf{Z}`. On PDF 220 one
  Z ("indem man Z = ζ − ξ setzt") is an ordinary italic Z, kept as `Z`. The upright sans M of
  PDF 241 and 248 (bound for Γ) is written `\mathsf{M}`, to keep it distinct from the italic M on
  the same lines.
- ζ, ξ and η are kept distinct as the page prints them. ε is the curly form, `\varepsilon`; rho is
  the open ϱ.
- PDF 240 (second line of the Γ series): the coefficient looks like α₃ rather than a₃. The text
  names a₁, a₂, a₃, so it is written a₃, with a comment. **Reviewer: please check (PDF 240).**
- PDF 220, the bound "ε · g^{λ₁/(λ₁²+λ₂²) − 1} · g": the base of the power looks like an italic g,
  where the parallel bounds have ϱ. It is kept as g, with a comment. A speck stands above the ε.
  **Reviewer: please check (PDF 220).**
- PDF 235, first A_λ line: "α_μ α_ν" (Greek α) where the second line has "a_μ α_ν". Read at
  600 dpi; kept as printed.
- PDF 239: the argument of δ in "|δ(ξ)| < M/2π ∫ ..." reads ξ at 600 dpi. Kept.

## What looks wrong in the original (kept as printed; each confirmed on a zoom)

- PDF 208: "Ich setze dann, wenn λ = 1 ist: ... wenn λ ≧ 1 ist". From the context the first
  case is probably λ = 0.
- PDF 210, second line of the sum: "∂Γ/∂π_ξ" (π for n) in the first denominator.
- PDF 211, last paragraph: "∂G/∂n_ξ + ∂G/∂n_ξ · ds'/ds": the second n is unprimed.
- PDF 212: "ein in s₁ holomorphes Potential u₃" (lowercase s₁; the parallel steps have S₁, S₂).
- PDF 214: "ds_ξ das entsprechende Randelement an der Stelle ξ'" (no prime on ds).
- PDF 216: "3c₂Z²" in the bound |c₁ + 2c₂Z + 3c₂Z² + ...| < g₁ (3c₃Z² elsewhere).
- PDF 217: "ξ − ξ = εp/(1 − εq)" (no prime on the first ξ; § 1 has 1 + εq).
- PDF 221: "G₁'(ξ)" in the first bound; "ds'_ξ/∂s_ξ" in the final statement of § 6.
- PDF 223: "a₂r² cos φ" (not cos 2φ) in the expansion of Γ.
- PDF 227: case 1), the numerator of the third fraction is λ₁ without a prime.
- PDF 242: "eine mit σ stetig verschwindende Grösse" (σ, where ε might be meant).
- PDF 245: "∂δ(ξ)/∂n_ζ" and the lower index "ζξ₀" of Γ in the integral for δ(ζ).
- PDF 246: "2c₁⁺" in the numerator of a_ν (subscript 1 for ν). A stray mark follows c_ν⁻ in a_{−ν}.
- PDF 248: "(c₀⁻ + c₀⁺)" in the second line, where the first line has c₀⁺ − c₀⁻.
- PDF 249: "den Punkt ξ ... den Punkt ξ" in the statement (ζ₀ might be meant).
- PDF 250: "ausden" (no space) and "beid n" (a letter missing). The page prints both. They are
  written "aus den" and "beiden", with a comment.
- PDF 206: in T'T⁻¹ the first row's first entry ends with a comma and the second row's does not.
  Kept, with a comment.

## Faint marks (kept at the sensible reading, commented, no question)

- PDF 213: blot on the e of "denke". PDF 234: a stray vertical stroke after λ in the second row
  of the large brace. PDF 249: a raised speck after "zusammenrücken". PDF 241: the denominator λ of
  the first sine's argument is broken. PDF 224, 226: the subscripts of λ in tiny exponents are at
  the limit of the scan, so they are read as λ₁, λ₂ like the surrounding bounds.

## Conventions to add

- Spaced-out personal names and place names: written plain (not `em`). The book has entries both
  ways (hurwitz-1895 uses `em`), so a rule is needed.
- A sans-serif capital used as a separate symbol (Ritter's Z, M; Γ printed sans-serif): `\mathsf{Z}`,
  `\mathsf{M}`; an upright sans Γ is plain `\Gamma`.
- The tangent function printed "tg": `\operatorname{tg}`.

## Renumbered divisions

None.

## Not done here

HTML and PDF builds (the worker's and reviewer's job). Watch the wide displays on PDF 210, 218,
226, 234, 247, which may overflow in the PDF.
