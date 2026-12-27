# Manifest: voss-1895, "Ueber isometrische Flächen"

A. Voss, Mathematische Annalen 46, printed pages 97–132 (PDF 101–136). The article
starts at the top of PDF 101 and fills PDF 136 to the end, so it shares no page with its
neighbours (hilbert-1895 ends on PDF 100; voss-1895-2 begins on PDF 137).

## 1. Front matter

- Title: "Ueber isometrische Flächen." (PDF 101). Byline: "Von A. Voss in Würzburg." →
  `<author>A. Voss</author>`, with the byline kept in a comment.
- No abstract, date, keywords. Closing line: "Würzburg, im Juli 1894." (PDF 136).
- An unheaded introduction before § 1 (PDF 101) → chapter `introduction`.

## 2. Divisions

| printed | title | PDF | xml:id |
|---|---|---|---|
| § 1. | Curven gleicher Normalkrümmung auf zwei isometrischen Flächen | 101 | voss-1895-section-1 |
| § 2. | Das charakteristische Coordinatensystem auf zwei isometrischen Flächen | 106 | voss-1895-section-2 |
| § 3. | Charakteristische Coordinatensysteme auf verschiedenen Flächengattungen | 116 | voss-1895-section-3 |
| Nr. 1 | (run-in) | 116 | voss-1895-nr-1 |
| Nr. 2 | (run-in) | 117 | voss-1895-nr-2 |
| Nr. 3 | (run-in) | 122 | voss-1895-nr-3 |
| Nr. 4. Flächen constanter positiver Krümmung | (run-in) | 124 | voss-1895-nr-4 |
| Nr. 5. Flächen, auf denen beide Schaaren … bestehen | (run-in) | 125 | voss-1895-nr-5 |
| Nr. 6. Flächen, bei denen … gleich sind | (run-in) | 126 | voss-1895-nr-6 |
| § 4. | Kleine Deformationen einer Fläche | 128 | voss-1895-section-4 |

PreTeXt numbers the sections 1–4, as printed. Nr. 1–6 are `paragraphs` with titles
"Nr. 1" … (no renumbering).

## 3. Numbered items

Equations restart in each § (and again within § 3 at Nr. 2), so every label is written
by hand with `\tag`, and none gets `number="yes"`.

§ 1: (1) eq-s1-1 p.102 · (2) eq-s1-2 p.103 · (3) eq-s1-3 p.103 · (4) eq-s1-4 p.104.
§ 2: (1) 106 · (2) 106 · (3) 106 · (4) 106 · (5) 107 · (6) 107 · (7) 108 · (8) 108 · (9) 108 ·
(10) 108 · (5a) 108 · (11) 109 · (12) 109 · (11) again 111 (eq-s2-11-repeat) · (12) again,
a different equation, 111 (eq-s2-12-second) · [no (13) printed] · (14) 112 · (15) 112 ·
(16) 112 · (17) 112 · (18) 112 · (18) again, a different equation, 113 (eq-s2-18-second,
cited in the text as "(19)") · (20) 113 · (21) 114 · (21') 114 (eq-s2-21p).
§ 3: (1) 117 · (2) 118 · (3) 118 · (4) 119 (ids eq-s3-1 … eq-s3-4).
§ 4: (1) 129 · (2) 131 · (3) 131 · (4) 131 · (5) 132 · (6) 133 · (7) 133 · (8) 133
(ids eq-s4-1 … eq-s4-8).

Unheaded italic statements set as their own paragraphs → `theorem` (one `definition`):
theorem-realitaet (102), theorem-reell-bezogen (105), theorem-potential (108),
theorem-gleichungen-12 (109), theorem-harmonisch (110), definition-charakteristisch (110),
theorem-bonnet-isotherm (117), theorem-minimal-constant (120),
theorem-minimal-developpabel (120), theorem-liouville (126), theorem-positiv-klein (129),
theorem-grenze-positiv (129), theorem-cosserat (130).
Italic sentences that open or close a running paragraph stay `em`.

Footnotes (marked *), **), restarting on each page): 19, all `fn` with ids voss-1895-fn-….

Figures: none. Tables: none.

## 4. Numbering

Book numbering from `publication.ptx` (chapter-level). No numbered blocks need the
printed numbers; equations are hand-tagged.

## 5. Macros and notation

No new macros. Notation: e, f, g (first order), E, F, G (second order), primes for the
second surface; A, A₁, B, B₁, C, C₁; H = eg − f²; φ (\varphi), ψ; Δ₁, Δ₂ (upright Greek
capital); ϱ for the normal curvature radius (\varrho, open-tailed as the conventions say);
ε (\varepsilon); Φ, Ψ; ξ, η, ζ; radicals printed V̄ with an overline → \sqrt{…}.

## 6. Bibliography

Only footnote citations (Bonnet, Königs, Stäckel, Darboux, Stahl, Dini, Cosserat,
Weingarten, Bour, Voss's own papers in Bd. 19 and 39). None is in this book; no
`biblio` entries were made.

## 7. Figures and tables

None.

## 8. Render risks

None beyond ordinary LaTeX: \varkappa not used; \varrho, \varepsilon, \zeta standard.

## 9. Unreadable

Nothing unreadable.

## 10. What looks wrong in the original (kept as printed)

See notes.md, "Looks wrong in the original".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (an 1895 article).
