# FireRatShader — Feature List

> **Version 1.5.1** · Dual-Pipeline Uber Shader for Unity  
> BRP (Built-in) · URP (Universal) · VR · Mobile · Desktop

---

## Platform Support

| Platform | Status |
|---|---|
| Meta Quest (Standalone VR) | ✅ Optimized |
| SteamVR (PC VR) | ✅ Optimized |
| PC Desktop (DX11, DX12, Vulkan) | ✅ Full Support |
| Mobile (iOS / Android) | ✅ Optimized |
| OpenGL ES 3.0+ | ✅ Full Support |
| Metal | ✅ Full Support |
| Single Pass Instanced (Stereo VR) | ✅ Native |

---

## Pipeline Variants & Master Shaders

| Master Shader Variant | BRP Shader (`FireRatShader/`) | URP Shader (`FireRatShaderURP/`) | Primary Use Case |
|---|---|---|---|
| **Master Uber Shader** | `FireRat/FireRatShader` | `FireRat/FireRatShader_URP` | Standard characters, props, clothing, VRChat avatars |
| **Two-Pass Transparency** | `FireRat/FireRatShader_TwoPass` | `FireRat/FireRatShader_URP_TwoPass` | Complex alpha meshes (backface depth prepass + frontface) |
| **Shell Fur Extrusion** | `FireRat/FireRatShader_Fur` | `FireRat/FireRatShader_URP_Fur` | Furry avatars, velvet fabrics, plush toys (1–16 layers) |

All 6 shader variants expose **identical features, properties, and inspector layout** (1024 properties) and are maintained in 100% lockstep parity.

---

## Rendering & Core

- **Render Modes**: Opaque, Cutout, Transparent, Additive, Multiply, Premultiplied (Fade)
- **Alpha to Coverage (A2C)**: MSAA-based anti-aliased cutout edges for VR foliage/hair, with adjustable **Edge Sharpening** and **Derivative Mip Scaling** to prevent distance edge thinning in VR
- **Dithered Transparency**: Smooth transparency for opaque shaders without sorting issues
- **Depth Test Override (`ZTest`)**: Per-material depth test control — `Always`, `LEqual`, `Greater`, etc. for overlays and HUDs
- **Color Write Mask**: Hardware-level RGB/A channel write control for stencil-only passes
- **Render Queue Offset**: Fine-tune render ordering for layered transparent materials (hair, clothing)
- **Main Stencil Buffer**: Full stencil operations (Ref, ReadMask, WriteMask, Comp, Pass, Fail, ZFail)
- **Dedicated Outline Stencil Buffer**: Independent stencil testing and masking for outlines (prevents outline bleeding onto inner face/body/hair)
- **Culling Modes**: Front, Back, Off (double-sided)
- **Depth Write Override**: Force depth write on/off independent of render mode
- **LOD Crossfade**: Native Unity LOD Group dithered crossfade support

---

## Texturing

- **Main Albedo Texture** with UV tiling, offset, scrolling, and rotation
- **Stochastic Texture Sampling**: Procedurally blends randomized texture samples to eliminate repetitive tiling patterns on large surfaces
- **UV Flow (Pathing)**: Dual-phase continuous vector flow map texture animation with seamless crossfading
- **10 Texture Projection Modes**: Standard UV0/UV1, World/Local Triplanar, Screen Space, Planar, Spherical, Cylindrical, Biplanar, Panosphere (360 Equirectangular), and Polar Coordinates
- **Normal Mapping**: Primary + Detail normal maps with adjustable strength and blend modes (RNM, Whiteout, UDN)
- **Metallic / Smoothness Map**: Standard PBR workflow
- **Roughness / Occlusion Map**: Alternative PBR workflow
- **Detail Texture**: Overlay detail with mask and blend modes
- **Flipbook / Sprite Sheet Animation**: Configurable rows, columns, frame count, speed and start frame; Loop, Ping-Pong or Random playback
- **UV Scrolling & Rotation**: Per-axis speed, ping-pong mode
- **Parallax Occlusion Mapping (POM)**: Adjustable step count with depth map and linear search interpolation
- **Vertex Animation Textures (VAT)**: Baked animation playback from texture data
- **Clipping Mask**: Texture-driven alpha masking with channel selection (R/G/B/A)
- **UV Tile Discard**: Toggle clothing/accessories per tile of a 4×4 UV grid, applied across all passes (main color, outline, shadow, depth)
- **Video Player Mode**: AVPro and Unity Video Player support with automatic gamma correction and Y-flip
- **Texture Mipmap & Quality Tools**: 1-click inspector drawer to batch configure Mipmap Generation (Enabled/Disabled), Mipmap Filter algorithms (Box: smooth vs Kaiser: sharpened), and Anisotropic Filtering (0 to 16) across all assigned textures
- **Mipmapped Projections**: UV and projected textures (triplanar, planar, screen, spherical, cylindrical, biplanar, panosphere, polar) are mip-filtered with seam-safe gradients, preventing shimmering at a distance; **Projected Texture Filtering** can switch projections to Full Resolution

