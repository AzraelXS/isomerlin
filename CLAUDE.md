# Isomerlin: notes for Claude Code

Everything is in `index.html`: markup, CSS, GLSL and JavaScript. No dependencies, no build step, no tests yet.

## Model

- Heights live on tile **corners**, not tiles. `F` (fractional levels) is the source of truth; `H` is the whole-level version the land is built from. After changing `F`, call `derive()`.
- `G` holds painted layers, 0 to 1 per corner: `trees`, `shrubs`, `stones`, `carve`, `floor`, `spires`, `crystals`, and the ground layers `road`, `farm`, `swamp`, `cobble`. What actually grows is decided at build time from the ground.
- Ground layers reach the shader as one RGBA texture (one texel per corner, linear filtering), uploaded by `paveGround()` whenever `groundDirty` is set; `regrow()` sets it. Worked ground (`worn()`) clears plants, so those chunks rebuild too.
- Caves are a second floor under the land. `underworld()` works out cave tiles, roofs and the sliced view; call it after changing `carve`, `floor` or `lava`.
- `survey()` marks crags. The same data blocks walking and draws bare rock, so the two always agree.
- `SCALE` is 3: ground bands are tuned in threes so the person fits the world at Ultima Online scale.

## Drawing

- Land is split into 8x8-tile chunks (`CH`). Mark a chunk `stale` to rebuild it, or call `regrow()` for all of them. Rebuilds run within a per-frame time budget.
- `shown` and `caveShown` ease toward `aim` and `CF`, and are what gets drawn.
- Vertices are 8 floats: position, normal, material, and one extra value whose meaning depends on the material.
- Pitch is fixed at 30 degrees for the classic 2:1 tile.

## Keep working

- Saved maps: localStorage key `isomerlin`. `start()` upgrades older saves, so extend it when `state()` changes shape.
- Call `remember()` before an edit so it can be undone, and `save()` after.
- The `window.claude?.hot` lines at the end support live updates as a Claude artifact. They do nothing elsewhere.
- Touch and small screens come first: controls stay out of the way in the corner menu and drawer.
