# Notes: ch2, Second Day (printed pp. 109–152, PDF 143–186)

## What was done

- I read every page image (PDF 143–186) beside `./scan pagetext`. The prose comes from the OCR,
  corrected against the image. Formulas, italic Italian and Latin, the footnotes, and every line the OCR
  had mangled (mostly lines next to a National Edition mark or a figure) were read on the page image,
  with 300-dpi zooms where the type was small or dense.
- I wrote the whole entry into `source/entries/ch2.ptx`. It has 44 page comments, the National Edition
  marks [151]–[189] inline, 13 footnotes and 26 figures (Figs. 14–39, cropped from the scan). It also has
  8 `proposition`s (I–VIII), 1 `corollary`, 3 `theorem`s, 1 `lemma`, 4 `problem`s, and 1 `blockquote`
  (the Ariosto verse).
- There are no displayed formulas on these pages. Every proportion is set in the line.
- `./scan validate`: clean, and every reference has a target.
- No macros were added to `main.ptx`. No left-out.yml is needed: PDF 143 opens with the heading, and
  PDF 186 ends with "END OF SECOND DAY.", so no text from outside the entry appears on them.
- **A stray file:** a mistyped command made `assets/ch2-figure-tmp.pdf` and `.svg`, a 1×1-point crop.
  Nothing uses it. I cannot delete it with the commands allowed, so please remove it.

## Conventions to add (choices the conventions file does not make)

1. **Propositions with a printed Roman numeral** ("Proposition I", in small capitals, centred): a
   `proposition` with the bare numeral as `title` and `<!-- Original: Proposition I -->`. The argument
   that follows is plain paragraphs, because no "Proof" is printed.
2. **"Corollary"** (centred small capitals, unnumbered): a `corollary` with no title.
3. **The unheaded enunciations** set in a narrower measure follow the ch1 rule: the block the text
   names. That gives a lemma for "the following lemma", a theorem where the text calls it "this theorem",
   and a problem where it says "problem" or the statement is a task ("To find…", "show how: Given…").
4. **Verse quotation with a footnote** (PDF 165): a `blockquote` of one `p` per verse line, since a
   `poem` line may not hold an `fn`. The opening-only quotation marks are written with `lq`/`rq`.
5. **Figures**: an empty `caption`, the printed number in the `Original` comment, and the asset named
   by the printed figure number (`ch2-figure-14`). This is the same as ch1, where figure and number
   happened to coincide.
6. **"End of Second Day."** (small capitals, centred) is a closing `p` in ordinary case, as in ch1.
7. **A reference to a figure by number** ("Using Fig. 25", PDF 164) is an `xref` with `text="custom"`
   and the printed words.

## Renumbered divisions

None.

## What looks wrong in the original (kept as printed, no correction made)

I found no clear misprint. The OCR offered many candidates ("amin", "FF", "AFB", "toO", "D;;"), and all
of them read correctly on the image. These places look odd but read as printed; a reviewer may want to
look:

- PDF 151 (p. 117): Simplicio says the two weights "BD and E" act like "the entire weight BD together
  with twice the weight E suspended at the middle of the lever BC". Kept as printed.
- PDF 173 (p. 139): "the maximum supported at the middle of the cylinder D". D is the midpoint of AB
  in Fig. 32. Kept as printed.
- PDF 186 (p. 152): "Let ABE denote a tube", and after that "the tube AE". Kept as printed.

## Damaged or cut print (sensible reading kept, with a comment)

- PDF 170 (p. 136), right edge, "Secondly,": the comma is lost in the shadow of the binding and is
  supplied.
- PDF 168 (p. 134), right edge, "In the first place,": the punctuation is cut and supplied. The other
  cut line ends there ("that", "same", "single", "having", "when", "the") are certain.
- PDF 185 (p. 151), "the diameter IL: which is the desired result": the page prints a single raised
  point after IL. I read it as a colon; a semicolon is equally possible. The meaning does not change.
- PDF 183 (p. 149), footnote: "not a parabola but a catenary the equation of which": no comma is
  printed after "catenary" (checked on a zoom). Kept.

## Judgments a reviewer should check

- **Proposition III (PDF 152).** The statement and its proof are printed as one paragraph at full
  measure. I end the statement at "…in proportion [159] to the square of the length." and start the
  plain paragraphs with "In order to prove this". There is a comment at the place.
- **Proposition I (PDF 149).** The statement is printed at full measure, not indented. I end it at
  "…exceeds its thickness.", where the paragraph ends.
- **Proposition VIII (PDF 161).** It is printed as "Proposition" although it is a problem ("to find the
  diameter"). I kept the class the heading gives.
- **The unheaded blocks** are classed as in the table in manifest.md:
  - PDF 172, "If upon a cylinder…", is a theorem: the text calls it "this theorem" (PDF 173).
  - PDF 185, "Given a hollow tube…", is a theorem ("By use of this theorem").
  - PDF 184, "In the case of two cylinders…", is a theorem.
  - PDF 164, 167, 173 and 185 are problems.
- **Terms** marked as defined:
  - "lever" (PDF 144, "which we call a lever").
  - "taking it in an absolute sense", "moment", "compound force" (PDF 147).
  - "absolute resistance to fracture" (PDF 149, "if now we define").
  - "air animals" (PDF 167).
  - "parabolic solid" (PDF 178; cited later as "what we have called the parabolic solid").
  - "mixed triangle" (PDF 179, at its description "whose sides are BP and PA, and whose base is the
    parabola").
  - "annulus" (PDF 184, "By annulus is here meant").
- **Footnotes holding indented lines**, all run together into one line because an `fn` holds no blocks.
  Each place has a comment:
  - PDF 174: the two problems.
  - PDF 165: the two Italian verse lines.
- **The footnote split across PDF 149–150** carries an inline comment at the page break, not a second
  page comment.
- **"ex æquali"** (PDF 148, 163, 164, 186): the 300-dpi zoom on PDF 148 shows the æ ligature, not ch1's
  œ. I wrote æ throughout. The OCR's "ex equali" on 164 and 186 is the same æ on the image.
- **References inside the entry**, given as `xref`s:
  - "Using Fig. 25" (PDF 164) points to `ch2-fig-25`.
  - "this theorem" (PDF 173) points to `ch2-thm-rectangles`.
  - "the lemma just demonstrated" (PDF 177) points to `ch2-lemma-levers`.
  - "this theorem" and "the preceding proposition" (PDF 185–186) point to `ch2-thm-equal-cylinder`.
- **Other references** were left as printed, with no XREF:
  - "as we remarked at the outset" (PDF 159) and "the proposition to which I referred, at the very
    beginning of our discussion" (PDF 159). They point loosely back to the First Day and name no
    numbered place.
- **"Prop. VI"** in the footnote on PDF 159 is an `xref` to `ch2-prop-VI`.
- **Speakers' names** are in ordinary case, as in ch1. The bracketed Italian is
  `foreign xml:lang="it"`, and convertendo, componendo, permutando, ex æquali and perturbata are
  `xml:lang="la"`.
