# Grok Sketch-to-UV

Follow-on to Blockbench AI Model Studio. Once a cube model exists, this page fits a sketch or reference into the texture atlas that cube reads, then downloads a PNG. Fitting runs in the browser. Texture variants are optional and use your own xAI API key.

## Local fit

Drop, pick, or paste an image. The page fits it into the atlas and can download `sketch-uv-32.png`, `sketch-uv-64.png`, or `sketch-uv-128.png`. That path does not upload the sketch. Closing the tab discards it. With no key, **Generate variants** stays off.

## Texture variants

The key field is the **xAI API key** box under **Texture variants**, at the bottom of the page. [console.x.ai](https://console.x.ai) is where you create a key.

1. Paste the key. **Show key** reveals it. By default it is kept only for this tab (`sessionStorage`). Closing the tab clears it.
2. Check **Remember on this browser** only if the key should survive the next visit. That writes `localStorage` on this site. On GitHub Pages the site is `elsopwa.github.io`, so other pages on that host can read it until you forget the key.
3. Add a sketch if the preview is still empty. Optionally type a short style note.
4. Press **Generate variants** itself. Enter in the key field, the style note, or the other controls does not start a request. Pick a result, or **Use local fit**. Download exports the active preview.

**Forget key** removes the tab copy and any remembered copy. **Cancel request** aborts the in-flight call, and the page also stops waiting after 2 minutes. Changing the sketch or forgetting the key aborts it too, so a late response is not shown. If xAI already accepted the request, it can still bill the key.

Generate sends one `POST` to `https://api.x.ai/v1/images/edits`:

- `model`: `grok-imagine-image-2.0` (Grok Imagine image edits)
- `n`: `2`
- `aspect_ratio`: `1:1`
- `resolution`: `1k`
- `response_format`: `b64_json`
- `image`: the current local atlas, nearest-neighbor scaled to 512×512 in the browser
- `prompt`: keep the Blockbench box-UV cells in place, plus the style note if you wrote one

The key is the `Authorization: Bearer` header on that request. It is not put in the page address, the PNG, or this repository. Unless Remember is checked, it is only in `sessionStorage` under `grok-sketch-to-uv.xai-api-key`. Remember also stores it in `localStorage` and sets `grok-sketch-to-uv.remember-xai-key`. `api.x.ai` answers browser calls with `Access-Control-Allow-Origin: *`, so this static page calls xAI directly and does not proxy the key.

Each returned image is center-cropped to a square when it is not already square, then scaled to the atlas size you selected. The prompt asks the model to leave every cell where it is; the swatches are there so you can check before export. If the call fails, the page shows the error and does not draw a stand-in. When xAI includes `usage.cost_in_usd_ticks`, the page prints that reported cost. xAI bills the key.

## How to run

Open `index.html` in a current browser. No install, build, or server.

```bash
python3 -m http.server 8080
```

Then visit `http://127.0.0.1:8080/`. The same file is what GitHub Pages serves.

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

Local captures of the page. The variant buttons stay empty here because a real result needs your key; the page does not ship sample generations.

![Empty state: local fit, 64×64 grid, and the xAI key field](docs/screenshots/01-empty.png)

![Sketch beside the fitted atlas and face swatches](docs/screenshots/02-preview.png)

![Phone width: controls wrap and the previews stack](docs/screenshots/03-mobile.png)

![Downloaded 64×64 PNG, scaled 4×, with no preview grid](docs/screenshots/04-png.png)
