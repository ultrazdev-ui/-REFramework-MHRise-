# REFramework MHRISE - Optimization Build

This repository contains REFramework 1.5.9.1 with experimental performance/optimization options for **Monster Hunter Rise**, including a render-scale control and configurable framerate cap.

## Build artifact

- Download prebuilt `dinput8.dll` from [Releases](https://github.com/ultrazdev-ui/-REFramework-MHRise-/releases) (not tracked in git).
- Rebuild locally with `build_mhrise_msvc.bat` (Visual Studio C++ workload + Ninja from `PATH` or VS CMake tools). The output is written to `out\dinput8.dll`.

## Added options

In the REFramework menu: **Graphics > Performance Tweaks (Optimization)**

- `Preset`: `Custom / Performance / Balanced / Quality`
- `Disable Motion Blur`
- `Disable Lens Flare`
- `Disable Lens Distortion`
- `Force Volumetrics Quality Low`
- `Disable VSync`
- `Disable TAA/FXAA (use none)`
- `Disable Dynamic Shadows`
- `Unlock Framerate (variable)`
- `Max FPS` — range `60` to `600` (shown when `Unlock Framerate` is enabled)
- `Dynamic Render Scale (Target FPS)` — automatically adjusts internal render scale (`DRS Min Scale` to `DRS Max Scale`) with EMA smoothing, hysteresis, and quantized `0.05x` steps every `1.2 s` (safe for DX12 render-target reallocation) to keep `DRS Target FPS` steady. Takes precedence over the manual `Override Render Scale` option while enabled.
- `DRS Target FPS` — range `30` to `240`
- `DRS Min Scale` — range `0.25x` to `1.0x`
- `DRS Max Scale` — range `0.50x` to `2.0x`
- `Override Render Scale` (shown when Dynamic Render Scale is off)
- `Render Scale (1.0 = native)` — range `0.25x` to `2.0x` (clamped automatically)

Changing any individual option switches the preset to `Custom`.

## Presets

| Option | Balanced | Performance | Quality |
| --- | :---: | :---: | :---: |
| Disable Motion Blur | Yes | Yes | Restored |
| Disable Lens Flare | Yes | Yes | Restored |
| Disable Lens Distortion | Yes | Yes | Restored |
| Force Volumetrics Low | Yes | Yes | Restored |
| Disable VSync | No | Yes | Restored |
| Disable TAA/FXAA | No | Yes | Restored |
| Disable Dynamic Shadows | No | Yes | Restored |
| Unlock Framerate | No | Yes (600 FPS) | Restored |
| Render Scale Override | Off (`1.0x`) | On (`0.75x`) | Restored |

## Notes

- Render scale is applied through `via.render.RenderOutput.get/set_ImageQuality` on the main camera. The original value is captured when the override is enabled, restored when turned off, and then cleared so no per-frame polling happens while disabled.
- Render scale state is tracked independently of `RenderConfig` availability (avoiding spurious logs during loading screens).
- If the game build does not expose a compatible method, a one-time warning is logged and the option does nothing.
- The VSync state cannot be read safely in MHRISE, so this build only writes `set_VSync`; turning the option off forces VSync back on.
- These options are experimental. DLSS/FSR may override the internal render scale.
