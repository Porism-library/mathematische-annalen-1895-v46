# Notes: enriques-1895

Federigo Enriques, "Sui sistemi lineari di superficie algebriche ad intersezioni variabili
iperellittiche", printed pages 179–199, PDF 183–203. Written to `source/entries/enriques-1895.ptx`.

## What was done

- Pass 1: I looked at every page image (PDF 183–203) beside the OCR text and wrote `manifest.md`.
- Pass 2: The prose comes from the OCR, checked line by line against 300-dpi zooms of every page.
  The OCR is poor here: it reads c as e, drops the Italian accents and garbles every formula. Every
  formula, relation sign and superscript was read from the zooms, and the doubtful ones at 600 dpi.
  Every printed page has its page comment. Every footnote (35, the same count as the scan) has its
  `Original` comment.
- Pass 3: `./scan validate` is clean, and every reference has its target. No HTML or PDF build was
  made (left to the worker).
- Displays: the article has no displayed formulas. All its mathematics is inline. See also the
  judgment on the centred "per n = …" lines below.
- Figures: none.

## Structure: judgments to check

- **Nos. 1–3** stand before § I. An `introduction` cannot hold a `paragraphs`, so each is a `p` that
  begins with the printed number ("1. Lo studio …"), with the id `enriques-1895-nr-1` … `-nr-3` on
  that `p`. Nos. 4–22 are `paragraphs` titled with their number, as in weber-1895.
- **Run-in headings** of nos. 4, 5, 7, 8 (italic in print) are `em` at the head of the first `p`.
- **Theorems.** Every italic statement is a `theorem`, whether it is headed "Teorema." (PDF 195,
  196) or unheaded (PDF 186, 192 ×2, 201, 203 ×2). "Teorema di Picard" and "Teorema di
  Castelnuovo-Del Pezzo" have `creator` Picard / Castelnuovo-Del Pezzo. Each of these headings
  carries a footnote, which is hung on the first words of the statement.
- **The lemma of no. 14** (PDF 197–198), introduced by "Premettiamo il seguente lemma.", is set in
  roman type in print. I marked it up as a `lemma` and left "Premettiamo il seguente lemma." as a
  paragraph before it.
- **Numbered alternatives** "1º)", "2º)" inside theorems and in the text are `p`s that begin with the
  printed label. An `ol` marker cannot give "1º)".
- **Centred lines in the theorem of no. 20** (PDF 201–202): "per n = 4", "per n = 5, 6, 7, 8, 9",
  "oppure: per n = 5", "per n = 6", "per n = 7, 8", "per n = 8 anche:". These are short phrases of
  words and formula. I set them as paragraphs of the statement with inline `m`, not as `md`, and a
  comment says they are centred. A reviewer may prefer displays.
- **Cases a)–f')** (nos. 13–19) are `p`s with ids. Where the text cites them ("tipo a) nº 13",
  "quello b) considerato", "sistema c)", "I sistemi d), d'), d'')") the citation is an `xref` with
  the printed label. "l'Osservazione del nº 14" links to `enriques-1895-osservazione-14`.
- **"nel § 7"** (no. 8, PDF 192) means no. 7. It is an `xref` to `enriques-1895-nr-7` with the
  text "§ 7". "nel §º I" (PDF 185, twice) links to section I.
- **Byline footnote** *) (PDF 183) is hung on "Lo studio", the first words of no. 1. The footnotes on
  the numbers "11.*)" and "21.*)" are hung on the first word of those paragraphs.

## Renumbered divisions

| printed label | PreTeXt number | xml:id |
|---|---|---|
| I. | 1 | enriques-1895-s1 |
| II. | 2 | enriques-1895-s2 |
| III. | 3 | enriques-1895-s3 |
| IV. | 4 | enriques-1895-s4 |

The only references to them are in this entry ("§º I", PDF 185, twice). Both are `xref`s with the
printed text.

## Conventions to add

- An article in Italian sets `xml:lang="it-IT"` on its `chapter`, so that PreTeXt's own words
  ("Teorema", "Lemma") are Italian. A French article would need the same.
- Italian ordinals printed with a raised a or o ("1ª", "2º", "nº", "§º") are written with the
  Latin-1 ordinal indicators ª and º.
- Other raised letters in abbreviations ("sigʳ", "sigⁱ", "§ⁱ", "tⁱ") are flattened, since PreTeXt
  has no superscript in text: sigr, sigi, §i, ti. This follows the skill's rule for "2<sup>e</sup>".
