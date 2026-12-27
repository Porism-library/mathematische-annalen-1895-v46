# Notes: cantor-1895

Georg Cantor, *Beiträge zur Begründung der transfiniten Mengenlehre* (Erster Artikel),
printed pages 481–512, PDF 485–516. The whole of PDF 516 belongs to the article (it ends
with "Halle, März 1895."); stackel-1895 begins on PDF 517.

## What was done

- Pass 1: read the OCR (`./scan pagetext`) and every page image; manifest in `manifest.md`.
- Pass 2: transcribed §§ 1–11 into `source/entries/cantor-1895.ptx`. Prose comes from the OCR,
  checked against the page images. The mathematics was read from zooms of every display
  and of every dense inline passage. Page comments `<!-- page N (PDF M) -->` stand at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays counted page by page against the scan: the counts agree on all 32 pages
  (156 displays in all, numbered and unnumbered; a display of several rows counts once).
- No macros were added to `main.ptx`. No figures. One footnote.
- Page images 494, 496 and 500–516 are not at the scale the image viewer shows. Their
  zoom boxes were worked out from `./scan lines` (points × 150/72).

## Renumbered divisions

None. The §§ 1–11 are PreTeXt sections 1–11.

## Conventions used (from conventions.md)

- κ is `\varkappa` (§ 5 Satz F, G; § 6; § 11 r_{κ_ν}). ν is `\nu` throughout. ℵ is `\aleph_0` etc.
- **≺ / ≻ (not settled in conventions; flagged as asked).** Every order sign was read on a zoom.
  Curved arms (`\prec`, `\succ`) appear only between elements of an ordered set, from § 7
  on: PDF 500 (7)(1); PDF 501 r_ν≺r_{ν+1}; PDF 503 e_ν≺, f_ν≺; PDF 504 e_{ν'}≺, f_{ν'}≺;
  PDF 506 e_ν≺; PDF 508 (2); PDF 512 (1), (2), a≺a′, a′≺a, b≻b′, b′≻b; PDF 513 all
  six; PDF 514 x≺x′; PDF 516 s_{λ_ν}≺m₀, s≺s_{λ_ν}, s≺m₀, s≻m₀, m₀≺m₀′.
  Straight `<`, `>`: cardinals in § 2, § 5, § 6 (ℵ₀ > μ, ℵ₀ < 𝔞), PDF 492, 498,
  508 (">0 und <1"), 511 (a<b, ν>1), 514 (x<x′ in (1)), and on PDF 516 r<x₀,
  r<r_{κ_ν}, r>x₀, x₀<x₀′. In § 11 (1) on PDF 514 both kinds stand in one line, which
  confirms the distinction.

## Conventions to add

- **Cardinal and type bars:** double overline for a cardinal number, `\overline{\overline{M}}`,
  and single for an order type, `\overline{M}`. Over a subscripted letter the bar covers the
  letter only: `\overline{\overline{E}}_\nu`, `\overline{\overline{P}}_1`. Over a compound
  the bar covers what the page covers: `(\overline{\overline{M, N}})` with the parentheses
  outside (PDF 489, 491, 506), but `\overline{\overline{(\{s_\nu\}, X)}}` and
  `\overline{\overline{(1, 2, 3, \ldots \mu)}}` with them inside (PDF 492, 497, 498).
- **Cantor's Fraktur cardinals** 𝔞, 𝔟, 𝔠, 𝔬: `\mathfrak{a}` etc.
- **Equivalence** (a curled tilde ∾-like): `\sim`. **Similarity** (a tilde over a short bar,
  PDF 501 ff.): `\simeq`.
- **≧ / ≦** (double-barred, PDF 492, 513, 514, 516): written `\geq`, `\leq` (the same meaning, plain rendering).
- **Product signs:** a low period where the page has one, `M \,.\, N` and `\mathfrak{a} \,.\, \mathfrak{b}`;
  `\cdot` where the page has a centred dot. The page mixes the two (ℵ₀·ℵ₀, α·β, but
  2 . ω), and the transcription follows the page.
