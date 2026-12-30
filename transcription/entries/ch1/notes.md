# Notes: ch1, First Day (printed pp. 1–108, PDF 35–142)

## What was done

- I read every page image (PDF 35–142) beside `./scan pagetext`. The prose comes from the OCR, corrected
  against the image. Italic bracketed Italian and Latin, numbers, point labels, damaged letters and every
  formula were checked on zooms.
- I wrote the whole entry into `source/entries/ch1.ptx`: 108 page comments, the National Edition marks
  [50]–[150] inline, 13 footnotes, 13 figures (cropped from the scan), 1 `problem`, 3 `theorem`s and 1
  `blockquote`.
- `./scan validate`: clean, and every reference has a target.
- No macros added to `main.ptx`. No left-out.yml: PDF 35 starts with the heading and PDF 142 ends with
  "End of the First Day." and an ornament, so neither page shows text from outside this entry.

## Conventions to add (choices the conventions file does not make)

1. **Speakers' names.** "Salv.", "Sagr.", "Simp." are printed in small capitals. They are written in
   ordinary case at the start of the paragraph, as plain text with no markup.
2. **National Edition page marks** ("[50]", printed centred on a line of their own). They are kept inline
   as plain text "[50]", between the two words whose lines they separate. Where a word is hyphenated
   across the mark ("car-" [64] "ried"), the mark follows the whole word. A mark that falls before a
   speech or paragraph opens that paragraph ("[54] Sagr. …").
3. **Point labels.** Roman capitals in the prose are plain text (the line AB). Proportions and
   rectangles are inline math with the letters upright: `\mathrm{AF:FE=EF:FB}`, `\mathrm{AB.BF}`. The
   rectangle's dot is a baseline period in print and is kept as ".". Italic lower-case labels are math
   letters (`\mathrm{B}b`, `bc`).
4. **Fractions.** A raised numerator, a slash and a lowered denominator (¹/₈, ½, ¼) is `\tfrac{1}{8}`.
   Fractions printed on the line in ordinary figures (1/10, 3/2, 9/4, 90/100) stay as text.
5. **Degrees and minutes.** `<m>60^\circ</m>`, `<m>\tfrac{1}{2}^\circ</m>`, `<m>4'</m>`.
6. **"7 x 25" (PDF 91).** Printed with a roman letter x; written `<m>7 \times 25</m>`.
7. **Bracketed original terms.** `[<foreign xml:lang="it">vasta mole</foreign>]`, with the brackets as
   text. Latin phrases in italics (continuum, ad hominem, in vacuo, vice versa, dividendo, componendo,
   convertendo, ex œquali in proportione perturbata) are `<foreign xml:lang="la">`.
