# IsometricStory — *We Are Living In A Simulation*

An interactive, self-contained **2:1 isometric voxel diorama time-lapse** and **3D explorable story** packaged in a single HTML file ([We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html)).

![IsometricStory — Chapter 1: Ordinary Day](Story.jpg)

## Overview

**We Are Living In A Simulation** (internally titled *Small Worlds*) is a 6-chapter, 270-second procedural voxel animation that runs entirely in the browser with no external assets, build tools, or network requests. The story follows a quiet isometric village from its creation through subtle visual glitches, the discovery of a glowing world boundary, an accelerating time loop, dissolution into green code lattice, and a final pull-back revealing the town as a miniature diorama sitting on a desk.

Viewers can watch it as a crisp 2:1 pixel-art time-lapse, scrub or jump between chapters, toggle a real-time **Three.js 3D view** to orbit or walk inside the scene in first-person (including riding or controlling individual villagers), listen to synthesized Web Audio ambience, and export the entire loop as a 60 fps MP4 or WebM video.

---

## Problem It Solves

- **Zero-asset pixel-art 3D storytelling:** Traditional isometric animations require large sprite sheets or heavy game-engine runtimes. This project generates its entire world, lighting, shadows, weather, and characters procedurally from a single compact HTML file.
- **Bridging 2D pixel art and 3D exploration:** Pixel-art renders are normally locked to a fixed camera. IsometricStory renders the same underlying voxel grid in both a pixel-exact 2:1 ray-marched 2D mode and an interactive Three.js WebGL 3D mode.
- **Browser-native 60 fps video export:** Capturing smooth, high-resolution time-lapse video from real-time canvas animations often drops frames or requires server-side FFmpeg. Built-in WebCodecs encoding with custom MP4/WebM muxers produces frame-accurate 60 fps exports client-side.

---

## Solution

The application combines a custom software voxel engine with hardware-accelerated WebGL and WebCodecs APIs:

- **2:1 Isometric Ray-Marched Renderer:** Maps each voxel on a `152 × 152 × 236` grid to an integer `(1, 1, 1)` diagonal on a `360 × 330` pixel buffer, producing clean 2:1 staircases, ordered Bayer dithering, depth-buffer silhouettes, and dynamic shadows.
- **Time-Lapse & Dynamic Overlay:** Static geometry stores `appear` and `vanish` timestamps (`0–255`), while moving entities (villagers, smoke, birds, clouds, windmill blades, glitch chunks, and code lattice) are written to a reversible per-frame overlay.
- **Optional Three.js 3D View (`T`):** Converts visible surface voxels into lit and emissive `InstancedMesh` batches with real-time shadows, point lights, orbit/pan/zoom controls, and first-person POV walking.
- **Procedural Audio & Video Export:** Synthesizes all soundscapes via the Web Audio API and encodes offline `1080 × 990` 60 fps video via `VideoEncoder`.

---

## Main Features

- **6 Narrative Chapters (45s each, 270s total loop):** *Ordinary Day*, *The Glitch*, *The Edge*, *The Loop*, *The Code*, and *Wake Up*.
- **Interactive Playback & Scrubbing:** Play/pause (`Space`), jump to chapters (`1`–`6`, `[` / `]`), arrow-key scrubbing (`←` / `→`), and draggable timeline slider.
- **2D Zoom & Saturation Control:** Cursor-anchored wheel zoom (`1×`–`12×`) with 4-sample zoom motion blur and a `VIVID` color saturation toggle (`V`).
- **3D Orbit & First-Person POV (`T`):** Orbit, pan, zoom, click any surface to enter first-person POV, or click a villager to ride/control them with `WASD` + `Shift`.
- **Procedural Web Audio (`M`):** Wind, detuned drones, crickets, hums, chirps, glitch bursts, footsteps, and bells.
- **60 fps Video Recording (`R`):** Exports `We_Are_Living_In_A_Simulation.mp4` (H.264) or `.webm` (VP9/VP8) directly from the browser.

See [FEATURES.md](FEATURES.md) for the complete feature breakdown and controls.

---

## Technology Stack

- **Core:** HTML5, CSS3, Vanilla JavaScript (`'use strict'`, Typed Arrays)
- **3D Rendering:** Three.js r160 (embedded inline) + WebGL
- **2D Rendering:** HTML5 Canvas 2D (`ImageData` / `Uint32Array` software rasterizer)
- **Audio:** Web Audio API
- **Video Export:** WebCodecs API (`VideoEncoder`, `VideoFrame`) + custom `Mux.Mp4` / `Mux.WebM`

See [TECH-STACK.md](TECH-STACK.md) for detailed library and API usage.

---

## How the Application Works

1. On load, the engine initializes noise/dither lookup tables, precomputes the `360 × 330` isometric ray table, and fits the canvas to the viewport.
2. Each animation frame advances `time` (0–270s), resolves the active chapter (`SCENES[idx]`) and normalized progress `q`, and lazily builds the scene's static voxel grid if not already in the 3-scene LRU cache.
3. Moving elements and per-frame lighting/palette updates are applied, then either the 2D voxel ray-marcher renders to `frameImg` (upscaled nearest-neighbor to screen) or `View3D` updates its WebGL `InstancedMesh` buffers.
4. `Sound.set()` and `Sound.tick_()` update continuous audio nodes and trigger procedural events in sync with the active chapter.

---

## Architecture Overview

The entire application lives in [We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html) (~2,292 lines), organized into:
1. Embedded Three.js r160 (`window.THREE`)
2. Software voxel engine, noise/dither math, and ray-marching acceleration
3. Shared story world (`FULL` and `MINI` town layouts, `WALKERS`, `life`, sky/edge/lattice FX)
4. Six self-contained chapter definitions (`SCENES`)
5. `Sound` (Web Audio synthesizer), `View3D` (Three.js 3D/POV controller), and `Mux` (MP4/WebM writers)
6. Main `requestAnimationFrame` loop, input handlers, and `recordLoop` exporter

See [ARCHITECTURE.md](ARCHITECTURE.md) for internal data flow and technical decisions.

---

## Installation and Setup

No installation, dependencies, or build steps are required.

1. Clone or download this repository:
   ```bash
   git clone https://github.com/sohmkaviskar/IsometricStory.git
   ```
2. Open [We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html) directly in a modern desktop browser (Chrome, Edge, Safari 16.4+, or Firefox 130+ recommended for WebCodecs recording).
3. *(Optional)* Append `#lowq` to the URL to start the 3D view with shadows and point lights disabled for lower-end GPUs.

---

## Current Development Status

**Status:** Complete, standalone single-file release.

- All 6 chapters, the 2:1 pixel-art renderer, Three.js 3D/POV mode, procedural Web Audio, and 60 fps MP4/WebM video export are fully implemented and functional.
- There is no external build pipeline, backend, or automated test suite in the repository.
