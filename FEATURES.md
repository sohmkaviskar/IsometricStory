# Features — IsometricStory

This document details all implemented features, user interactions, and current feature status in [We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html).

---

## Implemented Features

### 1. Six-Chapter Isometric Narrative Time-Lapse
The story runs as a continuous 270-second loop (6 chapters × 45 seconds each) with dithered fade-in (`0.04`) and fade-out (`0.03`) transitions:

| # | Chapter Title | Accent | Key Visual & Narrative Progression |
|---|---|---|---|
| 1 | **ORDINARY DAY** | Amber | *Dawn → Ground Forms → Houses Rise → Trees Grow → People Walk → Noon.* The floating soil slab with hanging roots forms radially, followed by 11 houses, 26 trees, street lamps, plaza fountain, windmill, flowers, fences, 16 villagers, birds, clouds, and a trotting dog. |
| 2 | **THE GLITCH** | Magenta | *Noon → Tree Flickers → House Skips → Colours Shift → Dusk → Night Falls.* Four scheduled glitch bursts displace voxel chunks (`chunks()`), rotate RGB palette channels (`rot3`), shake the camera (`shakeX`), tear horizontal pixel scanlines, and temporarily freeze walkers. |
| 3 | **THE EDGE** | Cyan | *Night → The Border → Hard Edge → The Void → They Stare.* A glowing cyan perimeter grid and corner posts sweep across the island. Eight villagers walk to the world boundary and raise an arm outward while others freeze under stars and a crescent moon. |
| 4 | **THE LOOP** | Orange | *Again? → Day 1–4 → Reset.* Four accelerated day/night cycles (`3.2×` speed) with three houses (`RESET = [1, 4, 8]`) repeatedly constructing, dropping their roofs, and de-rezzing back to glowing outlines. |
| 5 | **THE CODE** | Green | *Scanning → Turning Green → Dissolving → Lattice → Read the Code.* The town turns green and dissolves into a 3D glowing voxel lattice (`isLat`) with animated wave pulses and falling `0`/`1` binary rain (`skyDigits`) in the sky. |
| 6 | **WAKE UP** | Warm Gold | *Static → Dawn → Pull Back → A Small World → Wake Up.* The code lattice resolves in reverse onto a miniature town (`MINI` layout) mounted on a wooden plinth atop a desk with a desk lamp, steaming coffee mug, lined notebook, pencil, and potted cactus. The camera pulls back (`z: 2.25 → 1`) and types out `WAKE UP`. |

### 2. 2:1 Isometric Pixel-Art Voxel Engine
- **Pixel-Exact Diagonal Projection:** Every voxel on the `152 × 152 × 236` grid projects onto a `360 × 330` logical frame along `(1, 1, 1)` (`OX + x - y, OY + ((x + y) >> 1) - z`).
- **6-Shade Color Ramps:** Each material ramp generates 6 shade levels drifting toward cool violet (`[44, 32, 92]`) in shadow and warm yellow (`[255, 226, 160]`) in light, plus an outline shade (`pal[o + 6]`).
- **Ordered Dithering & Silhouettes:** Uses `BAYER4` for surface shading and light halos (`pGlow`), `BAYER8` for sky/background gradients and chapter dissolves, depth-buffer edge detection for dark silhouettes and warm upper-left rims, and contact shading where voxels meet ground faces.
- **Animated Materials:** Procedural water texture (`WTEX`) with thresholded sparkles (`F_WATER`), sinusoidal wind shimmer on grass/leaves (`F_WIND`), and emissive materials (`F_EMIT`) for windows, lamps, and code voxels.

### 3. Vivid Color Toggle (`V` / `VIVID` Button)
- Boosts color saturation by `1.45×` around luminance in `flushPalette()` (enabled by default) so ordered dithering does not wash out colors.

### 4. Interactive Timeline & Playback Controls
- **Autoplay:** Starts automatically at 60 fps (respects `prefers-reduced-motion: reduce`, pausing at `t = 4s` if enabled).
- **Keyboard Shortcuts:**
  - `Space`: Play / Pause
  - `1`–`6`: Jump to Chapter 1–6
  - `[` / `PageUp` and `]` / `PageDown`: Previous / Next chapter
  - `←` / `→`: Smoothly scrub backward/forward at `6 s/s`