8. **"[Trans.]"** at the end of a footnote: `[<em>Trans.</em>]`.
9. **Small-type insertion** (Galileo's annotation, PDF 116–117): a `blockquote`, since PreTeXt has no
   small type.
10. **Unheaded enunciations** set in a narrower measure: the block they state (`problem` for "the
    following problem", `theorem` for "the following theorem"). The argument after each is plain
    paragraphs, because no "Proof" is printed. PreTeXt then adds headings and numbers that the original
    does not print.
11. **Q. E. D.** (small capitals, set flush right) is plain text at the end of its paragraph.
12. **Ellipsis** ". . ." / ". . . ." is kept as printed, with spaced periods.

## Renumbered divisions

None.

## What looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 53 (p. 19): "multipled" for "multiplied" (checked on a zoom).
- PDF 113 (p. 79): "but his second bottle" for "this second bottle" (checked on a zoom).
- PDF 104 (p. 70): the running head reads "THE NEW TWO SCIENCES OF GALILEO". Running heads are not
  transcribed, so this is only recorded here.

## Damaged print (sensible reading kept, with a comment)

- PDF 128 (p. 94): the "a" of "place" is broken ("pl:ce").
- PDF 137 (p. 103): "whole" is printed with a broken h that looks like "wnole".
- PDF 108 (p. 74): a speck after "as I have said," looks like a period; ignored.
- PDF 107 (p. 73): the OCR's "vou" is "you" on a 300-dpi zoom.

## Cut edges in the scan (letters supplied from the sense)

- PDF 125 (p. 91), left edge: the first letter or two of most lines are lost. The words are certain from
  the sense ("start", "demonstrated", "duplicate", "proves", …).
- PDF 132 (p. 98), right edge. The reviewer should check these three supplied words:
  - "has returned and **is** about to begin": the end of the line is lost after "and", and "is" is the
    likely word. Its comment is marked "Supplied".
  - "than that of **a** single blast" and "able to ring **a** bell" are supplied the same way.
  - The other cut words there ("by", "blasts", "would", "spinet", …) are certain.
- PDF 134 (p. 100), right edge. Supplied punctuation, each with a comment: "the fifth**;**", "may be
  sharpened**,**", "derived from the length**,**", "must be sesquialteral**;**". The word endings there
  (to, three, constant, sounding, intervalli, two-thirds, accordingly, …) are certain.
- PDF 140 (p. 106), right edge: "very small equal intervals**;**" has its punctuation supplied. The other
  line ends are certain.

## Judgments a reviewer should check

- PDF 35: the "Interlocutors" line is the chapter's first `p`, because a chapter cannot take a `subtitle`
  (validation refused it).
- PDF 59, 62, 66, 133 and others: terms. I marked as `term` the names the text gives:
  - "first rank men" (PDF 35) and "pack rope" (PDF 44)
  - "empty" (PDF 57) and "bowl" (PDF 61)
  - "circular band" and "round razor" (PDF 62)
  - "squared number" (PDF 65); "squares", "sides" and "roots" (PDF 66)
  - "sesquialteral" (PDF 125) and "fifth" (PDF 133, "which we call the fifth")
  
  I did not mark "ribbon" (PDF 62, "as one might say") or "diapason, i. e. the octave".
- PDF 88 (p. 54): "ex œquali" is printed with the œ ligature, checked on a zoom. The survey's notation
  note gives "æquali". I kept œ as printed.
- PDF 52 (p. 18), "[p. 13 above]": an `xref` to Sagredo's speech on p. 13 ("a million of gold",
  ch1-gold). The footnote on p. 14 ("what Salviati says on p. 18") links to Salviati's speech on p. 18
  (ch1-coin).
- PDF 61/64: the footnotes "Cf. p. 30 below" and "Cf. p. 27 above" link to each other (the two "miracle"
  places).
- PDF 85 (p. 51), "[p. 70, Nat. Ed.]": linked to the paragraph that contains the National Edition mark
  [70] (PDF 56, p. 22), where the expansion argument is made.
- PDF 134 (p. 100), footnote "see p. 103 below": linked to the paragraph that runs from p. 102 to
  p. 103 about size and weight (ch1-size).
- PDF 121 (p. 87): "principles well- / known" is written "well known", following the entry's unhyphenated
  "well known" elsewhere (PDF 40, 47). "to-morrow", "to-day", "pulse-beat(s)" and "semi-circle" (PDF 73,
  mid-line) keep their printed hyphens.
- PDF 73 (p. 39): "semi-circle, CHE" and "semicircle EMC" differ in the print, and both are kept.
- PDF 59 (p. 25): "attraz- / zione" is joined as "attrazzione". The split at "z-z" implies the double z.
- Fig. 9 description: the side labels follow my reading of the cut; the figures will be redrawn later.

## Effort

About 108 page images read and roughly 60 zooms and crops. Figures were cropped with margins checked by a
zoom of the same box. On some pages (PDF 51, 53, 88) the page image as displayed is scaled, so I took
zoom boxes from a trial zoom rather than from the displayed image.
