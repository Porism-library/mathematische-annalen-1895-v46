# Manifest: schilling-1895

Fritz Schilling, *Die geometrische Theorie der Schwarz'schen s-Function für complexe
Exponenten (Erste Abhandlung)*, Mathematische Annalen 46, printed pages 62–76 (PDF 66–80).
The entry starts at the top of PDF 66 and ends on PDF 80 with the place-and-date line. PDF 80
holds nothing after that, and Klein's article starts on PDF 81.

## 1. Front matter

- Title (PDF 66), on two lines: "Die geometrische Theorie der Schwarz'schen *s*-Function für
  complexe Exponenten." with "(Erste Abhandlung.*))" below it. The footnote mark *) sits on
  "Abhandlung".
- Byline: "Von Fritz Schilling in Wilhelmshaven." (the name is in small capitals).
- Footnote *) on the title: "Vergl. eine vorläufige Mittheilung in den Göttinger Nachrichten
  vom August 1894." PreTeXt allows no footnote in a title, so it hangs on the first words of the
  Einleitung.
- The entry closes with "Göttingen, Anfang August 1894." (Göttingen letterspaced), PDF 80.

## 2. Divisions

| printed | page (PDF) | PreTeXt | xml:id |
|---|---|---|---|
| Einleitung. | 62 (66) | `introduction` with title | (none) |
| § 1. Aufstellung zweier Hülfssätze. | 62 (66) | section 1 | schilling-1895-s1 |
| § 2. Vorbemerkungen allgemeiner Natur. | 65 (69) | section 2 | schilling-1895-s2 |
| § 3. Construction der reducirten Fundamentalbereiche. | 67 (71) | section 3 | schilling-1895-s3 |
| § 4. Aufsteigen zu den erweiterten Fundamentalbereichen. | 73 (77) | section 4 | schilling-1895-s4 |

The sections keep their printed numbers 1 to 4, so none is renumbered. (Schilling II,
schilling-1895-2, carries the numbering on from § 5.)

## 3. Numbered and unnumbered items

- Displays (17 in all): PDF 67: 7; PDF 70: 2; PDF 72: 2; PDF 74: 1; PDF 76: 1; PDF 77: 1;
  PDF 78: 2; PDF 79: 1.
- Numbered displays: (1) on PDF 78, `schilling-1895-eq-1`; (2) on PDF 79, `schilling-1895-eq-2`.
  Each is a three-line system with a left brace and its label on the left. They are the article's
  run 1, 2, so both get `number="yes"`. The text cites them as "Ansatz 1" and "Ansatz 2".
- Theorem-like statements set as paragraphs of their own, in italics:
  - the two "Sätze" on PDF 70 (`schilling-1895-thm-oberhalb`, `schilling-1895-thm-unterhalb`);
  - the closing "Satz" on PDF 80 (`schilling-1895-thm-schluss`).
  Italic statements that run on inside a paragraph (the Hülfssätze on PDF 68–69, the Satz on
  PDF 79) stay `em`.
- Figures: Fig. 1 (PDF 68), Fig. 2 (PDF 70), Fig. 3 (PDF 71), Figs. 4 and 5 (PDF 73), Fig. 6
  (PDF 74), Figs. 7 and 8 (PDF 75), Fig. 9 (PDF 76), Fig. 10a and 10b (PDF 77; one figure with
  two subfigures). Ids: `schilling-1895-fig-1` … `schilling-1895-fig-10`, plus
  `schilling-1895-fig-10a` and `schilling-1895-fig-10b`.
- Footnote: one, `schilling-1895-fn-1`.

## 4. Numbering

The volume is in journal mode (`porism.numbering="article"`). The figures count 1–10 with
10a and 10b as subfigures, and the equations count (1), (2): both match the print.

## 5. Notation and macros

No new macros.
- `DV(a_1b_1c_1c_2')` is the cross ratio ("Doppelverhältniss"), written `DV`.
- The fundamental substitutions are printed in sans serif: `\mathsf{A}`, `\mathsf{B}`, and Γ as
  plain `\Gamma` (it is upright anyway).
- The angle sign ∢ is `\sphericalangle`.
- ≦ and ≧ are printed with two bars throughout: `\leqq`, `\geqq`.
- Greek: λ, μ, ν (convention: Schilling uses ν), φ as `\varphi`, ψ, ϱ as `\varrho`
  (convention), α, β, π.
- Primes: real parts λ′, μ′, ν′; imaginary parts λ″, μ″, ν″; reduced values `\nu_0'` and so on;
  barred values `\bar{\nu}_0'` (PDF 79).

## 6. Bibliography

None. References to the earlier paper „Beiträge zur geometrischen Theorie der Schwarz'schen
s-Function" (Math. Ann. 44, p. 161 ff., outside this book) are kept as printed, each with an XREF
comment saying that it lies outside the book.

## 7. Figures

Eleven crops from the scan (`assets/schilling-1895-figure-1` … `-9`, `-10a`, `-10b`), none
redrawn. Fig. 8's crop takes in its printed label "Fig. 8.", because that label sits level
with the c₂′ label of the drawing.

## 8. Render risks

`\sphericalangle`, `\leqq`, `\geqq` (amssymb; MathJax has them). `\bar{\lambda}_{0,}` as printed.

## 9. Unreadable

Nothing is unreadable.

## 10. Looks wrong in the original (kept as printed)

- PDF 69: in e^{-π(ν″−μ′−λ″)} the μ seems to carry one prime, where PDF 68 has μ″.
- PDF 79: `\bar{\lambda}_{0,} = \lambda_0' - 1` has a comma where the prime should be.
- PDF 79: "Anzatz" (once), beside "Ansatz" elsewhere.

## 11. Judgments

See notes.md.
