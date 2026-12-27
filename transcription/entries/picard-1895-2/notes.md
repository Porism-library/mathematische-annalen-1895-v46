# Notes: picard-1895-2

Picard, *Sur les points singuliers des équations différentielles du premier ordre*,
printed pp. 521–528, PDF 525–532. In French. The entry starts at the article's heading
on PDF 525 and ends with the dateline on PDF 532 (the rest of that page is blank; the next
entry, schilling-1895-2, begins on PDF 533).

## What was done

- Pass 1: read all eight pages with the OCR text beside them. Manifest in `manifest.md`.
- Pass 2: prose taken from the OCR and checked against zooms of every paragraph. The OCR
  was poor (é as "&", ö for é, "c" as "e"). Every display and every inline formula read from
  300–600 dpi zooms. The figure was cropped (`assets/picard-1895-2-figure-1.pdf/.svg`).
- Pass 3: `./scan validate` is clean and every reference has a target.
- Displays per page, file against scan: 525: 2/2; 526: 3/3; 527: 5/5; 528: 5/5; 529: 2 in
  the footnote, written inline (see Judgments); 530: 1/1; 531: 3/3; 532: 0.

## Structure

- The numbered articles are `paragraphs` titled with the printed number, as weber-1895 does.
  No division is renumbered: the titles keep the printed labels.
- Subtitle "(Extrait d'une lettre adressée à M. Klein)." is the first paragraph, as hilbert-1895 does.
- The final italic conclusion (PDF 532) is a `theorem`, under the standing rule.
- The figure has neither number nor caption in the original. It is a `figure` with an empty
  `caption`, so PreTeXt will print "Figure 1".

## Renumbered divisions

None.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 527: the third article is numbered **"5."** (between 2. and 4.). The title keeps "5". Its xml:id is `-art-3`.
- PDF 525: "c'est **á** dire", with an acute accent. Elsewhere the article prints "c'est à dire".
- PDF 525: "**suffissament**".
- PDF 526: "le point singulier **considérée**".
- PDF 526: "Supposons, pour fixer les idées**;** que": semicolon as printed.
- PDF 527: "une seule intégrale **on** une infinité" (for "ou").
- PDF 527: "Le second **nombre** de cette équation" (for "membre").
- PDF 528: "Ne pourrait-il pas … tend vers zéro**.**": a question ended by a full stop.
- PDF 528, eq. (6): the left-hand differential is printed **dφ** (the same glyph as in φ(Θ)).
  The footnote says "le coefficient de dϱ dans (6)", so dϱ is probably meant. Kept as dφ.
- PDF 528, f(Θ) display: "**f(Θ =**" has no closing parenthesis. The last factor under
  the radical is printed **(a₁ cos Θ + b₂ sin Θ)**, where P(Θ) on PDF 531 has a₂. Kept as printed.
- PDF 528: "aux racines **dé** l'équation".
- PDF 529 (footnote): "**Dan** ce cas"; "Les considérations **précedentes**".
- PDF 530: "aurait **du** rétrograder" (no circumflex); "**coincide**" without diaeresis (elsewhere "coïncide").
- PDF 531: P(Θ) is defined as the radical itself, but the text then writes √P(Θ). Kept as printed.
- PDF 531, figure: the curve the text calls C is labelled **G**.
- PDF 532: "**géometrie**" (géométrie on PDF 527); "me **parait**" (no circumflex).

## Faint or broken marks (sensible reading kept, comment in the file)

- PDF 525: in "général" (cas général c'est á dire), the first e shows no accent. Written "général".
- PDF 527: the first factor of the § 2 equation shows "+ · ·)" with two dots. Written \cdots, like the other factors.
- PDF 530: in the italic "toutes les courbes", the c is broken and looks like e. Written "courbes".
- PDF 527, eq. (4): a stray speck above "(a₁" was ignored. PDF 529: a speck before "Θ = 0" was ignored.

## Judgments for the reviewer

- PDF 528–529, footnote *): it has three paragraphs and two displays, one labelled (L) and
  one unlabelled. PreTeXt's `fn` holds neither `p` nor `md` (validation rejects `md` there).
  So the paragraphs are run together, with comments where the breaks are. The displays are
  written inline as `\displaystyle` math, with "(L)" printed before the first. This goes
  against the display rule only because the schema forces it. The two in-footnote references
  to "(L)" are plain text.
- Empty parentheses for series, "x(  )" and "ϱ(  )", are written `(\quad)`.
- "(y₀ =|= 0)" and "ab₂ − a₂b =|= 0" are printed with the old not-equal sign, written `\neq`.
- Article 1 is one paragraph across PDF 525–526, as printed (no indented break).
- The letter-spaced "Paris" in the dateline is written `em`, as hilbert-1895 writes letter-spacing.
- Greek letters were settled on zooms: ϱ is the open-tailed rho (`\varrho`, by the book's
  convention); φ is the curly form (`\varphi`); τ on PDF 531 is a tau, not an italic t; Γ is
  upright-style capital gamma. None was doubtful.

## Conventions to add

- Empty parentheses standing for an unwritten power series, "x(  )": `x(\quad)`.
- The old not-equal sign =|= : `\neq` (this is already the skill's rule, scans.md).
- A footnote holding displays: write them inline as `\displaystyle` math, keep a printed
  label before the formula as text, and mark the paragraph breaks with comments.

## Not done

HTML and PDF builds, as the job says: the worker and the reviewer do them. Check that the wide
fractions (3), (4) and the (E) display, PDF 527 and 530, fit the PDF text width.
