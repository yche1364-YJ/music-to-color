# Music → Color

Turn music into color animation data for 3D. Upload a song, watch a set of circles (or rings) change color with each frequency band, tune the palette, then download a Python file that writes the animation to **OpenUSD**.

**Live tool:** https://yche1364-YJ.github.io/music-to-color/

## How it works

1. **Load music** – upload an mp3 / wav / m4a / flac (or drag it onto the stage), or press *Try demo*. The audio is analyzed in your browser; nothing is uploaded anywhere.
2. **Tune it** – number of circles (3–24), layout (ring / row / grid), filled or ring per circle (click a circle to toggle), ring thickness, palette, smoothing, contrast, beat flash.
3. **Export** – pick the frame rate and press **Download Python (.zip)**.

Each circle follows one frequency band, from bass (circle 1) to treble. The louder its band, the further its color moves along the gradient.

## Using the export

The zip contains `musicviz_<song>.py`, the audio file (optional) and a README.

```bash
pip install usd-core
python musicviz_<song>.py          # writes musicviz_<song>.usda
```

Open the `.usda` in NVIDIA Omniverse (USD Composer) or usdview and press play.

- **Change colors later:** edit `PALETTE` at the top of the `.py` and run it again.
- **Change shapes:** edit `LAYOUT["shapes"]` (`"disc"` or `"ring"` per circle).
- **Add to the open Omniverse scene** (Script Editor):
  ```python
  exec(open(r"path/to/musicviz_<song>.py", encoding="utf-8").read())
  import omni.usd
  build_on_stage(omni.usd.get_context().get_stage())
  ```

### What's in the USD

| Path | Contents |
|---|---|
| `/MusicViz` | `musicviz:loudness`, `musicviz:beat` (per frame) |
| `/MusicViz/Circles/Circle_00…` | filled discs (Cylinder) or rings (hollow Mesh); animated `primvars:displayColor`, `musicviz:energy` (0–1), `musicviz:band_hz`, `musicviz:shape` |
| `/MusicViz/Looks/…` | one `UsdPreviewSurface` per circle, animated diffuse + emissive |
| `/MusicViz/Audio` | the song (`UsdMedia.SpatialAudio`), if included |

The web preview and the Python export use the same color algorithm, so what you see is what lands in USD.

## Files

- `index.html` – the whole tool, a single self-contained page (uses JSZip from cdnjs for the download).
