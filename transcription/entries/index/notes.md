# Notes: Index (entry `index`, PDF 331–334, printed 297–300)

## What was done

- I read both OCR texts (Tesseract and the library's) and checked every entry against
  300-dpi zooms of each column, plus 600-dpi zooms where the reading was in doubt
  ("266;", "183"). The Tesseract text is badly cropped on the left edge of PDF 331 and the
  right edge of PDF 332. The page images are clean and complete.
- Structure: one `<p>` per alphabetical group (`index-a` … `index-w`), each holding a
  `<ul marker="">` with one `<li>` per printed entry, in the printed order. Turn-over lines are
  joined into their entry. Words hyphenated at a line end are joined (prob-lem, uni-form,
  determina-tion, shorten-ing, pen-dulum, dif-ferent, impor-tance, magni-tude, re-quired,
  ac-celerated). "Rope-making" keeps its hyphen because the hyphen falls mid-line.
- A rule that stands for a repeated heading is written as one `<mdash/>`, and two rules as
  two dashes separated by a space ("Accelerated motion … / ——— ——— reduced to …",
  "Falling bodies … / ——— ———, laws of", "Inclined plane … / ——— ———, used to …").
  The rule lengths vary in print; here they are typography. Whether a comma follows the rule
  is kept as printed.
- Italic Italian headwords (Accelerandosi, Accelerazione, Canne, Energia, Forza,
  Frequenza, Mole, Momento ×2, Periodo, Peso, Tritono, Vigore) are
  `<foreign xml:lang="it">`. *et sq.* and *in vacuo* are `<foreign xml:lang="la">`, following
  the conventions. The italic *importance* ("Moment, used in sense of importance") is `<em>`.
  "Potenza" (PDF 333) is printed in roman type and is kept plain.
- Quotation marks are `<q>`: "dilute", "Natural", "in potenza," (the comma falls inside the
  closing quote, as printed), "Sublimity".
- Page comments are inside the lists at each printed page's first entry: page 298 begins with
  "Continuous quantities", page 299 with "Marsili", page 300 with "Resultant".
- The headpiece and tailpiece ornaments, and the running heads, are left out. No
  `left-out.yml` is needed: these pages show no other text.
- Displays: none on any page; the file has none.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer

1. **Page numbers kept as plain text (all pages).** The index has about 600 page
   references into every other entry. They are kept as printed, with no `xref` and no
   `XREF` comment on each one: a comment on every number would bury the list. The
   other entries' `<!-- page N (PDF M) -->` comments are enough for a script to link
   them later. If the book wants them linked, that is a mechanical later job.
2. **Impenetrability (PDF 332, right column).** The original sets "Impenetrability of matter,
   49, 51, 61" right under "Huygens, v", and the space that separates the groups comes
   after it, before "Impulsive forces". I put it in the I group, with a comment.
3. **"Momentum, 258, 259, 263, 266; 269, 270" (PDF 333).** The mark after 266 sits close
   against the 6. It looks like a comma with a dot over it, so I read it as a semicolon (the
   library OCR reads it the same way). Comma or semicolon, the meaning is the same.
4. **"Composition of motions, 244, 257, 267" (PDF 331).** The library OCR read "257;", but
   the zoom shows a comma.
5. **"Principle of virtual work, 183" (PDF 333).** The final 3 is faint, and both OCRs lost
   it. At 600 dpi it reads 183. Note that "Virtual work, principle of" points to 291.
6. **Speck after "Monochord, 99" (PDF 333).** It is a speck, not punctuation, and is not
   transcribed.
7. **"Canne = fathom" (PDF 331)** has no page number in print. Kept as printed.

## Looks wrong in the original (kept as printed)

- PDF 333: "Mersenne, M, v." has a comma after the initial and a full stop after the page
  number, where "M., v" was probably meant. It carries an `<!-- As printed -->` comment.
- PDF 332: *Energia* is sorted before "Elzevir". Kept in the printed order.
- PDF 334: "Sacrobosco (John Holywood) 57" has no comma before 57. Kept as printed.
- PDF 332: "Guevara (di) Giovani" is kept as printed.

## Renumbered divisions

None.

## Conventions to add

- Index layout: one `p` + `ul marker=""` per alphabetical group, one `li` per printed entry.
  A rule standing for a repeated heading is written as `<mdash/>`, one per rule.
- Page numbers in the index are kept as plain text (see judgment 1).
