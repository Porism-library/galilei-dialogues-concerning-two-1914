# Notes: Introduction (printed pp. ix–xiii, PDF 17–21)

## What was done
- I read both OCR texts (Tesseract and the library's) against all five page images, and zoomed
  into the places where they might differ: the italic, the signature and dateline, and the quoted Appendix title.
- The entry is prose only: no mathematics, displays, footnotes, figures or cross-references.
  Display count: 0 on every page, and 0 in the file.
- `./scan validate`: clean, and every reference has its target.

## Judgments for the reviewer
- PDF 17: the opening "WRITING" (decorated initial W and small capitals) is set in ordinary case as "Writing". The
  ornamental headpiece and the decorated initial are not transcribed (there is a comment in the file).
- PDF 17: the page prints no page number; the page comment calls it "[ix]".
- PDF 17: Sarpi's exclamation "To give us the Science of Motion, …" is printed in roman type
  without quotation marks. I kept it that way, with no `q`.
- PDF 20: the italic quoted title "Appendix containing some theorems … at an earlier date" is
  marked `<q><em>…</em>,</q>`, not `pubtitle`: it is the title of a part of the Leyden edition, not a separate
  book. The comma sits inside the closing quotation mark, in roman. A reviewer may prefer an `xref` to the
  `appendix` entry; I added none, because the sentence is about the 1638 edition.
- Every italic work title (PDF 18, 19, 20, 21) is `pubtitle`. "nullo excepto" (PDF 19) is
  `<foreign xml:lang="la">`. "his new Dialogues", "the four Dialogues" and "the four Days" are roman on the page and plain in the file.
- PDF 21: the signature ("Antonio Favaro.", flush right, small capitals) and the dateline ("University of Padua,
  *27th of October*, 1913.") are two plain paragraphs. I used no signature markup. The italic of the dateline is
  kept as `em` on "27th of October"; the year is roman on the page.
- PDF 21: "two years study" is printed without an apostrophe, and I kept it as printed. It is not marked as a misprint.
- The "ct" ligature (intellect, fact, projectiles) is written as plain letters. "de’ Medici" is written with a straight apostrophe.
- Words hyphenated at a line end were joined (witnessed, accustomed, resistances, questions, fragments,
  completion, mentions, however, condemned, consulted, Giovanni, manuscript, published, followed,
  because, material, dealing, Edition, determined, measure, Mechanics, Dialogue, Dialogues).
  "title-page", "above-mentioned" and "twenty-two" are printed with a hyphen in mid-line and keep it.
- The margins of PDF 17 and 20 carry pencil ticks (✓, V) in a reader's hand. They are not the book's and were left out.

## Looks wrong in the original
- Nothing.

## Renumbered divisions
- None.

## Conventions to add
- A closing signature and dateline in a front-matter entry: plain paragraphs, the small capitals in ordinary case.
