# Kisko & Mr. Freeze Desktop Nameplate, Pen Holder & Drawer — Complete Archive

> **Confirmed Optimal Snap Tolerance:** **`Standard (0.00 mm)` (`delta = 0.00 mm`)** — verified from physical test coupon printing. See [`GROOVE_INTERFACE_SPEC.md`](GROOVE_INTERFACE_SPEC.md) for exact reusable groove & snap-rib dimensions for any future logo or element.

![7 Snap-On Front Gadgets Showcase](4_previews_and_docs/front_gadgets_preview.png)

## Repository Structure
- `GROOVE_INTERFACE_SPEC.md` — Complete reusable horizontal groove & `Standard 0.00 mm` snap-rib specification (plus copy-paste prompt block).
- `1_modular_press_fit/` — Single-color grooved stand, single-color drawer, **face-down flush-inlay 2-color Kisko Trademark (`White` + `Red`)**, **4-color Surfing Alligator (`Green`, `Red`, `Blue`, `White`)**, **4-color Mr. Freeze (`Sky Blue`, `White`, `Red`, `Dark Navy`)**, **`front_gadgets/`** (**Focus Mode / Do Not Disturb, Canada, Red Poppy, Ukraine, Jamaica, Brazil, Mexico**), individual `ANDREW F.` snap-on letters, full 39-character `alphabet_A_to_Z/` library, 2-color subtitle strip, **`subtitle_templates/`** (blank `80 / 100 / 115 mm` face-down bars + step-by-step flush text `README.md`), and 10-minute snap-fit test coupon.
- `2_unified_one_piece_v2/` — Unified 1-piece stand & multi-color full-stand `.3mf`s + drawer STL.
- `3_cad_scripts/` — Standalone Python CAD generators (`generate_modular_nameplate.py`, `generate_mr_freeze.py`, `generate_subtitle_templates.py`, `generate_front_gadgets.py`), bundled with official logos, font, and Anycubic Kobra X slicer profiles.
- `4_previews_and_docs/` — High-resolution 3D CAD renders.

---

# Modular Press-Fit Kisko Desktop Nameplate, Pen Holder & Drawer (Anycubic Kobra X Guide)

![Modular Press-Fit Kisko Nameplate: Vertical-Fit Separated Kisko Trademark & Surfing Alligator, Face-Down Build Plate Pose w/ Upward Railings & Rear Z=0 Pen Holders](4_previews_and_docs/modular_nameplate_preview.png)

## Face-Down Flush Inlay + Separated Vertical-Fit Emblem Architecture

Splitting the official emblem into **two separate, vertically-stacked face-down units** with **non-embossed flush inlays** (`0.80 mm` = exact **4 equal `0.20 mm` layers** for every color, printed **front-face-down on `Z = 0`** so the **horizontal snap-railings point UPWARD**) delivers:

1. **Glass-Smooth / Micro-Textured PEI Front Finish**: Zero top-surface layer lines or embossing steps — every color is 100% flush on `Z = 0`.
2. **96% Fewer Filament Swaps**:
   - **3A. Kisko Trademark (`White` + `Red`)**: **5 filament swaps · `8m 49s`** (`2.53 g` PLA)
   - **3B. Surfing Alligator (`Green`, `Red`, `Blue`, `White`)**: **13 filament swaps · `18m 01s`** (`4.21 g` PLA)
   - *(Compared to **482 filament swaps / 7 hours** on a 1-piece upright multi-color stand!)*
3. **Even Lower Overhangs (`max = 34.2°`)**: Pointing the twin-prong snap-railings **upward (`+Z`)** keeps every rail flank and open-top flex slot at **`<= 34.2°` overhang** (`0.00 mm² > 45.5°`, zero supports, zero bridges).
4. **Vertical Fit**: The Kisko Trademark (`39.6 × 21.6 mm`, top tracks `k = 9..13`) snaps cleanly **above** the Surfing Alligator (`58.7 × 39.6 mm`, bottom tracks `k = 0..8`) with a `1.30 mm` vertical clearance gap (`0.00000 mm³` collision), freeing up `115+ mm` of horizontal width on the right for bold `ANDREW F.` individual letters.

---

## Generated Deliverables (`/home/antigravity/modular_nameplate/`)

