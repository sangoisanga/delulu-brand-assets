# delulu logo v1: design notes

## Design decisions

- **Beetle with a star.** The beetle is inspired by the Gourai Beetle idea. The star stands for the dream in "delulu". The horns curve inward and hold it.
- **Two backs.** Armour is the main logo and reads as a mecha shell. Shine is a softer version for playful uses.
- **Thick horns and short legs.** Fine details disappear at small sizes. Thick shapes keep the beetle readable at 16 px, so one drawing works at every size.
- **Black and Deep Blue.** Two colours keep printing simple. Night Blue exists only for the Shine shell on dark backgrounds.
- **Print first.** Deep Blue is defined as C100 M85 Y5 K15. The screen value `#1F366F` is converted from it with the macOS Generic CMYK profile.
- **Custom wordmark.** The name is drawn from circles and straight strokes. It uses no font, so there is no font licence.

## Test results (logo-design skill v1.4.5, 2026-12-11)

| Test | Result |
|---|---|
| `svg_audit.py` on all 15 SVG masters and favicons | 99 to 100 out of 100. No failures, no warnings. |
| Strokes | All strokes are filled shapes. Ready for print, vinyl and embroidery. |
| 16, 32 and 48 px | Reads as a beetle at all three. The star is lost at 16 px. |
| One colour, black and white | Pass. The cut-outs keep the shell shape. |
| Dark backgrounds | Pass with the `-dark` files, on `#111111` and on Deep Blue. |
| Dark-mode favicon | Pass. Checked in headless Chrome with dark mode forced on. |
| Blur, mirror and 180° rotation | Clean outline. No unwanted shapes or meanings. |
| Greyscale | Frame and panels stay apart. |
| Library check | 0 beetle logos among the skill's 1,432 reference logos. |
| `favicon.ico` and PNG icons | Light mode only. Browsers that support `favicon.svg` use the SVG, which switches for dark mode. |
