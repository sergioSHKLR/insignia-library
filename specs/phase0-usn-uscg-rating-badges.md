# Phase 0 Specification Pack: USN & USCG Enlisted Rating Badges (E-4 to E-9, 1950–Present)

**Purpose:** Regulation-grounded geometric schematic tables, era rules, and draft JSON recipe schema for United States Navy (USN) and United States Coast Guard (USCG) enlisted rating badges. Designed for the shared military-graphics recipe repository (inlined at build) using Sergio's unified house-style symbol library—no AI-authored SVGs.

---

## 1. Governing Primary Sources & Citations

| Document | Date / Edition | Scope | Notes / Caveats |
|---|---|---|---|
| **MIL-I-15864K (NU)** | 7 Sep 1990 | *Insignia, Embroidered (Men and Women)* — Navy men's Type I rating badges | Covers Class 1 (CPO), Class 2 (PO1), Class 5 (MCPO), Class 6 (SCPO), Class 7 (MCPON). **Classes 3 (PO2) and 4 (PO3) are omitted from this revision.** Fig. 3 caption mislabels senior classes; panels matched by star count. |
| **MIL-I-18496F (NU)** | 21 Nov 1989 | *Insignia, Embroidered (Women)* — Navy women's rating badges | Covers CPO, PO1, SCPO, MCPO (3/4 scale of men's). No MCPON figure; PO2/PO3 omitted. |
| **MIL-I-87097A (CG)** | 18 May 1992 | *Insignia, Embroidered (Coast Guard)* — All CG rating badges | Covers all 7 classes: Class 1 (CPO), 2 (PO1), 3 (PO2), 4 (PO3), 5 (MCPO), 6 (SCPO), 7 (MCPOCG). Includes Coast Guard shield and rocker arc radius. |
| **MIL-I-21899D (NU)** | Historical / tpub | *Insignia, Branch of Service (Collar and Sleeve)* | **Not enlisted petty officer badges.** Type II sleeve rating badges here are Naval Academy & NROTC Midshipmen insignia (90° chevrons, 2" sides, 1/4" spacing). Listed only to prevent conflation. |
| **NAVPERS 15665I / Navy Uniform Regs** | Current (`mynavyhr.navy.mil`) | Art. 4211 (CPO E-7–E-9 & special rating badges) and Art. 4221 (E-4–E-6 rating badges) | Confirms 3-1/4" men's / 2-1/2" women's (3/4 scale) chevron width, color matrix, eagle facing, and special badges (SEAC, MCPON, FLTCM/FORCM, CMC/CSC). |
| **USN Uniform Regulations (1959)** | 1959 ed. (`usnur1959`) | Post-Korea / early Cold War baseline | Confirms post-1958 E-8/E-9 adoption and uniform color pairings. |
| **COMDTINST M1020.6K** | Current USCG Uniform Regs | §4.A.8 (Rating Badges) | Confirms scarlet E-4–E-6 chevrons, gold E-7–E-9 chevrons, and max 1/4" excess backing hem top/bottom. |
| **USCG Uniform Regulations (1980)** | 1980 ed. (`cg1980`) | Cold War USCG baseline | Local PDF has damaged trailer dictionary; historical continuity cross-checked against MIL-I-87097A and M1020.6K. |

---

## 2. 1950–Present Era Timeline (USN & USCG)

Every historical era since Korea (1950) is supported from the start via `by_era` overrides on the recipe:

