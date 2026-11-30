# Technology Stack — IsometricStory

All technologies listed below are verified directly from [We_Are_Living_In_A_Simulation.html](We_Are_Living_In_A_Simulation.html).

---

## Programming Languages

| Language | Purpose |
|---|---|
| **HTML5** | Single-file document shell, `<canvas>` elements (`#c`, `#ui`), toolbar container (`#zoom`), and ARIA accessibility metadata. |
| **CSS3** | Full-viewport layout (`inset: 0`), `image-rendering: pixelated` canvas scaling, fixed HUD/toolbar styling. |
| **JavaScript (`'use strict'`)** | Core voxel engine, procedural world/chapter builders, 2D ray-marcher, 3D controller, Web Audio synth, and binary MP4/WebM muxer. Uses Typed Arrays (`Uint8Array`, `Uint32Array`, `Int16Array`, `Int32Array`, `Float32Array`) for memory-efficient voxel buffers and pixel manipulation. |

---

## Frameworks and Libraries

| Library | Version | Inclusion | Purpose |
|---|---|---|---|
| **Three.js** (`window.THREE`) | `r160` (`"160"`) | Embedded minified inline (MIT License) | Powers the optional `View3D` WebGL mode (`T` key): `WebGLRenderer`, `OrthographicCamera`, `PerspectiveCamera`, `InstancedMesh` (lit and emissive voxel batches), `DirectionalLight` with `PCFShadowMap`, `HemisphereLight`, `AmbientLight`, `PointLight`, `Points` (stars & additive light halos), `Fog`, `Raycaster`, and `CanvasTexture`. |

> **Note:** No package manager (`package.json`), bundler, CSS framework, or external CDN dependency is used.

---

## Browser APIs & Integrations

| API | Purpose |
|---|---|
| **Canvas 2D API** | Software pixel buffer (`ImageData` + `Uint32Array` view at `360 × 330`), nearest-neighbor GPU upscaling (`imageSmoothingEnabled = false`), and crisp UI strip compositing (`#ui` canvas). |
| **WebGL** (via Three.js) | Hardware-accelerated 3D rendering of up to `520,000` lit voxels and `90,000` emissive voxels with shadow mapping. |
| **Web Audio API** | Zero-asset procedural sound synthesis (`AudioContext`, `OscillatorNode`, `AudioBufferSourceNode`, `BiquadFilterNode`, `DynamicsCompressorNode`, `GainNode`, `ConstantSourceNode`). |
| **WebCodecs API** | Offline 60 fps hardware/software video encoding (`VideoEncoder`, `VideoFrame`) supporting H.264 (`avc1.640032`), VP9 (`vp09.00.50.08`), and VP8 (`vp8`). |
| **MessageChannel** | Cooperative yielding (`yieldNow`) during 16,200-frame video exports to keep the browser UI responsive and display progress. |
| **ResizeObserver** | Observes `device-pixel-content-box` on `#wrap` for exact device-pixel canvas sizing on high-DPI displays. |
| **Pointer & Keyboard Events** | Handles timeline scrubbing, 2D zoom/pan, 3D orbit/pan/POV look, `WASD` movement, and global hotkeys. |
| **Blob & Object URLs** | Packages muxed MP4/WebM byte arrays into downloadable files (`We_Are_Living_In_A_Simulation.mp4` / `.webm`). |

---

## Backend, Database & AI Services

- **Backend / Database:** None. The application is 100% client-side and executes offline from a single HTML file.
- **AI Models / Services:** None. All geometry, animations, lighting, and audio are deterministic procedural algorithms.
