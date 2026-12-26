# Muse Handoff Package — Foldable Foot Bath (`v2 · 1:1 Zero-Face POV Clone`)

## 1. Mission
Generate **6 real dynamic vertical `9:16` video clips** (Image-to-Video with **Native Audio**: unified US English off-screen female voiceover + realistic room Foley) using the provided keyframes and verbatim prompts in [`docs/VEO_PROMPTS_V2.md`](./docs/VEO_PROMPTS_V2.md).

Save the 6 generated outputs as:
`assets/veo/scene1.mp4` … `assets/veo/scene6.mp4`

*(Then send them back to the owner / Hypit pipeline for final trimming, native white-outlined captions, top italic serif title, and final MP4 export.)*

---

## 2. Exact Input → Output Mapping

| Output File | Input First-Frame Image | Target / Rec. Gen Duration | Spoken VO (US English, Exact) |
| :--- | :--- | :--- | :--- |
| `assets/veo/scene1.mp4` | `assets/pov1_pull_under_sofa.jpg` | `6s` (gen `6–8s`) | `"Apparently resting in my house is optional, so I hide this foldable tub under our couch."` |
| `assets/veo/scene2.mp4` | `assets/pov2_pop_open.jpg` | `5s` (gen `6–8s`) | `"My husband laughed when it arrived. Honestly, now he steals it every night."` |
| `assets/veo/scene3.mp4` | `assets/pov3_pour_steam.jpg` | `6s` (gen `6–8s`) | `"No cords or clutter. Just plain hot water from the kettle and real steam."` |
| `assets/veo/scene4.mp4` | `assets/pov4_half_lid_splash.jpg` | `5s` (gen `6–8s`) | `"And this half lid holds the warmth in without splashing my rug."` |
| `assets/veo/scene5.mp4` | `assets/pov5_pov_soak_mug.jpg` | **`7–8s`** *(VO measured 5.95s!)* | `"Flex your toes for five seconds. I promise you'll notice how tired your feet actually feel."` |
| `assets/veo/scene6.mp4` | `assets/pov6_fold_flat_store.jpg` | `6s` (gen `6–8s`) | `"Tucks right beside the couch. I linked it down below if you're a homebody like me."` |

---

## 3. Hard Rules & Continuity Lock
- **Aspect Ratio & Style**: `9:16` vertical, raw handheld iPhone POV footage (no gimbal polish, no studio sheen).
- **Zero Face**: No visible face, head, or mirror reflection in any clip.
- **Voice Lock (identical across all 6 prompts)**:
  > `Off-screen first-person American female voiceover (early 30s, natural neutral US accent, warm slightly husky contralto, dry deadpan conversational tone like a real friend recording a casual voice memo in a quiet living room, relaxed unhurried pace, no announcer energy, no background music).`
- **Product Accuracy (`assets/product-ref.jpeg`)**: Rounded-square grey-and-white **manual** foldable foot bath (matte white rigid rim with recessed front/back handle lips, medium cool-grey accordion-pleated silicone walls, matte white base, matte light-grey D-shaped **half-cover lid**).
- **Strictly Forbidden**: No buttons, LEDs, screens, power cords, motorized jets, massage rollers, bath salts, bubbles/foam, flower petals, on-screen text, subtitles, captions, watermarks, UI overlays, or background music.
- **Do NOT add copy claims**: No unsourced dimensions (`~3 in`, `~8 cm`), no `"deep enough for your ankles"`, no `"before it sells out"`.

---

## 4. Known Minor Keyframe Notes (from QA Re-Audit)
- `pov4_half_lid_splash.jpg`: Inner water reflection looks slightly shallow; keep focus on snug matte grey half-lid condensation and 100% bone-dry rug.
- `pov5_pov_soak_mug.jpg`: Background shows a second greige sofa facing the viewer's feet; keep camera steady/gentle downward POV so attention stays on the steaming soak, accurate 5-toe feet, and matching stoneware mug. (If regenerating keyframes first is preferred, re-shoot `pov5` looking toward open rug only.)
- `pov3_pour_steam.jpg`: One faint steam wisp sits slightly behind the sofa edge; ensure generated steam rises cleanly from the pouring stream.

---

## 5. Package Contents
```text
muse-pack/
├── README_MUSE.md                    # This handoff guide
├── assets/
│   ├── product-ref.jpeg              # Original user-uploaded product photo (1125x2000)
│   ├── pov1_pull_under_sofa.jpg      # Keyframe 1 (9:16)
│   ├── pov2_pop_open.jpg             # Keyframe 2 (9:16)
│   ├── pov3_pour_steam.jpg           # Keyframe 3 (9:16)
│   ├── pov4_half_lid_splash.jpg      # Keyframe 4 (9:16)
│   ├── pov5_pov_soak_mug.jpg         # Keyframe 5 (9:16)
│   ├── pov6_fold_flat_store.jpg      # Keyframe 6 (9:16)
│   └── veo/                          # Drop generated scene1.mp4 .. scene6.mp4 here
├── docs/
│   ├── VEO_PROMPTS_V2.md             # Verbatim copy-paste Veo I2V prompts (all 6 shots)
│   ├── TREATMENT_V2.md               # EN/ZH script, top title, native caption spec
│   └── SHOT_LIST_V2.md               # Visual continuity bible & safe zones
├── reference/
│   ├── (source.mp4 omitted in public pack; URL & notes in ANALYSIS.md)
│   ├── ANALYSIS.md / TIMELINE.md     # Evidence-backed breakdown & real transcript
│   └── evidence/overview_grid.jpg    # 27-frame timestamped overview grid
├── sample/
│   ├── foot_bath_v2_pov_en.mp4       # Local v2 preview cut (31.10s, pacing & style ref)
│   └── verify_sheet_v2_pov.jpg       # 6-shot + end frame QA contact sheet
└── hypit/
    ├── authors/v2-pov.svml           # Hypit 0.3.1 workflow (passed hypit check: 95 outputs)
    ├── recipes.svs                   # Native @kikisdeals-style caption recipes
    ├── runs/v2-pov.svrun             # Run target config
    └── vo/timings.json               # Measured edge-tts word-level timings (backup ref)
```
