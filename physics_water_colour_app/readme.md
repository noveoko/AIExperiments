# Watercolor Studio

A real-time, physically inspired watercolor painting environment that runs entirely in the browser.

It models pigment concentration, water flow, paper tooth, evaporation, gravity, board tilt, environmental conditions, fiber wear, and classic watercolor techniques — all at interactive speeds.

---

## Features

### Painting Tools
| Tool | Description |
|------|-------------|
| **Brush** | Deposits pigment and water. Pressure and speed affect load. |
| **Water** | Clear water for blooms, backruns, and soft edges. |
| **Lift** | Removes pigment (scrubbing / lifting). Accelerates fiber wear. |
| **Mask** | Applies liquid masking fluid (resist). Paint skips protected areas. |
| **Salt** | Sprinkles salt on wet washes for crystalline blooms and texture. |

### Paper Surfaces
- **Cold Press** — Classic medium tooth, balanced absorbency and granulation
- **Hot Press** — Smooth satin finish, crisp edges, minimal granulation
- **Rough** — Deep tooth for bold dry-brush and heavy granulation
- **Rice / Washi** — High absorbency, feathered wicking, warm tone

### Studio Environment
- Room temperature and relative humidity affect evaporation rate and paint fluidity
- Paper moisture (pre-wet) for wet-on-wet work
- Board stability — stretched flat vs. unstretched sheet that buckles and sways
- Board tilt (0°–90°) drives gravity-fed runs and drips
- Environment presets: Studio · Plein Air · Coastal Mist
- Mist paper button for instant wet-on-wet readiness

### Physics
- Kubelka-Munk pigment mixing on the canvas
- Capillary edge darkening (coffee-ring effect)
- Granulation of heavy pigments into paper valleys
- Topographic paper height maps that influence flow and dry-brush
- Buckling of unstretched paper when wet
- **Fiber health** — repeated wetting, scrubbing, or prolonged saturation wears individual pixels until the paper tears

### Export
Save the finished painting as:
- **PNG** — lossless
- **JPG** — compressed
- **TIFF** — uncompressed RGB

### Live Demos
Watch scripted recreations of:
- Hokusai · *The Great Wave*
- Monet · *Impression, Sunrise*

---

## Quick Start

1. Open `watercolor-studio-enhanced.html` in any modern browser.
2. Choose a pigment and a paper.
3. Paint. Use the side panel to adjust tools, environment, and physics.
4. Toggle the panel with the ☰ button when you want a clean view.
5. Export when finished.

No installation, no dependencies, no build step.

---

## Controls

| Action | How |
|--------|-----|
| Paint | Click / drag (stylus pressure supported) |
| Lift pigment | Hold right-click, or select Lift tool |
| Toggle panel | ☰ button |
| Reset tilt | Double-click the Board tilt slider |
| Dry immediately | **Dry now** |
| Fresh sheet | **New paper** |
| Remove resist | **Remove Mask** |

---

## Tips for Realistic Results

- **Blooms & backruns**: Paint into a damp area or drop clean water into a still-wet wash.
- **Granulation**: Use Ultramarine, Burnt Sienna, or Yellow Ochre on Rough or Cold Press paper and let gravity settle the pigment.
- **Hard edges**: Work on drier paper or lower humidity.
- **Soft edges**: Mist the paper or raise humidity first.
- **Protected whites**: Apply Mask before painting; peel it later with Remove Mask.
- **Salt texture**: Drop Salt while the wash is still glossy.
- **Tearing**: Repeatedly work the same area with water or the Lift tool — the fibers will eventually fail.
- **Plein-air feel**: Switch to the Plein Air preset and lower Board stability to see the sheet move.

---

## Technical Notes

The simulation uses a grid of floating-point fields for surface water, bound water, pigment concentrations (RGB + scattering), velocity, and paper height. A simplified shallow-water / capillary model runs each frame only over the active (wet or recently painted) region for performance.

Paper health is tracked per pixel. When health falls below a threshold the pixel is marked torn: remaining pigment and water are cleared and the area is rendered as a dark ragged hole that no longer accepts paint.

All rendering is done with the Canvas 2D API. Export uses native `toDataURL` for PNG/JPG and a minimal pure-JavaScript uncompressed TIFF writer.

---

## License

This is a single-file creative tool. Use it freely for painting, experimentation, or education.

---

*Paint with physics. Respect the paper.*
