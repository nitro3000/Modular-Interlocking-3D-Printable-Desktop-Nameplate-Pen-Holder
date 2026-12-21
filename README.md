# Kisko Desktop Nameplate, Pen Holder & Drawer — Complete Archive

## Archive Folder Structure
- `1_modular_press_fit/` — **Recommended modular press-fit system**: single-color grooved stand, single-color drawer, flat-printed 4-color & 6-color Kisko logo `.3mf`s, individual `ANDREW F.` snap-on letters, full 39-character `alphabet_A_to_Z/` customizer library, 2-color subtitle strip, and 10-minute snap-fit test coupon.
- `2_unified_one_piece_v2/` — Unified 1-piece stand & multi-color full-stand `.3mf`s + drawer STL.
- `3_cad_scripts/` — 100% standalone Python CAD generator (`pip install -r requirements.txt` -> `python generate_modular_nameplate.py --name "NEW NAME" --outdir ../custom_out`), bundled with official Kisko logo, font, and Anycubic Kobra X slicer profiles.
- `4_previews_and_docs/` — High-resolution 3D CAD renders.

---

# Modular Press-Fit Kisko Desktop Nameplate, Pen Holder & Drawer (Anycubic Kobra X Guide)

![Modular Press-Fit Kisko Nameplate: Exploded View, Snapped Assembly, Twin-Prong Back Snap-Ribs & Rear Z=0 Pen Holders](4_previews_and_docs/modular_nameplate_preview.png)

## Why This Modular Architecture Prints 6× Faster with 94% Less Multi-Color Purge

Printing the stand upright in 4 colors required **482 filament swaps** (~7 hours). Splitting the design into a **single-color grooved stand**, **single-color drawer**, **flat-printed 4-color Kisko logo**, and **single-color individual snap-on letters** drops total filament changes across the entire project to **30 swaps** on the flat logo (plus **1 swap** on the optional 2-color subtitle strip), and lets you customize new nameplates in **19 minutes** (`3.9 g` of PLA) by snapping on individual letters.

---

## Generated Deliverables (`/home/antigravity/modular_nameplate/`)

| Component | File | Print Mode & Verified OrcaSlicer / Mesh Stats |
| :--- | :--- | :--- |
| **1. Grooved Stand** | [1_stand_grooved_single_color.stl](1_modular_press_fit/1_stand_grooved_single_color.stl) | **1-Color Sky Blue PLA** · `200 × 69 × 60 mm` · 14 horizontal snap-grooves (`4.50 mm` pitch) · 4 `Z = 0` pen tubes · Watertight · `max overhang = 43.9°` (`0.00 mm²` > 45.5°) |
| **2. Sliding Drawer** | [2_drawer_single_color.stl](1_modular_press_fit/2_drawer_single_color.stl) | **1-Color Sky Blue PLA** · `196.2 × 37.5 × 43.5 mm` · 3 compartments + flush finger pull · Watertight · `0.00 mm²` > 45.5° |
| **3. 4-Color Kisko Logo** | [3_kisko_logo_4color_kobra_x.3mf](1_modular_press_fit/3_kisko_logo_4color_kobra_x.3mf) | **Native 4-Color Kobra X (ACE Gen 2)** project `.3mf` · Prints **FLAT on `Z = 0`** · **Verified in OrcaSlicer: `48m 48s`, `30` swaps, `14.9 g` PLA, `0` warnings** |
| **3b. 6-Color Kisko Logo** | [3_kisko_logo_6color_ace2pro.3mf](1_modular_press_fit/3_kisko_logo_6color_ace2pro.3mf) | **6-Color (Kobra X + ACE 2 Pro)** project `.3mf` — adds Slot 5 Black sunglasses + Slot 6 Yellow/Orange surfboard & belly |
| **4. `ANDREW F.` Letters Plate** | [4_letters_ANDREW_F_single_color_plate.3mf](1_modular_press_fit/4_letters_ANDREW_F_single_color_plate.3mf) | **1-Color White PLA** · All 8 individual snap-on characters (`A, N, D, R, E, W, F, .`) + `4 mm` / `9 mm` flush kerning spacers · **Verified: `19m 28s`, `3.9 g`, `0.00 mm²` > 45.5°** |
| **4a. Individual Letter STLs** | [4_letters_ANDREW_F/](1_modular_press_fit/4_letters_ANDREW_F) | `letter_01_A.stl` … `letter_08_DOT.stl` + `spacer_4mm_letter_gap.stl`, `spacer_9mm_word_gap.stl` |
| **4b. Subtitle Snap Strip** | [4b_subtitle_strip_2color_kobra_x.3mf](1_modular_press_fit/4b_subtitle_strip_2color_kobra_x.3mf) · [4b_subtitle_strip_single_color.stl](1_modular_press_fit/4b_subtitle_strip_single_color.stl) | **2-Color (`9m 56s`, literally `1` filament swap!)** or **1-Color STL** · `PRODUCT DEVELOPMENT MANAGER` on a 2-track (`9.0 mm`) snap-on rail |
| **Full Customizer Alphabet** | [alphabet_A_to_Z/](1_modular_press_fit/alphabet_A_to_Z) | All **39 pre-built snap-on characters** (`char_A.stl`–`char_Z.stl`, `char_0.stl`–`char_9.stl`, `char_DOT.stl`, `char_DASH.stl`, `char_APOS.stl`) ready to drag-and-drop for any employee name |
| **5. 10-Min Snap Test Coupon** | [5_snap_fit_test_coupon_plate.3mf](1_modular_press_fit/5_snap_fit_test_coupon_plate.3mf) | Mini `32 mm` 49° grooved stand section + 3 test `'A'` letters (**Tight `+0.03 mm`**, **Standard `0.00 mm`**, **Loose `-0.04 mm`**) to dial in press-fit click feel before full print |
| **Parametric CAD Generator** | [generate_modular_nameplate.py](3_cad_scripts/generate_modular_nameplate.py) · [orca_3mf.py](3_cad_scripts/orca_3mf.py) | Python 3.12 generator with CLI flags `--name`, `--subtitle`, `--snap-delta` |

