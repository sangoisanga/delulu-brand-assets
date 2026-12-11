# delulu logo: usage guide (v1)

## The mark

A horned beetle holds a star between its horns. It comes with two backs:

- **Armour** (main logo): black frame and seam with dark blue armour panels.
- **Shine** (second logo): plain dark blue shell with one glossy highlight.

## Colours

Deep Blue is defined in CMYK first. Its screen values are converted from the CMYK master.

| Name | CMYK (print) | HEX (screen) | RGB | Use |
|---|---|---|---|---|
| Deep Blue | **C100 M85 Y5 K15** (master) | `#1F366F` | 31, 54, 111 | Shell panels, brand accent |
| Beetle Black | C60 M40 Y40 K100 (rich black) | `#0B0D14` | 11, 13, 20 | Horns, thorax, frame, legs, wordmark |
| Paper | C4 M3 Y5 K0 | `#F4F1EA` | 244, 241, 234 | App icon tile, light backgrounds, mark on dark backgrounds |
| Night Blue | Screen only | `#3D5BD9` | 61, 91, 217 | Shine shell on dark backgrounds only |

- Use rich black for large black areas. Use plain K100 for small text and fine lines.
- Screen values were converted with the macOS Generic CMYK profile. Ask the print shop for a proof on the real paper.

## Files

| Path | Use |
|---|---|
| `armour/`, `shine/` | `delulu-<back>-symbol.svg`, `-horizontal.svg`, `-stacked.svg`: full colour for light backgrounds |
| `armour/`, `shine/` | `delulu-<back>-symbol-dark.svg`, `-horizontal-dark.svg`: full colour for dark backgrounds |
| `<back>/one-colour/` | Black, white and Deep Blue versions. Cut-outs show the background. |
| `<back>/icons/` | `favicon.svg` (switches for dark mode), `favicon.ico`, PNG icons 16 to 512 px, app icon, `site.webmanifest`, `head-snippet.html` |
| `delulu-wordmark.svg`, `wordmark/` | The name on its own |
| `print/` | PDF masters, and JPGs on white for office use |
| `png/` | 2048 px transparent PNGs of every master |
| `presentation.html`, `slides/`, `overview.png` | Presentation board with mockups |

## Where to use each back

- Use Armour for the site header, favicon and app icons.
- Use Shine for stickers, avatars and merch.
- Do not use both backs side by side.

## Clear space

The space on every side of the logo must be at least the width of one horn.

## Minimum size

- Symbol: 16 px on screen, 6 mm in print.
- Horizontal logo: 100 px wide on screen, 30 mm in print.

## Backgrounds

- On white or Paper: use the full-colour files.
- On black, dark grey or Deep Blue: use the `-dark` files.
- On photos or patterns: use a one-colour version, black or white, whichever has more contrast.
- Do not put the light-background files on dark backgrounds. The black parts disappear.

## Do not

- Do not change the colours or add gradients or shadows.
- Do not stretch, rotate or outline the mark.
- Do not move the star.
- Do not set the name in another typeface next to the mark.
- Do not use the Gourai Beetle name or the show's name with the logo.

## Licence

All rights reserved. See `LICENSE` for what others may and may not do.