- **Canvas Slider UI:** Drawn directly into the pixel buffer/UI overlay (`RAIL`) so exported video matches the live view; supports pointer click and drag seeking within the active chapter.

### 5. 2D Cursor-Anchored Zoom & Motion Blur
- **Hover / Wheel Zoom:** Mouse wheel or trackpad pinch (`Ctrl` + wheel for faster zoom) zooms between `1×` and `12×` anchored on the pointer, snapping to integer zoom levels after 140 ms to keep pixels sharp.
- **Motion Blur:** Applies 4-sample exponential trail averaging (`BLUR_N = 4`) during rapid zoom changes while keeping panning sharp.

### 6. Interactive Three.js 3D View (`T` / `3D` Button)
- **Orbit Camera:** Orthographic camera with drag-to-orbit, `Shift`+drag or right-drag to pan, cursor-anchored wheel zoom, `-` / `+` / `FIT` toolbar buttons (`=`, `-`, `F`, `0`), and double-click to reset.
- **First-Person POV (`Click`):** Clicking any voxel transitions (via a brief fade) into a perspective first-person camera (`fov = 72`, wheel adjusts FOV `35–105`). Clicking another spot hops there; `Esc` exits POV.
- **Ride & Control Villagers:** Clicking near any of the 16 `WALKERS` enters `RIDING PERSON N` mode, following their path. Pressing `WASD` or `ArrowUp`/`ArrowDown` switches to `WALKING AS PERSON N` (`Shift` to run), with collision/step-up up to 2 voxels and island boundary clamping. Exiting POV smoothly blends the controlled villager back to their original lane.
- **Adaptive Quality (`Q` / `#lowq`):** Automatically disables real-time shadows, point lights, and high-DPI scaling if frame time exceeds 130 ms for more than 3 frames; can be toggled manually with `Q`.

### 7. Procedural Web Audio (`M` / `SOUND` Button)
- Synthesizes all audio in real time via the Web Audio API:
  - Continuous layers: filtered brown-noise wind with LFO sweep, 3-oscillator detuned drone, 4.3 kHz LFO-chopped crickets, and 60 Hz sawtooth edge hum.
  - Event triggers: bird chirps, pentatonic code blips, glitch noise/square bursts, loop ticks, footsteps during POV walking, chapter-transition whooshes, and a harmonic bell in Chapter 6.
  - Audio initializes on the first pointer or keyboard interaction to satisfy browser autoplay policies.

### 8. 60 fps Video Export (`R` / `REC` Button)
- Renders every frame of the 270-second loop (`16,200` frames) offline at `3×` scale (`1080 × 990`) including the title and timeline slider.
- Uses WebCodecs `VideoEncoder` (preferring H.264 `avc1.640032` → MP4, falling back to `vp09.00.50.08` or `vp8` → WebM) and muxes chunks with built-in `Mux.Mp4` / `Mux.WebM` writers, triggering a download of `We_Are_Living_In_A_Simulation.<ext>`. Clicking `REC` again cancels an active export.

---

## Feature Status Summary

| Category | Status | Notes |
|---|---|---|
| 6-Chapter Voxel Story | **Completed** | All 6 chapters fully scripted and animated |
| 2:1 Isometric Software Renderer | **Completed** | Ray-table, acceleration, dithering, silhouettes, post FX |
| Timeline & 2D Zoom/Blur | **Completed** | Keyboard + pointer scrubbing, integer-snapped zoom |
| Three.js 3D & POV Mode | **Completed** | Orbit, pan, zoom, click-to-POV, walkable villagers |
| Procedural Web Audio | **Completed** | Full synth engine; starts on first user gesture |
| 60 fps MP4/WebM Video Export | **Completed** | Requires browser WebCodecs support |
| Partially Implemented Features | **None** | No incomplete stubs found in source |
| Planned Features | **Unknown** | No roadmap or TODO list exists in the repository |
