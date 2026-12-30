# Notes: Translators' Preface (printed v–vii, PDF 13–15)

## What was done
- Read the OCR text (`./scan pagetext 13 15`) against the three page images, and zoomed into the epigraph (PDF 13), where the type is small and accented.
- Wrote `source/entries/preface.ptx`: the epigraph, eleven paragraphs, the signatures, and the place and date, with page comments for v, vi and vii.
- `./scan validate`: clean, and every reference has its target.
- PDF 16 (viii) is blank. Nothing on PDF 13–15 belongs to another entry, so `left-out.yml` is not needed.

## Judgments for the reviewer
- **Title** (PDF 13): printed in capitals, "TRANSLATORS' PREFACE". Written as "Translators' Preface". The survey has "Translators' preface".
- **Epigraph** (PDF 13): PreTeXt has no `epigraph` in a `preface` (validation refused it), so it is a `blockquote` with an `attribution`, just after the title. The page prints it above the heading. The French is wrapped in `foreign xml:lang="fr"`. "accéléra-/trices" is joined at the line end. The source is "Lagrange *Mec.* *Anal.* I. 221.", with *Mec. Anal.* as a `pubtitle`. "Mec" has no accent on the page.
- **Book titles in italic** are `pubtitle`: *Light*, *Principia*, *Mechanics*, *Dialogues on Astronomy*, *Two New Sciences*, *Le Mechaniche*, *De Motu Accelerato* (PDF 13–14).
- **"[*Trans.*]"** (PDF 14): written as `[<em>Trans.</em>]`, following the conventions.
- **Hyphens**: words broken at a line end are joined (re-ferred, Dia-logues, Pro-fessor, presenta-tion, As-tronomy, signa-ture, lan-guage, modern-ity, trans-lators). Hyphens printed mid-line are kept: "country-men" (PDF 13), "foot-note" (PDF 14). "life time" (PDF 13) is two words, as printed. "foot-note" and "footnotes" both appear in one passage on PDF 14, each kept as printed.
- **Signatures and date** (PDF 15): set as separate paragraphs, as in `dedication.ptx`. Small capitals ("de", "Evanston, Illinois") are written in ordinary case; "February" is italic, as printed.
- **References to other entries**:
  - "Dialogue of the Third Day" (PDF 14): `xref` to `ch3`.
  - "his Introduction" (PDF 15): `xref` to `introduction`.
  - "the chapter on Strength of Materials" (PDF 15): an XREF comment, probably `ch2`, the Second Day.
  - "those pages which discuss the nature of Infinity" (PDF 15): an XREF comment, probably a passage in `ch1`.
- **Terms**: the preface defines none.

## Looks wrong in the original (kept as printed)
- PDF 13, epigraph: "forces accélératrices or retardatrices". The French should be "ou", but the page clearly prints "or" (checked at 600 dpi). It has an `As printed` comment.

## Unreadable
- None.

## Renumbered divisions
- None.

## Conventions to add
- An epigraph on a front-matter `preface` is a `blockquote` with an `attribution`, since the schema allows no `epigraph` there.