---

## Fire-V-Player Video

Everything the free Fire-V-Player video kit (Video Wall, Video Screen and Video Reflection shaders) does, inside FireRatShader, plus (in the full version) 16 video effects and an AudioLink pulse. Off by default; when off it compiles to nothing.

- **Video Source**: the global `_FVPVideoTex` that the Fire-V-Player Video Walls graph fills every frame, or the material's own **Video Texture** (for example a Unity Video Player render texture). Sampled at LOD 0 (the video has no mips), one texture read per pixel. Video Player Mode's AVPro Y-flip and gamma correction apply to it
- **Follow the Fire-V-Player Panel**: use the in-world panel's settings (`_FVPVideoStyle`, `_FVPSize`, `_FVPRotate`, `_FVPDrift`, `_FVPMirror`, `_FVPBrightness`, `_FVPFloors`, `_FVPVignette`, `_FVPCentre` / `_FVPRight` / `_FVPUp` / `_FVPForward`, `_FVPScreenFade`, `_FVPReflectionLevel`, the Picture tab's `_FVPContrast` / `_FVPSaturation` / `_FVPSharpness` / `_FVPGamma` / `_FVPHue` / `_FVPWarmth`, the 3D video `_FVPStereo` / `_FVPStereoSwap` / `_FVPStereoWalls`, the Style tab's `_FVPWedges` / `_FVPWarp` / `_FVPGalleryGap` / `_FVPBorder` / `_FVPBorderColour` / `_FVPBorderHue`, the Screens tab's `_FVPProjection` / `_FVPDomeFit` and colour key `_FVPKey` / `_FVPKeyHue` / `_FVPKeyThreshold` / `_FVPKeySoftness`, and for walls the Video Projector and Reflected Screen), or the material's own values, so a material can sit in a kit-controlled space or stand alone
- **Walls mapping**: the kit's twelve world-space projections with the same maths, needing no UVs: **Faces** (projection axis from the geometric normal, facing the viewer), **Curved** (mesh normal), **Wrap**, **Sphere** (360, rows ≈ copies × 0.889), **Dome** (planetarium fisheye), **Projector** (perspective from a Centre basis, distance falloff, facing dimming), **Gallery** (gap), **Kaleidoscope** (mirrored wedges, twisted by Warp), **Tunnel** (rings of copies round the Centre's forward axis, rushing along it with Drift), **Swirl** (copies twisted round their middles), **Ripple** (copies rippled by waves and rings round the Centre) and **Prism** (a honeycomb of kaleidoscopes). Picture width, rotation, drift, mirror tiles, floor and ceiling brightness, picture offset, frame width and darkness, base colour, wrap radius, wedges, **warp** and projector falloff, and a **border** round every picture (width; Black, White, Gold, pulsing Neon, Rainbow or a Custom hue; in the Gallery it sits in the gap)
- **Screen mapping**: the mesh UVs, with repeat (X, Y), mirrored repeats, flip left and right, **Projection** (Screen UVs, 360 and 180 equirectangular, Dome Fisheye with tilt, picture angle and Fill / Fit / Stretch, or Panorama, from a Projection Centre in object space with heading and pitch), soft edge, a **colour key** (Follow the Panel, Off, a Key Colour or the Video Corner, with threshold and softness, and the key colour taken out of half-shown edges), and the panel's Screen Opacity. Following the panel, its Projection and Fisheye fit replace the material's unless **Keep This Projection** is on, and a projection or 3D pinned for one screen on the panel's Screens tab (`_FVPScreenProjection`, `_FVPScreenStereo`, set on that screen's material) wins over both. Render Mode gives the kit's looks: Opaque (solid), Premultiplied (see-through), Additive (glow)
- **Floor Reflection mapping**: the kit's floor reflection (fade with distance, side fade, reach, 4-tap blur widening with distance, ripple), for the Additive render mode; skips its samples where it has faded out
- **3D**: Off, Side by Side or Over Under, with Swap Eyes, on every mapping (single-pass instanced and multiview); following the panel, its 3D video setting, on walls and floor reflections only with its **3D on walls** on (otherwise both eyes see the left eye's half, as on the kit's walls)
- **Walls following the panel** throw the Projector style from the panel's Video Projector, and show the panel's Projector light and screen reflection, as the kit's walls do
- **Colour controls**: brightness, contrast, saturation, gamma, hue, warmth, sharpness (an unsharp mask, four more samples while above 0), opacity, picture aspect, **Glow** (adds the video as emission so lit materials still show it), and (full version) an **AudioLink** band that pulses the brightness
- **16 video effects** (full version), each its own keyword with its own strength, so an unused effect costs nothing: CRT / scanlines (phosphor mask and tube curvature), pixelate, posterize, rainbow hue cycle (with spread), colour tint, thermal false colour, halftone dots, wave / ripple, glitch, vignette, chromatic split, edge glow, mirror / kaleido overlay (mirror X, mirror Y, quad, wedges), mono / sepia, invert, film grain. Effects depend only on the picture position and time, never the eye, so both eyes always match (glitch and grain are VR-safe). Chromatic split and edge glow each add two texture samples; the rest add none

