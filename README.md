# Afterlight

Dark, minimalist puzzle-platformer prototype. Light is a finite resource you drain from the world and emit into the things you want to wake up.

## Run it

```bash
cd afterlight
npm install
npm run dev
```

Then open the URL Vite prints (usually http://localhost:5173). It should open automatically.

## Controls

- `A` / `D` or arrow keys — move
- `Space` / `W` / `Up` — jump
- `E` — drain (hold near a lit lamp to pull its light into your lantern)
- `Q` — emit (hold near the crystal to pour light into it — opens the door)

## Project layout

```
afterlight/
  index.html          entry page
  package.json        phaser + vite
  vite.config.js
  src/
    main.js           phaser game config
    scenes/
      BootScene.js    generates a 1x1 texture for silhouettes
      GameScene.js    player, physics, drain/emit, lighting
```

## Lighting model

Everything is flat silhouettes over a black RenderTexture. Each light carves a soft hole in the overlay using `rt.erase()` with layered alpha discs — fake radial falloff, no shaders. A second warm/cool tint pass fills the carved areas with color. This stays fast (~1–2 ms) for 10–20 lights.

## Next steps

1. Replace the single-room level with a JSON level definition.
2. Add an enemy that only moves outside lantern range.
3. Port the crystal puzzle into a reusable `LightNode` class.
4. Add sound: ambient drone + drain/emit hums via Howler.
5. Pixel-perfect silhouettes via a small character sprite sheet.
