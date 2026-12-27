# Beast Sight
A 3D survival roguelike where you switch between animals' vision. One HTML file, three.js r128 from cdnjs. Open `index.html` or serve it with GitHub Pages.

## Map of the code (all in index.html)
- Data: `S` animals, `PREY`, `Z` attack zones, `F3`/`E3` part-built models, `MAPS`, `UP` upgrades, `TREE` skills
- Loop: `update()` and `draw()`; collision and pathing: `spot`, `block`, `flow`
- Luck (in-game currency only): `deal` level-up reels, `openChest`, `shrine`, `ride`
- Testing hook: `window.render_game_to_text()`

## Known weak points, where review helps most
- Code grew by patching: dense, global, should be split into modules
- Many meshes per creature, likely slow on phones
- Balance and pacing not tuned by human play
- `data.json` is a snapshot for porting to another engine