---

## Lighting Models

| Mode | Description |
|---|---|
| **Unlit** | Zero lighting — pure texture/color output |
| **Basic** | Simple diffuse Lambert shading |
| **Toon / Cel Shading** | Multi-tone ramp shading with adjustable steps, shadow color, dual-step cel shadows, **Shadow Border offset**, **Shadow Blur softening**, **AO Shadow Modulation**, and **Shadows Use Shadow Color** |
| **Stylized PBR** | Physically-based rendering with artistic control over specular and reflections |
| **Standard PBR** | Full physically-based rendering with GGX specular, metallic workflow, and cross-pipeline roughness parity |

- **Toon: Shadows Use Shadow Color**: Real-time received shadows on Toon materials blend toward the configured Shadow Color instead of falling off towards harsh black, eliminating dark cel-line shimmer and preserving stylized aesthetic
- **Subsurface Scattering (SSS) Across PBR Modes**: Skin/wax/foliage translucency with thickness map and transmission map, fully supported in both Stylized PBR and Standard PBR modes. **SSS Model**: Classic (cheapest, a light-independent tint) or Lit (the tint is lit by every light with a soft wrap-around falloff and fades out in the dark)
- **Cross-Pipeline PBR Parity**: Standard PBR roughness curves and GGX specular response are matched between Built-in and URP, with automatic migration for legacy Built-in materials
- **PBR Environment Reflections in URP**: Standard and Stylized PBR materials in URP sample scene reflection probes by default, mirroring Built-in pipeline behavior
- **LTCGI (Linearly Transformed Cosines) Area Lighting**: With the LTCGI package installed, receives the world's LTCGI video screens and area lights per pixel (diffuse and specular) through LTCGI's own shader code, in both BRP and URP. The shaders compile with or without the package
- **Forward+ & Clustered Lighting (URP 17+ / Unity 6)**: Native support for URP 17 / Unity 6 clustered light looping, evaluating additional lights per fragment for efficient multi-light scenes
- **Unity 6 URP Adaptive Probe Volumes (APV)**: Native per-pixel probe volume evaluation in URP forward shading for scenes utilizing Unity 6 Adaptive Probe Volumes
- **Detail Normal System (1–4 Layers + Bicubic Filtering)**: Micro-surface detail normal stacking supporting up to 4 independently scrolled and scaled layers with high-quality bicubic filtering and RNM/Whiteout blending
- **VRSL (VR Stage Lighting) GI**: Receives the point and spot GI lights that VRSL worlds publish for their stage fixtures and moving heads, with diffuse light and GGX highlights (GI Intensity, Direct Intensity, Specular Reception). Outside VRSL worlds it adds nothing
- **OKLab Color Blending**: Perceptually uniform OKLab color space interpolation for color tints, theme colors, and mask blends to eliminate muddy desaturation
- **Global Mask Routing Matrix**: Route individual RGBA Color Mask channels (None, R, G, B, A) to selectively scale MatCap, Rim, Glitter, and Dissolve modules, with consistent dissolve clipping evaluated across ShadowCaster, DepthNormals, DepthOnly, MotionVectors, and Outline passes
- **Shader Diagnostic & Debug View HUD**: 11 in-viewport buffer isolation modes (BaseColor, Normals, World Normals, Smoothness, Metallic, Direct Shading, Roughness, Emission, AudioLink, Texel Density, and Shader Complexity) plus inspector Stats HUD
- **URP Light Layers Support**: Fragment-level filtering for main and additional lights in URP 14+ / URP 17 / Unity 6, allowing lights to selectively illuminate mesh layers. BRP inspector displays an informative fallback notice.
- **OpenLit Harmony Mode**: CC0 OpenLit standard half-Lambert diffuse calculation for consistent lighting across avatar crowds in photo worlds
- **SDF Face Shadows**: Light-following anime face shadow mapping with softness, offset, and invert controls
- **Toon Shadow Granularity**: Dedicated Shadow Border, Shadow Blur, and Occlusion Map modulation
- **Monochrome & As-Unlit Lighting**: Scene light color desaturation and ambient unlit floor protection
- **Environmental Rim**: Modulates and tints rim lighting using ambient SH probes and scene reflections
- **Subsurface Scattering (SSS)**: Skin/wax/foliage translucency with thickness map and transmission map
- **Anisotropic Specular**: Ward and Kajiya-Kay models for hair and brushed metal, optimized for stereo stability and comfort in VR headsets
- **Clear Coat**: Secondary specular layer for car paint, lacquered surfaces
- **Skin Diffuse Wrap**: Pre-integrated skin shading model
- **Eye Refraction**: Physically-based iris depth refraction
- **Ambient Lighting Control**: Override/disable environment lighting
- **VRC Light Volumes**: Per-pixel voxel ambient lighting in worlds using REDSIM's VRCLightVolumes, with bias control, intensity control, and automatic fallback to standard light probes elsewhere
- **Scene Light Overrides**: Custom light direction and color for material-specific lighting
- **Geometric Specular Anti-Aliasing**: Reduces specular shimmer and flickering on dense meshes in VR
- **MatCap (Material Capture)**: Primary + secondary MatCap textures with blend modes
- **Custom Fog Color**: Override Unity fog color per-material

