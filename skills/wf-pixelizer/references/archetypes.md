# World Flipper Archetypes, Palette Rules & Troubleshooting

Distilled from **490 official World Flipper `neutral` sprites** and **32 paired high-res illustration ↔ pixel sprite samples**.

---

## 1. The 5 Archetypes (Content-Only Dimensions, Before 1px Auto-Outline)

| Archetype | Default Size | Allowed Range | When to Use | Official Examples in `wf_examples.json` |
| :--- | :---: | :---: | :--- | :--- |
| `humanoid_standard` | `11×12` | `10–14w × 11–14h` | Short/medium hair, simple hair ornament or ahoge, standard tunic/uniform | `alk`, `clarisse` |
| `humanoid_wide_hair_hat` | `13×12` | `11–16w × 11–14h` | Long flowing hair, twintails, wide witch/pirate hats, animal ears, tails, wide ribbons | `alice`, `fox_oracle`, `dimension_witch` |
| `humanoid_tall_or_armored` | `12×13` | `11–16w × 12–15h` | Long coats, knight armor, burly/bearded characters, cloaks | `veteran_hunter`, `master_knight` |
| `humanoid_masked_or_mecha` | `11×12` | `10–14w × 11–14h` | Robots/androids with visors or glowing eyes, shinobi/masked characters with mouth scarf | `rec_android`, `kunoichi` |
| `creature_non_human` | `15×13` | `12–19w × 10–16h` | Dragons, furry beasts with snouts, winged/tailed non-humans, mermaids | `white_tiger`, `fire_dragon` |

### Archetype-Specific Layer Rules

- **`humanoid_standard`**:
  - Head occupies 6 rows (`0..2` rounded dome + `3..5` 7×3 face).
  - Strict `3 → 5 → 7` A-shape torso (`neck_row=6` is 3px, `torso_rows[0]=7` is 5px, `torso_rows[1..2]=8..9` is 5px inner torso + 1px arms/hands on `limbs` at `cx±3`).
  - `leg_rows=[10, 11]` strictly 2 rows (`2px + 1px '.' + 2px`).
- **`humanoid_wide_hair_hat`**:
  - Keep clothing torso strictly slim (`3 → 5 → 7`) even when the canvas widens to `13–16` for hair/hats!
  - On `back_hair_cape`, paint **1px wide** slim hair curtains flanking the body, tucking **1px dark hair shadow** into the shoulder corners on `neck_row` and `torso_rows[0]`. Add 1–2 asymmetrical 1px outer hair wisps near the waist/hem for movement.
  - For tall hats/ears/ribbons, add `+1` or `+2` rows at the top (`crown_rows: [0, 3]` or `[0, 4]`), shifting `face_rows`, `neck_row`, `torso_rows`, `leg_rows` down accordingly.
- **`humanoid_tall_or_armored`**:
  - Keep chibi head-to-body ratio (`leg_rows` still strictly 2 rows!).
  - Slim coat wearers still use `3 → 5 → 7` torso; only heavy plate armor or burly males may widen `torso_rows[0]` to 7px or widen the mouth on Row E2 to 3px (see `veteran_hunter`).
  - Long coat tails may extend slightly onto Row 10 flanks on `back_hair_cape` while keeping `limbs` legs clean on Rows 10–11.
- **`humanoid_masked_or_mecha`**:
  - Keep the exact chibi body silhouette (`3 → 5 → 7` + 2-row legs).
  - For ninja/masked characters (`kunoichi`), cover Row E2 of `head_face` (or overlay on `front_hair_headgear`) with the scarf/mask color ramp instead of skin/mouth.
  - For androids/mecha (`rec_android`), replace the 7×3 skin face with helmet plating + a 1–2 row dark visor with 1–2px vivid glowing eye pixels.
- **`creature_non_human`**:
  - Prioritize iconic creature silhouette (snout, horns, wings, paws, tail) over human face rules.
  - Put wings/tails/mane on `back_hair_cape`, paws/legs/claws on `limbs`, torso/scales/fur on `body_torso`, head/snout/eyes on `head_face`, horns/ears/crest on `front_hair_headgear`.
  - Furry beasts (`white_tiger`) may add a 1px dark nose/snout dot centered on Row E1.

---

## 2. Color Ramp & Hue-Shifting Guide

