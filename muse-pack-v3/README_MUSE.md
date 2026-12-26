# Muse Handoff Package — `v3.0-real-sku` (US 110V Heated Collapsible Foot Bath)

> **Supersedes `v2.0-pov`!** Built strictly from the real supplier photos (`main2`–`main4`, `https://detail.1688.com/offer/884203783848.html`) and confirmed US listing pricing (`$49.99` single / `$79.99` 2-pack, `https://homefindslab-shop.fourthwall.com/products/collapsible-heated-foot-bath`).  
> *(Third-party reference video `source.mp4` is intentionally excluded from this public release; see `reference/ANALYSIS.md`.)*

## 1. Mission
Generate **6 real dynamic vertical `9:16` video clips** (Image-to-Video with **Native Audio**: unified US English off-screen female voiceover + realistic room Foley) using the 6 keyframes in `assets/` and verbatim prompts in [`docs/VEO_PROMPTS_V3.md`](./docs/VEO_PROMPTS_V3.md).

Save outputs as: `assets/veo/scene1.mp4` … `assets/veo/scene6.mp4`.

## 2. Exact Input → Output Mapping

| Output File | Input First-Frame Image | Rec. Gen Duration | Spoken VO (US English, Exact) |
| :--- | :--- | :--- | :--- |
| `assets/veo/scene1.mp4` | `assets/v3_pov1_unfold_full_lid.jpg` | `6–8s` (VO `5.14s`) | `"Apparently resting in my house is optional, so this heated tub folds to about five inches."` |
| `assets/veo/scene2.mp4` | `assets/v3_pov2_open_rollers.jpg` | `6–8s` (VO `5.52s`) | `"My husband laughed at these eight bottom rollers. Honestly, now he steals it every night."` |
| `assets/veo/scene3.mp4` | `assets/v3_pov3_carry_handle_fill.jpg` | `6–8s` (VO `5.57s`) | `"It folds down, carries with this handle, and heats on standard 110-volt power."` |
| `assets/veo/scene4.mp4` | `assets/v3_pov4_lid_steam_bubbles.jpg` | `6–8s` (VO `4.18s`) | `"The two-piece lid holds warm bubbles and steam in, keeping my rug dry."` |
| `assets/veo/scene5.mp4` | `assets/v3_pov5_pov_soak_mug.jpg` | **`7–8s`** (VO `5.95s`) | `"Flex your toes for five seconds. I promise you'll notice how tired your feet actually feel."` |
| `assets/veo/scene6.mp4` | `assets/v3_pov6_store_price_cta.jpg` | **`7–8s`** (VO `6.48s` raw) | `"Tucks beside the couch. $49.99 for one, or $79.99 for two—linked below."` |

*(Pronunciation tip: say `110-volt` as "one-ten volt", `$49.99` as "forty-nine ninety-nine", `$79.99` as "seventy-nine ninety-nine".)*

## 3. Hard Fact & Continuity Rules
- **Verified real SKU**: US 110V electric heated collapsible foot bath; expanded `43.7 × 38 × 24 cm`, folded `13 cm` (`5.1 in`); **8 dark-grey bumpy massage rollers** (4 left + 4 right) + acupressure bumps + central perforated box + lower-front red circular indicator window + **flip-up curved white U-arch carry handle** + **two-piece full cover lid** (clean & blank matte light-grey plastic, zero Chinese text/stickers!).
- **Unconfirmed — DO NOT claim**: Motorized/auto-rotating rollers, infrared/red-light therapy/healing/UV, exact wattage (W) / water capacity (L) / cord length, guaranteed remote included in every box.
- **No hype / no banned claims**: No `"before it sells out"`, no bath salts/petals/soap overflow, no medical efficacy claims, **no face**, **no subtitles/text overlays**, **no background music**.
- **Motion note for Shot 6**: Lower & tuck the closed folded tub horizontally onto the oak floor right beside the sofa armrest (matches `v3_pov6_store_price_cta.jpg` — do NOT force it upright into a narrow crack).

## 4. Package Contents
- `assets/v3_pov1..6*.jpg`: 6 consistent 9:16 real-SKU zero-face POV keyframes
- `assets/supplier-refs/`: Clean real supplier photos (`main2-folded.jpg`, `main3-open-rollers.jpg`, `main4-closed-handle.jpg`)
- `assets/veo/`: Drop generated `scene1.mp4` .. `scene6.mp4` here
- `docs/`: `SUPPLIER_TRUTH.md`, `VEO_PROMPTS_V3.md`, `TREATMENT_V3.md`, `SHOT_LIST_V3.md`
- `reference/`: Verified `@kikisdeals` `ANALYSIS.md`, `TIMELINE.md`, `evidence/overview_grid.jpg` (`source.mp4` omitted)
- `sample/`: `foot_bath_v3_real_sku_en.mp4` (`34.44s`, `8.96 MB`) & `verify_sheet_v3.jpg`
- `hypit/`: Validated Hypit `0.3.1` workflow (`v3-real-sku.svml`, `recipes.svs`, `v3-real-sku.svrun`, `vo/timings.json`)
