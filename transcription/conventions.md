# Transcription conventions: Dialogues Concerning Two New Sciences

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/galilei-dialogues-concerning-two-1914-glyphs.png`.

## Glyphs

- **1 / I**: Figures are oldstyle: the digit 1 is a short, heavy stroke with a flat foot, only x-height tall; the capital I (Roman numerals, the letter I) is full capital height and lighter. Read a short x-height I among figures or in page and figure numbers as the digit 1 Write: `1, I`. (see PDF 31, 211)
- **italic l / 1**: In the Fourth Day the italic letter l (a point named by a letter, 'gl') is a tall slanted stroke reaching ascender height; the digit 1 is short and upright (oldstyle). Read tall slanted strokes among italic letters as l Write: `l, 1`. (see PDF 309)
- **overlined square**: A bar printed over a pair of letters with a superscript 2 outside it is the square on that line, not a separate sign; the bar covers just the two letters Write: `\overline{DA}^2`. (see PDF 231, 309)
- **t with sub- and superscript**: In the translators' footnote formula a letter carries both an index and an exponent, the exponent set over the index (t²₂); write the index as subscript and the exponent as superscript Write: `t_2^2`. (see PDF 211)
- **0 / o**: Figures are oldstyle: the digit 0 is a round ring of x-height, the same shape and size as the roman lower-case o (compare '10000' with the o of 'computed', PDF 321). Read a round x-height ring inside a number (tables, amplitudes such as 10000, page and figure numbers) as the digit 0; read it as the letter o only within words, or where it is italic (slanted) among the italic point letters of the Fourth Day ('bo', 'ob', PDF 327) Write: `0, o`. (see PDF 321, 327)
- **> / <**: Only the plain inequality signs are printed, between italic or roman letters (c>d); no curly or slanted variants occur Write: `>, <`. (see PDF 327)

## Text and markup (settled on the First Day, ch1)

- **Speakers' names**: "Salv.", "Sagr.", "Simp." (small capitals in print) open their paragraph in ordinary case, plain text, no markup. (see PDF 48)
- **National Edition page marks** ("[62]", centred on a line of their own): kept inline as plain text between the words whose lines they separate. A word hyphenated across the mark is joined and the mark follows it; a mark before a speech or paragraph opens that paragraph ("[54] Sagr. …"). (see PDF 48, 128)
- **Point labels**: roman capitals in prose are plain text (the line AB). Proportions and rectangles are inline math with upright letters, the rectangle's baseline dot kept as ".": `\mathrm{AF:FE=EF:FB}`, `\mathrm{AB.BF}`. Italic lower-case labels are math letters (`\mathrm{B}b`, `bc`). (see PDF 80)
- **Fractions**: a raised numerator, slash and lowered denominator (½, ¹/₈) is `\tfrac{1}{8}`; fractions printed on the line in ordinary figures (1/10, 9/4) stay as text.
- **Degrees and minutes**: `<m>60^\circ</m>`, `<m>\tfrac{1}{2}^\circ</m>`, `<m>4'</m>`.
- **Multiplication printed as a roman x** between figures ("7 x 25 cubits"): `<m>7 \times 25</m>`. (see PDF 91)
- **Bracketed original terms**: `[<foreign xml:lang="it">vasta mole</foreign>]`, brackets as text. Italic Latin phrases (continuum, in vacuo, vice versa, componendo, convertendo, …) are `<foreign xml:lang="la">`. (see PDF 53, 88)
- **"[Trans.]"** closing a footnote: `[<em>Trans.</em>]`. (see PDF 48)
- **Small-type insertions** (Galileo's annotations): a `blockquote`, since PreTeXt has no small type. (see PDF 116–117)
- **Unheaded enunciations** set in a narrower measure: the block the text names (`problem` for "the following problem", `theorem` for "the following theorem"); the argument after it is plain paragraphs, since no "Proof" is printed.
- **Q. E. D.** (small capitals, flush right): plain text at the end of its paragraph. (see PDF 88)
- **Ellipsis**: ". . ." / ". . . ." kept as printed, with spaced periods.