- The printer's space after an elided apostrophe ("l' attenzione", "d' ordine") is typography, and
  is written without the space ("l'attenzione", "d'ordine").
- Numbered paragraphs that stand before the first section of an article (here nos. 1–3) are `p`s
  in the `introduction` that begin with the number, since an `introduction` holds no `paragraphs`.
- In footnotes, a title in quotation marks is an `articletitle`, and a journal or series
  (Math. Ann., Circolo di Palermo, Accad. dei Lincei, Ist. lomb., Cr. J.) is a `pubtitle`.
  Picard's title on PDF 186 is printed without quotation marks, so it is plain text.
- Spaced (gesperrt) personal names are plain text, as in weber-1895.

## What looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 183: "s'incontrano cosi con" has no accent (600 dpi), though "così" has one elsewhere.
- PDF 183, footnote *): "del" at a line end and "l' Accademia" on the next line, with no hyphen.
  Written "dell'Accademia", with a comment.
- PDF 184, footnote: "Nel cap. I §i 3, 4, 6)" has a closing parenthesis with no opening one.
  "di un altra" has no apostrophe.
- PDF 185: "sopra une quadrica" ("une" for "una").
- PDF 187: "iperpianali" (elsewhere "iperplanari").
- PDF 188: "un sisteme lineare" ("sisteme").
- PDF 191: "al variare di O' su C'". O' was taken on C, so the prime on C' looks wrong (600 dpi).
  Also "le stessa conica" ("le" for "la").
- PDF 192: "sezioni iperellitiche" and "curve iperellitiche" (one t), again on PDF 202 ("curve sezioni
  iperellitiche", "sezione piana iperellitica"). Footnote: "Sigr Humbert (Journ. da Math. 1893) e
  giunto" ("e" without its accent, 600 dpi; "da" for "de").
- PDF 193: "Le curve dalla rete" ("dalla" for "della").
- PDF 195: "insième" (with an accent); footnote "il sistema lineare della coniche" ("della").
- PDF 196: heading "III. I sistemi linari di superficie …" ("linari"). It is kept in the section title,
  with a comment.
- PDF 197: "la C possa assumersi d'ordine n − 3 (n ≤ 3)". The sign is ≤ at 600 dpi, though the sense
  seems to want something else (the second kind exists only for n = 8). Also "dobbiano", and in
  footnote **) "Göttinger Nachrichten 1869)", which has no opening parenthesis.
- PDF 199: "ha cone sistema rappresentativo" ("cone" for "come"); "imagini" (one m).
- PDF 201: f') "lo stesso quadrico tangente" (no "cono"; compare 8º) on PDF 202).

## Faint or damaged marks (sensible reading kept, with a comment)

- PDF 184, footnote: the exponent of "∞^r (r > 2)" is small and broken. I read it as r, the letter
  of the bracket.
- PDF 185: a speck below the line after "iperellittiche".
- PDF 189: "vi è una cubica gobba". The accent is worn and looks like a circumflex.
- PDF 191: a speck after "fuori di" looks like a full stop.
- PDF 198: in "si ha appunto n ≤ 6" the bar under the sign is faint. The same bound reads clearly as
  ≤ a few lines above.
- PDF 200: "perchè le V". A speck over the e makes it look like "lè".

## For the reviewer: readings that change the mathematics

1. **PDF 192, "certo numero v > 1" and "g_v^2":** I wrote Latin v. The glyph has a hooked left
   stroke and a rounded base. That fits the conventions' description of ν, but it is the same shape
   as the italic v of "virtuale" on PDF 186, so in this typeface it is the italic v.
2. **PDF 197, "(n ≤ 3)":** read as ≤ at 600 dpi and kept. See the list above.
3. **PDF 192, "un sistema lineare ∞³ di curve iperellittiche":** the exponent is clearly 3 on the
   zoom (the OCR has 2).
4. **PDF 183 and 187, "dell'nº ordine"** in the title of Del Pezzo's paper: the n is printed roman
   there and italic in "di n dimensioni". I wrote `<m>n</m>` both times.

## References out of the entry

- No reference points into another entry of this volume. The footnotes cite papers by Noether,
  Bertini, Guccia, Jung, Martinetti, Picard, Del Pezzo, Segre, Castelnuovo, Kronecker (through
  Castelnuovo), Cremona, Lüroth, Humbert, Brill–Noether, Clebsch, Klein, Caporali, Cayley, Veronese,
  Study, and the author's own notes in the Rendiconti dei Lincei (1893–94). None of them is in this
  book. One comment marks the author's Lincei note, "nº 2" (PDF 190), as outside the book.
