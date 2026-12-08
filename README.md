# Grok Sketch-to-UV

Follow-on to Blockbench AI Model Studio. Once a cube model exists, this page fits a sketch or reference into the texture atlas that cube reads, then downloads a PNG. It only constrains the texture.

## Honesty

**Grok Imagine is not connected.** This build makes no model call and sends the sketch nowhere. Every pixel is computed in the browser from the file you supply. The PNG is that fitted sketch. The on-page control labeled “Grok Imagine texture variants — not connected” is disabled.

## How to run

Open `index.html` in a current browser. No install, build, or server.

```bash
python3 -m http.server 8080
```

Then visit `http://127.0.0.1:8080/`. Drop, pick, or paste an image, then download `sketch-uv-32.png`, `sketch-uv-64.png`, or `sketch-uv-128.png`. Closing the tab discards the sketch.

## Atlas sizes

| Atlas | Face | Cube in Blockbench |
| --- | --- | --- |
| 32×32 | 8px | 8×8×8 |
| 64×64 | 16px | 16×16×16 |
| 128×128 | 32px | 32×32×32 |

Set the project texture to that size and import the PNG. On the cube: Box UV on, Mirror UV off, UV offset `0, 0`, and the size in the table.

## UV layout

Blockbench box UV for one equal cube. East is the left cell. The lower half is padding this cube does not read.

```
        up      down
east   north   west    south
        (padding)
```

Directions: up +Y, down −Y, east +X, north −Z, west −X, south +Z.

East, north, west, and south are stored upright. Blockbench samples up rotated 180° and down mirrored left-right, so flip those two faces in Blockbench if the model should match the sketch. The preview grid, labels, and checker stay out of the PNG.

Fit with crop, fit inside, or stretch. Place the sketch on the whole atlas, or copy it onto each face. Scale smooth, nearest, or in 2px / 4px / 8px blocks. Optional light-paper knockout and a white matte.

## Screenshots

Local captures of a generated test sketch. Same pipeline as any upload.

![Empty state: honesty banner, drop zone, and the 64×64 grid](docs/screenshots/01-empty.png)

![Sketch beside the fitted atlas and face swatches](docs/screenshots/02-preview.png)

![Phone width: controls wrap and the previews stack](docs/screenshots/03-mobile.png)

![Downloaded 64×64 PNG, scaled 4×, with no preview grid](docs/screenshots/04-png.png)

## Roadmap: BYOK Imagine variants

A later pass can take a bring-your-own Grok Imagine key and request texture variants locked to the same atlas size and box-UV cells. The key would stay in the browser. This build does not call the API, store a key, or show stand-in results.
