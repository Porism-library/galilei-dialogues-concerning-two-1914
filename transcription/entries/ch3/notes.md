# Notes: ch3, Third Day (printed pp. 153–243, PDF 187–277)

## What was done
- Read every page image (PDF 187–277) with `./scan pagetext` beside it; prose from the OCR checked against the
  image, every proportion, square and inequality read from zooms.
- Wrote `source/entries/ch3.ptx`: from the heading "Third Day" to "End of the Third Day." and the mark [268]
  under it (PDF 277). 91 page comments (pp. 153–243), 66 figures (Figs. 40–105) cropped to `assets/ch3-figure-N`,
  69 blocks, 7 footnotes. No macros added. Nothing on these pages belongs to neither neighbour, so there is no
  `left-out.yml`.
- `./scan validate`: clean, every reference has its target.

## Structure (judgments to check)
- The heading "CHANGE OF POSITION. [De Motu Locali]" (PDF 187) is a section titled so (3.1), since PreTeXt allows
  no title on an `introduction`; "Uniform Motion" (PDF 188) and "Naturally Accelerated Motion" (PDF 194) are
  sections 3.2 and 3.3. The printed headings are unnumbered; PreTeXt adds 3.1–3.3.
- "Theorem I, Proposition I" etc.: `theorem` with title "I, Proposition I"; "Problem I, Proposition XIII":
  `problem` with title "I, Proposition XIII". The theorem/proposition count restarts in the second section, so
  ids are `ch3-uniform-prop-*` and `ch3-accel-prop-*`.
- Definition (PDF 188) `definition`; Caution (PDF 188) `remark` titled "Caution"; Axioms I–IV `axiom` with the numeral
  as title; the three Scholia (PDF 214, 247, 273) are `remark`s titled "Scholium" (the extent of the second is
  discussed below).
- Unheaded enunciations in a narrower measure: the definition of uniformly accelerated motion (PDF 203,
  `definition`), the Author's single assumption (PDF 203, `assumption`), and Viviani's theorem on equal heights
  (PDF 218, `theorem`, "the following theorem").
- Corollary I of Prop. II (PDF 209–210): the paragraph "While, therefore, during equal intervals…" is taken to
  belong to the corollary.
- Problem XI, Proposition XXVIII (PDF 256) has no separate enunciation: its first full-width paragraph, up to
  "…over both AE and EB.", is taken as the statement.
- The lemmas on PDF 269 (two) and 270 print statement and proof in one full-width paragraph; each statement is
  taken to end at the "Then, I say, …" sentence.
- Scholium after Prop. XXIII (PDF 247–252): taken to run on through the dialogue-less discussion to "This is done
  as follows:" (PDF 252), where Theorem XV begins; the figures 81–84 are placed after the remark.
- Proofs (no "Proof" printed) are plain paragraphs after the block, as in the conventions.
- Figures are placed after the paragraph in which they are printed, or the next break.

## References
- Page references: "p. 175 below" (footnote, PDF 187) → Corollary I of Prop. II (on p. 175, odd numbers);
  "[p. 157 above]" (PDF 209) → Theorem IV, Prop. IV of uniform motion; "[p. 184]" (PDF 251) → Viviani's theorem.
- "the second proposition of the first book" (PDF 224) → uniform-motion Theorem II; "Proposition I" (PDF 220) →
  uniform-motion Theorem I; "Prop. VII", "Corollary I of Prop. VI", "Corollary II of Proposition VI",
  "Proposition XIX, corollary", "[Lemma]" (PDF 272, two) → `xref`s to the blocks meant. The first "[Lemma]" on
  PDF 272 (DC a mean proportional between AC and CB) is linked to the lemma on PDF 269; the second (CF greater than
  CB) to the lemma on PDF 270 — reviewer, check.
- "the figure just before the last" (PDF 226) → Fig. 57.

## Looks wrong in the original (kept as printed, each with an `As printed` comment)
- PDF 211: National Edition mark printed "[212[" (opening bracket for closing).
- PDF 219, footnote: ends "Q. D. E." (for Q. E. D.); no full stop after the first formula.
- PDF 224: "E. D." alone (Q. missing). PDF 264: "E. F." alone.
- PDF 213: "true and valid" with no full stop. PDF 221: Prop. IV statement ends "heights" with no full stop.
- PDF 272: "CD:DO = time PS . time PR" — a full stop where a colon (ratio) is meant.

## Faint or damaged marks (kept at their sensible reading, with comments)
- PDF 199: "subtle" printed with a short l. PDF 251: comma after "E" with a speck above (not a semicolon).
- PDF 253: the mark [246] printed with a damaged 6 that looks like 5. PDF 240: a faint mark after "A." before Q. E. F.

## Words checked where the OCR read differently (the page has the word as transcribed)
"subtle" (OCR "subtie"), "time FE" (OCR "FFE", PDF 189), "triangle AEB" (OCR "AFB", PDF 207), "interval AE"
(OCR "AF", PDF 208), "AE" (OCR "AF", PDF 222), "IA" (OCR "JA", PDF 224), "EO" (OCR "KO", PDF 247),
"EI:ID" (OCR "EJ:[D", PDF 255), "angles at B and I" (OCR "J", PDF 268), "Q. E. F." (OCR "Qr BF.", PDF 269).

## Other differences from the original
- The footnote equation on PDF 211 is printed centred on its own line; PreTeXt allows no display in a footnote, so
  it is inline `m` (comment in the source). The entry has no other display.
- Fig. 40 (PDF 189): the left end of the lower line (point G) is cut off at the scan's edge.
- "End of the Third Day." (small capitals, centred) and the mark [268] below it are plain paragraphs.
- Italic Italian/Latin words in brackets are `foreign` (it/la); "vires", "celeritatis momenta", "momentum ponderis",
  "ex mechanicis", "suapte natura", "impetus" (PDF 251), "planum elevatum", "plana", "lationem omnium
  velocissimam", "in quo tempore … descensus", "prima causa" taken as Latin; "momenta" (PDF 207) as Italian as printed.
  "con la proportione perturbata" (PDF 217) Italian after Latin "ex aequali".

## Conventions to add
- "Theorem n, Proposition m" / "Problem n, Proposition m": `theorem`/`problem` with title "n, Proposition m".
- Unheaded corollaries/lemmas: the block without title; Scholium and Caution: `remark` titled so.
- Inequalities between point labels: `\mathrm{EC \lt EF}`.
- A display printed in a footnote is inline `m` with a comment.
- National Edition mark printed above a block heading opens the block's first paragraph.

## Renumbered divisions
None renumbered from a printed label; the three printed (unnumbered) section headings become sections 3.1–3.3
(`ch3-change-of-position`, `ch3-uniform-motion`, `ch3-naturally-accelerated-motion`).
