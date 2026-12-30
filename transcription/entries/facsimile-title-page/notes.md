# Notes: facsimile-title-page (PDF 23, printed p. xv)

## What was done
- Read the page image, both OCR texts (Tesseract and the library's), and zooms of every line (`zoom/top.png`, `middle.png`, `bottom.png`, `date.png` at 600 dpi, `device.png`).
- Transcribed the Italian title page as one paragraph for each printed line or group of lines, each wrapped in `<foreign xml:lang="it">`; the italic lines ("intorno à due nuoue ſcienze", "del Signor", "Con vna Appendice …") are also `<em>`.
- Cropped the printer's device as `assets/facsimile-title-page-figure-1` (PDF 23, box 94 325 158 128 pt) and checked that the crop holds the whole woodcut. It is a bare `<image>` with a description, because PreTeXt allows no `figure` in a `preface`: validation rejected the figure.
- `./scan validate`: clean.

## Judgments for the reviewer (all PDF 23)
1. **Title.** The page prints no heading, and the Table of Contents (PDF 31) does not list the page. The placeholder's title, from the survey, is kept, with a comment saying so.
2. **Case.** Lines set in full capitals (DISCORSI E DIMOSTRAZIONI MATEMATICHE, GALILEO GALILEI LINCEO, IN LEIDA) keep their capitals. Lines in capitals and small capitals ("Mecanica & i Movimenti Locali") are in ordinary case, following the skill's rule for small capitals. The date's small-capital numerals are written "M. D. C. XXXVIII.".
3. **Long s** is kept as printed (ſcienze, Filoſofo, Sereniſſimo, Toſcana, Appreſſo, Elſevirii), as are the period's u/v spellings (nuoue, vna, grauità).
4. **Line grouping.** "DISCORSI / E / DIMOSTRAZIONI / MATEMATICHE," is one paragraph, as are "Attenenti alla / Mecanica & i Movimenti Locali;" and "Filoſofo … Sereniſſimo / Grand Duca di Toſcana.". The line breaks themselves are typography.
5. **Device.** Its position (between the appendix line and "IN LEIDA,") is kept. The motto on the ribbon, NON SOLUS, is given only in the description, since it is part of the woodcut.

## Faint marks (kept at their sensible reading, commented in the source)
- A speck above the A of "Attenenti": not an accent.
- The last I of "Locali" is broken. The semicolon after it is clear.
- A faint second dot after "Toſcana.".
- A worn mark over the u of "alcuni".
- The marks after "D" and "C" in the date look somewhat like commas at 600 dpi; read as full stops, like the one after "M".

## What looks wrong in the original
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Facsimile pages of Italian title pages: `<foreign xml:lang="it">`, long s kept, full capitals kept, capitals and small capitals in ordinary case.
- A picture in front matter (`preface`) is a bare `<image>` with a description, not a `figure`.

## Left out
Nothing (the page holds only this entry).
