---
name: wf-pixelizer
description: Convert any character illustration, photo, or text description into an authentic World Flipper (世界弹射物语 / 弹射世界) ultra-low-resolution front-view chibi pixel sprite.
---

# World Flipper Pixelizer (`wf-pixelizer`)

Translate any character image or text description into an authentic **World Flipper** front-view chibi pixel sprite using **5-layer pure-content Palette+Grid JSON** and the bundled zero-dependency deterministic engine ([wf_pixel_engine.py](./scripts/wf_pixel_engine.py)).

> **Hard Constraint**: Do **NOT** use diffusion or image-generation tools to draw the pixel sprite. Always author the structured 5-layer Palette+Grid JSON directly and render it deterministically with `scripts/wf_pixel_engine.py` for pixel-perfect grid alignment, authentic 4-neighbor `#000000` outlines, and clean `walk_front` animation.

---

## Step 0 — Mental Chibi Conversion & Blueprint

Before writing any pixels, mentally convert the character into a **1.5-head-tall World Flipper Chibi** (regardless of how tall or realistic the input art is):

1. **Inspect the input**:
   - If the user provided an image file, visually inspect it and optionally run the bundled color extractor (`<skill_dir>` = the directory containing this `SKILL.md`) to obtain hex hints and WF-boosted (`+10%` saturation & brightness) colors:
     ```bash
     python3 <skill_dir>/scripts/wf_pixel_engine.py colors <image_path> --count 8
     ```
     *(Tip: On busy illustrations with large flames, effects, or background props, `colors` may be dominated by FX colors—always visually verify hair, eye, and skin tones directly from the image.)*
   - If the user provided a text description, plan the trait breakdown and vibrant palette directly.
2. **Choose an archetype & content-only canvas size** (BEFORE the engine auto-trims empty margins and adds the 1px black outer outline + ground shadow):
   - `humanoid_standard`: **10–14 w × 11–14 h** (default `11×12`)
   - `humanoid_wide_hair_hat` (long hair, wide hats, ears, twintails, capes): **11–16 w × 11–14 h** (default `13×12`)
   - `humanoid_tall_or_armored` (long coats, heavy armor, burly builds): **11–16 w × 12–15 h** (default `12×13`)
   - `humanoid_masked_or_mecha` (visors, glowing eyes, face scarves/masks): **10–14 w × 11–14 h** (default `11×12`)
   - `creature_non_human` (dragons, beasts with snouts, wings, tails, mermaids): **12–19 w × 10–16 h** (default `15×13`)
3. **De-pose to clean front-facing neutral**:
   - Arms hang naturally at sides. **Omit** crossed arms, turned hips, floating FX, or held props/books/weapons that obscure the chest or silhouette.

For detailed archetype rules, color hue-shifting tips, and troubleshooting, read [references/archetypes.md](./references/archetypes.md).

---

## Step 1 — Author 5-Layer Pure-Content JSON

Read [references/worked_example.json](./references/worked_example.json) first to anchor exact alignment and proportions. When designing non-standard silhouettes (hats, beast ears, armor, mecha, dragons), also consult matching entries in [references/wf_examples.json](./references/wf_examples.json) (note: official reference sprites in `wf_examples.json` are finished flat sprites that already include the 1px black outline).

### Core Design Laws (Distilled from 490 Official WF Sprites)

1. **DO NOT draw an outer `#000000` outline**:
   - Paint **pure colored content pixels only** across all 5 layers. The deterministic engine composites them in Z-order (`back_hair_cape` → `limbs` → `body_torso` → `head_face` → `front_hair_headgear`) and automatically wraps the sprite in World Flipper's crisp 1px `#000000` 4-neighbor rounded outline + ground shadow.
   - Internal dark shades (dark colored hair shadow, eyelashes, belts, boots) are fine and encouraged.
2. **Identical dimensions across all 5 layers**:
   - Every layer array must have exact `meta.height` rows, and every row string must have exact `meta.width` characters. Use `"."` (`null`) for transparent pixels.
