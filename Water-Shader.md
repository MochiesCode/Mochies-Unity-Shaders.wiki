The **Water Shader** (`Mochie/Water`) is a water shader for **worlds**: oceans, lakes, rivers, pools, and stylized liquids like lava. For the view below the surface, see [Underwater Visuals](Underwater-Visuals).

## 📌 Variants

| Variant | Description |
| :--- | :--- |
| **`Mochie/Water`** | The standard water shader. |
| **`Mochie/Water (Tessellated)`** | Adds distance-based GPU tessellation and the [Tessellation](#tessellation-) section. |

Ready-made water prefabs (such as Clean and Lava) are in `Assets/Mochie/Unity/Prefabs`, alongside a Depth Light prefab, which is required for [depth effects](#depth-effects). The tessellated prefabs require Water (Tessellated). *Coming in the v2.0 update:* the Depth Light and the non-tessellated water prefabs are in `Packages/Mochie's Unity Shaders/Unity/Prefabs`, while the tessellated prefabs stay in `Assets/Mochie/Unity/Prefabs`.

## Shader Variant

- **Shading Model** *(Coming in the v2.0 update)*: The lighting model used for reflections and specular highlights.
  - `Unity Standard`: The default. Matches Unity's Standard shader.
  - `Google Filament`: The same model as the [Standard Shader](Standard-Shader#shader-variant)'s Specular Model. Its fresnel is less intense at glancing angles, most noticeably on rough water. Reflections also dim everything beneath them, like the view through the water and foam, so glancing angles show more reflection and less of what's below the surface. It also darkens reflections and Bakery lightmap highlights in dimly lit areas (specular occlusion), set by the specular occlusion options in [Specularity](#specularity).
- **Transparency Mode**: How the water handles transparency. The water casts a solid realtime shadow in every mode. *Coming in the v1.78 update:* only `Opaque` water casts shadows, since the shadow can't be transparent. Materials from older versions switch over when their Transparency Mode is changed. *Coming in the v2.0 update:* they switch over automatically.
  - `Opaque`: The water is solid. Cheapest, and good for stylized water or lava.
  - `Premultiplied`: Alpha-blended transparency without refraction.
  - `Grabpass`: The water refracts and tints the scene behind it. Required for [depth effects](#depth-effects).
- **Texture Coordinate Space**: How textures are mapped.
  - `UV`: Uses the regular UVs baked into the mesh. Vertex offsets (Noise, Gerstner, Voronoi, and Flipbook) are applied in object space, so they scale with the object.
  - `World`: Uses the world space coordinates of the mesh as UVs, so textures stay seamless across separate water meshes. The **Swizzle** sets which two axes are used; `XZ` is usual for water. *Coming in the v1.78 update:* vertex offsets are calculated from world position in world units too, so waves line up across separate meshes and aren't affected by the object's scale or rotation, and the remaining axis of the Swizzle is the direction they push the surface. Normal maps follow the world coordinates instead of rotating with the mesh. A scaled-up mesh needs more vertices to hold the same wave detail; `Mochie/Water (Tessellated)` adds them automatically by scaling its Max Factor with the object, so distant water doesn't get the extra vertices.
- **Texture Coordinate Scale**: Multiplies the coordinates of all textures, so higher values tile them more often. UV and World modes keep separate values.

## Base

- **Base Color**: A texture multiplied over the water's color, with optional **Stochastic** sampling (uses the UVs to generate pseudo-random sampling positions that hide tiling artifacts; 3 samples per texture). With a texture set, it also has:
  - **Tiling**, **Offset**, and **Scrolling**: Scale, shift, and animate the texture.
  - **Distortion Strength**: How much the normal maps warp the base color, so it ripples with the surface.
- **Opacity** *(Premultiplied and Grabpass)*: How visible the water is, with a mask that limits it further (with tiling, offset, and scrolling).
  - In Grabpass mode, lower values fade the whole water effect out, including refraction, reflections, foam, and depth effects, until only the scene behind it remains.
  - In Premultiplied mode, it blends between the plain Surface Tint and the fully lit surface (lighting, reflections, highlights, and foam). How much of the scene shows through is set by the Surface Tint's alpha.
- **Shadow Strength** *(Opaque)*: How strongly realtime shadows darken the surface.
- **Decal Base Color**: A texture drawn over the surface using its alpha, like floating leaves or debris. The color tints it.
- **Decal Normal Map**: A normal map for the decal. With a Decal Base Color set, it only shows where the decal's alpha is; otherwise it's layered over the whole surface. The value sets its strength.
- **Tiling**, **Offset**, and **Scrolling** *(with a decal texture)*: Shared by both decal textures.
- **Surface Tint**: The main water color. In Grabpass mode it tints the view through the water. In Opaque and Premultiplied modes it's the surface color, and in Premultiplied mode its alpha sets how much the water hides what's behind it.
- **Glancing Tint**: The color the water shifts toward when viewed at shallow, glancing angles. When looking straight down, the Surface Tint is used as is.
- **Backface Tint**: Replaces the Surface Tint on the underside of the surface, seen from below.
- **Horizon Tint**: The color the water shifts toward near the horizon.
- **Horizon Tint Distance**: How close to the horizon the viewing angle must be before Horizon Tint appears. Higher values limit the tint to angles nearer the horizon.
- **Horizon Tint Strength**: How strongly Horizon Tint replaces the Surface Tint.

Grabpass and non-grabpass modes keep separate tint values, so switching the Transparency Mode doesn't overwrite them.

## Normal Maps

Normal maps shape the small waves and ripples on the surface, which drive the refraction, reflections, and highlights. *Coming in the v2.0 update:* They also bend the sunlight for [Normal Maps caustics](#caustics) and [God Rays](#god-rays). For that, each normal map gets a caustics map, made automatically the first time it's needed and remade when the normal map changes. The included normal maps come with theirs. Others get theirs saved next to them as `<name> Caustics.asset` (or in `Assets` when the normal map is in a package), so keep it with the normal map. With a flipbook, the caustics and rays are a little softer deeper down.

- **Mode**: `Texture` (two scrolling normal maps) or `Flipbook` (an animated texture array).
- **Refraction Strength**: How strongly the normals distort the view through the water.
- **Refraction Fade Depth** *(Grabpass mode with Depth Effects on)* *(Coming in the v2.0 update)*: How much water, in meters along the view, it takes for refraction to reach full strength. Shallower water distorts less, like real refraction, so it doesn't pull in what's above the water at shorelines or around objects standing in it. Higher values keep shallow water calmer, and 0 turns the fade off.
- **Horizon Adjustment**: Adjusts the strength of the effect at sharper viewing angles to avoid artifacts. The normals flatten out toward the horizon, which hides noisy reflections in the distance.
- **Horizon Adjustment Distance**: How close to the horizon the viewing angle must be before Horizon Adjustment flattens the normals. Higher values limit the flattening to angles nearer the horizon.
- **Invert**: Flips the direction of all normals, in case your textures look lit from the wrong side.

### Primary *(Texture mode)*
- **Normal Map**: The first normal map, with optional **Stochastic** sampling.
- **Strength**: How pronounced the ripples are.
- **Scale**: How many times the texture repeats. Higher values give smaller ripples.
- **Scrolling**: How fast the texture moves on each axis, which animates the ripples.
- **Rotation**: Rotates the texture, in degrees.

### Secondary *(Texture mode)*
A second normal map, enabled with its toggle, blended with the first. Scrolling the two in different directions gives natural-looking, non-repeating motion. It has the same settings as Primary.

### Flipbook *(Flipbook mode)*
- **Flipbook**: An animated normal map texture array. Convert GIFs with **Tools > Mochie > Convert to Flipbook Asset**.
- **Scale**: How many times the flipbook repeats.
- **Strength**: How pronounced the ripples are.
- **Speed**: How fast the flipbook plays.

## Specularity

- **Roughness**: How rough or smooth the surface looks. Rougher water has blurrier reflections and broader highlights. The value multiplies the map.
- **Metallic**: How metallic the surface looks. Usually left at 0 for water, but useful for liquids like mercury. The value multiplies the map.
- **Decal Mode**: Uses the alpha and UVs of the decal base color for blending and sampling the roughness and metallic maps, so they only apply to the decal.
- **Indirect Specular Occlusion** *(Google Filament shading model)* *(Coming in the v2.0 update)*: How much baked lighting darkens reflections. Low values only affect the darkest spots, like under a dock, while higher values darken reflections in brighter areas too. Like the water's own lighting, water that isn't lightmapped is only affected through [light volumes](#light-volumes).
- **Realtime Specular Occlusion** *(Google Filament shading model)* *(Coming in the v2.0 update)*: How much the realtime directional light darkens reflections where the waves face away from it, and in its shadows in Opaque mode. Has no effect without a realtime directional light.

### Reflections
- **Reflections**: Where reflections come from.
  - `Off`: No reflections.
  - `Environment`: The world's reflection probes.
  - `Cubemap`: A cubemap you provide.
  - `Mirror`: Real VRChat mirror reflections. Requires a VRChat mirror component with this shader selected in its custom shader field. The mesh must face forward on its local Z axis (like Unity's default quad). It costs as much as any other VRChat mirror, so use it very sparingly.
- **Cubemap**: The reflection cubemap, with a color tint.
  - **Rotation**: Rotates the cubemap on each axis, in degrees.
- **Normal Swizzle** *(Mirror)*: Determines the axis of offset when applying the normal maps to mirror based reflections. If reflections look broken or incorrect, try each of these options to see which matches the orientation of your surface.
- **Tint**: A color multiplied over the reflections.
- **Strength**: Brightness of the reflections.
- **Screen Space Reflections** *(Environment and Cubemap modes, in Grabpass mode with Depth Effects on)*: Adds reflections of whatever is visible on screen, on top of the probe or cubemap reflections. Only smooth water (roughness below about 0.3) gets them. The value sets their strength. *Coming in the v2.0 update:* They blur as roughness rises, by the same amount at any screen resolution.
  - **Edge Fade**: The distance from the edge of the screen at which screenspace reflections will fade out. This helps mask edges where there is no screen information.
  - **Depth**: The distance from the surface at which objects will appear in screenspace reflections. Larger values will lose precision for closer objects.
  - **Enable in VR**: Whether SSR is also used for VR players.
- **Apply to Backfaces**: Shows reflections on the underside of the surface too, when viewed from below.

### Specular Highlights
- **Specular Highlights**: The source of the bright highlights on the waves.
  - `Off`: No highlights.
  - `Directional Light`: Highlights from the scene's realtime directional light, using its direction and color.
  - `Manual`: Highlights from a fixed, white light direction you set, so the water sparkles even in baked worlds.
- **Tint**: The color of the highlights.
- **Strength**: Brightness of the highlights.
- **Light Direction** *(Manual)*: The direction the highlight light comes from (XYZ). *Coming in the v2.0 update:* It's also the direction of the [God Rays](#god-rays) and [Normal Maps caustics](#caustics) when they don't follow a realtime light.

## Emission

Enabled with the **Emission** checkbox. Emission adds color after all lighting calculations, so the water appears to glow, like lava.
- **Global Illumination**: Whether the emission lights up the surrounding scene when lighting is baked or calculated in realtime (`Realtime`, `Baked`, or `None`).
- **Emission Map**: The glow texture, with optional **Stochastic** sampling.
- **Tint**: The HDR color multiplied over the emission map.
- **Tiling**, **Offset**, and **Scrolling**: Scale, shift, and animate the emission map.
- **Distortion Strength**: How much the normal maps warp the emission.
- **Apply Flow Mapping**: Moves the emission along the flow map, so glowing patterns follow the water's current.
- **Audio Link**: Multiplies the emission by the level of a [VRChat AudioLink](https://github.com/llealloo/vrc-udon-audio-link) **Band** (`Bass`, `Low Mids`, `Upper Mids`, or `Highs`), so it pulses with the music. **Strength** sets how much the band controls the emission: at 1 the emission fully follows the music, and at 0 it's unaffected.

## Flow Mapping

Makes the normal maps, foam, and optionally emission flow in different directions across the surface, like a river bending around rocks.

- **Flow Map**: A texture whose red and green channels set the direction of the flow at each point. Mid-gray (0.5) means no movement. Includes a UV set selector (`UV0`–`UV3`).
- **Blend Noise** *(Separate Texture source)*: Each normal map (and some other textures) is sampled twice with different UVs. This texture determines the pattern for blending between the two samples, which hides the moment the flow resets.
- **Flow Map Scale**: How many times the flow map repeats.
- **Blend Noise Scale**: How many times the blend noise repeats.
- **Speed**: How fast the textures flow.
- **Strength**: How far the textures are pushed along the flow. Too high can cause visible stretching.
- **Blend Noise Source**: Where the blend noise comes from: `Flowmap Alpha` (the flow map's alpha channel) or `Separate Texture`.
- **Visualize**: Displays the flow map on the surface, to check its direction and placement.

## Vertex Offset

Moves the mesh's vertices to create real waves in the geometry, not just the lighting. The mesh needs enough vertices for smooth waves.

- **Mode**: `Off`, `Noise Texture`, `Gerstner Waves`, `Voronoi`, or `Flipbook`.

### Noise Texture
Waves driven by a scrolling noise texture.
- **Noise Texture**: The texture that shapes the waves. Brighter areas rise and darker areas fall.
- **Precision**: How blurred the noise is sampled. Higher values give smoother, rounder waves.
- **Scale**: How many times the noise repeats. Higher values give smaller waves.
- **Scrolling**: How fast the noise moves on each axis.
- **Strength**: How far vertices move on each axis (XYZ). Usually only Y is used, for up-and-down waves.
- **Strength Multiplier**: Multiplies all three Strength values.
- **Remap**: Remaps the noise to the range vertices move in, from -1 (full downward) to 1 (full upward).

### Gerstner Waves
Physically based ocean waves with sharp crests and wide troughs. Up to three waves are combined. *Coming in the v1.78 update:* a fourth wave.

For best results ensure your base mesh is a plane of approximately 10m x 10m (before scaling in the scene). Also don't be afraid to use extremely large or small values, these settings vary significantly depending on the scale you're working at.

#### Global
- **Strength**: Multiplies the strength of all waves.
- **Scale**: Multiplies the scale (wavelength) of all waves.
- **Speed**: Multiplies the speed of all waves.
- **Recalculate Normals**: Recalculates the mesh's normals from the waves, so lighting and reflections follow their shape. *Coming in the v2.0 update:* They're calculated for every pixel rather than at the vertices, so the shading follows waves shorter than the gaps between the mesh's vertices and doesn't change with how finely the mesh is tessellated or which way it's turned. On mobile platforms like Quest they're still calculated at the vertices.
- **Warp Strength** *(Coming in the v1.78 update)*: Bends the wave crests with slowly moving noise, so the combined waves don't form a visibly repeating pattern. Higher values give more irregular, wandering crests. 0 turns it off. At high values the recalculated normals stop matching the wave shape exactly.
- **Warp Scale** *(Coming in the v1.78 update)*: The frequency of the noise. Lower values give broader bends. Keep the bends several times wider than the largest wave, or the waves distort instead of curving.
- **Warp Speed** *(Coming in the v1.78 update)*: How fast the noise changes over time.
- **Mask**: Limits where waves appear, with strength and channel selection, tiling, and offset. Useful for calming the water near a shore.

#### Wave 1, Wave 2, Wave 3, and Wave 4
Every wave has the same settings. A wave with a Strength of 0 is skipped.
- **Strength**: How steep and tall the wave is. Higher values give sharper crests.
- **Scale**: The wavelength. Higher values give longer, larger waves.
- **Speed**: How fast the wave travels.
- **Direction**: The direction the wave travels, in degrees.

*Coming in the v1.78 update:* Wave 4, and a toggle for each wave. All four waves are on by default, and a wave that's toggled off is skipped.

### Voronoi
Bubbling, cell-shaped waves, good for boiling liquids or lava.
- **Speed**: How fast the cells animate.
- **Scale**: The size of the cells. Higher values give smaller cells.
- **Scrolling**: How fast the pattern moves on each axis.
- **Strength**: How far vertices move on each axis (XYZ).
- **Strength Multiplier**: Multiplies all three Strength values.

### Flipbook
Waves driven by an animated height texture array.
- **Vertex Offset Flipbook**: The animated texture array.
- **Scale**: How many times the flipbook repeats. This is the same setting as the Scale of the Normal Maps flipbook, so the two stay aligned.
- **Strength**: How far vertices move.
- **Speed**: How fast the flipbook plays.

### Mask
*Noise Texture, Voronoi, and Flipbook modes.* Limits where the offset applies, with strength and channel selection.

### Subsurface Scattering
*When a vertex offset mode is on.* Light shining through the thin tops of waves, which gives crests a glowing, translucent color. It shifts the Surface Tint toward its color on the crests.
- **Tint**: The color of the light through the crests.
- **Strength**: How strongly the crests take on the tint.
- **Brightness**: Multiplies the tint's brightness.
- **Threshold**: How high on a wave the glow starts. Higher values limit it to the very tops.

*Coming in the v1.78 update:* it has its own toggle, on by default. It tints the [Depth Fog](#depth-fog) color instead of the Surface Tint, so it only shows when Depth Fog is on.

## Depth Effects

*Grabpass mode.* Turns on the effects that read the depth of the scene behind the water: the ones below, plus [Screen Space Reflections](#reflections). Requires a **Depth Light** prefab in the scene. *Coming in the v2.0 update:* [God Rays](#god-rays) and [Refraction Fade Depth](#normal-maps) are depth effects too.

### Caustics

Projects moving light patterns onto the geometry under the water, like sunlight focused through ripples. Caustics are only visible when looking down through the surface, not from below it. *Coming in the v2.0 update:* [Underwater Visuals](Underwater-Visuals#caustics) can show them from below. They only show where the sunlight reaches the ground, going by the same lightmap or realtime shadows as the [God Rays](#god-rays), so there are none in the shade under a pier.

- **Mode**: How the caustics are generated.
  - `Off`: No caustics.
  - `Voronoi`: Procedural, generated in the shader. No texture needed.
  - `Texture`: A caustics texture, layered twice for movement.
  - `Flipbook`: An animated caustics texture array. Gives the most realistic motion.
  - `Normal Maps` *(Coming in the v2.0 update)*: Calculated from the water's own [normal maps](#normal-maps): the sunlight is bent by the waves on the surface above, the way real caustics form, so they match the ripples and move with them. Like real caustics, the light is even right under the surface and gathers into bright lines a little deeper. With both normal maps in Texture mode, each one's waves also bend the light the other one focuses, so the lines bend and reshape as the two move across each other instead of sliding past one another. [God Rays](#god-rays) with the Normal Maps pattern come from the same light without that bending, so they land roughly on them. They brighten and darken the ground rather than adding light, since they only move the sunlight around. No texture needed.
- **Caustics Texture** *(Texture)*: The caustics pattern.
- **Shadow Texture** *(Texture)*: A second pattern that subtly darkens the ground under the caustics, for extra contrast. The value sets how strong the darkening is.
- **Caustics Flipbook** *(Flipbook)*: The animated caustics texture array.
- **Blending** *(Flipbook)*: How the caustics combine with the ground: `Add` brightens, `Overlay` also darkens the gaps between the lines for more contrast.
- **Color**: The color of the caustics. It's also tinted by the Surface Tint.
- **Strength**: Brightness of the caustics. *Coming in the v2.0 update:* In Normal Maps mode, how strongly they brighten and darken the ground.
- **Power** *(Voronoi)*: How thin and sharp the caustic lines are. Higher values give thinner lines.
- **Dispersion** *(Voronoi and Flipbook)*: Separates the red, green, and blue channels, giving the caustics rainbow-colored edges. *Coming in the v2.0 update:* Normal Maps mode has it too, where each color comes to a focus at a slightly different depth, tinting the edges of the lines like real water does a little.
- **Speed** *(Voronoi, Texture, and Flipbook)*: How fast the caustics animate.
- **Scale** *(Voronoi, Texture, and Flipbook)*: How large the caustic pattern is. Higher values give smaller patterns.
- **Depth Fade**: Determines how strongly caustics will fade out at greater depths. Higher values make them fade out closer to the surface.
- **Rotation** *(Voronoi, Texture, and Flipbook)*: Rotates the caustics projection in 3D space. This changes the angle they're projected at, like the angle of the sun. *Coming in the v2.0 update:* The shadows that hide them are found along this angle too, so match it to the baked sun.
- **Light Direction** *(Normal Maps)* *(Coming in the v2.0 update)*: The direction the light comes from (XYZ, pointing toward it) when Rotate With Light is off or there's no realtime directional light. It's the same setting as the Light Direction of the [God Rays](#god-rays) and Manual specular highlights, so the rays come in at the same angle as the caustics.
- **Rotate With Light**: Rotates the caustics projection to align with the directional light vector in the scene. If no directional light is present, falls back to the manual rotation setting. *Coming in the v2.0 update:* In Normal Maps mode it falls back to the Light Direction, and lights as dim as the Depth Light prefab are ignored.
- **Lightmap Threshold** *(Coming in the v2.0 update)*: On lightmapped water, how bright the lightmap is where the water is in sunlight. The caustics fade out where it's darker and are gone below half of it. It's the same setting as the Lightmap Threshold of the God Rays. Not used with a shadowmask.
- **Distortion** *(Voronoi and Texture)*: Warps the caustics with a normal map, so they wobble naturally.
  - **Distortion Texture**: The normal map that warps the caustics.
  - **Distortion Strength**: How far the caustics are warped.
  - **Distortion Scale**: The size of the warping pattern. Higher values give a smaller pattern.
  - **Distortion Speed**: How fast the warping pattern moves on each axis.

### Depth Fog

Makes the water murkier the deeper you look into it, hiding the bottom in deep areas. Like caustics, it only shows when looking down through the surface.
- **Color**: The color of the fog. Its alpha sets how opaque the fog gets in deep water. It's also tinted by the Surface Tint.
- **Brightness**: Multiplies the fog color's brightness.
- **Power**: How quickly the fog thickens with depth. Higher values make even shallow water murky.

### God Rays

*Coming in the v2.0 update.*

Shafts of sunlight in the water below the surface. Shadows that fall on the surface cut matching gaps out of the rays, so a pier or a boat leaves a dark wedge in the water beneath it. The light keeps the sun's angle instead of bending at the surface, like the shadows on the ground under the water, so the gaps line up with those shadows. The light is even right at the surface, and the waves focus it into rays further down. Looking down into the water, the rays fan out from the point opposite the sun, like real sunbeams under water. Like caustics and depth fog, they only show when looking down through the surface. [Underwater Visuals](Underwater-Visuals#god-rays) shows them from below.

The shadows come from the water's lightmap when it has one, otherwise from realtime shadows:
- **Lightmapped**: Sunlit parts of the lightmap let the light in and shadowed parts block it, as set by the Lightmap Threshold. If the light bakes a shadowmask, it's used instead. The water needs to be flat with its lightmap UVs in one piece, like Unity's Plane, or the shadows land in the wrong places. Lights baked as indirect only (Unity's Baked Indirect mixed lighting, or Bakery's Indirect Only) leave their shadows out of the lightmap, so they can't mask the rays.
- **Realtime**: Without a lightmap, the rays use the realtime shadows of the scene's main directional light, but only when it's the only directional light casting shadows. A realtime sun with shadows already gives the water its depth, so turn off the Depth Light, whose own shadows would keep the rays from using the sun's. Past the shadow distance there are no shadows to mask the rays.

- **Pattern**: Where the light the rays are made of comes from.
  - `Normal Maps`: The sunlight is bent by the water's own [normal maps](#normal-maps) on its way in, the way real waves focus it, so the rays line up with the waves on the surface and move with them. Their size and sharpness follow the normal maps: more tiling gives finer rays, and a higher Strength focuses the light into sharper rays closer to the surface. A lower sun focuses it more strongly. The rays land roughly on [Normal Maps caustics](#caustics). They're subtle, like real sunbeams seen from above, so raise the Strength or Contrast for bolder rays. Flow mapping and stochastic sampling of the normal maps don't move the rays.
  - `Flipbook`: The light comes from a caustics flipbook instead. The rays are bolder, but they don't follow the waves on the surface.
- **Flipbook** *(Flipbook pattern)*: The light as it lands on the surface, as a texture array played as a flipbook, fading from each frame into the next. Its red channel is used, and it needs mipmaps. Thin bright lines on black work best. It defaults to the included god rays flipbook.
- **Scale** *(Flipbook pattern)*: How large the flipbook is. Higher values give more, thinner rays.
- **Speed** *(Flipbook pattern)*: How fast the flipbook plays. It also drifts slowly across the surface.
- **Color**: The color of the rays. It's also tinted by the Surface Tint. Light in water takes on the water's color, so a color close to it keeps the water from turning milky.
- **Strength**: How bright the rays are. At 1, a deep, fully lit stretch of water adds about the full Color.
- **Contrast**: How much the pattern splits the light into separate rays. At 0 the lit water glows evenly, and the shadows still cut through it. At 1 the Normal Maps pattern is as strong as the waves make it.
- **Fade Distance**: How far the light travels through the water, in meters, before the rays fade to about a third. It counts both the way down from the surface and the way back to the viewer, so lower values keep the rays near the surface, like murkier water.
- **Directionality**: How much brighter the rays are when looking toward the light, the way real water scatters most light forward. When looking down into the water the light reaches the viewer sideways or backward, so higher values dim the rays there and brighten them when looking across the water toward the sun. At 0 they're the same from every angle.
- **Samples**: The most steps each pixel takes through the water. Each step also reads the light's pattern up to a quarter as many times as this (1 to 4), so higher values give smoother rays as well as following shadows more closely. They cost more, though, and the rays are traced for every pixel of the water, so they're one of its more expensive features, especially at VR resolutions. Distant water takes fewer steps on its own.
- **Light Direction**: The direction the light comes from (XYZ, pointing toward it) when Rotate With Light is off or there's no realtime directional light. Set it to match a baked sun so the rays line up with its shadows. It's the same setting as the Light Direction of Manual specular highlights and Normal Maps caustics.
- **Rotate With Light**: Uses the direction of the scene's realtime directional light when there is one, otherwise the Light Direction. Lights as dim as the Depth Light prefab are ignored.
- **Lightmap Threshold**: On lightmapped water, how bright the lightmap is where the water is in sunlight. The rays fade out where it's darker and are gone below half of it. Raise it if shadowed water still gets rays, lower it if sunlit water doesn't. It's the same setting as the Lightmap Threshold of the [caustics](#caustics). Not used with a shadowmask.

### Edge Foam

White water where the water meets geometry, like a shoreline or around rocks. It looks like the rest of the foam, using the foam texture, color, roughness, and Noise Texture from [Foam](#foam), even when Foam itself is off. *Coming in the v2.0 update:* it has its own toggle, so it can be combined with [Placed Foam](#placed-foam).
- **Power**: How quickly the foam fades away from the edge. Higher values give a thinner band of foam.
- **Strength**: How visible the foam is along the edges.
- **Noise**: How strongly the Noise Texture breaks up the edge foam.

### Edge Fade

Fades the water out where it meets geometry, so the shoreline blends in softly instead of cutting a hard line.
- **Power**: How quickly the water fades in away from the edge. Higher values give a narrower fade.
- **Offset**: Pushes the fade further out from the edge, widening the band where the water is fully clear. Edge foam is pushed out by the same amount, so it stays visible past the faded edge.

## Foam

Adds white water on wave crests and wherever it's placed with a mask or vertex colors. The settings at the top set how all foam looks, including [Edge Foam](#edge-foam) along shorelines.

- **Foam Texture**: The foam's pattern, with an HDR color and optional **Stochastic** sampling. Its alpha and brightness control where foam shows.
  - **Scale**: How many times the foam texture repeats.
  - **Scrolling**: How fast the foam moves on each axis.
  - **Distortion Strength**: How much the normal maps warp the foam.
  - **Create Normals**: Automatically generates normals for the foam based on the grayscale value of the foam texture, so it looks bumpy. The value sets their strength.
- **Roughness**: How rough the foam should be when calculating reflections and specular highlights.
- **Noise Texture**: A texture that breaks up the foam into irregular patches. How strongly it affects each kind of foam is set in that foam's own section.
  - **Scale** and **Scrolling**: Size and movement of the noise.

### Crest Foam

*Noise Texture, Gerstner Waves, and Voronoi [Vertex Offset](#vertex-offset) modes.* Foam on the highest parts of the waves.
- **Strength**: How visible the foam is on the wave crests.
- **Threshold**: How high on a wave the foam starts. Higher values limit it to the very tops.
- **Noise**: How strongly the Noise Texture breaks up the crest foam.

### Placed Foam

Foam wherever a mask or the mesh's vertex colors put it.
- **Mode**: Where the foam appears.
  - `Off`: No placed foam.
  - `Mask`: Where a **Foam Map** is white, with its own **UV Set**, tiling, and offset.
  - `Vertex Color`: Where a selected **Channel** of the mesh's vertex colors is bright, so foam can be painted onto the mesh.
- **Strength**: How visible the foam is.
- **Noise**: How strongly the Noise Texture breaks up the placed foam.

## Rain

Procedural rain ripples on the surface.
- **Mask**: Limits where ripples appear (green channel), with tiling and offset.
- **Strength**: How strongly the ripples distort the surface.
- **Speed**: How fast ripples play out.
- **Scale**: How many ripples fit across the surface. Higher values give smaller, denser ripples.
- **Ripple Density**: How many rings each ripple has. Higher values give wider ripples made of more rings.
- **Ripple Size**: How far each ripple spreads before it fades out.

## LTCGI

Only appears when [LTCGI](https://github.com/PiMaker/ltcgi) is installed in your project. LTCGI lets video players and other screens reflect realistically on the water.
- **Strength**: Brightness of LTCGI's reflections on the water.
- **Roughness Multiplier**: Multiplies the surface roughness used for LTCGI reflections. Higher values give blurrier reflections.
- **Tint**: The color multiplied over LTCGI's reflections.

## AreaLit

Only appears when AreaLit is installed in your project. Reflections must be enabled. AreaLit adds realistic reflections of rectangular area lights, like screens and light panels.
- **Mask**: Limits where AreaLit reflections appear, with tiling and offset.
- **Strength**: Brightness of AreaLit's reflections.
- **Roughness Multiplier**: Multiplies the surface roughness used for AreaLit reflections. Higher values give blurrier reflections.
- **Opaque Lights**: AreaLit's opaque lights option.
- **Mesh**: The light mesh data texture generated by AreaLit.
- **Texture 0**, **Texture 1**, **Texture 2** (intended for indirect light), and **Texture 3+** (intended for static lights): The textures shown on the area lights. These need mip maps and trilinear filtering; the inspector offers a one-click fix.

The AreaLit package files **must** be inside a folder named `AreaLit` (case sensitive) directly in the Assets folder (`Assets/AreaLit`).

## Tessellation 🔒

Subdivides the mesh on the GPU near the viewer, so waves stay smooth up close without needing a dense mesh everywhere. *Coming in the v1.78 update:* the mesh is only subdivided while a [Vertex Offset](#vertex-offset) mode is on, since without one the extra vertices wouldn't change anything. *Coming in the v2.0 update:* the **Tessellation** checkbox in the section header turns tessellation off, so waves only move the mesh's own vertices. While it's off, none of the settings below have any effect, including the Vertex Offset Mask, so waves reach full height at any distance. `Mochie/Water` is still cheaper for water that never needs tessellation.

- **Vertex Offset Mask**: Fades the vertex offset out over the same distance range as the tessellation, so distant, less-subdivided water stays flat instead of looking jagged.
- **Min Factor**: How much the mesh is subdivided at and beyond the Max Distance. *Coming in the v1.78 update:* in `World` [Texture Coordinate Space](#shader-variant) it isn't multiplied by the object's scale (only the Max Factor is), since by default the Vertex Offset Mask has flattened the waves that far out.
- **Max Factor**: How much the mesh is subdivided within the Min Distance. Higher values give smoother waves but cost more.
- **Min Distance**: The distance, in meters, within which tessellation is at its Max Factor.
- **Max Distance**: The distance, in meters, beyond which tessellation drops to its Min Factor.

Tessellation is known to cause issues on some hardware, and it can be extremely expensive if you turn the settings up too far. Expect some experimentation, since the factors need to be set based on the base triangle count of the mesh. Use Unity's **Wireframe** scene view for easy visualization.

## Light Volumes

Support for [VRChat Light Volumes](https://github.com/REDSIM/VRCLightVolumes), which provide higher quality, more localized baked lighting than Unity's light probes. Enabled by default. Water that isn't lightmapped is only darkened by baked lighting through light volumes; without them it's lit at full brightness.
- **Strength**: How strongly light volumes light the water. At 0 they have no effect.
- **Additive Volumes**: Enables additive light volumes, which add extra light on top of lightmapped water. The value sets their brightness. See the Light Volumes documentation for more info.
- **Specular Highlights**: Specular highlights derived from VRC Light Volumes. The value sets their brightness.
- **Bias**: Offsets the sampling position of the light volume along the surface normal to help avoid light leaking.

## Lightmap Settings

Turn off **Cast Shadows** on the Mesh Renderer of transparent water before baking lightmaps. Lightmappers treat the water as solid, so with it on, everything under the surface comes out dark.
- **Bakery Mode**: Support for the third-party lightmapper Bakery's directional lightmap modes: `None`, `SH`, `RNM`, or `MonoSH`. Match this to the directional mode used in your Bakery bake. See the Bakery documentation for details.
- **Bakery Specular Highlights**: Adds specular highlights from the directional information in Bakery lightmaps. The value sets their brightness. Requires one of the Bakery modes.
- **Lightmap UV Distortion**: How much the normal maps warp the lightmap, so baked lighting ripples with the surface.
- **Lightmap Strength**: How much the lightmap darkens the water. At 0 the water ignores the lightmap. The lightmap is softened on water, so only its darker areas have an effect.
- **Lightmap Saturation**: The color intensity of the lightmap on the water. Lower values give more neutral lighting.
- **Depth Fog Contribution**: How much of the depth fog color is added to the water's emission when baking lightmaps, so the fog color lights up the surrounding scene.
- **Bicubic Lightmap Sampling**: Samples lightmaps using bicubic filtering to hide aliasing on shadows. Provides a smooth gradient on otherwise low resolution shadows.
- **Ignore Realtime GI**: When enabled this material will ignore Enlighten realtime GI.

## Render Settings

- **Render Queue Offset**: Offsets the render queue by this value, to change when the water draws relative to other objects.
- **Stencil Reference**: The stencil value the water writes wherever its surface is drawn. [Underwater Visuals](Underwater-Visuals) uses it to keep its caustics off the water's surface, so both materials must use the same value.
- **Culling**: Which sides of the mesh are drawn. Set it to `Off` to see the underside of the water from below.
- **ZWrite**: Whether the water writes to the depth buffer. It's set automatically when you change the [Transparency Mode](#shader-variant) (on for Opaque, off otherwise), but can be overridden afterward.
