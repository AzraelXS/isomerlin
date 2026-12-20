<h1 align="center">Isomerlin</h1>

<p align="center"><em>A retro isometric map generator and editor. Floating islands, real caves, no endgame.</em></p>

<p align="center"><img src="docs/island.png" alt="A randomly generated floating island: a snow-capped mountain with two cave mouths, forests, beaches, a dirt road and farm fields, surrounded by shallow sea above a ragged rock underside" width="100%"></p>

Isomerlin builds a random island of sloped voxel tiles, hanging in a starry void, with caves winding through the mountain. Then it hands you the tools to reshape it. It looks back to the terrain editors of the early '90s and the maps of Ultima Online: a fixed 2:1 isometric view, chunky pixels and hand-placed charm, but generated in a click.

Everything is one `index.html` file of WebGL 2. Nothing to build, nothing to install.

## Run it

Open `index.html` in any browser with WebGL 2. The only outside request is for a Google Font, and it still works without it.

## What's in it

<table>
<tr>
<td width="50%"><img src="docs/closeup.png" alt="Close-up of a cave mouth in a hillside, with a cobbled yard in front, dirt roads winding over the sand and striped farm fields by the shore"></td>
<td width="50%"><img src="docs/underground.png" alt="The underground view: the island sliced open to show branching cave passages, stalagmites, glowing crystals and a pool of lava"></td>
</tr>
<tr>
<td><b>Paint the land.</b> Roads, farmland, swamp and cobblestone paint straight over the natural ground, and their edges blend in on their own, with no transition tiles to place by hand.</td>
<td><b>Go underground.</b> The mountain slices open to show its caves: halls, winding tunnels, stalagmites, crystals and lava, all paintable.</td>
</tr>
</table>

<p align="center"><img src="docs/walk.png" alt="Walking mode: a small caped adventurer stands on a grassy slope outside a cave entrance, among bushes and oak trees" width="100%"></p>
<p align="center"><b>Walk it.</b> Drop in a little adventurer and explore the land and the caves at person scale. The roof lifts away as you step under it.</p>

### Features

- **Random islands** up to 128x128 tiles: beaches, rolling hills, forests and snowy peaks, with adjustable sea and lava levels
- **Random caves** that start from doorways in the hillsides and run deeper the farther you walk, with chambers, loops and lava at the bottom
- **Sculpt** tile by tile, or paint height with a round brush that hugs the contours, and raise, lower, smudge or blur it
- **Plant** trees, brush and stones. What grows depends on the ground: palms on the beach, oaks on the hills, pines and snow up high, kelp in the sea
- **Ground paint**: dirt roads, furrowed farm fields, reedy swamps and cobblestone. Roads and fields clear the plants away
- **Underground painting**: dig tunnels, shape cave floors, and scatter stalagmites and crystals
- **Walk mode** with pathfinding: tap where to go, or use the keyboard
- **Undo**, and your map is kept in the browser between visits
- **Touch first**: plays on a phone, with the controls kept tucked into a corner menu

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
| `Shift` while painting | Swap raise and lower |
| `U` | Underground |
| `G` | Walk (then `WASD` or arrow keys) |
| `N` | Randomize island |
| `M` | Menu |
| `Ctrl+Z` | Undo |

## How it works

- Heights live on tile **corners**. Each tile folds along whichever diagonal keeps it flattest, which gives the classic sloped isometric look.
- The view is a fixed 30° pitch, so tiles come out in the classic 2:1 shape, and the camera turns in quarter steps.
- The land is drawn in 8x8-tile chunks, so an edit only rebuilds the ground around it.
- Painted ground reaches the shader as a small texture, one texel per corner. Blending it across tiles with a little per-pixel noise gives the ragged, hand-drawn edges.
- Caves are a second floor beneath the land. Where too little rock is left above for a roof, the cave opens to the sky.