| Milestone | Era / Date | USN Rule | USCG Rule | Recipe Impact |
|---|---|---|---|---|
| **Eagle facing & sleeve** | 1941–present (all post-Korea eras) | Left sleeve only; perched eagle with expanded wings pointing upward and **head facing wearer's right (viewer's left)**. Pre-1941 right-arm/left-arm split is outside the 1950+ scope. | Same left-sleeve wear, eagle head facing viewer's left, with USCG shield on specialty/lower area as prescribed. | Single canonical pose `house.eagle.perched-left` covers 1950–present. |
| **E-8 & E-9 creation** | 1958 (Career Compensation Act amendment) | Added Senior Chief Petty Officer (E-8, 1 star above eagle) and Master Chief Petty Officer (E-9, 2 stars above eagle). | Same E-8 (1 star) and E-9 (2 stars) structure adopted. | `era_min: 1958` on `e8` / `e9` recipes. |
| **Service Senior Enlisted** | 1967 (USN) / 1969 (USCG) | MCPON (E-9): 3 gold stars above eagle + 1 gold star replacing specialty mark (post-tour keeps 3 gold stars + gold specialty mark or CMC silver star). | MCPOCG (E-9): 3 gold stars above eagle + USCG shield / rating geometry per MIL-I-87097A Fig. 1. | Separate `mcpon` (`era_min: 1967`) and `mcpocg` (`era_min: 1969`) recipes. |
| **Chevron colors (dress blue / white)** | 1950–present | **Service Dress Blue / Dinner Dress Blue:** Navy blue backing; white/silver eagle & specialty mark; **cardinal/scarlet** chevrons (or **gold** with 12+ yrs good conduct). **Dress White:** white backing; blue eagle, specialty mark & chevrons (gold/silver on Dinner Dress White for CPO/gold-eligible). | **Service Dress Blue:** Navy blue backing; **scarlet** chevrons for E-4–E-6, **gold** chevrons for E-7–E-9; white/silver eagle & shield. | Palette tokens (`colorway: "dress_blue_red"`, `"dress_blue_gold"`, `"dress_white_blue"`). |
| **Women's sizing** | 1950–present | Women's rating badges are **3/4 scale** of men's (2-1/2" nominal chevron width in Art. 4211/4221; 2-3/8" design width in MIL-I-18496F). Women wearing men's peacoat or blue working jacket wear men's 3-1/4" size. | Mirrors 3/4-scale women's sizing on dress uniforms where issued. | Handled via `scale: 0.75` or dedicated `size_class: "womens"` override rather than duplicating geometry. |

---

## 3. Per-Tier Schematic Tables (Inches & Normalized Ratios)

All normalized ratios are expressed relative to the **design width `W`** (`W = 3.250"` for Men's USN and USCG; `W = 2.375"` for Women's USN per MIL-I-18496F). Coordinate origin `(0, 0)` is the horizontal centerline at the top of the upper chevron apex (or eagle perch datum where noted).

### 3.1 Shared Chevron & Rocker Geometry (Men's USN & USCG, `W = 3.250"`)

