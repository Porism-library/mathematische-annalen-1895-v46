# Notes: baur-1895

## What was done

- Pass 1: read every page (PDF 35–65) with the OCR text; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/baur-1895.ptx` in full, from the heading on PDF 35 to
  "Darmstadt, Mai 1894." on PDF 65 (the next article, schilling-1895, starts on PDF 66). Prose
  from the OCR checked against the page; every formula read from zooms (300–800 dpi).
  Page comments `<!-- page N (PDF M) -->` at each printed page.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- No macros were added to `main.ptx`. No figures.

## Structure

- Introduction (PDF 35–36) and §§ 1–7 as sections `baur-1895-s1` … `-s7`.
- Equations (1)–(17) are `number="yes"`. **No (18) is printed** (PDF 40, from (17) to (19)),
  so from (19) on every printed label is a hand `\tag{}`.
- Repeated labels, hand-tagged without ids: (1), (35), (36) on PDF 53; (68), (56) on PDF 62.
  Hand labels (1₁), (1'), (1₁') on PDF 53–54.
- Two unheaded italic statements are `theorem`s (PDF 42, PDF 58). On PDF 58 the italics of the
  statement are broken by an upright "sie ist"; the whole sentence is kept inside the
  theorem (comment in the file).
- Remarks "I)", "II)" (PDF 52) are paragraphs with ids, cited by `xref`s; the two conditions
  "I.", "II." on PDF 55 are an `ol` with `marker="I."`.

## Renumbered divisions

None (the sections print § 1–§ 7 and PreTeXt numbers them 1–7).

## References

- "I" (with page, section or equation numbers, about 30 times) is the author's earlier paper
  in Math. Ann. 43, outside this book. One comment at the head of the file and one
  `XREF` comment at the first mention say so; the individual "(I, p. 517)" etc. carry no
  comment each. Also outside: "32ten Bande dieser Zeitschrift" (Math. Ann. 32), "D. W."
  (Dedekind–Weber, Journal für Mathematik 92), Riemann's Werke.
- **Page references "Seite 7", "Seite 16", "Seite 17"** (PDF 51, 59): the article itself
  begins on p. 31, so these are evidently the pages of the separate offprint (= journal
  pp. 37, 46, 47). Linked, with the printed words, to: the y₃ equation (PDF 41,
  `baur-1895-p37-y3`), the ỹ₃ cubic at the foot of PDF 41 (`baur-1895-p37-ty3`), the first
  paragraph of § 5 (PDF 50, `baur-1895-p46`) and equation (55) (PDF 51). Reviewer: check.
  "Seite 38" (PDF 45) is a journal page and links to the theorem on PDF 42.
- "§ 7" (footnote, PDF 35), "§ 6" (PDF 51), "§ 4" (PDF 57) link to the sections.

## Looks wrong in the original (kept as printed, zoomed to confirm)

- PDF 37: "und ε₃₃ berechnet sich" — Greek ε, evidently for e₃₃.
- PDF 37: in the e₂₃ display the second "=" is printed as a single dash (lower bar missing);
  written "=" with a comment (faint mark, meaning unchanged).
- PDF 38: last congruence ends "− k²s²D ≡ 0", where the line above has k²s²D² (as printed).
- PDF 39: (14) ends ω(x₀, y₀), not ω(x₀, y_{x₀}).
- PDF 45: (37) ends "= ω̄(x, ȳ)" with x unbarred; the first line of the display after
  "Bezeichnung)" has "𝔬̄x" with x unbarred (the next two lines have x̄).
- PDF 47: in table (45), the exponent of Δ̄₁ ends "+ 4β" with no prime visible (Δ̄₂ has 4β');
  the exponent of Δ̄₃ is printed δ with a small subscript that looks like 2 (δ₂'), while the
  text below uses δ₃'. Both kept as seen; the left and middle columns both define "h̄₂".
- PDF 51: "die Discriminante der Grundgleichung (7)" — the Grundgleichung is (1).
- PDF 51: "Function y₃'" (with a prime) at the head of the page.
- PDF 52: "ḡ₂(x)" unbarred in the transformed equation.
- PDF 53: (36) restated as F̄(y, x̄) = ȳ³ + f̄₂(x̄) y + …, y unbarred twice; F̄(ȳ₁, x̄₁) = … +
  f̄₂₁(x̄₁) y₁ + …, y₁ unbarred.
- PDF 55: first fraction x̄^{r₃}/D with D unbarred.
- PDF 56: "c(1 + xg)" with x, g unbarred (twice), and "−l̄ x^{…}" in the congruence with x
  unbarred.
- PDF 62: λ = (−y + y₄)/(x − 1) is labelled (56) (λ was defined in (55)); (68) is repeated as
  a label.
- PDF 64: "w_x = α₁ + δ₃ + ϰ₁ + 2(α₂ + β + ϰ₁)" — the second ϰ₁ (ϰ₂ on PDF 62).
- PDF 64: "mithin gemäss 1 (56)" — the digit 1, where PDF 62 has "Nach I, (56)".

## Faint marks (kept at the sensible reading, comment in the file)

- PDF 41: (21) "y|," — a stray vertical stroke by the comma.
- PDF 51: "3ıA₂" — a speck after the 3 in the ỹ₃ cubic.
- PDF 61: "Th(f₂; f₃)" — the separator looks like a semicolon; written as a comma.

## Uncertain readings for a reviewer (all tiny scripts, zoomed at 600–800 dpi)

- PDF 43: exponents of r𝔢 = Π 𝔞₂𝔟𝔞₁^{e₁}𝔞₁'^{e₂}𝔡₃^{e₃}𝔡₃'^{e₄}: read e₁ … e₄.
- PDF 47, footnote: last term "AB² · x^{r'}" — the exponent is an r with a prime-like mark.
- PDF 47: Δ̄₁ exponent "4β" (prime?) and Δ̄₃ exponent "δ₂'" (subscript 2 or 3?), above.
- PDF 55: subscripts r₂/r₃ in the exponents of the k̄ formulas, read as shown in the file
  (they agree with the surrounding text).
- PDF 58: subscript of dw_{r₃−1+τ} in (62), read r₃ (matches σ = 1, … r₃ − 1).
- PDF 54–55: the index of y_ν, x_ν, 𝔬_ν: rounded with a hooked left stroke, read as Greek ν
  (conventions v / ν).

## Judgments

- Footnote displays (PDF 44–45, 47) are set as inline `<m>` with a comment "displayed in the
  original": PreTeXt does not allow `md` inside `fn` (tested; validation refuses it).
- The footnote mark *) on PDF 35 stands inside the display after ω; the note is attached
  right after the display.
- The old multiplication sign after "const." (like ⋊⋉) is `\times`; "=|=" (PDF 56) is
  `\neq`; ≦/≧ are `\leqq`/`\geqq`; the ditto marks „ in the display on PDF 45 are `\text{,,}`.
- Superscript ordinal endings in prose ("43ten", "3ten", "4ter", "1ter", "2ten", "3te") are
  written run on, with a comment; PreTeXt has no superscript in text.
- Names set letterspaced (Riemann, Clebsch, Dedekind, Weber; "Darmstadt") are plain text with a
  comment, not `em`.
- "Theorie der algebraischen Functionen einer Veränderlichen" (printed in quotes) is an
  `articletitle`; "Journal(s) für Mathematik", "Math. Ann.", Riemann's "Theorie der Abel'schen
  Functionen" are `pubtitle`.
- The large parentheses in "besitzt (I, (50) ff.)" (PDF 50) are plain parentheses.
- Table (45) keeps its three columns with `\Bigm|` for the printed vertical rules.

## Conventions to add

- Ordinal superscripts in prose ("43ten", "4ter"): run on in the text, with a comment.
- Letterspaced (gesperrt) names: plain text, with a comment.
- Old multiplication sign ⋊⋉ after "const.": `\times`.
- Offprint page references ("Seite 7" in an article beginning on p. 31): link to the journal
  page they mean, printed words kept, comment.