---

## Surface Styles

| Style | Description |
|---|---|
| **Crystal** | Refractive crystal surface |
| **MatCap** | Material capture sphere mapping with dual layers |
| **Skybox Reflection** | Reflects a cubemap of your choice, with optional rotation and blur |
| **Galaxy** | A galaxy or nebula texture seen through the surface, with parallax depth and rotation |
| **Triplanar** | World-space projected texture and normal map, blended across the three axes |
| **Iridescence** | Thin-film interference color shifting |
| **Glitter / Sparkle** | Procedural glitter particles with organic Random sparkles and geometric shapes (Circle, Square, Star), per-sparkle independent color randomization, size and softness controls, directional 2D scroll vector steering, decoupled twinkle vs. scroll speeds, and 6 color modes (Solid, Two-Color Ramp, Rainbow, Gradient Texture, AudioLink Theme, AudioLink Chord) |
| **Psychedelic** | Animated color cycling procedural effect |
| **3D Fractal** | Real-time procedural 3D fractal rendering with 18 mathematical formulas, animated rotation/sway/pulsate modes, plus Offset and Repeat Size spatial controls |

---

## Procedural Textures & Patterns

- **30-Pattern Generator Library**: Perlin/Simplex/Cellular noise, Voronoi, Truchet, Fractals, Houndstooth, Argyle, Herringbone, Tartan, Scales, and more
- **Target Modes**: Apply procedural textures to Base Color, Emission, Metallic, Smoothness, Detail, or Dissolve

---

## Emission & Overlays

- **HDR Emission Color**: Dedicated HDR base emission tint (default black) that multiplies with Emission Strength and integrates with the Emission Mask (functioning as the emission map) across both forward shading and baked Meta lighting passes
- **4 Independent Emission Layers**:
  - Primary, Secondary, Third, and Fourth Emission slots
  - Individual HDR Color tints, strength, and scrolling animation (X/Y)
  - Dedicated AudioLink frequency band reactivity per slot
  - Emission Pulse waveforms and AudioLink audio beat blinks
  - Texture Alpha to Emission and Emission Mask support
- **Bloom / Emission Luminance Clamp**: Clamps maximum HDR luminance with a smooth soft-knee compression curve, preventing blinding AudioLink bloom whiteouts in VR
- **Fluorescence Emission**: Automatically reacts to dark/lit scenes (glow-in-the-dark)
- **RGBA Color Masking (Recolor Workflow)**:
  - 4 independent color zones driven by RGBA mask channels
  - Independent color tint and HDR emission per zone
- **Grid Overlay**: Customizable grid lines with mask support, 4-way color styling modes (Solid, Rainbow, AudioLink Theme, AudioLink Chord), and a dedicated **Grid Intensity** slider for precise opacity control
- **Scanlines**: Horizontal/vertical scanline effects with speed and intensity
- **Noise Overlay**: Animated noise pattern overlay
- **Hologram Effect**: Sci-fi holographic display effect with scanlines and flicker
- **Wetness / Rain Ripples**: Dynamic surface wetness with animated ripple patterns
- **3 Decal Layers**: Each with:
  - Texture, UV set selection (UV0/UV1), rotation, clamping
  - Blend modes (Alpha Blend, Multiply, Additive, Replace, etc.)
  - Strength with AudioLink reactivity
  - **PBR Overrides**: Per-decal Normal Map, Metallic, and Smoothness for physically accurate decals