| Feature | Regulation Value (in / deg) | Normalized Ratio (`÷ 3.250"`) | Source |
|---|---|---|---|
| Design width (`W`) | `3.250"` (`3 1/4"`) | `1.000 W` | MIL-I-15864K Fig. 1; MIL-I-87097A Fig. 1; Navy Art. 4211/4221 |
| Backing pentagon width | `4.000"` (`4"`) | `1.231 W` | MIL-I-15864K Fig. 1; MIL-I-87097A Fig. 1 |
| Side backing margin (each side) | `0.375"` (`3/8"`) | `0.115 W` | MIL-I-15864K Fig. 1 |
| Chevron angle from horizontal | `30°` (`120°` included V-apex) | `30°` / `120°` | MIL-I-15864K Fig. 1; MIL-I-87097A Fig. 1 |
| Chevron bar width (stripe thickness) | `0.250"` (`1/4"`) | `0.077 W` | MIL-I-15864K Fig. 1; MIL-I-87097A Fig. 1 |
| Inter-chevron vertical/row spacing | `0.375"` (`3/8"` center-to-center / row step) | `0.115 W` | MIL-I-15864K Fig. 1; MIL-I-87097A Fig. 1 *(exact clear gap vs pitch callout: verify on clean print)* |
| CPO rocker arc radius (E-7–E-9) | `1.875"` (`1 7/8"`) | `0.577 W` | MIL-I-87097A Fig. 1 *(USN 15864K rocker radius smudged in scan; CG value verified)* |
| Eagle wingspan (Men's USN) | `2.1875"` (`2 3/16"`) | `0.673 W` | MIL-I-15864K Fig. 1 |
| Eagle body width (Men's USN) | `0.625"` (`5/8"`) | `0.192 W` | MIL-I-15864K Fig. 1 |
| Eagle height (USCG) | `1.750"` (`1 3/4"`) | `0.538 W` | MIL-I-87097A Fig. 1 *(USN 15864K height callout `1 13/16"` partly unclear in scan)* |
| Eagle perch bar (Men's USN) | `1.000" × 0.125"` (`1" × 1/8"`) | `0.308 W × 0.038 W` | MIL-I-15864K Fig. 1 |
| Specialty mark placement | Optically centered inside chevron/rocker cavity | `(0, center)` | MIL-I-15864K Fig. 1 |
| USCG Shield (CG badges) | `1.000"` tall × `0.8125"` wide (`1" × 13/16"`) | `0.308 W × 0.250 W` | MIL-I-87097A Fig. 1 |

### 3.2 Men's USN Per-Tier Envelope & Star Placement (`MIL-I-15864K`, `W = 3.250"`)

| Grade | Rate | Chevrons | Rocker | Stars Above Eagle | Star Diameter (`in` / `W`) | Star Offset Above Eagle (`in` / `W`) | Star Spacing (`in` / `W`) | Backing Height (`in` / `W`) |
|---|---|---|---|---|---|---|---|---|
| **E-4** | PO3 | 1 | No | 0 | — | — | — | *Not in 15864K / needs verification* |
| **E-5** | PO2 | 2 | No | 0 | — | — | — | *Not in 15864K / needs verification* |
| **E-6** | PO1 | 3 | No | 0 | — | — | — | Same base geometry as CPO minus rocker *(verify exact cut height)* |
| **E-7** | CPO | 3 | Yes | 0 | — | — | — | `5.875"` (`5 7/8"`) / `1.808 W` |
| **E-8** | SCPO | 3 | Yes | 1 | `0.625"` (`5/8"`) / `0.192 W` | `1.375"` (`1 3/8"`) / `0.423 W` | Centered (`x = 0`) | *Verify height (CG equiv. `7.250"`)* |
| **E-9** | MCPO | 3 | Yes | 2 | `0.625"` (`5/8"`) / `0.192 W` | `1.000"` (`1"`) / `0.308 W` | `2.000"` (`2"`) ctr-to-ctr / `0.615 W` (`1"` from backing edge) | *Verify height (CG equiv. `7.250"`)* |
| **E-9** | MCPON | 3 | Yes | 3 (+1 center) | `0.500"` (`1/2"`) / `0.154 W` | `1.375"` (`1 3/8"`) / `0.423 W` | 3-star arc/row *(exact chord unclear in scan)* | *Verify height (CG equiv. `7.250"`)* |

### 3.3 Women's USN Per-Tier Schematic (`MIL-I-18496F`, `W = 2.375"`)

| Feature / Grade | Regulation Value (`in`) | Normalized Ratio (`÷ 2.375"`) | Source & Notes |
|---|---|---|---|
| Backing envelope (CPO) | `3.000" × 4.500"` (`3" × 4 1/2"`) | `1.263 W × 1.895 W` | MIL-I-18496F Fig. 1 |
| Design width (`W`) | `2.375"` (`2 3/8"`) | `1.000 W` | MIL-I-18496F Fig. 1 *(Navy Art. 4211/4221 rounds to `2 1/2"` / 3/4 scale)* |
| Side margins | `0.3125"` (`5/16"`) | `0.132 W` | MIL-I-18496F Fig. 1 |
| Chevron angle | `30°` from horizontal (`60°` inner half-angle callout) | `30°` | MIL-I-18496F Fig. 1 |
| Chevron bar width / gap | ~`0.250"` (`1/4"`) bar, ~`0.09375"` (`3/32"`) clear gap | `0.105 W` / `0.039 W` | *Smudged in scan; needs verification* |
| Eagle wingspan × height | `1.6875" × 1.375"` (`1 11/16" × 1 3/8"`) | `0.711 W × 0.579 W` | MIL-I-18496F Fig. 1 |
| Eagle body width / perch | `0.500"` body; `0.750" × 0.09375"` perch (`3/4" × 3/32"`) | `0.211 W`; `0.316 W × 0.039 W` | MIL-I-18496F Fig. 1 |
| SCPO (1 star) | `0.5625"` (`9/16"`) dia, `1.125"` (`1 1/8"`) above eagle | `0.237 W` dia, `0.474 W` above | MIL-I-18496F Fig. 3 |
| MCPO (2 stars) | `0.5625"` (`9/16"`) dia, `0.750"` (`3/4"`) above eagle, `1.1875"` (`1 3/16"`) apart (`29/32"` from edge) | `0.237 W` dia, `0.316 W` above, `0.500 W` apart | MIL-I-18496F Fig. 3 |
| PO2 / PO3 / MCPON | *Not drawn in MIL-I-18496F / needs verification* | — | — |

### 3.4 USCG Per-Tier Envelope & Star Placement (`MIL-I-87097A`, `W = 3.250"`)

| Grade | Rate | Chevrons | Rocker | Stars | Star Dia / Spacing (`in` / `W`) | Backing Width × Height (`in`) | Height Ratio (`÷ W`) | Notes |
|---|---|---|---|---|---|---|---|---|
| **E-4** | PO3 | 1 | No | 0 | — | `4.000" × 4.375"` (`4 3/8"`) | `1.346 W` | Fig. 7; shares Fig. 1 chevron geometry |
| **E-5** | PO2 | 2 | No | 0 | — | `4.000" × 5.125"` (`5 1/8"`) | `1.577 W` | Fig. 6 |
| **E-6** | PO1 | 3 | No | 0 | — | `4.000" × 5.125"` (`5 1/8"`) | `1.577 W` | Fig. 5 (`1 1/2"` perch to lower chevron area) |
| **E-7** | CPO | 3 | Yes | 0 | — | `4.000" × 5.875"` (`5 7/8"`) | `1.808 W` | Fig. 4; rocker radius `1 7/8"` |
| **E-8** | SCPO | 3 | Yes | 1 | Centered, `1.000"` (`0.308 W`) above eagle | `4.000" × 7.250"` (`7 1/4"`) | `2.231 W` | Fig. 3 |
| **E-9** | MCPO | 3 | Yes | 2 | `2.000"` (`0.615 W`) apart, `1.000"` (`0.308 W`) above eagle | `4.000" × 7.250"` (`7 1/4"`) | `2.231 W` | Fig. 2 |
| **E-9** | MCPOCG | 3 | Yes | 3 | `0.750"` (`3/4"`, `0.231 W`) dia; outer ctrs `2.250"` (`0.692 W`) apart; `1.000"` above eagle | `4.000" × 7.250"` (`7 1/4"`) | `2.231 W` | Fig. 1; shield `1" × 13/16"` |

---

## 4. House-Style Unified Symbol Departure

Per Sergio's design decision (Dec 22, 2026), these badges **retain official regulation bounding boxes, placement offsets, chevron angles (`30°`), and rocker curvature** while departing from mil-spec engraving details to use one unified, hand-traced house-style symbol library (flat fills + uniform bold dark outlines, zero gradients):

- `house.eagle.perched-left` — unified eagle model, horizontal 3 & 9 o'clock wings, head facing viewer's left, perched on horizontal bar (scaled to `0.673 W` wingspan on men's/CG badges).
- `house.star.5pt` — unified 5-pointed star (flat fill for embroidered badges; 5-facet linework variant for metal collar/medals).
- `house.shield.uscg` — unified Union shield (`13/16 W_s` aspect ratio) for USCG rating badges.
- `house.chevron.usn-30deg` — single parametric/traced `30°` V-chevron (`0.077 W` bar width) with explicit per-tier geometry slots (never blindly scaled).
- `house.rocker.usn` — upper convex rocker arc (`R = 0.577 W`) joining the top chevron ends on E-7 through E-9.

Every rendered region emits `<g data-region="...">` (`backing`, `chevrons`, `rocker`, `eagle`, `specialty`, `stars`) so an optional embroidery mask or laser-etch pass can be applied later without changing the recipe.

---

## 5. Draft JSON Recipe Schema (`usn_e4`–`mcpon`, `uscg_e4`–`mcpocg`)

```json
{
  "$schema": "insignia-recipe/v0",
  "unit": "W",
  "reference_widths_in": {
    "mens": 3.25,
    "womens": 2.375
  },
  "colorways": {
    "usn_dress_blue_red":  { "backing": "#0B1D3A", "chevrons": "#B22234", "rocker": "#B22234", "eagle": "#FFFFFF", "specialty": "#FFFFFF", "stars": "#FFFFFF" },
    "usn_dress_blue_gold": { "backing": "#0B1D3A", "chevrons": "#C9A449", "rocker": "#C9A449", "eagle": "#D9D9D9", "specialty": "#D9D9D9", "stars": "#D9D9D9" },
    "usn_dress_white":     { "backing": "#FFFFFF", "chevrons": "#0B1D3A", "rocker": "#0B1D3A", "eagle": "#0B1D3A", "specialty": "#0B1D3A", "stars": "#0B1D3A" },
    "uscg_dress_blue_po":  { "backing": "#0B1D3A", "chevrons": "#C8102E", "rocker": "#C8102E", "eagle": "#FFFFFF", "specialty": "#FFFFFF", "stars": "#FFFFFF" },
    "uscg_dress_blue_cpo": { "backing": "#0B1D3A", "chevrons": "#C9A449", "rocker": "#C9A449", "eagle": "#D9D9D9", "specialty": "#D9D9D9", "stars": "#D9D9D9" }
  },
  "recipes": {
    "usn_e4": {
      "branch": "USN", "grade": "E-4", "title": "Petty Officer Third Class", "era_min": 1950,
      "envelope": { "width": 1.231, "height": 1.346, "height_note": "Using CG PO3 ratio pending USN 15864K PO3 verification" },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 1, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 }
      ]
    },
    "usn_e5": {
      "branch": "USN", "grade": "E-5", "title": "Petty Officer Second Class", "era_min": 1950,
      "envelope": { "width": 1.231, "height": 1.577, "height_note": "Using CG PO2 ratio pending USN 15864K PO2 verification" },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 2, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 }
      ]
    },
    "usn_e6": {
      "branch": "USN", "grade": "E-6", "title": "Petty Officer First Class", "era_min": 1950,
      "envelope": { "width": 1.231, "height": 1.577 },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 3, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 }
      ]
    },
    "usn_e7": {
      "branch": "USN", "grade": "E-7", "title": "Chief Petty Officer", "era_min": 1950,
      "envelope": { "width": 1.231, "height": 1.808 },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 3, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "rocker",    "symbol": "house.rocker.usn", "radius": 0.577, "bar_w": 0.077 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 }
      ]
    },
    "usn_e8": {
      "branch": "USN", "grade": "E-8", "title": "Senior Chief Petty Officer", "era_min": 1958,
      "envelope": { "width": 1.231, "height": 2.231 },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 3, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "rocker",    "symbol": "house.rocker.usn", "radius": 0.577, "bar_w": 0.077 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 },
        { "region": "stars",     "symbol": "house.star.5pt", "count": 1, "dia": 0.192, "offset_above_eagle": 0.423 }
      ]
    },
    "usn_e9": {
      "branch": "USN", "grade": "E-9", "title": "Master Chief Petty Officer", "era_min": 1958,
      "envelope": { "width": 1.231, "height": 2.231 },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 3, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "rocker",    "symbol": "house.rocker.usn", "radius": 0.577, "bar_w": 0.077 },
        { "region": "specialty", "slot": "rating_mark", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 },
        { "region": "stars",     "symbol": "house.star.5pt", "count": 2, "dia": 0.192, "offset_above_eagle": 0.308, "center_spacing": 0.615 }
      ]
    },
    "usn_mcpon": {
      "branch": "USN", "grade": "E-9", "title": "Master Chief Petty Officer of the Navy", "era_min": 1967,
      "envelope": { "width": 1.231, "height": 2.231 },
      "layers": [
        { "region": "backing",   "shape": "pentagon_usn" },
        { "region": "chevrons",  "symbol": "house.chevron.usn-30deg", "count": 3, "angle_deg": 30, "bar_w": 0.077, "step_y": 0.115 },
        { "region": "rocker",    "symbol": "house.rocker.usn", "radius": 0.577, "bar_w": 0.077 },
        { "region": "specialty", "symbol": "house.star.5pt", "color_override": "#C9A449", "anchor": [0, "optical_center"] },
        { "region": "eagle",     "symbol": "house.eagle.perched-left", "wingspan": 0.673, "perch_w": 0.308 },
        { "region": "stars",     "symbol": "house.star.5pt", "count": 3, "dia": 0.154, "offset_above_eagle": 0.423, "color_override": "#C9A449" }
      ]
    },
    "uscg_e4":     { "extends": "usn_e4",    "branch": "USCG", "envelope": { "width": 1.231, "height": 1.346 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_e5":     { "extends": "usn_e5",    "branch": "USCG", "envelope": { "width": 1.231, "height": 1.577 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_e6":     { "extends": "usn_e6",    "branch": "USCG", "envelope": { "width": 1.231, "height": 1.577 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_e7":     { "extends": "usn_e7",    "branch": "USCG", "envelope": { "width": 1.231, "height": 1.808 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_e8":     { "extends": "usn_e8",    "branch": "USCG", "envelope": { "width": 1.231, "height": 2.231 }, "override_stars": { "offset_above_eagle": 0.308 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_e9":     { "extends": "usn_e9",    "branch": "USCG", "envelope": { "width": 1.231, "height": 2.231 }, "override_stars": { "offset_above_eagle": 0.308, "center_spacing": 0.615 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] },
    "uscg_mcpocg": { "extends": "usn_mcpon", "branch": "USCG", "era_min": 1969, "envelope": { "width": 1.231, "height": 2.231 }, "override_stars": { "dia": 0.231, "outer_spacing": 0.692, "offset_above_eagle": 0.308 }, "add_layers": [{ "region": "shield", "symbol": "house.shield.uscg", "w": 0.250, "h": 0.308 }] }
  }
}
```

---

## 6. Explicit Gaps Flagged for Verification

1. **USN PO2 & PO3 backing heights:** Classes 3 (PO2) and 4 (PO3) are omitted from `MIL-I-15864K` and `MIL-I-18496F`. The draft recipes temporarily borrow Coast Guard's verified `MIL-I-87097A` envelope heights (`4 3/8"` for PO3, `5 1/8"` for PO2/PO1) since all other CPO/PO1 chevron dimensions match identically.
2. **Smudged scan callouts:** On `MIL-I-15864K` Fig. 1, the exact USN rocker radius and eagle height (`1 13/16"`?) are partly illegible in the tpub scan (`MIL-I-87097A` clearly gives `1 7/8"` rocker radius and `1 3/4"` eagle height). On `MIL-I-18496F` Fig. 1, the women's chevron clear gap (`~3/32"`) is smudged.
3. **Backing pentagon side/point angles & chevron end-cut bevels:** The outer cloth backing pentagon's exact corner angles and vertical vs. perpendicular chevron end cuts are not called out numerically in the text tables—easy to lock once you trace the first master chevron/rocker pair.
4. **USN MCPON 3-star arc chord:** `MIL-I-15864K` Fig. 3 gives the star diameter (`1/2"`) and vertical clearance (`1 3/8"`), while the exact horizontal spacing between the 3 stars is partly obscured; `MIL-I-87097A` Fig. 1 gives `2 1/4"` outer center-to-center for MCPOCG.

---

## 7. Modular `house.eagle` Composable Specification

All US military eagle uses across rating badges, collar ranks, shoulder patches, and medal obverses resolve from one traced master body (`W = 1.000` horizontal wingspan) with composable layer slots:

```json
{
  "symbol": "house.eagle",
  "head_facing": "left",
  "head_angle_deg": 0,
  "beak_angle_deg": 0,
  "wings": "horizontal_3_9",
  "chest_shield": "union_stars_and_stripes",
  "talons": "splayed_5_7",
  "talon_props": {
    "center_6": null,
    "left_7": "house.prop.olive-branch",
    "right_5": "house.prop.arrows-bundle"
  }
}
```

| Slot | Allowed Values | Anchor / Geometry (`W = 1.000`) | Typical Uses |
|---|---|---|---|
| `head_facing` | `"left"` \| `"right"` | Horizontal mirror around `x = 0` | `"left"` for rating badges & Great Seal; mirrored pair for O-6 collar/shoulder rank |
| `head_angle_deg` | `-15` to `+25` (default `0`, level profile) | Neck pivot `(0, +0.16)`, rotates head/neck group around pivot (positive = tilted up toward sky) | `0°` level for USN/USCG rating crow & O-6; `+10°` to `+20°` raised for heraldic seals/crests |
| `beak_angle_deg` | `0` (closed) to `30` (open; default `0`) | Jaw hinge inside head group; `0°` closed hooked beak, `15°–25°` open (lower mandible rotated down) | `0°` closed for O-6 & USN/USCG crow; `15°–25°` open for Great Seal / scroll-holding crests |
| `wings` | `"horizontal_3_9"` \| `"raised_10_2"` | Shoulder pivot `(±0.11, +0.02)` | `3 & 9` for USN/USCG rating badges, O-6, ARCOM; `10 & 2` for circular medals, Army Specialist, EGA |
| `chest_shield` | `"none"` \| `"union_plain_chief"` \| `"union_stars_and_stripes"` | Centered at `x = 0`, top at `y = +0.01`, size `0.21 W × 0.25 W` (top `25%` chief with 0 or 13 stars; lower `75%` vertical stripes) | `"none"` for rating badges & O-6; `"union_plain_chief"` for ARCOM/small medals; `"union_stars_and_stripes"` for Great Seal medals, USCG/Joint crests, large patches |
| `talons` | `"parallel_6"` \| `"splayed_5_7"` | Hip pivot `y = -0.22`; `parallel_6` claws at `(±0.085, -0.37)`; `splayed_5_7` claws at `(±0.18, -0.35)` | `parallel_6` grips **1 single centered prop** (`center_6`: perch bar, sword, anchor stock, globe); `splayed_5_7` holds **2 independent props** (`left_7` + `right_5`: olive branch + arrows, lightning + sword, etc.) |
