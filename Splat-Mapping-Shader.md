The **Splat Mapping Shader** (`Mochie/Splat Mapping`) is a terrain and surface blending shader for **worlds**. It blends up to four PBR layers across a single mesh using vertex colors or a mask texture, with height-based blending, parallax occlusion mapping, rain, and puddles. Screen space reflections require the Depth Light prefab in `Assets/Mochie/Unity/Prefabs`, or any directional light with shadows enabled. *Coming in the v2.0 update:* the Depth Light prefab is in `Packages/Mochie's Unity Shaders/Unity/Prefabs`.

## Shader Variant

- **Shading Model** *(Coming in the v2.0 update)*: The lighting model used for reflections and specular highlights.
  - `Unity Standard`: The default. Matches Unity's Standard shader.
  - `Google Filament`: The same model as the [Standard Shader](Standard-Shader#shader-variant)'s Specular Model. Its fresnel is less intense at glancing angles, and it darkens reflections and Bakery lightmap highlights in dimly lit and occluded areas automatically (specular occlusion), set by the specular occlusion options in [Specularity](#specularity).
- **Blending Mode** *(Coming in the v2.0 update)*: How the surface handles transparency. Realtime shadows follow the alpha: Cutout's have the same holes, and Fade and Transparent cast dithered shadows that let some light through.
  - `Opaque`: The default. The surface is fully solid and ignores alpha.
  - `Cutout`: Pixels with alpha below **Alpha Cutoff** are removed, giving hard-edged holes. Edges are smoothed with alpha to coverage when MSAA is on.
  - `Fade`: Smooth transparency that fades everything, including reflections and highlights, based on alpha.
  - `Transparent`: Smooth transparency that keeps reflections and specular highlights visible on transparent areas, so it behaves like real glass.
- **Alpha Source** *(Coming in the v2.0 update)*: With Cutout, Fade, or Transparent. Where transparency comes from.
  - `Base Color Alpha`: The alpha of each layer's Base Color texture, multiplied by its color's alpha and blended between the layers like their colors.
  - `Layer Blending Alpha`: The alpha channel of the Layer Blending Source: the vertex colors' alpha, or the mask's alpha channel. Lets transparency be painted or masked separately from the layers.
- **Layer Blending Source**: Where the layer blend values come from. The red, green, and blue values control how much of Layers 1, 2, and 3 show, in that order, each drawn on top of the layers before it. Wherever all three are black, only the Base Layer shows.
  - `Vertex Color`: The mesh's vertex colors, so layers can be painted directly onto the mesh with a vertex painting tool.
  - `Mask Texture`: A texture mapped with the mesh's first UV set.
- **Mask (RGBA)** *(Mask Texture)*: The blend mask, with tiling and offset.
  - **Bicubic Sampling**: Samples the mask with bicubic filtering, which smooths out the blocky edges of low resolution masks.
- **Mip Map Rescaling** *(Coming in the v2.0 update)*: With Cutout. Keeps cutout surfaces from thinning out and disappearing at a distance, where lower resolution mip maps blur the alpha until it falls below the cutoff. Vertex colors have no mip maps, so it does nothing with Layer Blending Alpha from vertex colors.
  - **Mip Map Scale**: How strongly alpha is boosted at a distance. Raise it if distant cutouts still thin out; lower it if they look too thick.
- **Alpha Cutoff** *(Coming in the v2.0 update)*: With Cutout. The alpha threshold. Pixels below this value are removed.

**Mobile** *(Coming in the v2.0 update)*: Cutout can be *extremely* expensive on mobile platforms. Avoid it there if at all possible.

## Base Layer

The bottom layer, shown wherever the other layers aren't.

- **Base Color**: The layer's color texture, multiplied by the color next to it.
- **Normal Map**: Determines how light behaves on the surface. Primarily used to fake small details or smooth bevels. The value sets its strength.
- **Packed Map**: A single texture holding the layer's occlusion, roughness, metallic, and optional height values in its channels (by default occlusion in red, roughness in green, metallic in blue, and height in alpha).
- **UV Set**: Which UV set the layer's textures use: `UV0`–`UV4`. The **Tiling** and **Offset** below it apply to all of the layer's textures.
- **Roughness Channel**, **Metallic Channel**, and **Occlusion Channel**: Which channel of the Packed Map holds each value.
- **Height Channel** *(Height Mapping)*: Which channel of the Packed Map holds the height.
- **Roughness**: Multiplies the roughness from the Packed Map. Rougher surfaces have blurrier reflections and broader highlights.
- **Metallic**: Multiplies the metallic value from the Packed Map. Higher values decrease visibility of the base color in favor of reflective color, like metal.
- **Occlusion**: How strongly the occlusion from the Packed Map darkens crevices and corners.
- **Height Strength** *(Height Mapping)*: How deep the Parallax Occlusion effect looks. Only used when Parallax Occlusion is enabled.
- **Height Offset** *(Height Mapping)*: Shifts the whole height map up or down for Parallax Occlusion, changing how far the surface appears to be pushed in.
- **Height Samples** *(Coming in the v2.0 update)*: With Parallax Occlusion. How many steps are used to trace the height, from 1 to 16 (8 by default). More samples look smoother, especially at sharp angles, but cost more.
- **Refinement Steps** *(Coming in the v2.0 update)*: With Parallax Occlusion. Once the samples find roughly where the view passes under the surface, each refinement step halves the gap around that point to pin down the exact spot, for one more texture sample each. Steps too small to see, like on distant surfaces or ones seen head-on, are skipped, so the value is a maximum and higher values mostly cost up close at sharp angles. They smooth out stepping artifacts more cheaply than extra samples. From 0 to 8 (4 by default).
- **Height Falloff** *(Parallax Occlusion)*: Fades the effect out based on distance. This can help with performance in larger scale environments.
  - **Min Range**: The distance from the viewer, in meters, within which parallax is at full strength.
  - **Max Range**: The distance, in meters, where parallax has fully faded out.
- **Stochastic Sampling**: Uses the UVs to generate pseudo-random sampling positions that hide tiling artifacts. 3 samples per texture. Can't be combined with Height Mapping.
- **Height Mapping**: Enables the use of height-based features including Parallax Occlusion, Layer Height Blend, and Puddles, using the height from the Packed Map.
- **Parallax Occlusion** *(Height Mapping)*: Uses parallax occlusion mapping to simulate detailed 3D geometry on the surface, based on the height map.
- **Puddle Height Blend** *(Height Mapping)*: Fills the low areas of the height map with puddles. Inside a puddle, the layer's normal map, roughness, and occlusion fade out, leaving a flat, glossy water surface. Puddles only form on surfaces facing nearly straight up.
  - **Puddle Blend Threshold**: The height range of the puddle's shoreline. Areas below the minimum are fully flooded, areas above the maximum stay dry, and areas in between blend.
  - **Puddle Tint**: How much of the layer's color remains inside puddles. Lower values give darker, wetter looking puddles; 1 leaves the color unchanged.

## Layer 1 (R)

Enabled with its toggle. Controlled by the red channel of the blending source, and drawn on top of the Base Layer.

- **Blend Threshold**: Remaps the red channel before it's used. Below the minimum, the layer is hidden; above the maximum, it fully covers the layers below. A narrow range gives sharp transitions, and a wide range gives soft ones.
- All of the [Base Layer](#base-layer) settings, plus:
- **Layer Height Blend** *(Height Mapping)*: Uses the height maps to decide where this layer appears as it's blended in. Instead of fading in evenly, it shows up on the highest points first, like sand settling between stones or moss growing on top of them.
  - **Layer Edge Mask**: Only applies the height blending near the edges of the blended area, so the layer stays solid where it's fully painted in. The value sets how far in from the edge the height blending reaches; higher values widen it.
  - **Layer Blend Threshold**: The height range over which the layer blends in. Below the minimum it's hidden, and above the maximum it's fully shown. A narrow range gives a sharper transition.

## Layer 2 (G)

The same settings as [Layer 1](#layer-1-r), controlled by the green channel and drawn on top of Layer 1.

## Layer 3 (B)

The same settings as [Layer 1](#layer-1-r), controlled by the blue channel and drawn on top of Layer 2.

## Specularity

- **Specular Highlights**: GGX specular highlights from realtime lights. The value sets their brightness.
- **Environment Reflections**: Reflections of the world's reflection probes, with support for box projection and blending between probes. The value sets their strength.
- **Screen Space Reflections**: Reflections of whatever is visible on screen, on top of the probe reflections. Only smooth surfaces (roughness below about 0.3) get them. The value (up to 1) sets how strongly they replace the probe reflections. Enabling them moves the material to the Transparent render queue (3000) with a grab pass. They can be expensive, so use them sparingly. *Coming in the v2.0 update:* They blur as roughness rises, by the same amount at any screen resolution. Opaque and Cutout materials move to render queue 2501 instead of 3000, right after opaque objects. They don't render on mobile platforms like Quest, where the material keeps its usual render queue and has no grab pass.
  - **Edge Fade**: The distance from the edge of the screen at which screenspace reflections will fade out. This helps mask edges where there is no screen information. At 0 the edges are hard.
  - **Depth**: The distance from the surface at which objects will appear in screenspace reflections. Larger values will lose precision for closer objects.
  - **Enable in VR**: Whether SSR is also used for VR players.
- **Fresnel**: The Fresnel effect changes the behavior of specularity (reflections and specular highlights) based on viewing angle. Reflections are more visible on surfaces when viewed from a sharp angle. The value sets its strength. When off, reflections are equally strong from every angle. *Coming in the v2.0 update:* Only with the Unity Standard shading model.
- **Specular Occlusion**: Uses shadows from either realtime directional lights or baked lightmaps to occlude reflections and specular highlights, so shaded areas don't reflect as brightly as lit ones. The value sets its strength. On lightmapped surfaces, it's based on the lightmap and also affects Bakery and light volume highlights. On other surfaces, it's based on realtime shadows and only affects reflections. *Coming in the v2.0 update:* Only with the Unity Standard shading model. Google Filament uses Indirect and Realtime Specular Occlusion instead.
  - **Lightmap Tint**: A color multiplied into the lightmap-based occlusion, which tints the reflections it affects.
  - **Lightmap Brightness**: Multiplies the lightmap before it's used as occlusion. Higher values mean only darker areas of the lightmap occlude reflections.
  - **Lightmap Contrast**: Adjusts the contrast of the lightmap before it's used as occlusion. Higher values separate lit and shadowed areas more sharply.
  - **Lightmap HDR**: Blends toward a gamma-expanded version of the lightmap, which darkens its midtones so shadows occlude more strongly.
- **Indirect Specular Occlusion** *(Google Filament shading model)* *(Coming in the v2.0 update)*: How much baked lighting darkens reflections, from lightmaps, light probes, and light volumes. Low values only affect the darkest spots, while higher values darken reflections in brighter areas too.
- **Realtime Specular Occlusion** *(Google Filament shading model)* *(Coming in the v2.0 update)*: How much the realtime directional light darkens reflections in its shadows and where the surface faces away from it. Has no effect without a realtime directional light.
- **Global Roughness**: Multiplies the roughness of every layer.
- **Contact Hardening**: Sharpens reflections at points of contact between box reflection probe bounds and geometry. Only affects box projected reflection probes.

## Rain

Procedural rain ripples. The ripples use the mesh's first UV set, regardless of each layer's UV Set.
- **Base Layer**, **Layer 1 (R)**, **Layer 2 (G)**, and **Layer 3 (B)**: Which layers get ripples.
- **Strength**: How strongly the ripples distort the surface's normals.
- **Scale**: How large the ripple pattern is. Higher values give smaller, denser ripples.
- **Speed**: How fast ripples play out.
- **Angle Mask**: How flat a surface must be to get rain. Higher values limit rain to flatter surfaces.
- **Angle Mask Blend**: How gradually the rain fades out around the Angle Mask.
- **Ripple Density**: How many rings each ripple has. Higher values give wider ripples made of more rings.
- **Ripple Size**: How far each ripple spreads before it fades out.
- **Puddle Ripple Density** and **Puddle Ripple Size**: Separate ripple settings used inside puddles (with Puddle Height Blend), so pooled water can ripple differently than wet ground.

## Lightmap Settings

- **Bakery Mode**: Support for the third-party lightmapper Bakery's directional lightmap modes, which make baked lighting respond to normal maps: `None`, `SH`, `RNM`, or `MonoSH`. Match this to the directional mode used in your Bakery bake. See the Bakery documentation for details.
- **Bakery Specular Highlights**: Adds specular highlights from the directional information in Bakery lightmaps. The value sets their brightness. Requires one of the Bakery modes.
- **Nonlinear SH**: Evaluates light probe lighting and Bakery's SH and MonoSH lightmaps with a non-linear method, which gives more accurate contrast between lit and unlit sides.
- **Bicubic Lightmap Sampling**: Samples lightmaps using bicubic filtering to hide aliasing on shadows. Provides a smooth gradient on otherwise low resolution shadows.
- **Apply Height Mapping** *(Coming in the v2.0 update)*: Shown when a layer uses Parallax Occlusion. Applies the parallax offset to the lightmap as well, so baked shadows follow the parallax depth. Where layers blend, the offset blends between them the same way, and layers without Parallax Occlusion don't move the lightmap. Lightmaps are atlased, so moving their UVs often reveals visual artifacts and usually isn't recommended. Check for artifacts if you use it.
- **Ignore Realtime GI**: When enabled this material will ignore Enlighten realtime GI.

## Light Volumes

Support for [VRChat Light Volumes](https://github.com/REDSIM/VRCLightVolumes), which provide higher quality, more localized baked lighting than Unity's light probes. Enabled by default.
- **Strength**: How much light volumes replace regular light probe lighting.
- **Additive Volumes**: Enables additive light volumes, which add extra light on top of lightmapped surfaces. The value sets their brightness. See the Light Volumes documentation for more info.
- **Specular Highlights**: Specular highlights derived from VRC Light Volumes. The value sets their brightness.
- **Bias**: Offsets the sampling position of the light volume along the surface normal to help avoid light leaking.

## AreaLit

Only appears when AreaLit is installed in your project. AreaLit adds realistic lighting and reflections from rectangular area lights, like screens and light panels.
- **Strength**: Brightness of AreaLit's lighting and reflections.
- **Roughness Multiplier**: Multiplies the surface roughness used for AreaLit reflections. Higher values give blurrier reflections.
- **Opaque Lights**: AreaLit's opaque lights option.
- **Apply Specular Occlusion**: Also applies [Specular Occlusion](#specularity) to AreaLit's lighting. Requires Specular Occlusion to be enabled. *Coming in the v2.0 update:* With the Google Filament shading model, it applies Filament's specular occlusion instead, to AreaLit's reflections only.
- **Mesh**: The light mesh data texture generated by AreaLit.
- **Texture 0**, **Texture 1**, **Texture 2** (intended for indirect light), and **Texture 3+** (intended for static lights): The textures shown on the area lights. These need mip maps and trilinear filtering; the inspector offers a one-click fix.
- **Occlusion**: A texture that darkens AreaLit's lighting, like an ambient occlusion map, with tiling and offset.
  - **UV Set**: Which UVs the occlusion texture uses: `UV0`–`UV4`, or `UV1_LightmapST` (the lightmap UVs with the lightmap's scale and offset, so it lines up with a baked lightmap layout).

The AreaLit package files **must** be inside a folder named `AreaLit` (case sensitive) directly in the Assets folder (`Assets/AreaLit`).

## LTCGI

Only appears when [LTCGI](https://github.com/PiMaker/ltcgi) is installed in your project. LTCGI lets video players and other screens light up and reflect on the surface realistically.
- **Strength**: Brightness of LTCGI's lighting and reflections. At 0 they're turned off.
- **Roughness Multiplier**: Multiplies the surface roughness used for LTCGI reflections. Higher values give blurrier reflections.
- **Diffuse Color**: A color multiplied over the light LTCGI casts onto the surface.
- **Specular Color**: A color multiplied over LTCGI's reflections.

## Debug

Enabled with its toggle. Replaces the material's output with the selected components, to help troubleshoot layers and lighting. Enabling several adds them together.
- **Layer Blending**: The blend values from the vertex colors or mask texture.
- **Base Color**: The blended base color.
- **Normals**: The blended normal maps.
- **Roughness**, **Metallic**, and **Occlusion**: The blended values from the packed maps.
- **Height**: The blended height, with Height Mapping enabled.
- **Realtime Shadows**: Shadows and shading from realtime lights.
- **Reflections**: The reflections, with Environment Reflections enabled.
- **Specular Highlights**: The specular highlights, with Specular Highlights enabled.
- **Rain Angle Mask**: Where rain can appear based on the Angle Mask, with Rain enabled.

## Render Settings

*Coming in the v2.0 update.*

- **Render Queue Offset**: Offsets the render queue by this value, to change when the material draws relative to other objects. The base queue comes from the blending mode: Geometry (2000) for Opaque, AlphaTest (2450) for Cutout, and Transparent (3000) for Fade and Transparent. With Screen Space Reflections on, Opaque and Cutout start from 2501 instead, right after opaque objects.
- **Culling**: Which sides of the mesh are drawn. Back faces are shaded with the front faces' normals, so their lighting can look wrong where both sides are visible.
  - `Off`: Renders both back and front faces at all times. Only use this if absolutely necessary.
  - `Front`: Culls front faces, only displaying back faces.
  - `Back`: Culls back faces, only displaying front faces.
- **Enable GPU Instancing**: Lets many copies of the same mesh with this material render in one batch, which helps performance.