3. **Golden `7×3` Face Core (`head_face`, Z=4)** centered at `cx = floor(width / 2)`:
   - **Row E0**: `[skin] [EYE_DARK] [skin][skin][skin] [EYE_DARK] [skin]` — eyes are `1×2` separated by **EXACTLY 3 pixels**.
   - **Row E1**: `[skin] [EYE_IRIS] [skin][skin][skin] [EYE_IRIS] [skin]` — vivid high-saturation iris.
   - **Row E2**: `[BLUSH] [skin_shade] [skin_shade] [MOUTH_1PX] [skin_shade] [skin_shade] [BLUSH]` — **omit nose** (except beast snouts); **1×1 px warm dark-brown or rosy mouth** at `cx` (never pure black `#000000`).
4. **Crown & Bangs (`front_hair_headgear`, Z=5)**:
   - Broad **flat-rounded hair dome (5–7 px wide)** across rows `0..2` — **never** a pointy egg/triangle unless wearing a pointed hat or vertical ahoge.
   - Bangs dip naturally 1–2 px into Row E0 between the eyes; thin side strands frame the cheeks; ribbons/hats/ears extend cleanly above.
5. **A-Shape Triangle Torso (`body_torso`, Z=3 — `3 → 5 → 7` rule)**:
   - **Neck / Collar Row (`neck_row`, e.g. Row 6)**: tightly pinched to **3 px wide** (`[collar][neck][collar]`). Directly under the 1px mouth (`cx`), place 1px skin neck or light collar — **never** let a dark tie/brooch touch the mouth!
   - **Upper Chest Row (`torso_rows[0]`, e.g. Row 7)**: **5 px wide ONLY** (`cx-2..cx+2`). Start vertical neckties/neck-brooches here (for centered chest pins or apron badges, placing them on `torso_rows[1]` framed by garment color often reads cleaner). Do **NOT** place arms on Row 7 (prevents boxy football-player shoulders!).
   - **Lower Chest & Waist (`torso_rows[1..2]`, e.g. Rows 8–9)**: 5 px inner torso (tie/shirt/coat + belt/skirt hem).
6. **Separated Limbs for Walk Animation (`limbs`, Z=2)**:
   - **Arms / Sleeves / Hands**: ONLY on the lower 2 torso rows (e.g. Row 8 = 1px sleeve at `cx±3`, Row 9 = 1px hand at `cx±3`), creating the graceful `3 → 5 → 7` silhouette.
   - **Legs & Boots (`leg_rows`)**: **STRICTLY 2 ROWS TOTAL** below `torso_rows`! Row 1 = `2px left leg + 1px '.' gap + 2px right leg`; Row 2 = `2px left boot + 1px '.' gap + 2px right boot`. Never draw 3+ rows of legs.
7. **Slim Long Hair / Cape (`back_hair_cape`, Z=1)**:
   - Drape **slim 1 px wide** side curtains down the outer flanks with 1px dark hair shadow tucked into the shoulder corners (Rows 6–7) and 1–2 playful 1px asymmetrical outer wisps — **never** heavy 2–3 px thick hair blocks.
8. **Vibrant WF Palette**:
   - Target **14–22 opaque colors** in your JSON (QC `opaque_colors` reports content colors `+1` for the auto-generated `#000000` outline; official WF median is 19). Use 2–3 shades per material (highlight / base / hue-shifted dark shadow; warm colors shift darker toward red-purple, cool colors toward blue-purple) and boost saturation ~`+10%` and value ~`+10%` vs high-res art so shapes stay crisp at 13×14 px.

### Required JSON Schema

```json
{
  "meta": {
    "id": "character_slug",
    "name": "Character Name",
    "archetype": "humanoid_wide_hair_hat",
    "width": 13,
    "height": 12,
    "chibi_layout": {
      "crown_rows": [0, 2],
      "face_rows": [3, 5],
      "neck_row": 6,
      "torso_rows": [7, 9],
      "leg_rows": [10, 11]
    }
  },
  "palette": {
    ".": null,
    "H": "#944624"
  },
  "layers": {
    "back_hair_cape": ["..."],
    "limbs": ["..."],
    "body_torso": ["..."],
    "head_face": ["..."],
    "front_hair_headgear": ["..."]
  }
}
```