| Component | File | Print Orientation & Verified OrcaSlicer / Mesh Stats |
| :--- | :--- | :--- |
| **1. Grooved Stand** | [1_stand_grooved_single_color.stl](1_modular_press_fit/1_stand_grooved_single_color.stl) | **Upright · 1-Color Sky Blue PLA** · `200 × 69 × 60 mm` · 14 horizontal snap-grooves (`4.50 mm` pitch) · 4 `Z = 0` pen tubes · `max overhang = 43.9°` (`0.00 mm²` > 45.5°) |
| **2. Sliding Drawer** | [2_drawer_single_color.stl](1_modular_press_fit/2_drawer_single_color.stl) | **Flat · 1-Color Sky Blue PLA** · `196.2 × 37.5 × 43.5 mm` · 3 compartments + flush finger pull · `0.00 mm²` > 45.5° |
| **3A. Kisko Trademark (2-Color)** | [3a_kisko_trademark_2color_white_red.3mf](1_modular_press_fit/3a_kisko_trademark_2color_white_red.3mf) | **FACE-DOWN on `Z = 0` (Railings UP)** · **2 Colors: Red + White** · Equal `4` flush color layers (`0.80 mm`) · **OrcaSlicer verified: `8m 49s`, `5` swaps, `max overhang = 34.2°`, `0` warnings** |
| **3B. Surfing Alligator (4-Color)** | [3b_surfing_alligator_4color_kobra_x.3mf](1_modular_press_fit/3b_surfing_alligator_4color_kobra_x.3mf) | **FACE-DOWN on `Z = 0` (Railings UP)** · **4 Colors: Green, Red, Blue, White** · Equal `4` flush color layers (`0.80 mm`) · **OrcaSlicer verified: `18m 01s`, `13` swaps, `max overhang = 34.2°`, `0` warnings** |
| **3C. Mr. Freeze Logo (4-Color)** | [3c_mr_freeze_4color_kobra_x.3mf](1_modular_press_fit/3c_mr_freeze_4color_kobra_x.3mf) | **FACE-DOWN on `Z = 0` (Railings UP)** · `78.8 × 22.0 mm` (`5` tracks, `delta = 0.00 mm` verified Standard) · **4 Colors: Sky Blue, White, Red, Dark Navy** · Equal `4` flush layers (`0.80 mm`) · **OrcaSlicer verified: `16m 43s`, `12` swaps, `4.18 g` PLA, `max overhang = 34.2°`, `0` warnings** |
| **3A/3B/3C Individual Color STLs** | [logo_parts/](1_modular_press_fit/logo_parts) | Kisko, Alligator, and Mr. Freeze individual color STLs (`3c_mr_freeze_slot1_sky_blue.stl` … `slot4_dark_blue.stl`) |
| **4. `ANDREW F.` Letters Plate** | [4_letters_ANDREW_F_single_color_plate.3mf](1_modular_press_fit/4_letters_ANDREW_F_single_color_plate.3mf) · [4_letters_ANDREW_F/](1_modular_press_fit/4_letters_ANDREW_F) | **1-Color White PLA** · All 8 individual snap-on characters (`A, N, D, R, E, W, F, .`) + `4 mm` / `9 mm` flush kerning spacers · `0.00 mm²` > 45.5° |
| **4B. Subtitle Snap Strip** | [4b_subtitle_strip_2color_kobra_x.3mf](1_modular_press_fit/4b_subtitle_strip_2color_kobra_x.3mf) · [4b_subtitle_strip_single_color.stl](1_modular_press_fit/4b_subtitle_strip_single_color.stl) | **2-Color (`1` filament swap, `~10 min`)** or **1-Color STL** · `PRODUCT DEVELOPMENT MANAGER` on a 2-track (`9.0 mm`) snap-on rail |
| **4C. Blank Subtitle Bar Templates** | [subtitle_templates/README.md](1_modular_press_fit/subtitle_templates/README.md) · [80 mm](1_modular_press_fit/subtitle_templates/blank_subtitle_bar_80mm_facedown.3mf) · [100 mm](1_modular_press_fit/subtitle_templates/blank_subtitle_bar_100mm_facedown.3mf) · [115 mm](1_modular_press_fit/subtitle_templates/blank_subtitle_bar_115mm_facedown.3mf) | **FACE-DOWN on `Z = 0` (Railings UP)** · Pre-loaded Slot 1 Blue + Slot 2 White · Add any title in 30s with Anycubic Slicer Next's **Text (`T`) → Modifier** tool (`max overhang = 34.2°`, `17` layers, `0` warnings) |
| **4D. Snap-On Front Gadgets (7)** | [front_gadgets/README.md](1_modular_press_fit/front_gadgets/README.md) · [front_gadgets/](1_modular_press_fit/front_gadgets) | **Status (`Focus Mode / Do Not Disturb`), Canada, Red Poppy, Ukraine, Jamaica, Brazil, Mexico** · Face-down flush `0.80 mm` (`4` layers), `Standard 0.00 mm`, all 7 OrcaSlicer verified (`5–13 min`, `0` warnings) |
| **Full Customizer Alphabet** | [alphabet_A_to_Z/](1_modular_press_fit/alphabet_A_to_Z) | All **39 pre-built snap-on characters** (`char_A.stl`–`char_Z.stl`, `char_0.stl`–`char_9.stl`, `char_DOT.stl`, `char_DASH.stl`, `char_APOS.stl`) |
| **5. 10-Min Snap Test Coupon** | [5_snap_fit_test_coupon_plate.3mf](1_modular_press_fit/5_snap_fit_test_coupon_plate.3mf) | Mini `32 mm` 49° grooved stand section + 3 test `'A'` letters (**Confirmed best fit: `Standard 0.00 mm`**) |
| **Groove & Snap-Fit Spec** | [GROOVE_INTERFACE_SPEC.md](1_modular_press_fit/GROOVE_INTERFACE_SPEC.md) | Exact reusable groove dimensions, `Standard 0.00 mm` snap-rib coordinates, and copy-paste spec block for any future logo |
| **Parametric CAD Generators** | [generate_modular_nameplate.py](3_cad_scripts/generate_modular_nameplate.py) · [generate_mr_freeze.py](3_cad_scripts/generate_mr_freeze.py) · [generate_subtitle_templates.py](3_cad_scripts/generate_subtitle_templates.py) · [generate_front_gadgets.py](3_cad_scripts/generate_front_gadgets.py) · [orca_3mf.py](3_cad_scripts/orca_3mf.py) | Python 3.12 generators with CLI flags `--name`, `--subtitle`, `--snap-delta` |

