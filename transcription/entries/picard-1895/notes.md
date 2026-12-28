# Notes: picard-1895

## What was done
- Pass 1: read PDF 165–170 (all six pages belong to the entry; it begins at the head of PDF 165 and ends at the top of PDF 170, and Runge's article starts on PDF 171). Manifest in `manifest.md`.
- Pass 2: prose from the OCR text, checked sentence by sentence against 300-dpi zooms (the OCR mangles nearly every accent, as `&` and `ö`); every formula read from the zooms. Doubtful accents checked at 600 dpi.
- Pass 3: `./scan validate`: clean, every reference has its target.

Structure: an `introduction` (the opening paragraph) and five sections with empty titles for the printed articles 1–5. The two italic statements (art. 2 and 3) are `theorem` blocks with no printed heading, as the standing rules require. Their proofs ("Considérons en effet …", "Je ne l'ai démontré …") have no printed "Démonstration", so they are plain paragraphs. The chapter carries `xml:lang="fr-FR"`, as enriques-1895 carries `it-IT`.

Displays per page (scan = file): PDF 165: 1, 166: 4, 167: 3, 168: 4, 169: 3, 170: 1.

## Judgments for the reviewer
- **Guillemets (PDF 165–170).** The whole article is printed as a quotation from the Comptes rendus: « at the start, » at the head of every later paragraph (French continuation marks), and » at the end. A `<q>` cannot span paragraphs, and the rules forbid typing the marks, so they are left out and recorded in a comment at the head of the file. A reviewer could instead wrap the whole body in a `blockquote`.
- **Title footnote (PDF 165).** It is hung on "J'ai montré autrefois", since PreTeXt allows no footnote in a title. The journal name in it is a `pubtitle`, although it is printed in roman.
- **"nº 1" (PDF 169).** Printed as n with a raised o. Written with U+00BA (º), since PreTeXt has no superscript in text. It is an `xref` to art. 1.
- **System (S) (PDF 167).** One display with `\left\{ aligned \right.` and `\tag{S}`. The row of dots in (S) and in the y-system (PDF 166) is written as spaced `\cdot`s.
- **(3) (PDF 166).** Printed with a semicolon before the last argument: `\frac{dV}{dx}, \cdots; \frac{d^kV}{dx^k}`. Kept.
- **φ in (3)** is the curly form, written `\varphi`. **Φ** (PDF 168–169) is an upright capital. **Σ′** (PDF 169–170) is an italic capital Sigma, written `\Sigma'`.
- **G** (the group, PDF 167–170) is an italic Latin G, not Fraktur. The OCR's "@" is only its misreading.
- **λ** in the y-system (PDF 166) and **μ** (PDF 168–169) are clearly Greek on the zooms.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)
- PDF 166: "degrè" (grave accent; the entry has "degré" elsewhere). Checked at 600 dpi.
- PDF 167: "correspondant a une certaine solution" (no accent on à). Checked at 600 dpi.
- PDF 167: in the theorem, "y_1, y_2, . ., y_m" is printed with two dots. Written `\ldots` like the other lists (a faint mark, not raised as a question).
- PDF 168: "l'enoncé" (no accent on the first e). Checked at 600 dpi.
- PDF 168: "F devient une function" ("function" for "fonction").
- PDF 170: in the last display, the second argument is printed "V,'", with the prime set over the comma. Written `V',`. The sense and the following arguments dV′/dx, d^pV′/dx^p require it. Recorded in a comment.
- PDF 165: "me parait" has no circumflex, as printed (period spelling). It is not a misprint, so it has no comment.
- The last line of (S) ends with a raised point, read as the full stop.

## Word-coverage check (second round)
The first round failed the prose-coverage check (81%; PDF 165–169 at 80–84%). In the second round I compared the file with the OCR of PDF 165–170 line by line and found no missing sentence, clause or word. Where the OCR and the file disagree, the zoom agrees with the file. Example: PDF 166, "en écrivant ceci", where the OCR has "derivant"; zoom `p166-ecrivant.png`. I believe the shortfall comes from the OCR, not from the transcription. I did not see the checker's code, so this is an inference:
- Nearly every accented letter is read as `&`, `@`, `ö` or `®` ("&quation", "prec&dente", "difförentielles", "degr®"). That splits one word into fragments that match nothing in a correct transcription. There are dozens on each page.
- The running heads ("Sur les groupes des équations différentielles linéaires", "Émile Picard") and the byline's "Par M. … à Paris" are in the OCR. The rules leave them out of the transcription.
- Single letters in the prose (x, y, V, m, A, p, k, f) are mathematics and stand in `<m>`.

I left the file unchanged in this round, because making up the shortfall would mean departing from the page or from the rules. Validation is still clean.

## Renumbered divisions
None (the sections' numbers 1–5 are the printed ones).

## Conventions to add
- French continuation guillemets (» at the head of each paragraph of a quoted text) are dropped, with a comment. Alternatively a `blockquote` could be used: the reviewers should pick one for the book.
- "nº" (n with a raised o) is written with U+00BA.

## Unreadable
Nothing.
