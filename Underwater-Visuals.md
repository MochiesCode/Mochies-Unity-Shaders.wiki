**Underwater Visuals** (`Mochie/Underwater Visuals`) is the companion shader to the [Water Shader](Water-Shader). It adds blur, caustics, and fog to the viewer's screen while they're under the water. *Coming in the v2.0 update:* it can also show `Normal Maps` caustics and [God Rays](#god-rays), either a water's own from below, so they match what the water shows from above, or set up on the material itself.

The effect is drawn over the whole screen whenever any part of the object is in view, so the prefab uses a large cube that covers the underwater area. Enable **Falloff** to only show the effect while the viewer is inside a box, such as the volume below the water's surface. The effect doesn't render on mobile platforms like Quest. *Coming in the v2.0 update:* it's also hidden in mirrors.

A ready-made **Underwater** prefab is in `Assets/Mochie/Unity/Prefabs`. The shader needs the camera's depth texture, so the prefab includes a Depth Light, which isn't needed when a realtime directional light with shadows is already in the scene (see [Installation & Setup](Installation-and-Setup)). *Coming in the v2.0 update:* the prefab is in `Packages/Mochie's Unity Shaders/Unity/Prefabs`.

## Surface Material

*Coming in the v2.0 update.*

The material slot beside the header, at the top of the inspector.
- **Surface Material**: The [Water](Water-Shader) material of the water this effect is under, which sets the effect up to match it. The [caustics](#caustics) are the water's own, on the same spots on the ground as the ones it shows from above, and the [fog](#fog) takes its depth fog color. `Normal Maps` caustics and [God Rays](#god-rays) also use its normal maps, light direction, and god rays settings (all but **Strength** and **Samples**), so they're the same light the water shows from above. Without a Surface Material they're set up here instead, along with the [Normal Maps](#normal-maps) they bend the light through. The rest comes from the object in the open scene that uses the material (if several do, the one this object is placed in):
  - **Surface**: The top of the object's bounds, so the water should be flat. Its waves don't move it. The [Fog](#fog) and Depth of Field [blur](#blur) stop at it, and the whole effect hides once the viewer is more than 0.1 m above it, the same way it does outside the **Falloff** box.
  - **Area**: The object's bounds across X and Z, which the **Falloff** box covers.
  - **Texture coordinates**: For `Normal Maps` caustics and God Rays, the water needs world space texture coordinates across XZ, or UVs that lie flat across it, like Unity's Plane.
  - **Shadows**: Where sunlight comes in through the surface, since the [caustics](#caustics) and [God Rays](#god-rays) only show under it. It's from the object's lightmap (or shadowmask), the same way the water's own [depth effects](Water-Shader#depth-effects) use it, so its lightmap UVs need to be in one piece. Without a lightmap, realtime shadows are used like the water does.

  If something's wrong, a warning under the header says what. Everything updates on its own as you work. The exception is a Bakery bake, after which it updates when you open this material, enter Play mode, or upload.

## Base

- **Falloff**: Only shows the effect while the viewer is inside a box. The box follows the object's position and rotation, but not its scale. The effect switches on and off instantly as the viewer crosses the box's edges. While the object is selected, the box is drawn in the Scene view. *Coming in the v2.0 update:* with a [Surface Material](#surface-material) picked, the box is fitted to the water instead of the object: across X and Z it covers the area of the water object, its top is the water's surface, and **Depth** sets how far down it reaches. The object is scaled around its position to take in the box, so the effect stays in view anywhere inside it. Any scale you set on the object is replaced. Without a Surface Material, the top of the box is the water's surface for `Normal Maps` caustics and [God Rays](#god-rays), and with Falloff off, the surface is at the object's height.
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

Projects moving light patterns onto everything around the viewer, like sunlight filtering down through the surface. They're added on top of the scene, fade out with distance, and don't appear on the sky. *Coming in the v2.0 update:* `Normal Maps` caustics are multiplied in instead, and only light what's under the water's surface. Like the water's, all the caustics only show where the sunlight reaches what's under the surface, so there are none in the shade under a pier. With a [Surface Material](#surface-material) picked, the caustics are the water's [Caustics](Water-Shader#caustics), landing on the same spots seen from above and below the surface, and only **Range** and **Fade** are set here. When the water's caustics are off, these are too. The water's **Depth Fade** doesn't carry over, and its `Flipbook` caustics are added here even with **Blending** set to `Overlay`. Without a Surface Material, only realtime shadows hide them, and only with **Rotate With Light** on, since they come in along the light's direction.

- **Style**: How the caustics are generated.
  - `Voronoi`: Procedural, generated in the shader. No texture needed.
  - `Texture`: A caustics texture, layered twice for movement.
  - `Flipbook`: An animated caustics texture array. Gives the most realistic motion.
  - `Normal Maps` *(Coming in the v2.0 update)*: The Water shader's own `Normal Maps` [caustics](Water-Shader#caustics), bent through the [Normal Maps](#normal-maps) here, or the [Surface Material](#surface-material)'s. They brighten and darken what's under the surface rather than adding light, and only while the viewer is under it too.
- **Caustics Texture** *(Texture)*: The caustics pattern.
- **Caustics Flipbook** *(Flipbook)*: The animated caustics texture array.
- **Color**: The color of the caustics.
- **Strength**: How bright the caustics are. *Coming in the v2.0 update:* for `Normal Maps` caustics, how strongly they brighten and darken what's under the surface.
- **Range**: The distance from the viewer, in meters, within which caustics are at full strength.
- **Fade**: The distance, in meters, over which caustics fade out beyond the Range.
- **Power** *(Voronoi)*: How thin and sharp the caustic lines are. Higher values give thinner lines.
- **Dispersion** *(Voronoi and Flipbook)*: Separates the red, green, and blue channels, giving the caustics rainbow-colored edges. *Coming in the v2.0 update:* `Normal Maps` caustics have it too, where each color comes to a focus at a slightly different depth, tinting the edges of the lines.
- **Speed** *(Voronoi, Texture, and Flipbook)*: How fast the caustics animate. In Flipbook mode, this is the flipbook's playback speed.
- **Scale** *(Voronoi, Texture, and Flipbook)*: How many times the caustic pattern repeats. Higher values give smaller patterns.
- **Rotation** *(Voronoi, Texture, and Flipbook)*: Rotates the caustics projection in 3D space. This changes the angle they're projected at, like the angle of the sun.
- **Light Direction** *(Normal Maps)* *(Coming in the v2.0 update)*: The direction the light comes from (XYZ, pointing toward it) when Rotate With Light is off or there's no realtime directional light. It's the same setting as the Light Direction of the [God Rays](#god-rays).
- **Rotate With Light**: Rotates the caustics projection to align with the directional light vector in the scene. If no directional light is present, falls back to the manual rotation setting. *Coming in the v2.0 update:* `Normal Maps` caustics fall back to the Light Direction instead.
- **Distortion** *(Voronoi and Texture)*: Warps the caustics so they wobble naturally.
  - **Distortion Texture**: The normal map that warps the caustics.
  - **Distortion Strength**: How far the caustics are warped.
  - **Distortion Scale**: How many times the warping pattern repeats. Higher values give a smaller pattern.
  - **Distortion Speed**: How fast the warping pattern moves on each axis.

## God Rays

*Coming in the v2.0 update.*

The Water shader's own [God Rays](Water-Shader#god-rays) seen from under the water: shafts of sunlight in the water around the viewer. They reach as far as whatever's in front of the viewer, or the surface when looking up, and they're dimmer the deeper the viewer is, since the light has further to come down.

With a [Surface Material](#surface-material) picked, they're the water's own rays, so they line up with the ones it shows from above, with the same shadows cutting gaps out of them, and only **Strength** and **Samples** are set here. Without one, all of their settings are here, and only realtime shadows cut gaps out of them, under the same conditions as the water's [realtime shadows](Water-Shader#depth-effects).

While [Blur](#blur) is enabled, it softens them and its Screen Tint colors them. The water's Surface Tint doesn't color them, since the viewer isn't looking through the surface. Unlike the caustics, they also cover the surface seen from below, since they're in the water in front of it.

- **Pattern** *(without a Surface Material)*: Where the light the rays are made of comes from.
  - `Normal Maps`: The sunlight is bent by the [Normal Maps](#normal-maps) on its way in, so the rays move with those waves and land roughly on `Normal Maps` [caustics](#caustics). A higher normal map Strength focuses the light into sharper rays closer to the surface.
  - `Flipbook`: The light comes from a caustics flipbook instead. The rays are bolder, but they don't follow the waves.
- **Flipbook** *(Flipbook pattern)*: The light as it lands on the surface, as a texture array played as a flipbook, fading from each frame into the next. Its red channel is used, and it needs mipmaps. Thin bright lines on black work best.
- **Scale** *(Flipbook pattern)*: How many times the flipbook repeats across the surface. Higher values give more, thinner rays.
- **Speed** *(Flipbook pattern)*: How fast the flipbook plays. It also drifts slowly across the surface.
- **Color** *(without a Surface Material)*: The color of the rays. Light in water takes on the water's color, so a color close to the [Fog](#fog) color keeps the water from turning milky.
- **Strength**: How bright the rays are. With a Surface Material, it's separate from the water's own god rays **Strength**, so the rays can be brighter or dimmer from below than from above.
- **Contrast** *(without a Surface Material)*: How much the pattern splits the light into separate rays. At 0 the lit water glows evenly, and the shadows still cut through it.
- **Fade Distance** *(without a Surface Material)*: How far the light travels through the water, in meters, before the rays fade to about a third. It counts both the way down from the surface and the way back to the viewer, so lower values keep the rays near the surface, like murkier water.
- **Directionality** *(without a Surface Material)*: How much brighter the rays are when looking toward the light, the way real water scatters most light forward. At 0 they're the same from every angle.
- **Samples**: The most steps each pixel takes through the water. Higher values give smoother rays that follow shadows more closely, but cost more. Under the water the rays cover the whole screen, which makes them the most expensive part of the effect, especially at VR resolutions, so this can be lower than the water's.
- **Light Direction** *(without a Surface Material)*: The same setting as the caustics' [Light Direction](#caustics). It's used when Rotate With Light is off or there's no realtime directional light.
- **Rotate With Light** *(without a Surface Material)*: Uses the direction of the scene's realtime directional light when there is one, otherwise the Light Direction.

## Normal Maps

*Coming in the v2.0 update.*

The water's waves, which `Normal Maps` [caustics](#caustics) and [God Rays](#god-rays) bend the sunlight through. They only show without a [Surface Material](#surface-material), while one of those two uses them. With one, they're the water's own. They lie across the world the way the [Water Shader](Water-Shader)'s default texture coordinates do (world space across XZ, at a scale of 0.1), so the same settings make the same waves as a water set up that way. Like the [water's](Water-Shader#normal-maps), each normal map gets a caustics map, made automatically the first time it's needed.

- **Mode**: `Texture` (two scrolling normal maps) or `Flipbook` (an animated texture array).

### Primary *(Texture mode)*
- **Normal Map**: The first normal map.
- **Strength**: How pronounced the ripples are, and so how strongly they focus the light.
- **Scale**: How many times the texture repeats. Higher values give smaller ripples.
- **Scrolling**: How fast the texture moves on each axis, which animates the ripples.
- **Rotation**: Rotates the texture, in degrees.

### Secondary *(Texture mode)*
A second normal map, enabled with its toggle. Each one's waves also bend the light the other one focuses, so the caustics reshape as the two move across each other. It has the same settings as Primary.

### Flipbook *(Flipbook mode)*
- **Flipbook**: An animated normal map texture array. Convert GIFs with **Tools > Mochie > Convert to Flipbook Asset**.
- **Scale**: How many times the flipbook repeats.
- **Strength**: How pronounced the ripples are.
- **Speed**: How fast the flipbook plays.

## Fog

Fills the view with colored fog that thickens with distance from the viewer. It covers everything behind it, including the sky. *Coming in the v2.0 update:* with a [Surface Material](#surface-material) picked, only the water fogs, so what's seen up through the surface, like the sky, only gets as much fog as the water in front of it.
- **Color**: The color of the fog. *Coming in the v2.0 update:* its alpha sets how opaque the fog gets at full thickness, replacing **Opacity**. With a [Surface Material](#surface-material) picked, it's the water's [Depth Fog](Water-Shader#depth-fog) color, alpha included, times its **Brightness**, and it isn't shown here.
- **Opacity**: How opaque the fog gets at full thickness. At 1, anything past the Radius is completely hidden. *Coming in the v2.0 update:* replaced by the alpha of **Color**.
- **Radius**: The distance from the viewer, in meters, at which the fog reaches full thickness.
- **Fade**: How far before the Radius the fog starts, in meters. Objects closer than Radius minus Fade are clear of fog.

## Render Settings

*Coming in the v2.0 update:* these settings move here from [Base](#base), where the render queue is set directly instead of with an offset.

- **Render Queue Offset**: Offsets the render queue by this value, to change when the effect draws relative to other objects. It starts from Transparent+1 (3001). The effect has to draw after the water surface, which it needs for the stencil, and anything that draws after the effect isn't blurred or fogged. Existing materials keep their queue, converted to the matching offset.
- **Enable GPU Instancing**: Lets many copies of the same mesh with this material render in one batch.
- **Stencil Reference**: Must match the [Stencil Reference](Water-Shader#render-settings) of the water's material, which keeps the caustics off the water's surface.
