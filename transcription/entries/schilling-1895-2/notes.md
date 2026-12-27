# Notes: schilling-1895-2

Fritz Schilling, *Die geometrische Theorie der Schwarz'schen s-Function für complexe
Exponenten (Zweite Abhandlung)*, printed pp. 529–538, PDF 533–542. Whole entry
transcribed, from its heading (PDF 533) to the date line "Göttingen, Anfang Januar 1895."
(PDF 542). The next entry (hoyer-1895) starts on PDF 543.

## What was done

- Pass 1: read all ten pages against the OCR; manifest in `manifest.md`.
- Pass 2: prose from the OCR, corrected against the page images (OCR errors such as
  "eonstruiren", "sichelförnigen", "Kreisbegen", "Exponenteniripel", "Becken", "besitst",
  "ganezahlig", "Beitrüge", "Abünderung", "ihmen", "weun", "solehe", "Speeialfalles",
  "insbesoudere", "geomelrisch" are the OCR's, not the page's). Mathematics read from
  300/600-dpi zooms. Line-end hyphens joined (every such word appears unhyphenated
  elsewhere in the entry, or is an ordinary compound).
- Figures cropped, not redrawn: `schilling-1895-2-figure-1`, `-2`, `-3a` … `-3e`, `-4`.
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- Opening paragraph → chapter `introduction`.
- § 5, § 6, § 7 → sections `schilling-1895-2-art-5`, `-art-6`, `-art-7`.
- "Schlussbemerkung." (unnumbered, centred, PDF 542) → a titled `paragraphs`
  (`schilling-1895-2-schluss`) closing § 7, because a chapter's `conclusion` takes no
  `title`. The date line is its last paragraph.
- Two unheaded italic statements set as paragraphs of their own → `theorem`:
  PDF 538 "Für jede beliebige Auswahl …" (the text calls it "dem Satze") and PDF 542
  "Die Gesammtheit aller …" (called "das … Resultat"). PreTeXt prints a heading the page lacks.
- **Judgment (PDF 538, 539):** the italic criterion "Ist λ − μ ± ν = 2n + 1, … identischen
  Charakter" and "Ist dagegen … parabolischen Charakter", and the italic sentence "Sind daher
  nur 2 Exponenten ganzzahlig, …" (which the text calls "diesem Satze") are kept as `<em>`
  inside their paragraphs, not as theorems. On the page they run straight into roman text
  ("d. h. …") in the same paragraph, so a block would split the printed paragraphs. A
  reviewer may prefer theorems here.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| § 5 | 1 | schilling-1895-2-art-5 |
| § 6 | 2 | schilling-1895-2-art-6 |
| § 7 | 3 | schilling-1895-2-art-7 |

The numbering continues Schilling I (schilling-1895, §§ 1–4). The ids follow the
`<entry>-art-<n>` pattern that the house XSL shows as "§ n" when
`porism.section-number = printed`. Every reference to these sections in the entry is an
`xref` with `text="custom"` and the printed "§ 5", "§ 6", "§ 7".

## Cross-references

- "Annalen Bd. 46, pag. 62ff." → `xref` to `schilling-1895` (the whole first article).
- "§ 4 daselbst", "§ 2 des ersten Theiles", "Hülfssatze in § 1" → `<!-- XREF: schilling-1895, § N -->`.
- Winston, "diesen Annalen Bd. 46, pag. 159–160" (PDF 541 footnote) → `xref` to
  `winston-1895` (the whole article is those two pages).
- "Beiträge" §§ 12, 16, 17, 26: Schilling's earlier paper. I take it to be his *Beiträge
  zur geometrischen Theorie der Schwarz'schen s-Function* in Math. Ann. 44, not in this
  book ("probably" in the comments). Left as plain text, as the page prints it (roman, a
  short title).
- Math. Ann. Bd. 44 pag. 176 ff. (PDF 534 footnote) and Klein's Selbstreferat Ann. Bd. 45
  pag. 151 (PDF 539 footnote): outside the book.

