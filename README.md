# Insignia Library (house style)

Shared, traceable raster library of common US military heraldic elements for the Memorial Shadowbox and sibling projects. Every sheet is a clean flat-fill render that Sergio traces by hand into SVG.

## House-style rules

- Flat warm-gold fill `#C9A449`, uniform bold dark-ink outline `#1B150A`.
- No gradients, no shading, no 3D, no texture.
- No text or labels on the art (the only exception is the literal ribbon-device letters V, C, M and the numeral 2).
- Raster only (PNG/JPG). **No AI-drawn SVG vectors.** Traced SVGs are authored by hand from these renders.
- One unified eagle model in several poses; shield, talon articulation, talon props and mirror are swappable layers (see `specs/phase0-usn-uscg-rating-badges.md` §7).
- Placement, bounding boxes and regulation ratios still follow the official specs; only the motif drawing is unified.

## Categories

| Folder | Contents |
|---|---|
| `shared-motifs/` | Unified eagle 4 poses, 4 use cases, talon articulation, 36-element 3×12 master sheet, style reference |
| `shoulder-patches/` | Enlisted chevrons & rockers (angled and curved), remaining chevron/stripe/cavity shapes |
| `navy-whites/` | Navy Whites enlisted insignia E-2 to E-9 (transparent PNGs) |
| `uscg-whites/` | USCG enlisted insignia E-2 to E-9 with Coast Guard shield on E-4 to E-9 (transparent PNGs) |
| `officers/` | Commissioned officer rank insignia O-1 to O-11 (transparent PNGs, house style) |
| `warrants/` | Warrant officer rank insignia: USA W-1 to W-5, USMC W-1 to W-5, USN W-1 to W-5, USCG W-2 to W-4 (transparent PNGs, house style) |
| `imported-svgs/` | Rank insignia SVGs imported from `sergioSHKLR/nametag` |
| `collar-devices/` | Officer bars, oak leaf, flag star, warrant bar, Chief fouled anchor, USMC EGA, Army enlisted disk, crossed swords |
| `ribbon-devices/` | Service star, oak leaf clusters, V / C / M devices, arrowhead, numeral, clasp bar |
| `medal-obverses/` | Pixel crops of existing renders: circular & hexagonal planchets + heater shield frame; circular eagle medal obverse |
| `specs/` | Phase 0 USN & USCG rating-badge spec pack (governing specs, ratios, era timeline, `house.eagle` contract) |

`catalog.json` indexes every sheet and every element: element ID (`house.eagle.*`, `house.star.5pt`, …), category, sheet path, grid cell (row/col), primary uses and status (`rendered_for_tracing`).

Grid cells are numbered from the top-left, rows top to bottom, columns left to right.

## How downstream repos use it

Downstream repos (`memorial`, `awards`, `nametag`, battle streamers) do **not** embed these rasters in final keepsakes. The workflow is:

1. Pick the element ID from `catalog.json` and open its sheet/cell.
2. Sergio traces the cell by hand into a clean SVG named after the element ID (for example `house.star.5pt.svg`).
3. The traced SVG is committed to a `traced/` folder (added once traces exist) and inlined at build time by each downstream repo's build step, colored per context (gold, silver, bronze) via fill/stroke swaps.
4. Composed insignia (rating badges, collar rank, medal obverses) follow the recipes in `specs/`, which reference element IDs and keep regulation placement ratios.

## Known render caveats

- `shoulder-patches/chevrons-missing-2x3.png`, top-left: the USSF chevron stack rendered with pointed apexes rather than the flat-apex faceted Space Force shape (one regeneration attempt). Treat as a placeholder until re-rendered or corrected in tracing.
- `ribbon-devices/ribbon-devices-3x3.png`, row 1 right: the "double oak leaf cluster" rendered as two separate oak leaves.
