## 🔒 Free vs. Patrons Only

| Free | 🔒 Patrons only |
| :--- | :--- |
| Uber, Uber (Outline) | Uber X, Uber X (Outline) |
| Particles | Particles X |
| Screen FX | Screen FX X |
| Water, Underwater Visuals | Water (Tessellated) |
| Standard, Standard Lite, Standard Mobile | Splat Mapping |
| Glass, Glass (Two Pass) | Taken |
| LED Screen, LED Screen (Transparent) | Corruption |
| | Blindness package, X-Ray package |

Patron-only shaders are documented here and marked with a 🔒 so you know what's available. They're distributed only through [Patreon](https://www.patreon.com/mochieshaders).

---

### 👤 Avatar Shaders
- **[Uber Shader](Uber-Shader)**: Full-featured avatar shader with toon shadow ramps, optional Disney diffuse, non-linear SH, dual matcaps, inverted hull outlines, subsurface scattering, AudioLink, near-clip culling, and mirror-specific behavior.
  - **Uber X** 🔒 *Patrons only*: Adds geometry-shader special features like clones, glitch, shatter culling, wireframe, and geometry dissolve.
- **[Taken Shader](Taken-Shader)** 🔒 *Patrons only*: Stylized avatar effect shader featuring inverted AO emission, noise emission layers, noise patches, axis gradient masking, and inverted-tint outlines.
- **[Blindness & X-Ray](Avatar-Props)** 🔒 *Patrons only*: Ready-to-use avatar prop prefabs.

---

### 🌍 World & Environment Shaders
- **[Standard Shader](Standard-Shader)**: PBR environment shader supporting Metallic, Packed Metallic, and Specular workflows, Parallax Occlusion Mapping (POM), Unity Standard and Filament specular models, Screen Space Reflections (SSR), multi-layer wind, procedural rain & puddles, and integrations for Bakery, LTCGI, AreaLit, and VRChat Light Volumes. Available in **Standard**, **Standard Lite** (fewer variants for faster compile times), and **Standard Mobile** (optimized for mobile/Quest).

- **[Water Shader](Water-Shader)**: Water shader with 4 vertex displacement modes (Gerstner waves, noise, Voronoi, flipbooks), wave crest SSS, dual normal maps, flow mapping, depth fog, caustics with directional light tracking, foam, and SSR. Includes the [Underwater Visuals](Underwater-Visuals) companion shader.
- **Water (Tessellated)** 🔒 *Patrons only*: Adds distance-based GPU tessellation.

- **[Glass Shader](Glass-Shader)**: Refractive surface shader supporting Index of Refraction (IOR), normal and mesh-normal refraction, multi-tap frosted blur, rain droplets/ripples, parallax emission, and specularity-only lightmapping.

- **[Splat Mapping Shader](Splat-Mapping-Shader)** 🔒 *Patrons only*: Multi-layer terrain blending shader supporting up to four blendable PBR layers via splat maps or vertex colors, each featuring independent POM, stochastic sampling, and height-based puddles.

- **[LED Screen Shader](LED-Screen-Shader)**: Display panel shader emulating physical RGB sub-pixel grids, backlight, luminance boost, and UV scrolling or flipbook playback.

---

### 🎨 VFX & Camera Shaders
- **[Particle Shader](Particle-Shader)**: VFX shader for Unity Shuriken particle systems with soft particles, flipbook frame blending, distortion, AudioLink, and optional lit PBR shading.
- **Particles X** 🔒 *Patrons only*: Adds polar/panosphere UVs, dissolve, random hue, rim lighting, cutout rims, light-reactive emission, and outlines.

- **[ScreenFX Shader](ScreenFX-Shader)**: Screen-space effects in sphere or box falloff volumes: color filtering, shake, distortion, blur, and noise.
- **Screen FX X** 🔒 *Patrons only*: Adds zoom, image overlays, triplanar/scanner effects, Sobel and aura outlines, fog, letterboxing, and more.

- **[Corruption Shader](Corruption-Shader)** 🔒 *Patrons only*: Procedural cosmic corruption effect using layered 3D noise (tanoise / simplex) and a rotating starfield.
---

## 📋 System Requirements

| Parameter | Specification |
| :--- | :--- |
| **Unity Version** | `2022.3` (the version used by VRChat) |
| **Render Pipeline** | Built-in Render Pipeline (BiRP) |
| **Depth Texture** | Required for depth-based features. In VRChat, add the **Depth Light** prefab from `Assets/Mochie/Unity/Prefabs`. |
