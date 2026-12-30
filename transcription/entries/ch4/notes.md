# Notes: ch4, Fourth Day (printed pp. 244–294, PDF 278–328)

## What was done

- Read every page image (PDF 278–328) beside both text layers. The words come from the
  library's text layer (`./scan pagetext … library`), which is from a scan with full
  margins: the project's own OCR loses the last letters of many lines where the right
  edge is cropped. Every line was checked against the page image, and dense or uncertain
  places were zoomed (zooms in `zoom/`).
- Wrote `source/entries/ch4.ptx`: an `introduction` holding Salviati's opening speech,
  then one `section` "The Motion of Projectiles" (the only heading in the Day) running to
  "End of Fourth Day." Fourteen propositions, three corollaries, one lemma, one example,
  21 figures, five table parts, 7 footnotes. Page comments at every printed page;
  National Edition marks [269]–[313] inline, as in the other Days.
- Cropped Figs. 106–126 with `./scan crop`, each checked on the crop, with positions
  taken from `./scan lines` (the page images are not all at the same scale). The figure
  labels "Fig. N" are left out of the crops.
- Nothing on my pages belongs to another entry; no `left-out.yml` is needed.
- `./scan validate`: clean; every reference has its target.

## Structure and markup judgments (for the reviewer)

- **Opening speech** (PDF 278): printed before the heading "THE MOTION OF PROJECTILES",
  so it is the chapter's `introduction`; the speaker is printed in full ("SALVIATI.") and
  kept so.
- **Theorem III, Proposition III** (PDF 292): the heading is followed at once by a
  full-measure paragraph that sets the problem ("Let the motion take place … the length
  ac."), with no narrower enunciation. I put that paragraph in the theorem's `statement`
  and the proof ("Take as as a mean proportional…") after it. A reviewer may prefer an
  empty statement or a plain paragraph.
- **Class words.** "Proposition V, Problem", "Proposition VI, Problem", "Problem.
  Proposition XI–XIII" → `problem` titled "Proposition N"; "Theorem. Proposition VII–X" →
  `theorem` titled "Proposition N". **Proposition XIV** (PDF 322) prints no class word;
  it is a `problem` (its proof opens "The problem is easily solved").
- **Corollaries** after V, VII, X: `corollary`. The corollary of VII (PDF 309–310) is set
  in the full measure; I took its whole paragraph (to "a shorter range.") as the statement.
- **Lemma for the following Proposition** (PDF 312): `lemma` titled "For the following
  Proposition".
- **Example.** (PDF 320, italic run-in): an `example` block, ending at "6710 for the
  altitude of bf."; the paragraph after it ("It will be worth while to add a third
  table…") is plain.
- **Tables** (PDF 318–322). The amplitude and altitude tables are printed side by side
  on p. 284 and continued, headings repeated, on p. 285; each page's part is a `table` of
  its own with the printed title (so the four tables keep the printed page layout). The
  third table runs from p. 287 to p. 288 with its column headings repeated; it is one
  `table` with a page comment between the rows for 38°/83° and 39°/84°. The unlabelled
  number columns have empty header cells. Degree signs only in each column's first row,
  as printed. "infinita" (90°) is `foreign` Italian. Every number was read on a 300-dpi
  zoom.
- **National Edition marks** before a heading open the block's statement ([269], [280],
  [296], [297], [305], [308]); [304] closes the paragraph before the tables; [307],
  printed above the third table's title, is a paragraph of its own (as ch3 did with
  [268]).
- **Footnote on Theorem II** (PDF 291): two paragraphs in print (Latin enunciation, then
  "For the justification…"), joined in one `fn` since `fn` holds no `p`.
- **Defined terms**: projection (278), parabola (280), height and amplitude (294),
  sublimity (294), altitude (294, in the reminder paragraph where the word first appears).
- **pubtitle**: Archimedes' *Mechanics* (PDF 285, printed in roman type) and Aristotle's
  *Questions in Mechanics* (PDF 325, italic).
- *in so far as the projectile is concerned* (PDF 304, italic, quoting the speaker's own
  words): `em`.

## References

- "See p. 169 above" (PDF 292 footnote) → `ch3-assumption-equal-heights` (the assumption
  on printed p. 169 that speeds acquired down planes of equal height are equal).
- "see p. 266 below" (PDF 291 footnote) → paragraph `ch4-potentia` (p. 266, "in potenza").
- "[p. 257]" (PDF 300) → `ch4-prop-II`; "Proposition III" (PDF 300) → `ch4-prop-III`;
  "[V]" (PDF 308) → `ch4-prop-V`; "[Prop. IV]" (PDF 309) → `ch4-prop-IV`;
  "[by Proposition VI]" (PDF 312) → `ch4-prop-VI`; "the preceding lemma" (PDF 313) →
  `ch4-lemma`; "[Cor. Prop. V]" (PDF 314) → `ch4-prop-V-cor`; "the third paragraph below"
  (PDF 316 footnote) → paragraph `ch4-third-proportional` (Salviati's answer, PDF 317).
- No cross-entry `XREF` comments were needed.

## Looks wrong in the original (kept as printed)

- **PDF 327**: "Hence nf bears to fi the same ratio as that of *cb* to d" — the 600-dpi
  zoom shows "cb" clearly; the argument (d the mean proportional between ob and be)
  requires "ob". Kept, with an `As printed` comment.
- **PDF 321 table**: altitude for 60° printed 8600 (the tangent gives 8660; the
  sublimity beside it, 2887, is 25,000,000/8660); altitude for 70° printed 13237 (the
  tangent gives 13737; sublimity 1819 = 25,000,000/13737). Both confirmed on zooms; kept,
  with comments. Other small departures of a unit in the last place (e.g. amplitude
  8659 for 60°, altitude 5173 for 46°) are the rounding of the time and are not marked.
- **PDF 293**: "the speed at c is to that at b as ca is to sa, that is, as the time of
  fall through ab." — reads incomplete but is printed so; not marked.
- **PDF 314**: Proposition XI asks "to find its altitude", while the proof begins "it is
  required to find the sublimity"; printed so; not marked.

## Faint marks (not questions)

- PDF 296: a speck like a full stop after "if" in "then if we turn"; kept as "if we",
  with a comment.
- PDF 309: in "gn²: gk² = gk²: gm.²" the full stop stands before the last exponent; the
  formula is written with the stop after it, with a comment.

## Checked and found as printed (not OCR errors)

- PDF 309: "as cg or (hg) is to gk" — clearly "hg" at 600 dpi (and hg = cg by the
  tangent property, so it is right).
- PDF 311: "dh:hi = ih:hl", "hl is equal to fe", "sublimity hl" — read on zoom.
- PDF 281: "the triangles deg and dcb", "the line ea will bear to the line ca".

## Renumbered divisions

None (the one section is unnumbered in print; PreTeXt numbers it 4.1).

## Conventions to add

- Points named by italic lower-case letters in the Fourth Day are written as plain math
  letters, `<m>bd</m>`, rectangles as `<m>id.dk</m>`, proportions `<m>hg:gk = gk:gl</m>`
  (no `\mathrm`, since the print sets them italic).
- `c>d` (PDF 327) is written `<m>c \gt d</m>`.
- Tables printed across a page break with repeated headings: one `table` per printed
  title per page; a table whose title is not repeated is one `table` with a page comment
  between rows.

## Effort

One session; pass 1 and 2 together page by page, then figures, validation and notes.