---

## Effects & Vertex Animation

- **Shell Fur Master Shaders**: Shell extrusion (1 to 16 layers) along vertex normals with procedural tapering strands of random length (or a strand mask texture), wind sway, gravity vectors, root-to-tip color gradients, and root AO shadowing (`FireRatShader_Fur`, `FireRatShader_URP_Fur`)
- **Rim Glow / Fresnel**: Edge lighting with color, power, and AudioLink reactivity
- **PS1 Retro Vertex Snapping**: Quantizes vertex positions to emulate classic PlayStation 1 aesthetic
- **LookAt Billboarding**: Aligns meshes/sprites toward the active camera (3D or Y-axis)
- **Network-Synced Animation Time**: Synchronizes shader animation clocks across all network clients via AudioLink/Udon
- **Photosensitivity Strobe Clamp**: Safety feature clamping high-frequency flashing/strobing to prevent seizures
- **Camera & Mirror Visibility Filtering**: Hide elements from mirrors, desktop cameras, or custom camera IDs
- **Intersection Fade**: Soft blending where objects intersect other geometry
- **Outline**: Inverted-hull second pass with:
  - Dedicated Stencil Buffer (Ref, Read/Write masks, Comp, Pass, Fail, ZFail)
  - Width map for per-vertex control
  - World-space, screen-space, or local-space width
  - Color, transparency, and pulse animation
  - Smoothed Normal Baker integration
  - Lighting Mix with **Lighting Source**: shade the outline with all scene lights (main and additional lights, no shadows) or ambient only
- **Ripple Effect**: Animated surface ripples with normal displacement, 4-way color styling modes (Solid, Rainbow, AudioLink Theme, AudioLink Chord), and selectable AudioLink modulation targets (Strength, Radius, Speed)
- **Vertex Distortion Suite (17 Modes)**: Procedural vertex displacement with 17 algorithms: SineX, SineZ, Ripple, Noise, Swirl, Texture, Twist, Stretch, Pulse, Shear, Inflate, Wind, Wobble, Vortex, Flap, ButterflyFlap, and **Harmonic Wobble** (Mode 16 with exact 1:2:1 integer harmonic ratios for seamless periodic looping). Features an expanded **Distortion Strength** range [0–1.0] and singularity protection against mesh holes and pole spikes in Swirl and Vortex.
- **Screen-Space Refraction**: Real glass/water refraction using the camera opaque texture in URP with a grab-texture fallback in BRP, supporting chromatic dispersion and adjustable IOR
- **Crystal Refraction**: Internal UV distortion simulating crystal/gemstone refraction
- **Depth Fade**: Soft particle blending using scene depth

---

## Color Controls

- **Hue / Saturation / Value (HSV)**: Global and masked color adjustment
- **HSV Mask**: Texture-driven selective HSV adjustment
- **Hue Shift Animation**: Automatic rainbow cycling with adjustable speed
- **Brightness / Contrast / Gamma**: Full color grading controls
- **Color Invert**: Toggle color inversion
- **Pixelation**: Resolution reduction effect
- **Posterize**: Color quantization effect
- **Gradient Mapping**: Remap luminance to a gradient texture
- **Vertex Color Support**: Use mesh vertex colors as base color or emission

---

## Glitch Effects

- **7 Comprehensive Glitch Modes**: Flicker, Scanlines, Blocky, Channel Shift (chromatic aberration blocks), Interference, Signal Loss, and Transparency Glitch
- **Glitch Coordinate Space**: Toggle glitch patterns between **Object Space** and **Screen Space**. Object Space anchors scanlines and glitch blocks directly to mesh geometry for stable, nausea-free VR viewing, while Screen Space provides traditional retro camera-locked distortion
- **Dynamic Trigger Scaling**: Glitch frequency and channel shifts scale dynamically with Flicker Intensity for snappy, high-impact jittering

---

## Transitions

- **Proximity Effects**: Distance-based visual reactions relative to Camera/Player Head, Object Pivot, or Custom World Position:
  - **4 Action Modes**: Glow / Emission, Dissolve / Fade, Dither Transparency, Color Tint
  - Smooth radius, softness roll-off, color shift animation hook, and distance inversion
- **Dissolve**: 4 modes with adjustable edge width, color, and emission:
  - **Noise Dissolve**: Texture-based organic dissolve
  - **Directional Wave**: Sweeping dissolve with direction control and **Wave Center Offset** to ensure meshes with ground/base pivots dissolve completely
  - **Spherical**: Point-origin expanding dissolve
  - **Glitch**: VR-safe world-space block dissolve (consistent across both eyes)
