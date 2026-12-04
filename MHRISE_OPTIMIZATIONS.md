# REFramework MHRISE - Optimization Build

This repository contains REFramework 1.5.9.1 with experimental performance/optimization options for **Monster Hunter Rise**, including a render-scale control.

## Build artifact

- `out/dinput8.dll` — prebuilt target `MHRISE` (x64, MSVC).
- Rebuild with `build_mhrise_msvc.bat` (Visual Studio 2022 + Ninja).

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
- `Unlock Framerate (variable, up to 600 FPS)`
- `Override Render Scale`
- `Render Scale (1.0 = native)` — range `0.25x` to `2.0x`

Changing any individual option switches the preset to `Custom`.

## Notes

- Render scale is applied through `via.render.RenderOutput.get/set_ImageQuality` on the main camera. The original value is captured the first time the override is enabled and restored when it is turned off.
- If the game exposes no compatible method, the option logs a warning and does nothing.
- The VSync state cannot be read safely in MHRISE, so this build only writes `set_VSync`; turning the option off forces VSync back on.
- These options are experimental. DLSS/FSR may override the internal render scale.
