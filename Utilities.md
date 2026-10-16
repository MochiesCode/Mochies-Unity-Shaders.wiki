Mochie's Shaders come with several editor utilities. Most are under **Tools > Mochie** in Unity's menu bar. The rest are on the Project window's right-click menu or built into the material inspectors.

| Utility | Where to find it | What it does |
| :--- | :--- | :--- |
| [Global Standard Settings](#global-standard-settings) | **Tools > Mochie > Global Standard Settings** | Changes settings on many Standard materials at once and swaps them between shader variants. |
| [Texture Packer](#texture-packer) | **Pack Textures** button in the Standard, Uber, Glass, and Particles inspectors | Packs separate occlusion, roughness, metallic, and height maps into one texture. |
| [Convert to Flipbook Asset](#convert-to-flipbook-asset) | Right-click a GIF, or **Tools > Mochie > Convert to Flipbook Asset** | Turns an animated GIF into a texture array for flipbook slots. |
| [Create Material](#create-material) | **Assets > Create > Material (Mochie Standard / Standard Lite / Standard Mobile)** | Creates a new material that already uses a Standard variant. |
| [Material Upgrader](#material-upgrader) | Runs automatically | Moves materials made with older versions of Standard and Standard Lite to the current version. |
| [Fix Old Grabpass Settings](#fix-old-grabpass-settings) | **Tools > Mochie > Fix Old Grabpass Settings** | Turns off grabpasses that older materials leave running when nothing uses them. |

## Global Standard Settings

Open it with **Tools > Mochie > Global Standard Settings**. The window, titled **Standard Shader Settings**, edits every [Standard](Standard-Shader), Standard Lite, and Standard Mobile material it finds at once. Use it to keep lighting settings consistent across a whole world (for example, setting every material to your Bakery bake's directional mode), or to move a world to Lite or Mobile.

### Finding Materials
The top of the window controls which materials the tool works on.
- **Scene Materials Only**: On by default. Only materials used by renderers in the active scene are affected. Turn it off to affect every material in the project instead, including ones no scene uses.
  - **Inactive Objects** *(Scene Materials Only)*: Also includes renderers on disabled GameObjects. On by default.
- **Material count**: How many Standard, Standard Lite, Standard Mobile, and Unity Standard materials were found.
- **Refresh Materials List**: Scans for materials again. The list is only built when the window opens and when you change the toggles above, so refresh after adding objects or materials, or after switching scenes.

### Tools
These buttons act immediately, without **Apply Changes**.
- **Restore Default Textures**: Reassigns the Standard shader's built-in textures on every found material: the [Default Textures](Standard-Shader#default-textures) (Filament LUT, SSR noise, droplet mask, and rain texture sheet) and the hidden default sampler textures. Use it if materials lose them, such as materials copied from another project, or ones where a built-in texture was swapped by mistake. The textures are loaded from `Assets/Mochie/Unity/Textures`, so the package must be in its default location.
- **Debug View**: Switches every found material to the chosen [Debug View](Standard-Shader#debug) and turns on its **Debug Mode**, so the whole scene shows the same component: base color, normals, roughness, lighting, and so on. It's useful for spotting inconsistent textures or lighting across a scene. Set it back to `None` to turn debug output off on all of them.

### Swap Shaders
Moves every found material from one shader to another.
- **Change from**: The shader to swap away from.
  - `Unity Standard`: Unity's built-in Standard shader, including Autodesk Interactive.
  - `Filamented`: Silent's Filamented shader.
  - `Standard`, `Standard Lite`, or `Standard Mobile`: One of Mochie's Standard variants.
- **To**: The Mochie Standard variant to swap to: `Standard`, `Standard Lite`, or `Standard Mobile`.
- **Swap Shaders**: Swaps every found material that uses the **Change from** shader.

Swapping between Mochie's Standard variants keeps every setting, since they share the same properties. Features the new variant doesn't have (see the [variant table](Standard-Shader#-variants)) are ignored, and come back if you swap back.

### Settings
The rest of the window holds settings to apply to every found material. Each one has a checkbox on its left: only checked settings are applied, and unchecked settings are left as they are on each material. That lets you change one setting everywhere without flattening the rest.

Nothing changes until you click **Apply Changes** at the bottom of the window. Settings only apply to Mochie's Standard variants, not to Unity Standard or Filamented materials (swap those first).

#### Specularity Settings
Matches the [Specularity](Standard-Shader#specularity) and [Shader Variant](Standard-Shader#shader-variant) settings.
- **Shading Model**: `Unity Standard` or `Google Filament`.
- **Reflections**: Turns **Environment Reflections** `On` or `Off`.
- **Specular Highlights**: Turns realtime **Specular Highlights** `On` or `Off`.

#### Lightmapping Settings
Matches the [Lightmap Settings](Standard-Shader#lightmap-settings) and [Light Volumes](Standard-Shader#light-volumes) settings.
- **Directional Mode**: The **Bakery Mode**: `None`, `SH`, `RNM`, or `MonoSH`. Match it to the directional mode of your Bakery bake.
- **Bicubic Sampling**: Turns **Bicubic Lightmap Sampling** on or off.
- **Non-Linear SH**: Turns **Non-Linear SH** on or off.
- **Lightmap Specular**: Turns **Bakery Specular Highlights** on or off.
- **Additive Light Volumes**: Turns **Additive Volumes** on or off.

#### Filtering Settings
Matches the [Filtering](Standard-Shader#filtering) settings.
- **Enable**: Turns Filtering on or off.
- **Hue Mode**: `HSV` or `Oklab`.
- **Hue**, **Saturation**, **Brightness**, **Contrast**, and **ACES**: The Post Processing values.

#### AreaLit Settings
Matches the [AreaLit](Standard-Shader#arealit) settings. Handy for assigning a scene's AreaLit textures to every material in one go.
- **Enable**: Turns AreaLit on or off.
- **Specular Occlusion**: Turns AreaLit specular occlusion on or off.
- **Strength** and **Roughness Multiplier**: The AreaLit values.
- **Light Mesh** and **Light Texture 0** to **Light Texture 2**: AreaLit's light mesh and light textures. These accept any 2D texture, including regular textures and Render Textures.
- **Light Texture 3**: AreaLit's static light textures. Only accepts a texture array.
- **Occlusion**: The AreaLit occlusion texture. Accepts any 2D texture.
- **Occlusion UV Set**: Which coordinates the occlusion texture uses: `UV0` to `UV4`, or `Lightmap UV`.

## Texture Packer

The **Pack Textures** button combines separate grayscale maps into one packed texture, then switches the material to its packed workflow. Packed textures use fewer texture samples and less memory than separate maps (see [Packed Maps](PBR-Overview#packed-maps)). The button is in the Metallic workflow, and works once at least one of the maps is assigned:
- **[Standard](Standard-Shader#primary-textures)**: In Primary Textures, and in Detail Textures (Standard only).
- **[Uber](Uber-Shader#primary-maps)**: In Textures > Primary Maps.
- **[Glass](Glass-Shader#textures)**: In Surface.
- **[Particles](Particle-Shader#lighting)**: In Lighting.

Clicking it:
1. Packs the maps into these channels:
   - **R**: Occlusion
   - **G**: Roughness (a smoothness map stays smoothness, so Standard's **Smoothness Mode** still applies)
   - **B**: Metallic
   - **A**: Height, in Standard and Uber. The texture only gets an alpha channel when a height map is assigned.
2. Saves the result as a PNG next to the material, named `<Material Name>_Packed.png`.
3. Assigns it to the packed map slot, switches the workflow to Packed Metallic, sets the channel selectors to match the layout above, and turns on packed height if a height map was included.

### Keeping the Same Look
The material should look the same before and after packing:
- **Standard, Glass, and Particles**: The Metallic and Roughness values multiply their maps, and the Occlusion value sets how strong the occlusion is. These are baked into the packed texture, and the packed strength values are then reset to 1, so nothing is applied twice.
- **Empty slots are filled with the value.** For example, with no metallic map and Metallic at 0, the blue channel is black. An empty occlusion slot is white (no occlusion).
- **Tiling in Glass and Particles**: These give each map its own tiling and offset, which is baked into the texture at the resolution of the largest map. A map tiled more than once is repeated within that resolution, so it loses detail.

### Source Maps
- **One channel is read from each map**: red, so use grayscale maps.
- **Resolution**: The packed texture is the same size as the largest assigned map, and never larger, even when tiling is baked in. PNG and JPG files are read from their original files at full resolution, ignoring their import settings like **Max Size** and compression. Other formats, and textures without an image file of their own, are read from the imported texture.
- **Precision**: The packed texture has 8 bits per channel, so 16-bit height maps are reduced to 8 bits.
- **The separate maps stay assigned.** Switch the Workflow back to Metallic to return to them.

## Convert to Flipbook Asset

Converts an animated GIF into a texture array (a `.asset` file), which is the format flipbook slots use:
- [Uber](Uber-Shader)'s Flipbook
- [LED Screen](LED-Screen-Shader)'s Flipbook
- [Water](Water-Shader)'s normal map flipbook, vertex offset flipbook, and caustics flipbook, and the [Underwater Visuals](Underwater-Visuals) caustics flipbook

To convert a GIF, select it in the Project window, then either right-click it and choose **Convert to Flipbook Asset**, or use **Tools > Mochie > Convert to Flipbook Asset**. It converts one GIF at a time.

- **Output**: A texture array with the GIF's name, saved next to it (`Fire.gif` becomes `Fire.asset`). Converting again replaces the existing asset.
- **Frames**: Each frame becomes one slice of the array, in order.
- **Size**: Every frame is resized to the nearest power of two in each direction. For example, a 500×280 GIF becomes 512×256.
- **Compression**: `DXT5` if any pixel in any frame is transparent, otherwise `DXT1` (no alpha), for less memory.
- **Filtering**: The array has mip maps, trilinear filtering, and 16× anisotropic filtering.
- **Timing**: The GIF's frame timing isn't kept. The playback speed and frame count are set on the material.

Large GIFs can take a while to convert.

The converter was written by [Poiyomi](https://www.patreon.com/poiyomi) and is included with permission.

## Create Material

Adds three entries to **Assets > Create** (also on the Project window's right-click **Create** menu):
- **Material (Mochie Standard)**
- **Material (Mochie Standard Lite)**
- **Material (Mochie Standard Mobile)**

Each one creates a material that already uses that variant, so you don't have to create a material and then change its shader.

## Material Upgrader

Standard and Standard Lite had their properties renamed and their shader files replaced in an update. Materials made before that would otherwise lose their textures and settings. The upgrader moves them to the current shader and carries their settings over. It recognizes old materials by the older shader file they point to, so it also finds materials that show up pink because that file is gone.

### Automatic Upgrades
- **When you import or update the package**, the upgrader scans the project and upgrades any materials made with the older shaders.
- **When you import an older material later**, such as from an old unitypackage or a model's asset folder, it's upgraded automatically, without asking.

### What an Upgrade Does
1. Switches the material to the current Standard or Standard Lite shader.
2. Copies each old setting to its new property: textures, strengths and multipliers, workflow and sampling modes, emission and emission pulse, detail maps, specular occlusion, AreaLit settings, UV sets, rotation, and scrolling, culling, and more.
3. Assigns the built-in rain texture sheet, droplet mask, and default sampler.

**Material variants** (materials that inherit from a parent material) are skipped, since they take their shader from their parent. Upgrade the parent material instead.

Back up your project before upgrading a large number of materials.

## Fix Old Grabpass Settings

A grabpass copies the screen so a material can refract or reflect it, which costs performance. Each material turns its grabpass off when nothing uses it, but older versions saved that setting in a way the current shaders no longer read. Materials last saved with those versions keep running their grabpass, even with screen space reflections or distortion off. Opening one of these materials in the inspector fixes it. **Tools > Mochie > Fix Old Grabpass Settings** fixes every material in the project at once.

It checks every material in the `Assets` folder that uses one of these shaders, and turns its grabpass on only when the material needs it:
- **Standard** and **Splat Mapping** 🔒: When **Screen Space Reflections** is on.
- **Standard Lite** and **Standard Mobile**: Never, since they have no grabpass.
- **Glass**: When **Transparency** is `Grabpass`.
- **Water** and **Water (Tessellated)** 🔒: When the **Transparency Mode** is `Grabpass`.
- **Particles** and **Particles X** 🔒: When **Distortion** is on and the **Blending Mode** isn't `Opaque`.

**Material variants** are skipped, since they take the setting from their parent material. Fixing the parent fixes them too.
