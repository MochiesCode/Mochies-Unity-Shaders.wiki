**Underwater Visuals** (`Mochie/Underwater Visuals`) is the companion shader to the [Water Shader](Water-Shader). It adds blur, caustics, and fog to the viewer's screen while they're under the water. *Coming in the v2.0 update:* it can also show the water's own caustics and [God Rays](#god-rays) from below, so they match what the water shows from above.

The effect is drawn over the whole screen whenever any part of the object is in view, so the prefab uses a large cube that covers the underwater area. Enable **Falloff** to only show the effect while the viewer is inside a box, such as the volume below the water's surface. The effect doesn't render on mobile platforms like Quest. *Coming in the v2.0 update:* it's also hidden in mirrors.

A ready-made **Underwater** prefab is in `Assets/Mochie/Unity/Prefabs`. The shader needs the camera's depth texture, so the prefab includes a Depth Light, which isn't needed when a realtime directional light with shadows is already in the scene (see [Installation & Setup](Installation-and-Setup)). *Coming in the v2.0 update:* the prefab is in `Packages/Mochie's Unity Shaders/Unity/Prefabs`.

## Surface Material

*Coming in the v2.0 update.*

The material slot beside the header, at the top of the inspector.
- **Surface Material**: The [Water](Water-Shader) material of the water this effect is under, which sets the effect up to match it. The [caustics](#caustics) are the water's own, on the same spots on the ground as the ones it shows from above, and the [fog](#fog) takes its depth fog color. `Normal Maps` caustics and [God Rays](#god-rays) also use its normal maps, light direction, and god rays settings (all but **Strength** and **Samples**), so they're the same light the water shows from above. Neither of those two shows until a water is picked. The rest comes from the object in the open scene that uses the material (if several do, the one this object is placed in):
  - **Surface**: The top of the object's bounds, so the water should be flat. Its waves don't move it. The [Fog](#fog) and Depth of Field [blur](#blur) stop at it, and the whole effect hides once the viewer is more than 0.1 m above it, the same way it does outside the **Falloff** box.
  - **Area**: The object's bounds across X and Z, which the **Falloff** box covers.
  - **Texture coordinates**: For `Normal Maps` caustics and God Rays, the water needs world space texture coordinates across XZ, or UVs that lie flat across it, like Unity's Plane.
  - **Shadows**: Where sunlight comes in through the surface, since the [caustics](#caustics) and [God Rays](#god-rays) only show under it. It's from the object's lightmap (or shadowmask), the same way the water's own [depth effects](Water-Shader#depth-effects) use it, so its lightmap UVs need to be in one piece. Without a lightmap, realtime shadows are used like the water does.

  If something's wrong, a warning under the header says what. Everything updates on its own as you work. The exception is a Bakery bake, after which it updates when you open this material, enter Play mode, or upload.

## Base

- **Render Queue**: When the effect draws relative to other objects. It has to draw after the water surface, which it needs for the stencil, and anything that draws after the effect isn't blurred or fogged.
- **Stencil Reference**: Must match the [Stencil Reference](Water-Shader#render-settings) of the water's material, which keeps the caustics off the water's surface.
- **Falloff**: Only shows the effect while the viewer is inside a box. The box follows the object's position and rotation, but not its scale. The effect switches on and off instantly as the viewer crosses the box's edges. While the object is selected, the box is drawn in the Scene view. *Coming in the v2.0 update:* with a [Surface Material](#surface-material) picked, the box is fitted to the water instead of the object: across X and Z it covers the area of the water object, its top is the water's surface, and **Depth** sets how far down it reaches. The object is scaled around its position to take in the box, so the effect stays in view anywhere inside it. Any scale you set on the object is replaced.
  - **Size**: The width, height, and depth of the box in meters, along the object's local axes.
  - **Offset**: Moves the box away from the object's position, in meters, along the object's local axes.
  - **Depth** *(Coming in the v2.0 update)*: Replaces Size and Offset while a **Surface Material** is picked. How far below the water's surface the box reaches, in meters, which should be how deep the water is.

## Blur

Blurs the view and applies the tint and hue settings below, which only work while Blur is enabled.
- **Strength**: How far the blur spreads. Higher values give a stronger blur.
- **High Quality**: Uses about three times as many samples and a slightly wider blur, which gives a smoother result at a higher cost.
- **Samples** *(Coming in the v2.0 update)*: Replaces High Quality. The most samples the blur takes, from 1 to 64. The blur only takes as many samples as its size on screen needs, so weak blurs and the sharp areas of Depth of Field cost less. More samples look smoother.
- **Depth of Field**: Keeps nearby objects sharp and blurs distant ones, based on their distance from the viewer. *Coming in the v2.0 update:* with a [Surface Material](#surface-material) picked, only the distance through the water counts, like the [Fog](#fog).
  - **Radius**: The distance from the viewer, in meters, at which the blur reaches full strength.
  - **Fade**: How far before the Radius the blur starts, in meters. Objects closer than Radius minus Fade stay sharp.
  - **Depth Aware** *(Coming in the v2.0 update)*: Keeps sharp objects near the viewer from smearing a blurred halo into the blurred background behind them, while blurred objects still spread over what's behind them. It checks the depth texture at each blur sample, which adds a texture read to every sample. Only opaque objects are in the depth texture, so transparent ones in front can still leave a halo.
- **Screen Tint**: A color multiplied over the whole view.
- **Hue**: Shifts every color around the color wheel. 0 and 1 are both the original colors. With **Auto Hue Shift** on, this becomes **Shift Speed**, which sets how fast the hue cycles.
- **Hue Mode**: The method used to shift hue.
  - `HSV`: Standard hue shift.
  - `Oklab`: A more subtle, less saturated hue shift that better preserves perceived brightness.
- **Mono Tint**: Forces all colors to the same hue (set by **Hue**), varying only in brightness and saturation.
- **Auto Hue Shift**: Continuously cycles the hue over time.

## Caustics

Projects moving light patterns onto everything around the viewer, like sunlight filtering down through the surface. They're added on top of the scene, fade out with distance, and don't appear on the sky. *Coming in the v2.0 update:* `Normal Maps` caustics are multiplied in instead, and only light what's under the water's surface. With a [Surface Material](#surface-material) picked, the caustics are the water's [Caustics](Water-Shader#caustics), landing on the same spots seen from above and below the surface, and only **Range** and **Fade** are set here. Like the water's, they only show where the sunlight reaches what's under the surface, so there are none in the shade under a pier. When the water's caustics are off, these are too. The water's **Depth Fade** doesn't carry over, and its `Flipbook` caustics are added here even with **Blending** set to `Overlay`.

- **Style**: How the caustics are generated.
  - `Voronoi`: Procedural, generated in the shader. No texture needed.
  - `Texture`: A caustics texture, layered twice for movement.
  - `Flipbook`: An animated caustics texture array. Gives the most realistic motion.
  - `Normal Maps` *(Coming in the v2.0 update)*: The water's own `Normal Maps` [caustics](Water-Shader#caustics), so they need a [Surface Material](#surface-material). They brighten and darken what's under the surface rather than adding light.
- **Caustics Texture** *(Texture)*: The caustics pattern.
- **Caustics Flipbook** *(Flipbook)*: The animated caustics texture array.
- **Color**: The color of the caustics.
- **Strength**: How bright the caustics are.
- **Range**: The distance from the viewer, in meters, within which caustics are at full strength.
- **Fade**: The distance, in meters, over which caustics fade out beyond the Range.
- **Power** *(Voronoi)*: How thin and sharp the caustic lines are. Higher values give thinner lines.
- **Dispersion** *(Voronoi and Flipbook)*: Separates the red, green, and blue channels, giving the caustics rainbow-colored edges.
- **Speed**: How fast the caustics animate. In Flipbook mode, this is the flipbook's playback speed.
- **Scale**: How many times the caustic pattern repeats. Higher values give smaller patterns.
- **Rotation**: Rotates the caustics projection in 3D space. This changes the angle they're projected at, like the angle of the sun.
- **Rotate With Light**: Rotates the caustics projection to align with the directional light vector in the scene. If no directional light is present, falls back to the manual rotation setting.
- **Distortion** *(Voronoi and Texture)*: Warps the caustics so they wobble naturally.
  - **Distortion Texture**: The normal map that warps the caustics.
  - **Distortion Strength**: How far the caustics are warped.
  - **Distortion Scale**: How many times the warping pattern repeats. Higher values give a smaller pattern.
  - **Distortion Speed**: How fast the warping pattern moves on each axis.

## God Rays

*Coming in the v2.0 update.*

The water's own [God Rays](Water-Shader#god-rays) seen from under the water: shafts of sunlight in the water around the viewer, from the [Surface Material](#surface-material) picked, so they line up with the rays the water shows from above, with the same shadows cutting gaps out of them. They reach as far as whatever's in front of the viewer, or the surface when looking up, and they're dimmer the deeper the viewer is, since the light has further to come down.

While [Blur](#blur) is enabled, it softens them and its Screen Tint colors them. The water's Surface Tint doesn't color them, since the viewer isn't looking through the surface. Unlike the caustics, they also cover the surface seen from below, since they're in the water in front of it.

- **Strength**: How bright the rays are. It's separate from the water's own god rays **Strength**, so the rays can be brighter or dimmer from below than from above.
- **Samples**: The most steps each pixel takes through the water. Higher values give smoother rays that follow shadows more closely, but cost more. Under the water the rays cover the whole screen, which makes them the most expensive part of the effect, especially at VR resolutions, so this can be lower than the water's.

## Fog

Fills the view with colored fog that thickens with distance from the viewer. It covers everything behind it, including the sky. *Coming in the v2.0 update:* with a [Surface Material](#surface-material) picked, only the water fogs, so what's seen up through the surface, like the sky, only gets as much fog as the water in front of it.
- **Color**: The color of the fog. *Coming in the v2.0 update:* its alpha sets how opaque the fog gets at full thickness, replacing **Opacity**. With a [Surface Material](#surface-material) picked, it's the water's [Depth Fog](Water-Shader#depth-fog) color, alpha included, times its **Brightness**, and it isn't shown here.
- **Opacity**: How opaque the fog gets at full thickness. At 1, anything past the Radius is completely hidden. *Coming in the v2.0 update:* replaced by the alpha of **Color**.
- **Radius**: The distance from the viewer, in meters, at which the fog reaches full thickness.
- **Fade**: How far before the Radius the fog starts, in meters. Objects closer than Radius minus Fade are clear of fog.
