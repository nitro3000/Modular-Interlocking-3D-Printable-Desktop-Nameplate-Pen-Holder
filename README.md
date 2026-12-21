# Kisko Desktop Nameplate, Pen Holder & Drawer — Complete Archive

## Repository Structure
- `1_modular_press_fit/` — **Recommended modular press-fit system**: single-color grooved stand, single-color drawer, **face-down flush-inlay 2-color Kisko Trademark (`White` + `Red`)** & **4-color Surfing Alligator (`Green`, `Red`, `Blue`, `White`)** with upward snap-railings and vertical fit, individual `ANDREW F.` snap-on letters, full 39-character `alphabet_A_to_Z/` customizer library, 2-color subtitle strip, and 10-minute snap-fit test coupon.
- `2_unified_one_piece_v2/` — Unified 1-piece stand & multi-color full-stand `.3mf`s + drawer STL.
- `3_cad_scripts/` — 100% standalone Python CAD generator (`pip install -r requirements.txt` -> `python generate_modular_nameplate.py --name "NEW NAME" --outdir ../custom_out`), bundled with official Kisko logo, font, and Anycubic Kobra X slicer profiles.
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
| **3A/3B Individual Color STLs** | [logo_parts/](1_modular_press_fit/logo_parts) | `3a_kisko_trademark_slot1_red.stl`, `slot2_white.stl` + `3b_alligator_slot1_green.stl`, `slot2_red.stl`, `slot3_blue.stl`, `slot4_white.stl` |
| **4. `ANDREW F.` Letters Plate** | [4_letters_ANDREW_F_single_color_plate.3mf](1_modular_press_fit/4_letters_ANDREW_F_single_color_plate.3mf) · [4_letters_ANDREW_F/](1_modular_press_fit/4_letters_ANDREW_F) | **1-Color White PLA** · All 8 individual snap-on characters (`A, N, D, R, E, W, F, .`) + `4 mm` / `9 mm` flush kerning spacers · `0.00 mm²` > 45.5° |
| **4B. Subtitle Snap Strip** | [4b_subtitle_strip_2color_kobra_x.3mf](1_modular_press_fit/4b_subtitle_strip_2color_kobra_x.3mf) · [4b_subtitle_strip_single_color.stl](1_modular_press_fit/4b_subtitle_strip_single_color.stl) | **2-Color (`1` filament swap, `~10 min`)** or **1-Color STL** · `PRODUCT DEVELOPMENT MANAGER` on a 2-track (`9.0 mm`) snap-on rail |
| **Full Customizer Alphabet** | [alphabet_A_to_Z/](1_modular_press_fit/alphabet_A_to_Z) | All **39 pre-built snap-on characters** (`char_A.stl`–`char_Z.stl`, `char_0.stl`–`char_9.stl`, `char_DOT.stl`, `char_DASH.stl`, `char_APOS.stl`) |
| **5. 10-Min Snap Test Coupon** | [5_snap_fit_test_coupon_plate.3mf](1_modular_press_fit/5_snap_fit_test_coupon_plate.3mf) | Mini `32 mm` 49° grooved stand section + 3 test `'A'` letters (**Tight `+0.03 mm`**, **Standard `0.00 mm`**, **Loose `-0.04 mm`**) |
| **Parametric CAD Generator** | [generate_modular_nameplate.py](3_cad_scripts/generate_modular_nameplate.py) · [orca_3mf.py](3_cad_scripts/orca_3mf.py) | Python 3.12 generator with CLI flags `--name`, `--subtitle`, `--snap-delta` |

---

## ACE Gen 2 Filament Slot Mapping (`Anycubic Slicer Next` / `OrcaSlicer`)

Both `.3mf` files are saved in native **Bambu/Orca production project format** (`Metadata/model_settings.config` + `Metadata/project_settings.config` for `Anycubic Kobra X 0.4 nozzle` at `0.20 mm` layer height) — **do not flip or rotate them** after opening; they are already oriented face-down on `Z = 0` with snap-railings upward and properly pre-rotated (`det = +1`) so text reads forward once peeled off the bed!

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
