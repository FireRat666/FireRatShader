# FireRatShader

**The single shader that does everything — for every Unity project.**

FireRatShader is a high-performance Uber shader for Unity that consolidates hundreds of effects, lighting models, and tools into one master shader per render pipeline. Built for creators who want one material that works everywhere: VR, mobile, desktop, anime, realistic, audio-reactive, and beyond.

[![Website](https://img.shields.io/badge/Website-shader.firer.at-00c00a?style=flat-square)](https://shader.firer.at/)
[![Showcase](https://img.shields.io/badge/Showcase-130%2B%20Shader%20Captures-00d4ff?style=flat-square)](https://shader.firer.at/docs/showcase.html)
[![Documentation](https://img.shields.io/badge/Documentation-v1.5.1-blue?style=flat-square)](https://shader.firer.at/docs/index.html)
[![Parity](https://img.shields.io/badge/Parity-1024%20Properties%20(100%25)-green?style=flat-square)](FEATURES.md)
[![Ko-fi](https://img.shields.io/badge/Get%20it%20on-Ko--fi-FF5E5B?style=flat-square&logo=kofi)](https://ko-fi.com/s/0ae54bd7a3)
[![Patreon](https://img.shields.io/badge/Get%20it%20on-Patreon-FF424D?style=flat-square&logo=patreon)](https://www.patreon.com/FireRat)

---

## Quick Links

- 🌐 **[Official Website](https://shader.firer.at/)** — Overview, stats, and download info
- 🆓 **[Free Edition](https://ko-fi.com/s/6c04b4498c)** — the core shader for both pipelines, free on Ko-fi (pay what you want)
- ✨ **[Live Media Showcase](https://shader.firer.at/docs/showcase.html)** — 130+ looping video/WebP captures of shaders, AudioLink visualizers, fractals, and effects
- 📖 **[User Documentation](https://shader.firer.at/docs/index.html)** — Setup guides, inspector reference, and workflow tutorials
- 📋 **[Full Feature Reference](FEATURES.md)** — Exhaustive list of all 1024 properties and capabilities
- 📝 **[Changelog](CHANGELOG.md)** — Release notes and version history
- 🌍 **[Language Packs](Languages/)** — 14 localized languages (plus a translation template) for the Unity inspector

---

## ✨ Live Interactive Showcase

Want to see FireRatShader in action before diving into the documentation?

Visit the **[Interactive Media Showcase](https://shader.firer.at/docs/showcase.html)** to explore over 130 high-framerate, looping captures categorized across five environments:

1. **Showcase Looks**: 20 complete avatars and shader-balls (Toon Anime, Hammered Gold, Cyber Grid, Hologram, Plush Fur, Galaxy, and more).
2. **AudioLink Stage**: Every spectrum and waveform visualizer, beat-synchronization modes, ColorChord mapping, and 18 audio-reactive effects driven in real-time.
3. **Surface Styles**: Iridescence, MatCap, Crystal Refraction, Triplanar mapping, and all 18 raymarched 3D fractals.
4. **Effects & Transitions**: Vertex distortions (including Harmonic Wobble), VR-stable glitch suite, dissolve modes, planar wipe, proximity glow, and shell fur.
5. **Lighting Lab**: Comparison of all 5 lighting models, cel ramps, subsurface scattering (SSS), clear coat, anisotropy, and hair specular.

---

## Why FireRatShader?

- **One Shader, Every Pipeline:** True 100% feature and property parity between Built-in (BRP) and Universal Render Pipeline (URP). Both variants share the exact same 1024 properties, custom inspector, and rendering behavior. Switch pipelines with a single click without rebuilding materials.
- **Engineered for VR & Meta Quest:** Designed from the ground up for Meta Quest (Adreno mobile GPUs), SteamVR, and standalone Android. Fully compatible with Single-Pass Instanced (stereo) rendering.
- **Zero Cost for Disabled Features:** Every optional effect is gated by one of 180+ `#pragma shader_feature_local` keywords, so a disabled effect compiles to no GPU instructions or texture lookups. Only the global colour adjustments, which have no on/off toggle, skip their maths with a single check at their neutral values. A disabled outline skips its draw call in URP; in Built-in it collapses its vertices in unlocked materials, and locking removes the pass.
- **Material Lock Optimizer:** One-click material locking analyzes active features, physically strips unused passes (e.g. the outline pass when outlines are off, and the extra lighting, depth and motion-vector passes at Low performance), removes dead keywords, and rewrites include paths into an ultra-lean, customized shader asset.
- **AudioLink Without the Headache:** Includes an **AudioLink Editor Companion** that performs real-time audio analysis directly inside the Unity Editor scene/game view without entering Play Mode or requiring external world controllers.
- **Automated VRChat Avatar Setup:** Includes a 1-click Avatar Setup tool that automatically configures VRChat FX animators, Expression Menus, and Parameters to puppet shader features directly in-game.

---

## By the Numbers

| Specification | Value |
|---|---|
| **Total Synchronized Properties** | **1024** (100% BRP & URP parity) |
| **Shader Keywords** | **180+** `shader_feature_local` |
| **Surface Styles** | **9** styles (Crystal, Galaxy, Skybox, Triplanar, MatCap, Iridescence, Glitter, Psychedelic, 3D Fractal with **18** raymarched types) |
| **Dependencies** | None. Materials need no scripts; the one runtime script, the optional AudioLink Editor Companion, previews AudioLink effects without the AudioLink package and removes itself from player builds other than WebGL |
| **Lighting Models** | **5** modes (Unlit, Basic Lambert, Toon Cel, Stylized PBR, Standard PBR) |
| **Glitch Modes** | **7** modes (Random, Pulse, Scanlines, Blocky, Channel Shift, Interference, Signal Loss) |
| **Vertex Distortion Algorithms** | **17** procedural modes (including Harmonic Wobble for seamless looping) |
| **Inspector Localizations** | **14** languages (`en-US`, `ja-JP`, `zh-CN`, `zh-TW`, `ko-KR`, `de-DE`, `es-ES`, `fr-FR`, etc.) |
| **Supported Engines** | Unity 2022.3 LTS (VRChat official) & Unity 6 / 6.3 LTS |
| **Target Platforms** | PC (DX11/12), Meta Quest (Vulkan/GLES3), SteamVR, Mobile (iOS/Android), macOS (Metal), Linux |

---

## Feature Overview

### 🎨 Surface Styles & Shading
- **5 Master Lighting Models**: Unlit, Basic Lambert, Toon / Cel Shading (with dual cel shadows, shadow blur, and received shadow tinting), Stylized PBR, and Standard PBR (with cross-pipeline GGX roughness parity and URP reflection probe sampling).
- **9 Surface Styles**: Crystal Refraction, Galaxy, Skybox, Triplanar, MatCap, Iridescence, Glitter & Sparkle, Psychedelic, and 18 Raymarched 3D Fractals (Mandelbulb, Menger Sponge, Apollonian, Julia, KIFS, and more).
- **Character Shading**: Skin with Subsurface Scattering (SSS) and diffuse wrap, Hair Specular (Kajiya-Kay), Eye Iris Parallax, plus Cyber Grid and Procedural Pattern overlays.
- **Advanced Shading Modules**: Clear Coat, Anisotropy, LTCGI (Linearly Transformed Cosines) area lighting, VRSL (VR Stage Lighting) GI from stage fixtures, Detail Normal stacking (up to 4 layers with bicubic filtering), and OKLab color space interpolation.

### 🎵 AudioLink & Visualizers
- **Real-Time Audio Spectrum**: 6 spectrum modes (EQ Bars, Continuous Curve, Radial, 2D Waterfall Spectrogram, Band History, and VU Meter with physical peak hold decay).
- **Dual Trace Spectrum Mode**: Floating peak hold caps on EQ bars and transient trace line over smoothed curves, with customizable peak color modes (High Frequency, Hue Shift, or Match Spectrum).
- **Audio Waveform**: 6 waveform modes (Oscilloscope trace, Filled ribbon, Polar ring, Stereo Lissajous X-Y, Vertex displacement, and Triggered Oscilloscope zero-crossing lock).
- **GPU Temporal Buffer CRT**: Hardware-accelerated temporal smoothing with separate attack/release envelopes for ultra-smooth visualizer motion.
- **Audio Modulation Matrix**: Route 4 AudioLink frequency bands (Bass, Low Mid, High Mid, Treble) and ColorChord live musical chords to Emission, Rim Glow, Ripple, Glitch, Dissolve, Fur Swell, and more.

### ⚡ Effects & Transitions
- **Shell Fur Extrusion**: 1–16 shell layers with tapering procedural strands of random length (or your own strand mask), gravity droop and wind sway.
- **Procedural Vertex Distortion**: 17 algorithms including Harmonic Wobble (exact integer ratios for seamless periodic loops), Swirl, Twist, Vortex, Ripple, Pulse, and Wave, with singularity protection against mesh holes.
- **VR-Safe Glitch Suite**: 7 glitch patterns with **Glitch Coordinate Space** allowing glitch blocks and scanlines to anchor to mesh geometry in Object Space for stable, nausea-free VR viewing, or Screen Space for retro camera distortion.
- **Dissolve & Transitions**: 4 dissolve modes (Organic Noise, Spherical, Glitch, and Directional Wave with center offset), Planar Wipe with full fragment and light culling, Proximity Effects (distance-based glow/dissolve/dither), distance fade, and soft depth fade.
- **Outlines**: Hull extrusion with independent color, width map, vertex color modulation, emission, dissolve clipping, scene lighting (all lights or ambient only), and stencil mask filtering.

For an exhaustive breakdown of every setting, see [FEATURES.md](FEATURES.md).

---

## Demo Package & Presets

FireRatShader includes an optional demo suite (`FireRatShader-Demo-v<version>.unitypackage`) containing:
- **5 Demonstration Scenes**: Showcase, AudioLink Stage (with embedded royalty-free audio loop), Surface Styles, Effects & Transitions, and Lighting Lab.
- **100+ Preconfigured Materials**: Ready to inspect, learn from, or drag directly onto your avatars and world props.
- **Automatic Pipeline Matcher**: 1-click tool (`Tools > FireRat Shader > Demo > Match Demo Materials To Render Pipeline`) to instantly adapt all demo materials between Built-in and URP.

The shader package itself also ships a **Preset Library** of 13 ready-made looks (Toon Crisp Cel, Soft Anime, Pastel, Warm Skin, Polished Metal, Pearl Iridescent, Glossy Latex, Sci-Fi Hologram, Retro PS1 and more), applied with **Load Preset** in the inspector toolbar.

---

## Localization

The FireRatShader inspector interface is localized in **14 languages**, plus a template for new translations:
- English (`en-US`), Japanese (`ja-JP`), Simplified Chinese (`zh-CN`), Traditional Chinese (`zh-TW`), Korean (`ko-KR`), German (`de-DE`), Spanish (`es-ES`), French (`fr-FR`), Italian (`it-IT`), Polish (`pl-PL`), Portuguese (`pt-BR`), Russian (`ru-RU`), Thai (`th-TH`), and Vietnamese (`vi-VN`).

All language files reside in the [`Languages/`](Languages/) directory in clean JSON format. Community translation updates and improvements are welcome!

---

## Documentation & Repository Structure

- **[`docs/`](docs/)**: Full static web documentation and the interactive media showcase.
  - **[`docs/index.html`](docs/index.html)**: Comprehensive manual for all shader sections and inspector drawers.
  - **[`docs/showcase.html`](docs/showcase.html)**: 130-item media gallery with high-speed WebP/MP4 recordings.
- **[`FEATURES.md`](FEATURES.md)**: Complete technical specification of all 1024 synchronized properties and capabilities.
- **[`CHANGELOG.md`](CHANGELOG.md)**: Detailed historical log of all releases, features, and fixes.
- **[`Languages/`](Languages/)**: Translation files for the custom editor.
- **[`LICENSE.txt`](LICENSE.txt)**: CC-BY-4.0 license covering documentation, showcase, and language assets.

---

## Get FireRatShader

FireRatShader is a commercial software product. You can get it on **[Ko-fi](https://ko-fi.com/s/0ae54bd7a3)** or **[Patreon](https://www.patreon.com/FireRat)**, as a one-off purchase or a membership. Every copy is built and signed for its owner.

**Free Edition**: A free edition is available on **[Ko-fi](https://ko-fi.com/s/6c04b4498c)** (pay what you want). It includes the master shader for both pipelines (`FireRat/FireRatShader` and `FireRat/FireRatShader_URP`) with all five lighting models, MatCap and Iridescence, emission, rim glow, outlines, dissolve, AudioLink reactivity, Lock & Optimize, the Material Migration Converter and the Smoothed Normal Baker. Materials made with it keep working when you install the full version over it. See **[Free vs. Premium Editions](https://shader.firer.at/docs/index.html#free-vs-pro-editions)** for the full comparison.

> **Compatibility**: Tested and fully supported on **Unity 2022.3 LTS** (official VRChat engine) and **Unity 6 / 6.3 LTS**. Supported across Windows, macOS, Linux, Meta Quest (Android), SteamVR, and mobile.

---

## License

- The contents of this public repository (documentation, website, interactive showcase, media files, and language packs) are licensed under [Creative Commons Attribution 4.0 International (CC-BY-4.0)](LICENSE.txt). You are free to share and adapt this material with appropriate attribution.
- **Note:** The compiled shader code, master shaders, and proprietary C# editor assemblies are commercial software distributed separately under the FireRatShader End User License Agreement (EULA).