- **Inverse type** *M, *ω: `{}^*M`.
- **Superscript ordinal endings** in text ("84ten", "84sten", PDF 492, 499) are written in line,
  with a comment. PreTeXt has no superscript in text.
- **Spaced type (Sperrsatz)** for names (Veronese, Fontenelle, Killing, Halle) and for "Beweis"
  is typography. Names are set plain with a comment. "Beweis" becomes the `proof` element.

## Judgments for the reviewer

1. **Sätze as blocks.** Lettered Sätze (§ 2 A–E, § 5 A–G, § 6 A–D, § 10 A–G) are `theorem`
   with the letter as `title`. The unlettered Sätze on PDF 487, 508, 515 are untitled
   `theorem`. The four quoted consequences on PDF 511 are `corollary` (the text calls them
   consequences of the Satz just proved; `theorem` would do as well). The italic
   definitions and statements that run in the prose (e.g. (5), (6) of § 1) stay `em` in paragraphs.
2. **Quotation marks around Sätze.** The printed „…“ around each Satz are kept, as `<q>`,
   or as `<lq/>…<rq/>` where a display falls inside the quotation (§ 5 A, G; § 9 Satz). In
   § 5 G and the § 9 Satz the closing mark is printed at the end of the last display, and
   here it follows the display (PDF 496, 508).
3. **Proofs.** "Beweis von D." etc. (PDF 494–495) are standalone `proof` elements with `ref`
   to the Satz. PreTeXt prints "Beweis (D)" instead of "Beweis von D.". The proof of (8) in § 6
   (PDF 498) is a standalone `proof` without `ref`.
4. **Small type.** § 2 from "Erst später" to the end (PDF 488), and the end of § 4 from
   "Wie inhaltreich" (all of PDF 492), are in small type. This is marked by comments only.
5. **Epigraphs** are a Latin `blockquote` in the chapter's `introduction` (PDF 485). The
   schema refused `epigraph` both in the chapter and in the introduction.
6. **Lists.** The conditions 1) 2) of § 2 (PDF 487), the 1) 2) of § 8 (PDF 506) and the
   three conditions of the § 9 Satz (PDF 508) are `ol marker="1)"`. The conditions on
   PDF 513 contain displays, so they are paragraphs that begin "1)", "2)".
7. **Speck on PDF 506**, line 1: a dot above the similarity sign in (M, N) ≃ (M′, N′).
   It is read as plain ≃, with a comment.
8. **Reader's pencil** "2?" above "§ 3" in the first line of PDF 497: not transcribed (comment).
9. **Horizontal rule** after "w. z. b. w." on PDF 510: not transcribed (comment).
10. **The letter X** in § 11 is upright, and in § 4 bold italic: typography, so `X` throughout.
11. **Title.** The title element keeps "(Erster Artikel)" as job.yml gives it. The page sets
    it under the byline.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 494, last line: "dann ist *E* entweder E_{ν−1}", with no prime on E (600 dpi). E′ is meant.
- PDF 505: "Géometrie de L'Infini", with one accent.
- PDF 514: § 11 labels both "X ≺ …" and "X̄ = θ" as (1). The next label is (2). Both are
  `\tag{1}`, with different ids.
- PDF 514: ‚insichdichte Menge.“ opens with a single quotation mark and closes with a double one.
  It is set as `<sq>`, with a comment.
- PDF 516: "welch ein M" stands for "welche in M".

## External references (outside the book)

Crelle's Journal Bd. 84, pag. 242 (PDF 492, 499); Crelle's Journal Bd. 77, pag. 258
(PDF 511); Math. Annalen Bd. XXI (PDF 500). Each has an `XREF ... outside this book`
comment. The cross-references inside the entry (§§, formula labels, lettered Sätze) are
`xref` with `text="custom"`.

## Nothing unreadable.
