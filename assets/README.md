# LorkoLab Brand Assets

This directory holds the static brand marks referenced by `lorkolab.github.io` and `.github/profile/README.md`.

## Active Asset Slots

| File | Purpose | Format & Recommended Size |
| :--- | :--- | :--- |
| `raccoon-mark.svg` | Primary geometric raccoon icon, hero badge, and browser favicon | Flat 2D SVG (`128x128` viewBox, sharp corners) |
| `lorkolab-lockup.svg` | Horizontal lockup (raccoon mark + `LORKO LAB` wordmark) for header & GitHub org README | Flat 2D SVG (`420x96` viewBox) |
| `raccoon-mark.png` *(optional)* | Raster fallback / Google Play & social avatar export | PNG (`512x512` or `1024x1024`) |
| `lorkolab-lockup.png` *(optional)* | Raster fallback for platforms without SVG support | PNG (`1260x288`, 3x) |
| `og-card.png` *(optional)* | Open Graph social preview card | PNG (`1200x630`, `#0F1722` background) |

## Replacing Placeholders

To swap in finalized vector or PNG artwork without modifying HTML:
1. Overwrite `raccoon-mark.svg` and/or `lorkolab-lockup.svg` in place, keeping the same filenames.
2. Add optional PNG exports (`raccoon-mark.png`, `lorkolab-lockup.png`, `og-card.png`) to this folder when ready.

## Palette Reference

- Background: `#0F1722`
- Surface: `#162032`
- Accent: `#F59E0B`
- Off-White: `#F4F7FA`
- Muted: `#94A3B8`
- Blueprint / Border: `#334155`
