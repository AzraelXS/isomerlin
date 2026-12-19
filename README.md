# Isomerlin

An isometric voxel map editor in WebGL 2: a floating island of low-poly sloped tiles in a dark void, with real caves inside it. Inspired by Ultima Online and early SimCity's terrain editor.

There is no endgame.

## Run it

Open `index.html` in a browser with WebGL 2. There is no build step and nothing to install. The only outside request is for a Google Font.

## What it does

- Maps up to 128x128 tiles, with adjustable sea and lava levels
- Sculpt tile by tile, or paint height, trees, brush and stones straight onto the land
- An underground view that slices the mountain open, with paintable cave floors, stalagmites and crystals
- Random islands, random caves and automatic planting
- A person who can walk the land and the caves
- Undo, and the map is kept in the browser between visits

## Controls

| Input | Action |
| --- | --- |
| Tap or hold a tile | Raise or lower it |
| Drag | Turn the view (in Paint: paint; drag the sky to turn) |
| Two fingers, or wheel and right button | Zoom and pan |
| `Q` / `E` | Turn |
| `R` / `F` | Raise / Lower tool |
| `P` | Paint |
| `[` / `]` | Brush size, while painting |
| `U` | Underground |
| `G` | Walk (then `WASD` or arrow keys) |
| `N` | Randomize island |
| `M` | Menu |
| `Ctrl+Z` | Undo |
