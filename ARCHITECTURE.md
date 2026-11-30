# Architecture — IsometricStory

## Directory Structure

```text
Isometric Story/
├── We_Are_Living_In_A_Simulation.html   # Complete self-contained application (2,292 lines)
├── Story.jpg                            # Screenshot of Chapter 1 (Ordinary Day)
├── README.md                            # Project overview and setup
├── FEATURES.md                          # Implemented features and user interactions
├── TECH-STACK.md                        # Languages, embedded libraries, and browser APIs
└── ARCHITECTURE.md                      # Internal structure, data flow, and design decisions
```

---

## Internal Module Breakdown

All code resides inside [We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html), organized into distinct logical sections:

1. **DOM & CSS Shell (Lines 1–26):**
   - `#zoom`: Top-right control bar (`SOUND`, `3D`, `-`, `+`, `FIT`, `VIVID`, `REC`).
   - `#wrap > #c`: Main display canvas.
   - `#ui`: Transparent overlay canvas for the top chapter title and bottom timeline rail (`RAIL`).
   - `#help`: Bottom keyboard shortcut legend.
2. **Embedded Three.js r160 (Lines 27–35):**
   - Minified `window.THREE` bundle.
3. **Math, Noise, Dither & Ray Table (Lines 36–106):**
   - `HASH` (4096-entry xorshift table), `fbm`, `BAYER4`, `BAYER8`, `SIN`, `WTEX` (`256×256` tileable water texture).
   - Precomputed ray table (`rBase`, `rDx`, `rDy`, `rDz`, `rHmin`, `rHmax`) for `W = 360`, `H = 330`.
4. **Scene Memory & Palette System (Lines 107–175):**
   - `allocScene` / `useScene`: Allocates `152 × 152 × 236` (`N * N * Z`) `Uint8Array` buffers for `grid` (material ID), `ap` (appear time), and `va` (vanish time).
   - `ramp`, `mat`, `fm`, `flushPalette`: Manages up to 128 color ramps × 7 shade levels and 255 materials.
5. **Voxel Primitives & Dynamic Overlay (Lines 176–390):**
   - Static builders: `box`, `cyl`, `roundCyl`, `dome`, `cone`, `gableX`, `gableY`, `blobTree`, `soilSlab`.
   - Reversible dynamic overlay (`JCAP = 3,000,000`): `dyn`, `undoDyn`, `dbox`, `puff`.
   - `setSun` and `state` (frame-level environment parameters).
6. **Ray-Marching Acceleration & 2D Renderer (Lines 391–781):**
   - `prepareAccel`, `buildStaticT`, `buildHorizon`, `renderVoxels`.
   - Post-processing: `pPlot`, `pDot`, `pLine`, `pGlow` (dithered halos).
   - UI rasterizer: `FONT` (5×7 bitmap font), `drawText`, `roundRect`, `drawUI`.
7. **Story World & Kit Helpers (Lines 783–1179):**
   - `ACTORS`, `PLAYER`, `LIGHTS`, `WALKERS` (16 villagers), `FULL` and `MINI` town layouts, `buildTown`, `decor`, `life`, `edgeGrid`, `latticePass`/`latticeDraw`.
8. **Chapter Definitions (`SCENES`, Lines 1180–1491):**
   - Six scene objects, each implementing `build()`, `update(q, t)`, `sound(q)`, and `post(q, t)` (plus optional `cam(q)` in Chapter 6).
9. **Procedural Audio (`Sound`, Lines 1493–1562):**
   - Web Audio API synthesizer graph and event triggers.
10. **Three.js 3D View (`View3D`, Lines 1564–1908):**
    - `InstancedMesh` builder, voxel raycaster (`pick`), `groundAt`, `walk`, `placeOrtho`, `placePov`, adaptive quality (`setQuality`).
11. **Video Muxer (`Mux`, Lines 1910–1985):**
    - `Mux.Mp4` (ISO BMFF) and `Mux.WebM` (Matroska EBML) container writers.
12. **Main Loop, Input & Exporter (Lines 1987–2289):**
    - `requestAnimationFrame` loop, pointer/keyboard listeners, `ResizeObserver`, and `record()` offline 60 fps exporter.

---

## Data Flow

```text
time (0..270s)
  │
  ▼
sceneAt(time) ──► [idx, p] ──► renderScene(idx, p)
                                 ├── ensureBuilt(scene) [3-scene LRU cache]
                                 ├── undoDyn() + buildStaticT() [cached per integer T]
                                 ├── scene.update(q, t) ──► dyn() voxels, ACTORS, LIGHTS, state
                                 ├── flushPalette() ──► pal[128 * 7]
                                 ├── renderVoxels() ──► pix[360*330], gD, gR, gL, gF, gE
                                 ├── scene.post(q, t) ──► sun, moon, stars, pGlow, skyDigits
                                 └── applyShiftAndFade()
                                       │
         ┌─────────────────────────────┴─────────────────────────────┐
         ▼ (2D Mode)                                                 ▼ (3D Mode, T)
  lctx.putImageData(frameImg)                                 View3D.draw(scene, q)
  uiLayer.draw() ──► #ui canvas                                 ├── Cull hidden interior voxels
  paint() ──► GPU nearest-neighbor + 4-sample zoom blur         ├── Update lit/emi InstancedMesh
                                                                └── Update lights, halos, ocam/pcam
```

- **Audio Sync:** `renderLow()` calls `Sound.set(scene.sound(curQ), idx, playing && !recording)` to smoothly target oscillator frequencies and gains, while `frame()` calls `Sound.tick_(dt)` for stochastic events.

---

## API Communication

There is **no API communication**. The application makes zero `fetch`, `XHR`, `WebSocket`, or external CDN requests.

---

## Important Technical Decisions

1. **Integer Diagonal Ray-Table (`(1, 1, 1)`):**
   Every pixel `(sx, sy)` maps to a fixed starting grid coordinate and marches along `STRIDE = 1 + N + NN`. This guarantees exact 2:1 isometric pixel alignment without per-pixel floating-point matrix math.
2. **Per-`T` Static Caching & Horizon Sun Culling:**
   Re-marching `118,800` rays every frame is avoided by caching the first visible static voxel per ray (`cH`) whenever integer time-lapse step `T` (`0..254`) changes, and precomputing per-column horizon heights (`hMax`, `hDyn`) to skip sun-shadow rays that cannot be occluded.
3. **Reversible Dynamic Overlay (`dyn` / `undoDyn`):**
   Instead of cloning the `~5.4M`-voxel grid for moving characters and particles, dynamic writes record the previous `(index, grid, ap, va)` tuple into a `3,000,000`-entry journal and roll it back in O(edits) at the start of the next frame.
4. **3-Scene LRU Memory Budget:**
   `ensureBuilt()` keeps at most 3 built scenes in `BUILT` (`grid`, `ap`, `va` = `~16 MB` per scene), freeing older scenes' typed arrays when the user jumps across chapters.
5. **Zero-Dependency Video Muxing:**
   Rather than bundling FFmpeg.wasm (~25 MB+), the app pairs browser-native `VideoEncoder` with a ~75-line custom `Mux.Mp4` / `Mux.WebM` binary writer, keeping the entire application under 820 KB.