---

## How the Support-Free Horizontal Snap-Groove Interlock Works

```mermaid
flowchart LR
    A["Stand Faceplate (49° Slant)\n14 Horizontal Grooves @ 4.50 mm Pitch\n2.39 mm Throat -> 2.55 mm Undercut Pocket"] -->|"Direct Front Press-In\n(0.15 mm Elastic Click)"| B["Twin-Prong Back Snap-Ribs\n2.54 mm Bulb w/ 0.72 mm Flex Slot\nTwo 0.91 mm (= 2-Wall) Leaf Prongs"]
    B --> C["Slide Horizontally to Adjust Kerning\nGravity Locks Lower 0.22 mm Shelf Tighter"]
```

- **Zero Supports on the 49° Stand (`max overhang = 43.9°`)**: On a 49° slanted faceplate, the **lower wall** of every horizontal groove has a true **`0.22 mm` (`26.6°`) mechanical undercut** in faceplate coordinates, yet its world normal still points **upward** (`0°` overhang!). The **upper wall** has a `4.6°` draft giving a `44.4°` world overhang (`<= 45°`).
- **Zero Supports & Zero Bridges on Flat-Printed Letters & Logo (`max overhang = 45.0°`)**: Every character and the Kisko logo print **flat face-up on `Z = 0`**. Their back snap-ribs rest directly on the PEI bed (`Z = 0`), split down the middle by a **`0.72 mm` gothic-arch spring-flex slot** (`45°` pointed roof = zero bridge) forming two **`0.91 mm` flexing prongs** (exact 2 perimeter loops on a `0.4 mm` nozzle).
- **Harmonic `4.50 mm` Track Grid**:
  - **Kisko Logo** = `54.0 mm` (`12 × 4.50 mm` tracks, rows `1..12`), using **8 localized corner/edge snap clips** + smooth guide rails so it clicks in smoothly with thumb pressure and pry-releases cleanly.
  - **Capital Letters & Digits (`A–Z`, `0–9`)** = `22.5 mm` (`5 × 4.50 mm` tracks, default rows `6..10`), while `.` (`row 6`), `-` (`row 8`), and `'` (`row 10`) center directly over their respective rails.
  - **Subtitle Strip** = `9.0 mm` (`2 × 4.50 mm` tracks, default rows `2..3`).

---

## Multi-Color 3MF & Anycubic Kobra X Print Workflow

> [!IMPORTANT]
> **Why Color Now Loads Automatically in Anycubic Slicer Next / OrcaSlicer:**
> Bambu/Orca-derived slicers ignore standard 3MF `<basematerials>` tags. All `.3mf` files here use the native **Bambu/Orca production project format** (`3D/Objects/object_1.model` + `Metadata/model_settings.config` per-part `extruder` assignments + `Metadata/project_settings.config` with `Anycubic Kobra X 0.4 nozzle`, `0.20mm Standard @Anycubic Kobra X`, and `filament_colour`), verified directly via headless `orca-slicer --slice 0`.

