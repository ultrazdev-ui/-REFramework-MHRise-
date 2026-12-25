# REFramework — Monster Hunter Rise Optimization Build

Custom build of [REFramework](https://github.com/praydog/REFramework) 1.5.9.1 with experimental performance and render-scale controls for **Monster Hunter Rise**.

For full details on the added options and presets, see [MHRISE_OPTIMIZATIONS.md](MHRISE_OPTIMIZATIONS.md).

## Installation

1. Download `dinput8.dll` from the latest [Release](https://github.com/ultrazdev-ui/-REFramework-MHRise-/releases).
2. Copy `dinput8.dll` into your Monster Hunter Rise game folder (next to `MonsterHunterRise.exe`).
3. On Linux/Proton, add the Steam launch option:
   `WINEDLLOVERRIDES="dinput8.dll=n,b" %command%`
4. In-game, open the REFramework overlay and go to **Graphics > Performance Tweaks (Optimization)**.

## Building

Requires Visual Studio 2022 (or Build Tools) with the **Desktop development with C++** workload and Ninja (either on `PATH` or installed via Visual Studio's CMake tools).

```bat
build_mhrise_msvc.bat
```

The compiled DLL is written to `out\dinput8.dll` (ignored by git).

## Added Features

- **Presets:** `Custom`, `Performance`, `Balanced`, `Quality`
- **Post-processing toggles:** Motion Blur, Lens Flare, Lens Distortion, Volumetrics Quality
- **Rendering & framerate:** VSync toggle, Anti-Aliasing (TAA/FXAA) toggle, Dynamic Shadows toggle, Variable Framerate unlock with configurable **Max FPS** (`60–600`)
- **Render Scale override:** manual `0.25x–2.0x` or **Dynamic Render Scale (Target FPS)** (`30–240` FPS target, configurable min/max scale) via `via.render.RenderOutput.get/set_ImageQuality`

## Credits

Based on [REFramework](https://github.com/praydog/REFramework) by praydog, cursey, and contributors. Licensed under the [MIT License](LICENSE).