- **Planar Wipe**: Axis-aligned reveal/hide with adjustable plane position; fully culls wiped fragments across Opaque materials, outline hulls, dynamic lights, and shadow passes
- **Distance Fade**: Fade in/out based on camera distance
- **Depth Fade**: Soft particles — fade near intersecting geometry
- **Effect Distance LOD**: Automatically disable expensive effects at distance for performance; the 3D fractal is hidden or shows its base colour beyond the fade (**Fractal Distance Fade**)
- **Chroma Key**: Green/blue screen masking with adjustable threshold
- **Cut Holes In Opaque** (on by default): Dissolve, Clipping Mask and Chroma Key cut real holes in Opaque materials, including their shadows, depth and outline; turn off to skip alpha testing in opaque passes (cheaper on Quest)
- **Vertex Collapse**: Animated mesh collapse to a point

---

## Advanced Backface Rendering

- **Backface Color**: Separate color for back-facing triangles
- **Backface Texture**: Completely different texture for back faces (jacket interiors, capes)
- **Backface Emission**: Independent emission color and strength on back faces
- **Two-Pass Transparency Shaders**: Dual-pass backface depth prepass (`Cull Front`) and frontface forward pass (`Cull Back`) for solving alpha self-sorting artifacts on complex meshes (`FireRatShader_TwoPass`, `FireRatShader_URP_TwoPass`)

---

## AudioLink Integration

Deep integration with VRChat's AudioLink system across almost all visual features:

- **Chronotensity Musical Beat-Sync**: Master beat-sync clock with 8 selectable tempo modes (1/4 to 2× forward speeds, 3/4 to 1/2 inverse speeds) and per-feature beat-sync toggles across Color Shift, Procedural Textures, Glitter, Grid Overlay, Ripple, Scanlines, Flicker, Dissolve, Outline, 3D Fractal, and Emission Pulse
- **Beat-Sync Auto-Detection & Quick-Fix**: The inspector identifies when feature beat-sync toggles are active without master beat-sync time enabled, providing an inline notification and a 1-click quick-fix button
- **AudioLink World Theme Color Tinting**: Dynamically tints Albedo, Emission, or Both across all 4 venue theme colors broadcast by world AudioLink systems
- **ColorChord Integration**: Live musical note-to-frequency color mapping (ColorChord Chromagram & ColorChord Chord) for visualizers, glitter, grid, and ripples
- **Extended AudioLink Modulation Targets**: Dedicated modulation target selectors for Glitter (Brightness, Size, Sparsity, Sparsity Inverse), Grid (Thickness, Alpha, Hue), Rim Glow (Intensity, Width), Ripple (Strength, Radius, Speed), and Scanlines (Thickness, Density, Alpha)
- **Audio Spectrum Visualizer**: Real-time Discrete Fourier Transform (DFT / FFT) frequency analysis directly on the shader:
  - **6 Spectrum Modes**: EQ Bars, Continuous Curve, Radial Spectrum, 2D Waterfall Spectrogram, Band History Strip (Mode 4), and VU Meter (Mode 5)
  - **VU Meter Peak Hold**: VU Meter peak caps hold at the recent peak before falling smoothly, accurately emulating physical broadcast audio meters
  - **Add-on VU Meter Overlay**: Standalone 4-band LED ladder meter overlay rendered over any spectrum mode, with independent position, scale, rotation, intensity, and Broadcast (green/amber/red) or Gradient color modes
  - **Dual Trace Spectrum Mode**: Floating peak hold caps on EQ bars and raw transient trace line over smoothed continuous curves, featuring separate **Peak Line Thickness**, **Peak Color Mode** (High Frequency Color, Hue Shift, or Match Spectrum), and Temporal Buffer peak decay
- **Audio Waveform Visualizer**: Raw time-domain audio signal visualization:
  - **6 Waveform Modes**: Oscilloscope trace, Filled ribbon, Polar ring, Stereo Lissajous X-Y scope, Vertex displacement, and Triggered Oscilloscope (Mode 5, zero-crossing lock with 2× zoom)
  - **Stereo Split Channel Mode**: Discrete Left and Right channels with velocity and beat-pulse brightening towards white
- **Global Smoothing**: Adjustable temporal smoothing for all AudioLink-driven effects
- **Temporal Buffer Smoothing**: Dedicated GPU-backed temporal smoothing of the spectrum and waveform with independent attack and release envelopes, plus non-flattening Waveform Smoothing Time supporting Left, Right, and Stereo Split channels
- **Native Audio Smoothing CRT (BRP & URP)**: Dedicated GPU temporal-smoothing update shaders for each render pipeline, with automatic render-pipeline detection when creating the smoothed-audio CRT asset and 1-click inspector repair
- **Universal AudioLink Band Delays**: Per-band delay settings apply universally across all band-reactive modules, not just Theme Colors
- **AudioLink Editor Companion**: Runs native AudioLink analysis directly in the Unity Editor so visualizers and audio-reactive effects preview accurately without entering Play Mode or requiring an external controller
- **Reactive Features**: Emission, procedural textures, grid overlay, distortion, dissolve, decals, rim glow, and more — each with per-band (Bass/Low Mid/High Mid/Treble) and strength controls