From 32 paired official `(high-res fullshot ↔ pixel sprite)` measurements:
- **Color budget**: **14–22 opaque colors** (official median: `19`, P10–P90: `15–23`).
- **Per-material ramp**: Every major material (hair, skin, main outfit) needs **2–3 tones**:
  - `highlight` (brighter, slightly warmer/yellower)
  - `base` (saturated midtone, ~`+10%` sat and `+10%` val relative to illustration)
  - `shadow` (darker, hue-shifted toward cool blue-purple for cool hues or deep crimson-brown for warm hues — **never** pure black `#000000` for interior hair/cloth folds)
- **Classic WF Skin Ramp** (light anime skin example):
  - Face center (`E0..E1`): `#ffe0c4` (bright peach)
  - Chin shadow (`E2`): `#f5b288` (warm peach shade)
  - Cheek blush (`E2` outer cols `cx±3`): `#ff9b82` (soft coral-pink)
  - 1px Mouth (`E2` center `cx`): `#82381c` or `#b5545c` (warm dark brown or muted rose — never `#000000`)
- **Eye `1×2` Dual-Tone Formula**:
  - Top pixel (`E0`): very dark tinted eyelash/upper iris (e.g. `#322058` for purple eyes, `#001050` for blue, `#350000` for red/brown, `#003d14` for green).
  - Bottom pixel (`E1`): vivid bright iris (e.g. `#7b68ee`, `#1a63f4`, `#e03a3e`, `#33aa48`).

---

## 3. Official WF `walk_front` 4-Frame Mechanics

Because your sprite separates `limbs` from `body_torso` and `back_hair_cape`, the engine deterministically generates World Flipper's authentic 4-frame `walk_front` cycle (`120 ms/frame`):
- **Frame 0 & Frame 2**: Neutral standing pose at `dy = 0`.
- **Frame 1 (Left Step)**: Entire head/hair/torso bobs down `dy = +1`; left leg steps down (`+1`), right trailing foot tucks up & retracts from the bottom foot row; left arm swings up/back (`dy = 0`), right arm drops forward (`dy = +1`); ground shadow stays anchored at bottom.
- **Frame 3 (Right Step)**: Exact left-right mirror of Frame 1.

**What this means for authoring `limbs`**:
- Always put left & right arms symmetrically around `cx` (never on `cx`), ONLY on the lower 2 torso rows (`torso_rows[1..2]`).
- Always put left leg at `x < cx` (typically `cx-2, cx-1`) and right leg at `x > cx` (typically `cx+1, cx+2`) with a 1px empty `.` column at `cx`, strictly on `leg_rows` (2 rows tall).
- Always set `meta.chibi_layout.leg_rows` accurately (e.g. `[10, 11]`) — the walk engine reads `leg_rows` directly to know which `limbs` pixels are legs vs arms!

---

## 4. Common Failure Modes & Fixes

| Symptom on QA Sheet | Root Cause | Exact Fix |
| :--- | :--- | :--- |
| **Boxy football-player shoulders** | Sleeves/arms drawn on `torso_rows[0]` (Row 7) or torso is 7px wide too early | Make `neck_row` 3px wide, `torso_rows[0]` 5px wide, and move sleeves/hands on `limbs` down to `torso_rows[1..2]` (`cx±3`) |
| **Pointy egg / cone head** | Top crown row (`Row 0`) is only 1–3px wide without a hat/ahoge | Widen `Row 0` to `5–7 px` flat-rounded dome (`....hhhhh....` → `...hHHhHHh...`) |
| **Mouth visually merges into tie/collar** | Dark tie or brooch placed directly at `cx` on `neck_row` | Put 1px skin (`S`) or light collar (`W`) at `cx` on `neck_row`, and start the tie 1 row lower on `torso_rows[0]` |
| **Stilted / non-chibi tall legs** | `leg_rows` spans 3+ rows | Compress legs + boots into strictly 2 rows (1 row leggings/pants + 1 row boots/shoes) |
| **Fat blocky hair silhouette** | Side hair curtains on `back_hair_cape` are 2–3px thick | Trim side curtains to 1px wide along body + 1–2 playful 1px asymmetrical wisps |
| **Thick double black outline** | Manual `#000000` outline drawn in the 5-layer JSON | Remove all outer `#000000` pixels from the 5 layers; let `wf_pixel_engine.py` wrap the 1px 4-neighbor outline automatically |
| **Detached pixels or wrong limbs moving in walk GIF** | `meta.chibi_layout.leg_rows` missing/wrong, or skirt/coat drawn on `limbs` instead of `body_torso`/`back_hair_cape` | Put skirts/coats on `body_torso`/`back_hair_cape`, keep only arms + 2-row legs on `limbs`, and set `chibi_layout.leg_rows` to exact 0-based indices |
