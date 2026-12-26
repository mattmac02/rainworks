# Sources and provenance

All third-party assets are CC0. Verified at build time (BUILD R2, Dec 26, 2026).

## Textures and environment (Poly Haven, CC0)

- Forest Ground 04
- Mossy Rock
- Wood Plank Wall
- Corrugated Iron 02
- Bark Brown 01
- Misty Pines (tonemapped equirect environment, LDR)

Source: https://polyhaven.com (CC0 license). Files MD5-verified against Poly Haven at build time.

## Audio (OpenGameArt, CC0)

- Rain recordings by Ylmir (two recordings carry the rain bed)
- Thunder by WuxiaScrub
- Drips by Independent.nu
- Water loop by rubberduck

Source: https://opengameart.org (CC0 license). Loops loudness-normalized and made seamless at build time. Pump hum and sale chime are synthesized in code.

R2 adds a verified CC0 rain-on-tin layer and dry-spell birdsong, mixed around the R1 rain balance.

## Code

Three.js via CDN. Game code, procedural terrain/machines and shaders are original to this project.

## R2 rustic assets (adopted vs rejected)

- Adopted: Kenney Factory Kit (CC0) conveyor and crates; Quaternius (CC0) nature dressing, retextured/muted; ambientCG (CC0) rust, metal plate and wood PBR on large tiling surfaces only.
- Rejected: Kenney pipe/hopper/catwalk and City Kit pieces (fit), Quaternius structures and non-CC0 QAL kits (license/fit), KayKit and Poly Haven hero props and Sketchfab models (not adopted this round, reasons in the in-game Credits manifest).
- Low-poly atlas pieces get palette plus wet-roughness treatment rather than tiled PBR, to avoid stretching.
