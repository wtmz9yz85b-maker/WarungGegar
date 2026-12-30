# Warung Kita 3D 🇲🇾

An original, dependency-free cooking game prototype inspired by the hands-on feel of 3D kitchen games. It uses a custom-drawn isometric scene and original procedural visuals; it does not copy Warung Kalut source code or assets.

## Play
Open `index.html` in a modern browser. For full offline/PWA support, serve from localhost or deploy to GitHub Pages.

## Controls
- Desktop: WASD or arrow keys to move; Space or Enter to interact.
- Mobile: use the directional pad and INTERACT button.
- Walk to the ingredient basket, prep table, cooking stations and serving counter.
- Pick an ingredient, chop it at the prep table, start cooking at the matching station, wait while it cooks, collect the ready dish, then take it to the counter to serve a matching order.

## Features
- Original isometric night-market kitchen scene.
- Mobile touch controls and keyboard movement.
- Customer orders, VIP customers and patience timers.
- Nasi lemak, satay, waffles, bubble tea, kuih, ramen and sushi.
- Ingredient pickup and chopping interaction.
- Independent wok, pot, grill and prep stations; cooking continues while moving around.
- RM rewards, reputation, recipe unlocks and upgrades.
- Pause/resume and local autosave.
- PWA manifest and service worker for install/offline shell.

## Publish with GitHub Pages
1. Create a public GitHub repository.
2. Upload the files in this folder to the repository root.
3. Open Settings → Pages.
4. Choose Deploy from a branch → `main` → `/ (root)` → Save.
5. Open the published Pages URL on your phone. Use browser menu → Add to Home Screen / Install.

## Prototype notes
- The scene is isometric 2.5D drawn in Canvas, not a full polygonal 3D engine. It is designed to feel like a small 3D kitchen while loading quickly on phones.
- Save data is local to the current browser/device.
- Ingredient pickup uses a simple numbered picker dialog in this prototype.