---

## Performance & Optimization

### Three-Tier Performance System

| Level | Target | Behavior |
|---|---|---|
| **High** | PC VR, Desktop | All features enabled |
| **Medium** | Quest, Mobile | Disables SSS, Anisotropy, Parallax, Clear Coat, Environment Reflections, High Quality Ambient (SH) and VRC Light Volumes; fewer fractal raymarching steps |
| **Low** | Low-end Mobile | All Medium restrictions, plus Basic or Unlit lighting only, no Crystal or Glitter styles, Intersection, Ripple, Distortion, LTCGI or VRSL; locking also removes the Built-in point and spot light pass (ForwardAdd) and, unless Keep Depth Passes When Locked is on, the depth passes |

### Zero-Overhead Architecture

- **Zero Cost for Disabled Features**: Every optional effect starts switched off and is compiled out entirely while it is off, so it adds no GPU instructions or texture lookups. New materials use Basic lighting with ambient light. The global colour adjustments (Hue, Saturation, Value, Brightness, Contrast, Gamma, Desaturation) have no on/off toggle; at their neutral values they skip their maths with a single check. In URP a disabled outline also skips its draw call; in Built-in its pass is removed when the material is locked.
- **Disabled Pass Culling**: Multi-pass effects that are switched off (e.g., Outline, fur shells) are culled before rasterization, so they never consume GPU time.
- **Keyword-Driven Compilation**: Features switch on through shader keywords, so a material compiles only the code its enabled features need, and locking bakes that set in as a single variant.
- **Mobile Interpolator Budgeting**: The shader is engineered to stay within mobile GPU limits, keeping it lightweight on Meta Quest and low-end hardware.
- **Decal Layer Boundary Optimization**: Eliminates redundant texture sampling and processing outside active decal boundaries, maximizing efficiency on mobile and standalone VR.
- **Driver-Safe Area Lighting**: Enhanced LTCGI area lighting loop safety for robust performance across mobile and standalone GPU drivers.
- **Mobile & Quest GPU Optimization**: Streamlined shading, lighting, and projection paths reduce GPU register pressure on Quest and mobile GPUs; procedural fractals and raymarching enforce strict iteration bounds for stable frame rates.

### Material Lock Optimizer

One-click material locking that:
1. Removes shader passes your material never uses (e.g., Outline, ForwardAdd, depth passes)
2. Freezes in your enabled feature set as a single optimized shader variant — no runtime variant switching
3. Strips everything your material doesn't need, leaving only the code that is actually in use
4. Produces a self-contained shader tuned for the target platform

The project-wide **Shader Model** setting (4.5 for PC / Quest / Metal, 3.5 to add WebGL and OpenGL ES 3.0) applies to the master shaders and every material locked afterwards. **Keep Depth Passes When Locked** keeps the depth, depth-normals and motion-vector passes that Low performance otherwise removes.

---

## Inspector & Editor Tools

