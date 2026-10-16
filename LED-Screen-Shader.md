The **LED Screen Shader** (`Mochie/LED Screen`) emulates the red, green, and blue sub-pixels of a real display, for **world** screens, monitors, and video walls. From a distance the pixels blend into a normal image; up close, the individual sub-pixels show. The screen darkens when viewed from steep angles, like a real display, and its surface is glossy black, so it reflects its surroundings like a real screen. It's based on Xiexe's [RGB SubPixel Display shader](https://github.com/Xiexe/RGBSubPixelDisplay-Shader).

## 📌 Variants

| Variant | Description |
| :--- | :--- |
| **`Mochie/LED Screen`** | Opaque screen. *Coming in the v2.0 update:* the only variant, with the transparent screen as a [Blending Mode](#shader-variant). |
| **`Mochie/LED Screen (Transparent)`** | Semi-transparent screen. The alpha of the RGB Matrix Texture sets the transparency, so the scene can show through the gaps between sub-pixels. *Coming in the v2.0 update:* replaced by LED Screen's Transparent blending mode. |

## Shader Variant

*Coming in the v2.0 update.*

- **Blending Mode**: How the screen handles transparency. It replaces the `Mochie/LED Screen (Transparent)` variant, and materials using that variant switch to Transparent on their own.
  - `Opaque`: The default. A solid screen.
  - `Transparent`: The alpha of the RGB Matrix Texture sets the transparency, so the scene shows through the gaps between sub-pixels. The image and reflections stay fully visible.

## Image

- **Main Texture**: The image shown on the screen, such as a video player's render texture. It's multiplied by the **Color** below it. With a texture set, it has:
  - **Tiling** and **Offset**: Scale and shift the image on the screen.
  - **Scrolling**: How fast the image moves on each axis.
- **Flipbook**: The toggle next to the texture. When on, the texture slot becomes **Flipbook**, which shows an animated texture array instead of the Main Texture. Convert GIFs with **Tools > Mochie > Convert to Flipbook Asset**. *Coming in the v2.0 update:* the **Color** shows here too and tints the flipbook. With a flipbook set, it has:
  - **Tiling** and **Offset**: Scale and shift the flipbook on the screen.
  - **FPS**: How many frames of the flipbook play per second.
- **Emission Strength**: The brightness of the screen.
- **Lightmap Emission Strength**: How brightly the screen's image lights up the surrounding scene through global illumination. It's used instead of Emission Strength for this, and doesn't include the sub-pixel pattern or the viewing angle falloff.
- **Boost Multiplier**: How much the brightest parts of the image are multiplied, which makes highlights glow, especially with bloom.
- **Boost Threshold**: The brightness at which boosting starts. Colors between the threshold and full brightness are boosted gradually.

## Panel

- **RGB Matrix Texture**: The sub-pixel layout pattern of the panel, with tiling and offset. The **Tiling** sets the screen's resolution: the image is shown as one pixel per repeat of the pattern, so higher tiling gives a sharper image made of smaller pixels. Included patterns are in `Assets/Mochie/Unity/Textures/Subpixel Patterns`: LG OLED, Modern LED, Old CRT, and Pentile. *Coming in the v2.0 update:* they're in `Packages/Mochie's Unity Shaders/Unity/Textures/Subpixel Patterns`.
- **Backlit**: Adds a faint glow to every sub-pixel, even where the image is black, like the backlight of an LCD panel.

## Surface

*Coming in the v2.0 update:* Roughness moves here from [Image](#image).

- **Roughness**: How rough the screen's surface is, which blurs its reflections. The value multiplies the map, with tiling and offset. Low values give a glossy screen.

## Render Settings

- **Render Queue**: When the screen draws relative to other objects. Defaults to Geometry (2000) for the opaque variant and Transparent (3000) for the transparent one.
- **Render Queue Offset** *(Coming in the v2.0 update)*: Replaces Render Queue. Offsets the render queue by this value, to change when the screen draws relative to other objects. It starts from Geometry (2000) for an opaque screen and Transparent (3000) for a transparent one. Existing materials keep their queue, converted to the matching offset.
- **ZWrite** *(Coming in the v2.0 update)*: Whether the screen writes to the depth buffer, which hides objects drawn after it behind the screen. Turning it off can fix sorting issues with other transparent objects. Picking a **Blending Mode** sets it: on for Opaque, off for Transparent. The transparent variant's old ZWrite setting never took effect, so upgraded transparent screens have it off.
- **Enable GPU Instancing** *(Coming in the v2.0 update)*: Lets many copies of the same mesh with this material render in one batch, which helps performance.
