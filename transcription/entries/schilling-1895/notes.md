# Notes: schilling-1895

Fritz Schilling, *Die geometrische Theorie der Schwarz'schen s-Function für complexe
Exponenten (Erste Abhandlung)*, printed pages 62–76, PDF 66–80. The entry starts at the top of
PDF 66. It ends on PDF 80 with "Göttingen, Anfang August 1894." and the rule below it. Klein's
article starts on PDF 81.

## What was done

- **Pass 1.** I read all 15 page images beside the OCR and wrote the manifest (`manifest.md`):
  divisions, displays, figures, notation.
- **Pass 2.** I wrote `source/entries/schilling-1895.ptx`. The prose comes from the OCR, checked
  against 300-dpi zooms of every paragraph. The mathematics comes from zooms, at 450–900 dpi
  where it is dense: the nested fractions and exponents on PDF 67, the fractions on PDF 70 and 78,
  the barred quantities on PDF 79, and every ≦/≧. I joined words hyphenated at line ends, since
  the entry prints all of them unhyphenated elsewhere. I cropped eleven figure pieces with
  `./scan crop` (`assets/schilling-1895-figure-1` … `-9`, `-10a`, `-10b`) and redrew none.
- **Pass 3.** `./scan validate` is clean, and every reference has its target.
- **Counts.** 17 displays (PDF 67: 7, PDF 70: 2, PDF 72: 2, PDF 74: 1, PDF 76: 1, PDF 77: 1,
  PDF 78: 2, PDF 79: 1), the same number as the page images. 4 sections, 3 theorems, 1 footnote,
  10 figures (Figure 10 holds subfigures 10a and 10b), 15 page comments.

## Structure decisions (for the reviewer)

- **Einleitung (PDF 66).** The PreTeXt schema allows no `title` in an `introduction`, so the
  centred heading "Einleitung." is kept only in a comment before the introduction. It does not
  show in the output.
- **Title footnote (PDF 66).** The footnote *) on "(Erste Abhandlung.*))" hangs on the first
  words of the Einleitung ("Die vorliegende Arbeit"), because PreTeXt allows no footnote in a
  title.
- **Shorttitle.** The title contains `<m>s</m>`. To silence the validator's warning I added a
  `shorttitle` with the same words and a plain s.
- **Theorems.** The two "Sätze" on PDF 70 ("Liegt der vierte Eckpunkt …", "Liegt aber c₂′ …")
  and the closing "Satz" on PDF 80 are each set in italics as a paragraph of their own, so they
  are `theorem` blocks. PreTeXt adds a heading the print does not have. The upright "(Fig. 2.)"
  at the end of the second Satz is inside the statement and so comes out italic. The italic
  statements that run on inside a paragraph (the Hülfssätze on PDF 68–69, the Satz on PDF 79,
  "Gilt es …" on PDF 69) are `em`.
- **Figures.** No figure has a caption beyond its "Fig. N." label, so `<caption/>` is empty and
  the build numbers them 1–10. Fig. 10a and 10b (PDF 77) are one figure with two subfigures. Each
  figure set beside a paragraph is moved to after that paragraph (Fig. 3: before it), with a
  comment. The crop of Fig. 8 (PDF 75) takes in the printed label "Fig. 8.", because that label
  stands level with the drawing's c₂′ label.
- **Numbered displays.** (1) on PDF 78 and (2) on PDF 79 are the article's run 1, 2, so both are
  `number="yes"`. Each is a braced three-line `aligned` in one `md`. "Ansatz 1" and "Ansatz 2" on
  PDF 79 are `xref`s with custom text "1" and "2".
- **References.** Every citation of the earlier paper „Beiträge …" (Math. Ann. 44, outside this
  book), whether § 2, §§ 21, 22, § 10, § 14, § 24 ff., § 12, § 22 or § 25, keeps its printed words
  and has an XREF comment marking it as outside the book. The full title on PDF 66 is
  `articletitle`; the short form „Beiträge" is `<q>`. "Annalen" and "Göttinger Nachrichten" are
  `pubtitle`. "in einer zweiten Arbeit" (PDF 80) is an `xref` to schilling-1895-2.

## Readings to check

- **PDF 69, line 5.** In e^{-π(ν″−μ′−λ″)} the μ seems to carry one prime; the same relation on
  PDF 68 has μ″. I kept μ′ as printed, with a comment. At 900 dpi the mark looks single, but the
  scan is near its limit there, so a reviewer should confirm it.
- **PDF 79, line 2.** `\bar{\lambda}_{0,} = \lambda_0' - 1`: the page prints a comma after the
  subscript 0 where a prime is expected. Kept as printed.
- **PDF 79.** "Anzatz" (once) beside "Ansatz" everywhere else. Checked on the zoom and kept as
  printed.
- **PDF 74.** ν′ = 0 + α + β: the first term is printed as the digit 0, not ν₀′. Kept.
- **ν, φ, ϱ.** ν follows the conventions (Schilling uses ν, PDF 71). φ is the open form,
  `\varphi`. ϱ follows the conventions, `\varrho`.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 70: a speck over the e of "des" in "der Axe des Reellen".
- PDF 72: a stray vertical mark in "den |Winkel".
- PDF 74: a stray mark in "brauchbares˅reducirtes".
- PDF 75: the r of "wir" in "drehen wir" is broken.
- PDF 80: the t of "Methoden" is broken.
- PDF 75: a speck after "es" in "ohne dass es auch". No comment; it is not punctuation.

## Looks wrong in the original (kept as printed)

- PDF 69: μ′ for μ″ (see above).
- PDF 79: \bar{\lambda}_{0,} (see above).
- PDF 79: "Anzatz".

## Unreadable

Nothing.

## Renumbered divisions

None. §§ 1–4 are sections 1–4.

## Conventions to add

- **≦ / ≧.** In Schilling every "less/greater or equal" sign is printed with two bars:
  `\leqq`, `\geqq` (PDF 67, 71, 74, 78, 79).
- **∢.** The angle sign (PDF 72, 74) is `\sphericalangle`.
- **Sans-serif substitutions.** Schilling prints the fundamental substitutions A, B, Γ in sans
  serif (PDF 67–70): `\mathsf{A}`, `\mathsf{B}`, and plain `\Gamma`. I avoided `\mathsf{\Gamma}`
  as a render risk under unicode-math. The plain Γ is upright already.
- **DV.** The cross ratio is written `DV(a_1 b_1 c_1 c_2')`, in plain math italic.
- **Letterspaced words.** Following reye-1895, the letterspaced place name "Göttingen" (PDF 80)
  is `em`. The letterspaced "Schwarz'schen" inside the italic title on PDF 66 is not marked;
  there is a comment.
- **Introduction headings.** "Einleitung." over an unnumbered introduction cannot be a title in
  PreTeXt and is kept in a comment. The book may want one rule for this.