- **Unified Custom Inspector**: Identical layout and styling across BRP and URP variants
- **Live Property Search**: Dynamic search filter toolbar with auto-expanding section matching
- **Comprehensive Demo Suite & Package**: Dedicated 5-scene demonstration environment (`Tools > FireRat Shader > Demo`) with 100+ preconfigured materials covering Showcase looks, AudioLink Stage (with embedded music loop), Surface Styles (all styles & 18 fractals), Effects & Transitions, and Lighting Lab
- **Automatic Demo Pipeline Matcher**: 1-click automatic or manual pipeline converter (`Tools > FireRat Shader > Demo > Match Demo Materials To Render Pipeline`) to retarget demo materials between Built-in and URP instantly
- **Rebuilt Preset Library (13 Avatar Looks)**: 13 brand new overlay presets designed to layer non-destructively over existing avatar textures, selectable from an intuitive inspector dropdown menu with custom browse support
- **Adaptive Visualizer Inspector Layout**: Dynamic conditional UI layout that adaptively displays only the settings and color pickers relevant to the currently active visualizer and color modes
- **Section Foldouts**: Organized, collapsible sections with per-section Copy / Paste / Reset
- **Conditional Visibility**: Properties only shown when their parent feature is enabled
- **Performance Warnings**: Automatic warnings and guidance when expensive features are active on unlocked materials
- **Material Preset System**: One-click JSON preset saving and loading — export the full material state (floats, colors, vectors, textures with tiling and offset) to JSON and re-import it onto other materials
- **Scene & Hierarchy Material Locking**: Quickly batch lock or unlock all FireRat materials across active scenes or selected GameObject hierarchies in the Multi-Material Batch Editor
- **Texture Mipmap & Quality Tools**: 1-click batch tool directly in the material inspector to configure Mipmap Generation (Enabled/Disabled), Mipmap Filter algorithms (Box: smooth averaging vs Kaiser: edge-sharpened downscaling), and Anisotropic Filtering levels (0 to 16) across all assigned textures via Unity's TextureImporter
- **VRChat Avatar Setup Wizard**: Automated tool (`Tools > FireRat Shader > Avatar Setup`) to generate VRChat Expressions Menus, radial puppets, toggles, submenus, FX Animator Controller layers, and parameter assets for controlling shader features in-game with built-in 256-bit parameter budget tracking. Toggled features stay compiled into the avatar's materials, so every toggle works whether or not the feature is enabled in the editor
- **Safe Optional VRChat SDK Integration**: Built with a dedicated editor assembly and a zero-error fallback window ensuring clean compilation in standard non-VRChat Unity projects
- **Multi-Material Batch Editor**: Scan avatar hierarchies, tick the materials to change, batch-edit common properties or any property, copy inspector sections from a source material, switch pipeline variants, and batch lock/optimize materials with automatic keyword re-syncing (`Tools > FireRat Shader > Multi-Material Batch Editor`)
- **Sprite Sheet & Flipbook Importer (with Animated GIF Converter)**: Apply sprite sheets to a material, pack loose image frames into an atlas, and decode Animated GIFs (with transparency, frame disposal and interlacing) into an atlas with 1-click material setup (`Tools > FireRat Shader > Sprite Sheet & Flipbook Importer`)
- **VRChat Quest Fallback Baker**: Render each avatar material in UV space with the FireRat shader and bake it (plus HDR emission) into mobile albedo maps and generate Quest-compatible avatar materials with automatic keyword synchronization (`Tools > FireRat Shader > VRChat Quest Fallback Baker`)
- **Re-sync All Material Keywords**: Project-wide utility to clean up stale keywords and ensure 100% synchronization between material properties and shader variants
- **Automated Keyword Synchronization**: The Material Converter, Multi-Material Batch Editor, and VRChat Quest Fallback Baker re-sync shader keywords automatically, so converted, batch-edited, and baked materials render correctly immediately
- **Texture Channel Packer & Baker**: In-editor tool to bake the base color, Hue / Saturation / Value adjustments and RGBA Color Mask tints into one albedo texture, plus 4-channel linear packing
- **Smoothed Normal Baker**: Averages vertex normals across split UV seams to eliminate anime outline gaps
- **Material Migration Converter**: 1-click automated converter from Poiyomi, lilToon, Standard, and UTS shaders to FireRatShader, with automatic keyword synchronization
- **Inspector Localization**: Community-driven UI translation packs in 14 languages with real-time hot-reloading and English fallback (`Languages/`)
- **Multi-Language Web Documentation & i18n System**: Full documentation portal translated into 14 languages with dynamic client-side language switching and offline navigation
- **AudioLink Offline Simulation Rig**: In-editor AudioLink Companion component to test audio-reactive materials without running VRChat or entering Play Mode, with dynamic sample-rate support and automatic cleanup in standalone player builds

---

## Technical Specifications

| Spec | Value |
|---|---|
| Total Properties | 1024 |
| Shader Keywords | 180+ `shader_feature_local` |
| Render Passes (BRP) | ForwardBase (Two-Pass: back and front), ForwardAdd, Outline, ShadowCaster, DepthNormals, MotionVectors, Meta; Fur draws its shells from a geometry stage in ForwardBase and ForwardAdd |
| Render Passes (URP) | UniversalForward (Two-Pass: back and front), Outline, ShadowCaster, DepthOnly, DepthNormals, MotionVectors, Meta; Fur draws its shells from a geometry stage in UniversalForward |
| Supported Graphics APIs | DirectX 11/12, OpenGL ES 3.0+, Vulkan, Metal |
| Unity Version | Unity 2022.3 LTS (VRChat official), 2023.x, Unity 6 (6000.x) |
| Dependencies | None (fully self-contained; materials need no scripts. The one runtime script, the optional AudioLink Editor Companion, lets you preview AudioLink effects without the AudioLink package and removes itself from player builds other than WebGL) |

---

*FireRatShader is a product of FireRat. All rights reserved.*
