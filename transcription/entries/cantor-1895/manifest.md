# Manifest: cantor-1895

Georg Cantor, *Beiträge zur Begründung der transfiniten Mengenlehre* (Erster Artikel),
Math. Ann. XLVI, printed pages 481–512, PDF 485–516. In German. File:
`source/entries/cantor-1895.ptx` (root `chapter`, `xml:id="cantor-1895"`).

## 1. Front matter

- Title (PDF 485): "Beiträge zur Begründung der transfiniten Mengenlehre." with
  "(Erster Artikel.)" set under the byline; the title element holds both, as job.yml gives it.
- Byline: "Von Georg Cantor in Halle a./S." → `<author>Georg Cantor</author>`, with the
  byline kept in a comment.
- Three Latin epigraphs without attributions (PDF 485), in a `blockquote` (`xml:lang="la"`)
  inside an `introduction`, since the schema allows no `epigraph` in a chapter here.
- Closing line "Halle, März 1895." (PDF 516): last paragraph of § 11.

## 2. Divisions

| printed | title | id | PDF |
|---|---|---|---|
| § 1 | Der Mächtigkeitsbegriff oder die Cardinalzahl | cantor-1895-s1 | 485 |
| § 2 | Das ‚Grösser‘ und ‚Kleiner‘ bei Mächtigkeiten | cantor-1895-s2 | 487 |
| § 3 | Die Addition und Multiplication von Mächtigkeiten | cantor-1895-s3 | 489 |
| § 4 | Die Potenzirung von Mächtigkeiten | cantor-1895-s4 | 490 |
| § 5 | Die endlichen Cardinalzahlen | cantor-1895-s5 | 493 |
| § 6 | Die kleinste transfinite Cardinalzahl Alef-null | cantor-1895-s6 | 496 |
| § 7 | Die Ordnungstypen einfach geordneter Mengen | cantor-1895-s7 | 500 |
| § 8 | Addition und Multiplication von Ordnungstypen | cantor-1895-s8 | 505 |
| § 9 | Der Ordnungstypus η der Menge R … | cantor-1895-s9 | 508 |
| § 10 | Die in einer transfiniten geordneten Menge enthaltenen Fundamentalreihen | cantor-1895-s10 | 512 |
| § 11 | Der Ordnungstypus θ des Linearcontinuums X | cantor-1895-s11 | 514 |

PreTeXt numbers the sections 1–11, the same as the printed §§: nothing renumbered.

## 3. Numbered items

Formulas restart at (1) in every §, so every printed label is a hand `\tag{n}`; ids
`cantor-1895-sK-eq-N`.

| § | labels | notes |
|---|---|---|
| 1 | (1)–(9) | |
| 2 | (1), (2) | |
| 3 | (1)–(11) | (9)–(11) one display of three rows |
| 4 | (1)–(14) | (5)–(7), (8)–(10) multi-row displays |
| 5 | (1)–(6) | (4)–(5) one display |
| 6 | (1)–(10) | |
| 7 | (1)–(7) | |
| 8 | (1)–(8) | |
| 9 | (1)–(15) | (2)–(3), (7)–(11), (12)–(13) multi-row |
| 10 | (1)–(6) | |
| 11 | (1), (1), (2) | the label (1) is printed twice; second id `cantor-1895-s11-eq-1-second` |

Lettered Sätze → `theorem` titled with the letter (ids `cantor-1895-sK-theorem-x`):
§ 2 A–E (small type), § 5 A–G, § 6 A–D, § 10 A–G.
Unlettered statements set as Sätze → `theorem` without title: § 1 (PDF 487,
`cantor-1895-s1-theorem-union`), § 9 (PDF 508, `cantor-1895-s9-theorem-eta`),
§ 11 (PDF 515, `cantor-1895-s11-theorem-theta`). The four quoted consequences on PDF 511
→ `corollary` `cantor-1895-s9-corollary-1` … `-4`.
Proofs: "Beweis." directly after a Satz → `proof` inside it (§ 5 F, § 6 A, B, D, § 9, § 11);
"Beweis von D." etc. after the Sätze (§ 5) → standalone `proof ref=...`; the proof of
§ 6 (8) → standalone `proof`.
Footnote: one, PDF 505 (`cantor-1895-fn-veronese`).

## 4. Numbering

Journal volume (`porism.numbering="article"`). No `number="yes"` anywhere: every
label is hand-tagged, as the article restarts its numbering in each §.

## 5. Notation

| printed | written |
|---|---|
| cardinal number, double bar | `\overline{\overline{M}}`; over a subscripted letter `\overline{\overline{E}}_\nu` |
| order type, single bar | `\overline{M}` |
| cardinals in Fraktur 𝔞 𝔟 𝔠 𝔬 | `\mathfrak{a}` … `\mathfrak{o}` |
| equivalence ∼ (curled tilde) | `\sim` |
| similarity (tilde over a bar) | `\simeq` |
| Cantor's order sign (curved) | `\prec`, `\succ` (§ 7 ff.) |
| ordinary < > (straight) | `\lt`, `\gt` |
| ≧ ≦ (double bar) | `\geq`, `\leq` |
| Verbindungsmenge, product with period | `M \,.\, N`, `\mathfrak{a} \,.\, \mathfrak{b}` |
| product with centred dot | `\cdot` (as printed: ℵ₀·ℵ₀, α·β, 𝔬·𝔬, ω·2) |
| Belegungsmenge | `(N \mid M)` |
| inverse type *M | `{}^*M` |
| κ (ϰ form) | `\varkappa` |
| ρ | `\varrho` |
| ι in m_{ι_ν} | `\iota` |
| ∥ | `\parallel` |

No macros added.

## 6. Bibliography

None. References in the text (Crelle 84 and 77, Math. Ann. XXI, Grundlagen 1883,
Veronese, Zur Lehre vom Transfiniten, Fontenelle, Killing) are kept in prose with
`pubtitle` and `<!-- XREF: ... outside this book -->` comments where a page is cited.

## 7. Figures and tables

None.

## 8. Render risks

`\mathfrak` lower-case letters; `\varkappa`; `\overline{\overline{…}}`; `{}^*`. All standard
in MathJax and amsmath.

## 9. Unreadable

Nothing.

## 10. Looks wrong in the original (kept)

- PDF 494: "dann ist E entweder E_{ν−1}" — no prime on E (600 dpi zoom); E′ meant.
- PDF 505: "Géometrie de L'Infini" — one accent only.
- PDF 510: second list "m_1, m_{ι_2}, …, m_{ι_{λ+σ−1}}" omits m_{ι_3} (unlike the list before it). Not an error, just printed shorter.
- PDF 514: §11 prints (1) twice (the second should be (2)).
- PDF 514: ‚insichdichte Menge.“ opens with a single quotation mark and closes with a double one.
- PDF 516: "welch ein M" for "welche in M".

## 11. Judgments

See notes.md.

## 12. Advice for the authors

Not applicable (1895).
