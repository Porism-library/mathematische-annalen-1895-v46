# Notes: hoyer-1895

## What was done

- Pass 1: read the six pages (PDF 543–548) with the OCR beside them. Manifest written in `manifest.md`.
- Pass 2: wrote `source/entries/hoyer-1895.ptx`. The prose comes from the OCR, checked line by
  line against 300-dpi zooms. All the mathematics was read from the zooms, at 600–1200 dpi where it was dense
  (PDF 544 transpositions, PDF 545 Hilfssatz II, the relation sign on PDF 546). Page comments
  for pages 539–544.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Displays: 8 in the file, 8 on the pages (543: 1, 545: 3, 546: 2, 547: 2).
- No macros were added to `main.ptx`. There are no figures.

## Markup choices (for the reviewer)

- **The two Sätze I and II (PDF 543)** are printed as run-in "I." and "II." with no heading word, upright. Each is a `theorem` titled with its numeral. Satz I and Satz II on PDF 544 are `xref`s with `text="custom"`.
- **The main Satz (PDF 544)** is an unheaded italic statement, marked up as a `theorem` with no title. The phrase "Damit ist der obige Satz bewiesen" (PDF 547) links the word "Satz" to it.
- **Hilfssatz I and II (PDF 545)** are `lemma`s titled "I" and "II". The later references to them (PDF 547) are `xref`s.
- **Proofs:** no "Beweis" is printed, so the arguments are plain paragraphs, not `proof`s.
- **Byline:** "P. Hoyer in Schnepfenthal b. Waltershausen". The author is "P. Hoyer", and the place is kept in a comment.
- **Dateline** "Schnepfenthal, Januar 1895." (PDF 548) is a closing paragraph. The letter-spacing of the place name is not kept.
- **"(s. meine Abhandl. d. Ann. Bd. 42)"** (PDF 543): "Ann." is a `pubtitle`, followed by an XREF comment saying the target is outside this book.
- **Notation:** `k^{\text{ter}}` for the raised "ter" (PDF 544, 547–548). The quoted defined terms are `<q><em>…</em></q>`.

## Glyph readings

- **PDF 546**, "Ist l + 1 − α ≷ α": zoomed at 1200 dpi. The sign is > above <, so `\gtrless`. It means "≠" here.
- **α against a**: every subscript α in this entry has the open-loop α shape (conventions: a / α). On PDF 545 the subscript in "(x_l y_1 x_α)" is blotted but has the α shape.
- **PDF 547**, "dritter Ordnung besitzt": the d of "Ordnung" is broken in the print (it looks like "Or:lnung"). Transcribed as "Ordnung", with a comment.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- **PDF 544**, the sentence on Satz I: "die Reihe der Transpositionen (x_1x_2), (x_2x_3) ... (x_1x_n)". Satz I itself (PDF 543) has (x_1x_3). There is a comment in the file.
- **PDF 545**, Hilfssatz II: "Transformation mit den Potenzen von S_1", but the substitution has just been named S. The subscript 1 is clearly printed. There is a comment in the file.
- **PDF 545**: "(x_α y, z) (α = 0 … l)" has a comma between y and z, unlike "(x_0 y z)" two lines earlier. There is a comment in the file.

## Unreadable

Nothing.

## Renumbered divisions

None. The entry has no divisions.

## Conventions to add

- `≷` (Hoyer, PDF 546) is written `\gtrless`.
- A raised ordinal suffix such as "k^ter" is written `k^{\text{ter}}`.