---

## ACE Gen 2 Filament Slot Mapping (`Anycubic Slicer Next` / `OrcaSlicer`)

All `.3mf` files are saved in native **Bambu/Orca production project format** (`Metadata/model_settings.config` + `Metadata/project_settings.config` for `Anycubic Kobra X 0.4 nozzle` at `0.20 mm` layer height) — **do not flip or rotate them** after opening; they are already oriented face-down on `Z = 0` with snap-railings upward and properly pre-rotated (`det = +1`) so text reads forward once peeled off the bed!

### [3c_mr_freeze_4color_kobra_x.3mf](1_modular_press_fit/3c_mr_freeze_4color_kobra_x.3mf) — 4 Colors (`16m 43s`, `12` swaps, `4.18 g` PLA)

| Slot | Anycubic PLA Color | Pre-Assigned Mesh Part | Layers |
| :--- | :--- | :--- | :--- |
| **Slot 1** | **Sky Blue** (`#3898EC`) | `Slot1_SkyBlue_Frost_Border_And_Upward_Snap_Rails` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) + solid backing + upward snap rails (`Z = 0.80–3.37 mm`) |
| **Slot 2** | **Pure White** (`#F7F7F7`) | `Slot2_White_SnowCaps_Wave_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |
| **Slot 3** | **Bright Red** (`#D92626`) | `Slot3_Red_MrFreeze_Letters_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |
| **Slot 4** | **Dark Navy Blue** (`#113C8A`) | `Slot4_DarkNavy_Outlines_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |

### [3a_kisko_trademark_2color_white_red.3mf](1_modular_press_fit/3a_kisko_trademark_2color_white_red.3mf) — 2 Colors (`8m 49s`, `5` swaps)

| Slot | Anycubic PLA Color | Pre-Assigned Mesh Part | Layers |
| :--- | :--- | :--- | :--- |
| **Slot 1** | **Bright Red** (`#D92626`) | `Slot1_Red_Plaque_And_Upward_Snap_Rails` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) + solid backing + upward snap rails (`Z = 0.80–3.37 mm`) |
| **Slot 2** | **Pure White** (`#F7F7F7`) | `Slot2_White_Kisko_Letters_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers, equal to Red) |

### [3b_surfing_alligator_4color_kobra_x.3mf](1_modular_press_fit/3b_surfing_alligator_4color_kobra_x.3mf) — 4 Colors (`18m 01s`, `13` swaps)

| Slot | Anycubic PLA Color | Pre-Assigned Mesh Part | Layers |
| :--- | :--- | :--- | :--- |
| **Slot 1** | **Vibrant Green** (`#3AB54A`) | `Slot1_Green_Alligator_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |
| **Slot 2** | **Bright Red** (`#D92626`) | `Slot2_Red_Tongue_Surfboard_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |
| **Slot 3** | **Sky Blue** (`#3898EC`) | `Slot3_Blue_Wave_Shorts_And_Upward_Snap_Rails` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) + solid backing + upward snap rails (`Z = 0.80–3.37 mm`) |
| **Slot 4** | **Pure White** (`#F7F7F7`) | `Slot4_White_Wave_Foam_Teeth_Flush_4Layers` | Flush inlay `Z = 0.00–0.80 mm` (`4` layers) |

> [!TIP]
> **Crisp First-Layer Flush Inlay Tips on Kobra X:**
> - Clean the PEI plate with isopropyl alcohol so all 4 colors bond evenly on layer 1.
> - Set **First Layer Filament Sequence** to print **White first** (`Slot 2` on Kisko; `Slot 4` on Alligator) so white letter/foam edges stay razor-sharp before darker colors fill around them.
> - Keep **Supports OFF** and **Brim OFF** on every plate (`max overhang = 34.2°` on both upward-railed badges).

---

## Customizing Any Colleague's Penholder

1. **Zero-Code Drag & Drop**: Open [alphabet_A_to_Z/](1_modular_press_fit/alphabet_A_to_Z), drop any characters onto a plate, print in any single color, and press-snap onto the horizontal grooves.
2. **One-Command Full Plate & Custom Title Generator**:
   ```bash
   python3 3_cad_scripts/generate_modular_nameplate.py \
     --name "SARAH M." \
     --subtitle "SENIOR R&D MANAGER" \
     --snap-delta 0.00
   ```