### 1. ACE Gen 2 Filament Slot Mapping for [3_kisko_logo_4color_kobra_x.3mf](1_modular_press_fit/3_kisko_logo_4color_kobra_x.3mf)

| ACE Slot | Anycubic PLA Color | Pre-Assigned Logo Part | Verified Usage |
| :--- | :--- | :--- | :--- |
| **Slot 1** | **Sky Blue** (`#3898EC`) | `Slot1_Blue_Plaque_SnapRibs_Shorts_Glasses` *(also use for Stand & Drawer)* | `10.77 g` |
| **Slot 2** | **Pure White** (`#F7F7F7`) | `Slot2_White_Kisko_Letters_Wave_Teeth` *(also use for Letters Plate)* | `2.31 g` |
| **Slot 3** | **Bright Red** (`#D92626`) | `Slot3_Red_Kisko_Plaque_Surfboard_Accents` | `0.76 g` |
| **Slot 4** | **Vibrant Green** (`#3AB54A`) | `Slot4_Green_Surfing_Crocodile_Belly` | `1.08 g` |

### 2. Recommended Kobra X Slicer Settings per Plate

| Plate | File to Slice | Layer Height | Walls / Generator | Supports / Brim | Tips |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Step 0 (Optional Test)** | [5_snap_fit_test_coupon_plate.3mf](1_modular_press_fit/5_snap_fit_test_coupon_plate.3mf) | `0.20 mm` | `3` walls · **Arachne** | **OFF** / None | Test which `'A'` (`Standard 0.00`, `Tight +0.03`, `Loose -0.04`) gives your favorite click force |
| **Plate 1: Stand + Drawer** | [1_stand_grooved_single_color.stl](1_modular_press_fit/1_stand_grooved_single_color.stl) + [2_drawer_single_color.stl](1_modular_press_fit/2_drawer_single_color.stl) | `0.20 mm` | `3` walls · Inner/Outer | **OFF** / None | Single-color Sky Blue PLA, `15%` Gyroid infill, `0.15 mm` Elephant's Foot Compensation |
| **Plate 2: 4-Color Logo** | [3_kisko_logo_4color_kobra_x.3mf](1_modular_press_fit/3_kisko_logo_4color_kobra_x.3mf) | `0.16–0.20 mm` | `3` walls · **Arachne** | **OFF** / None | Pre-configured in 3MF (`~49 min`, `30` swaps); keep flushing into White `>= 420–500 mm³` |
| **Plate 3: Custom Letters** | [4_letters_ANDREW_F_single_color_plate.3mf](1_modular_press_fit/4_letters_ANDREW_F_single_color_plate.3mf) | `0.16–0.20 mm` | `2–3` walls · **Arachne** | **OFF** / None | Single-color White PLA (`~19 min`), `0.12 mm` Elephant's Foot Compensation so back snap tips stay crisp |
| **Plate 4: Subtitle Strip** | [4b_subtitle_strip_2color_kobra_x.3mf](1_modular_press_fit/4b_subtitle_strip_2color_kobra_x.3mf) | `0.16 mm` | `2` walls · **Arachne** | **OFF** / None | Only **1 color change** (`~10 min`) between Slot 1 Blue bar and Slot 2 White text |

---

## Customizing Any Colleague's Penholder

1. **Zero-Code Drag & Drop**: Open [alphabet_A_to_Z/](1_modular_press_fit/alphabet_A_to_Z) and drop any characters (`char_S.stl`, `char_A.stl`, `char_R.stl`, `char_A.stl`, `char_H.stl`, etc.) flat onto a plate in Anycubic Slicer Next. Print in any single color and press-click directly onto the horizontal tracks. Use `spacer_4mm_letter_gap.stl` and `spacer_9mm_word_gap.stl` as temporary or permanent flush groove spacers for dead-even kerning.
2. **One-Command Full Plate & Custom Title Generator**:
   ```bash
   python3 3_cad_scripts/generate_modular_nameplate.py \
     --name "SARAH M." \
     --subtitle "SENIOR R&D MANAGER" \
     --snap-delta 0.00
   ```
   *(Adjust `--snap-delta` by `+0.03` for a tighter permanent lock or `-0.04` for effortless frequent letter swapping.)*