## Differences from the original forced by PreTeXt

- **PDF 541, footnote:** the two formulas "(α′+β′+γ′) + (α″+β″+γ″) = 1" and
  "(α′+β′+γ′) − (α″+β″+γ″) = (λ₀ ± p) + (μ₀ ± q) + (ν₀ ± r)." are displays on the page.
  PreTeXt's schema allows no `md` in `fn` (validation refused it), so they are inline `m`,
  with a comment. This breaks the standing rule that displays are `md`. A reviewer may want
  to settle it in the conventions.
- **PDF 537, Fig. 3:** the page sets a), b) in one row, c) alone in the middle, and d), e)
  below. PreTeXt allows no one-panel `sidebyside` in a `sbsgroup`, so c), d), e) share the
  second row. Each panel is a subfigure with its printed exponents as its caption.
- **Title:** the italic *s* of "s-Function" is plain in the chapter title. A title with `m`
  needs a `shorttitle`, which validation warns about. In the body it is `<m>s</m>`.
- **Theorems:** see above.

## Display count

PDF 533: 1 (`md`); PDF 534: 1 (`md`); PDF 541: 2, in the footnote (inline, see above). No
other page has a display.

## What looks wrong in the original (kept as printed)

- **PDF 539:** "(für (μ′ > ν′) genügen". The opening parenthesis is doubled. Confirmed at 300 dpi.
- **PDF 538:** the criterion has "für μ′ ≧ ν′", where PDF 537, 539 and 542 have "μ′ > ν′".
  Confirmed on a zoom, and kept as printed.

## Faint or broken marks (sensible reading kept, with a comment)

- **PDF 535, the word "welches":** the page shows "welchcs" (italic e without its bar,
  600 dpi). Transcribed "welches".
- **PDF 535, "Ecke c₂′":** a line of Fig. 2 crosses the c, and the OCR reads it as "4,".
  Read as c₂′ at 600 dpi. It is the image of c₁ under A, as the construction requires.
- **PDF 537, "(Fig. 3c, d, e)":** the last letter's bar is faint. Read as e.

## Glyph decisions

- ν (Greek) throughout, per conventions ("Schilling uses ν"). On PDF 534 "λ, μ, ν
  entsprechend" the ν is lighter than elsewhere, but it has the same shape.
- **Substitutions A, B, Γ:** sans-serif capitals on the page → `\mathsf{A}`, `\mathsf{B}`,
  `\Gamma` (a Greek capital is upright already). "ABΓ = 1" → `\mathsf{A}\mathsf{B}\Gamma = 1`.
- **Lines of the kernel:** printed in bold, "I, II, III" (PDF 538) and "1, 2, 3"
  (PDF 540) → `\mathbf{…}`.
- ≧ (PDF 534 "ν′ ≧ μ′", PDF 538 "μ′ ≧ ν′") → `\geqq`; > and < read on zooms each time.
- The primes stand after the subscript zero (μ₀″) → `\mu_0''`.
- Apostrophes ("Schwarz'schen", "Riemann's") are typed as plain apostrophes.

## Gesperrt (letterspaced) text

- **PDF 541:** "positiven" and "negativen" are letterspaced inside an italic sentence.
  PreTeXt cannot nest `em`, so the italic is split into separate `em` runs around these
  words, with a comment. The letterspacing itself is not shown.
- "Schwarz'schen" in the title and "Göttingen" in the date line are letterspaced:
  typography, plain (as beke-1895 did with letterspaced names).

## Conventions to add

- Substitution letters set in sans-serif capitals (Schilling): `\mathsf{A}`, `\mathsf{B}`,
  with Greek Γ plain `\Gamma`.
- Displays inside a footnote: PreTeXt allows no `md` in `fn`; inline `m` with a comment
  (or whatever the reviewers prefer).
- An unnumbered closing division of an article ("Schlussbemerkung") → titled `paragraphs`
  at the end of the last section.

## Unreadable

None.
