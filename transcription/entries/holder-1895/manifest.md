# Manifest: holder-1895, "Bildung zusammengesetzter Gruppen"

Mathematische Annalen 46 (1895), printed pages 321–422, PDF pages 325–426.

## 1. Front matter

- Title: "Bildung zusammengesetzter Gruppen." (PDF 325), stored without the full stop.
- Byline: "Von Otto Hölder in Tübingen." → `<author>Otto Hölder</author>`, byline kept in a comment.
- No abstract, keywords or subject codes. The introduction is untitled (PDF 325–327).
- Dateline at the end: "Tübingen, den 21. December 1894." (PDF 426), kept as the last paragraph.

## 2. Divisions

The article has twelve Abschnitte (centred "Erster Abschnitt." … "Zwölfter Abschnitt." with a bold title), and §§ 1–64 numbered straight through them. PreTeXt cannot number §§ straight through two levels, so:

- each § is a `section` (`holder-1895-s1` … `holder-1895-s64`); in article numbering the build prints 1–64, which matches the page;
- each Abschnitt heading is a paragraph `holder-1895-abschnitt-N` (N = 1…12), placed where the page prints it: in the introduction for the first, otherwise at the end of the § that comes before it.

| Abschnitt | Title | §§ | PDF |
|---|---|---|---|
| 1 | Allgemeine Hilfsmittel | 1–5 | 327 |
| 2 | Die alternirende Gruppe als ausgezeichnete Untergruppe | 6–10 | 337 |
| 3 | Die Gruppe der Modulargleichung als ausgezeichnete Untergruppe | 11–12 | 349 |
| 4 | Die cyklische Gruppe ist als ausgezeichnete Untergruppe gegeben | 13–23 | 354 |
| 5 | Die nichtcyklische Gruppe von Primzahlquadratordnung soll ausgezeichnete Untergruppe werden | 24–25 | 367 |
| 6 | Metacyklische Gruppen als ausgezeichnete Untergruppen | 26–29 | 370 |
| 7 | Die Gruppe K_60^(m) als ausgezeichnete Untergruppe | 30–39 | 375 |
| 8 | Die Gruppe K_168^(m) als ausgezeichnete Untergruppe | 40–43 | 393 |
| 9 | Die aus den Factoren … 60, 60 gebildete Gruppe Z_60^(2) ist ausgezeichnete Untergruppe | 44–48 | 397 |
| 10 | Das directe Product der Ikosaedergruppe in eine Gruppe von Primzahlordnung … | 49–55 | 405 |
| 11 | Das directe Product der Gruppe von Primzahlordnung in die Gruppe G_168 … | 56–58 | 414 |
| 12 | Folgerungen | 59–64 | 416 |

## 3. Numbered items

- Sätze I–XXIV: `theorem` with the bare Roman numeral as `title`, `holder-1895-satz-1` … `-satz-24`. The page prints "Lehrsatz I", "Satz II", "III.", "Lehrsatz IV", "V." … ; each has an `Original` comment.
- Zusatz to Lehrsatz IV: `corollary` titled "Zusatz", `holder-1895-satz-4-zusatz` (PDF 335).
- Definition ("vollkommen"): `definition`, `holder-1895-def-vollkommen` (PDF 329).
- Unheaded italic statements (marked up as `theorem`/`corollary` per the standing rule): `-satz-5-form` (337), `-thm-transitiv-dreicyklen` (340), `-thm-ordnung-zwei-gleichberechtigt` (353), `-thm-k60-isomorphismenclassen` (379–380), `-thm-k168-isomorphismenclassen` (394), `-thm-ikosaeder-prim-isomorphismenclassen` (407), `-thm-princip` (388, set upright), `-thm-g168-prim-einfach`, `-thm-g168-prim-index` (415, set upright).
- Equations (1)–(103): `number="yes"`, ids `holder-1895-eq-N`; in a display of several lines the number sits on the line that carries the printed label. (50a) and (57a) are hand-tagged `\tag{50a}`, `\tag{57a}`.
- Footnotes: 31 `fn`, one per printed footnote, ids `holder-1895-fn-*`.
- One uncaptioned table (PDF 424), a bare `tabular`.

## 4. Numbering

The book's `porism.numbering="article"`: sections 1–64, equations 1–103 in one run, as printed.

## 5. Macros and notation

No new macros. `\mathfrak{G}` for Hölder's Fraktur G (conventions), `\mathfrak{K}`, `\mathfrak{L}`, `\mathfrak{H}`, `\mathfrak{Z}` (his Fraktur Z, set in a form like a script 3), `\mathfrak{S}`, `\mathfrak{T}`, `\mathfrak{U}`, `\mathfrak{V}`, `\mathfrak{W}`, `\mathfrak{R}` for the Fraktur letters he uses; upright Greek capitals Δ, Γ, Θ, Σ, Λ; `\varrho`, `\vartheta`, `\varepsilon` for the curly forms the page prints; `n^{\text{ten}}`, `m^{\text{ter}}` for the superscript endings.

## 6. Bibliography

None; all references are in footnotes (Math. Ann. 20, 34, 40, 43; Netto; Young; Cole and Glover; Jordan; Klein; Klein–Fricke; Cauchy; Dziobek; Dyck; Hamilton; Bolza; Cole).

## 7. Figures and tables

No figures. One table (PDF 424, 2 rows × 10 columns).

## 8. Render risks

Fraktur capitals (`\mathfrak`), wide `pmatrix` substitutions with fractional subscripts (PDF 349, 360), long relation displays on PDF 342–343 (split into two `mrow`s each, as printed).

## 9. Unreadable

PDF 409, display (90): last exponent of `U^{-1}SU` (see notes).

## 10.–11. What looks wrong; judgments

See `notes.md`.
