How to install **Mochie's Shaders** and set up your project.

## 📦 Installation

### Free Shaders
1. Download the latest **Free Shader Package** (`Mochies.Unity.Shaders.vX.Free.unitypackage`) from the [Releases](https://github.com/MochiesCode/Mochies-Unity-Shaders/releases) page.
2. In Unity, select **Assets** > **Import Package** > **Custom Package...**
3. Select the downloaded package and import everything.

The shaders install to `Assets/Mochie`.

### 🔒 Patron-Only Shaders
Patron-only shaders and packages are distributed only through [Patreon](https://www.patreon.com/mochieshaders), and follow the same setup process as the free package.

## 🌫️ Depth Texture & the Depth Light Prefab

Some features read the camera depth texture:
- **Screen Space Reflections** in Standard, Glass, Splat Mapping 🔒, Uber, and Water
- **Water**: Foam, edge fade, depth fog, and caustics
- **Particles**: Softening
- **Screen FX**: Depth of field and triplanar distortion, plus Triplanar, Outline, Fog, and Depth Buffer in Screen FX X 🔒
- **Depth Aware blur** *(Coming in the v2.0 update)*: Glass, Uber refraction, and Screen FX
- **Underwater Visuals**, **Corruption** 🔒, and **Blindness** 🔒: The whole shader

Unity only generates a depth texture when something requests it. In VRChat you can't add scripts to cameras, so the included **Depth Light** prefab (`Assets/Mochie/Unity/Prefabs`) handles it. It's a directional light with near-zero intensity and shadows enabled, which makes Unity render the depth texture. Any directional light with shadows enabled has the same effect. *Coming in the v2.0 update:* the Depth Light prefab is in `Packages/Mochie's Unity Shaders/Unity/Prefabs`.

- **Worlds**: Place a Depth Light in the scene if no directional light with shadows is present.
- **Avatars**: Parent a Depth Light anywhere on the avatar. Its position doesn't matter.

## 🧱 Render Queues

The inspectors set the render queue automatically from the blending mode:

| Blending | Queue |
| :--- | :--- |
| Opaque | `2000` (Geometry) |
| Cutout | `2450` (AlphaTest) |
| Fade / Transparent / Grabpass | `3000` (Transparent) |

- **Screen Space Reflections and refraction** need to render after opaque geometry. For example, Standard moves opaque materials with SSR to queue `2501`, and Uber's SSR and refraction require a queue of `2501` or higher.
- **Render Queue Offset**: Most inspectors (Standard, Glass, Water, Particles, Taken 🔒) have an offset field that adds to or subtracts from the queue above.

## 🧰 Editor Tools

The package includes these editor utilities. See [Utilities](Utilities) for full details.

- [Global Standard Settings](Utilities#global-standard-settings): Applies specularity, lightmapping, filtering, and AreaLit settings to many Standard materials at once, and swaps materials between Standard variants.
- [Texture Packer](Utilities#texture-packer) *(Coming in the v1.78 update)*: A window that packs any channel of any texture into one texture, with filtering, previews, and presets.
- [Pack Textures Button](Utilities#pack-textures-button): The **Pack Textures** button in the inspectors packs separate PBR maps into one packed texture.
- [Copy and Paste Sections](Utilities#copy-and-paste-sections) *(Coming in the v2.0 update)*: Right-click a section header in a material's inspector to copy its settings to the same section of other materials.
- [Convert to Flipbook Asset](Utilities#convert-to-flipbook-asset): Converts a GIF into a texture array flipbook.
- [Create Material](Utilities#create-material): Creates a new material that uses Standard, Standard Lite, or Standard Mobile.
- [Material Upgrader](Utilities#material-upgrader): Moves materials made with older versions of Standard or Standard Lite to the current version. *Coming in the v2.0 update:* also converts settings that changed in other shaders, and animation clips that animate them.