---

## Step 2 — Validate & Render Deterministically

Save your 5-layer JSON (e.g. `<name>.json`) and run the bundled engine (`<skill_dir>` = path to this skill folder):

```bash
python3 <skill_dir>/scripts/wf_pixel_engine.py render <name>.json \
  --out-dir <output_dir> \
  --scale 16 \
  --shadow wf_classic \
  --gif \
  --sheet \
  --source-image <image_path>   # omit if generated from text only
```

This single zero-dependency command validates schema & 5-layer hygiene, prints WF statistical QC diagnostics, and produces:
- `<name>.wfpixel` — portable WF-Pixelized Studio workspace archive (embeds the 5-layer sprite, style params, and optional reference image; can be loaded at `https://wf-pixelized.fenx.work/` for further pixel editing and Gallery sharing)
- `<name>_neutral_1x.png` — native 1× pixel sprite
- `<name>_neutral_x16.png` — crisp nearest-neighbor HD preview
- `<name>_neutral.svg` — crisp 1px-unit vector SVG
- `<name>_idle_x16.gif` — 2-frame WF idle breathing animation (`420ms/frame`)
- `<name>_walk_x16.gif` — 4-frame authentic WF `walk_front` cycle (`120ms/frame`)
- `<name>_sheet_x16.png` — visual QA contact sheet (top row: neutral + 4 walk frames + idle; bottom row: all 5 individual layers)

Useful optional flags:
- `--outline wf_4neighbor|wf_8neighbor|tinted_4neighbor|none` (default: `auto` → `wf_4neighbor` for 5-layer)
- `--shadow wf_classic|none` (default: `wf_classic`)
- `--sat-boost 0.08 --val-boost 0.06 --hue-shift 0.25` (if colors look muted)
- `--max-colors 22` (compress palette if too noisy)

---

## Step 3 — Visual Self-Inspection & Refinement Loop

**Always inspect the generated QA contact sheet** (`<name>_sheet_x16.png`) with your image-reading tool before delivering the result!

Verify visually:
- [ ] **Recognizability**: Hair color/silhouette, eye color, iconic headgear/accessories, and outfit anchor match the reference character.
- [ ] **Head & Face**: Rounded dome (not pointy), 7×3 face readable, eyes separated by 3px, 1px warm mouth clearly separated from collar/tie.
- [ ] **Chibi Proportions**: Slim `3 → 5 → 7` A-shape torso (not boxy shoulders), legs+boots strictly 1–2 rows, slim 1px hair curtains.
- [ ] **Walk Cycle Integrity**: In the 4 walk frames on the contact sheet, feet alternate cleanly without orphaned pixels or clipped torso/skirt pixels, and arms swing naturally at the sides.
- [ ] **QC Diagnostics**: No schema errors; check any warnings (e.g., accidental manual black outline, >2 leg rows, limbs on upper chest row).

If any item fails, edit `<name>.json` to fix it and re-run Step 2, then re-verify the contact sheet.

---

## Step 4 — Deliver Outputs

Provide the user with:
1. A brief summary of the chosen archetype, final sprite dimensions, and key character features preserved.
2. Clickable paths to the generated files (`<name>.wfpixel`, `<name>.json`, `<name>_neutral_x16.png`, `<name>_neutral_1x.png`, `<name>_neutral.svg`, `<name>_idle_x16.gif`, `<name>_walk_x16.gif`, and `<name>_sheet_x16.png`).
3. Explicitly let the user know that `<name>.wfpixel` can be loaded at **https://wf-pixelized.fenx.work/** (via the **LOAD / 载入** button) to visually inspect, fine-tune pixels/layers/animations, export, or share to the Gallery.
