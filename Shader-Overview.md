A **shader** is a small program that runs on the graphics card and decides what a surface looks like on screen. Every visible object in Unity is drawn by one: it places the mesh on screen, then works out the color of every pixel the mesh covers from its textures, the lights around it, and the camera's point of view. A **material** is the asset that picks a shader and stores its settings, like colors, textures, and feature toggles.

This page covers how shaders work, how Unity's Built-in Render Pipeline draws objects with them in forward rendering (which is what VRChat uses), and how to set them up with materials. For how lighting and textures work in physically based shaders, see the [PBR Overview](PBR-Overview).

## How Shaders Work

Each time an object is drawn, the graphics card runs the shader in stages:
- **Vertex stage**: Runs once for every vertex in the mesh. It works out where each vertex lands on screen, and passes along data like UVs, normals, and vertex colors. Effects that move the mesh, like wind, waves, and outlines, happen here.
- **Rasterization**: The graphics card fills in the triangles between the vertices, finding every pixel each one covers. The vertex data is blended smoothly across each triangle. This stage isn't programmable.
- **Fragment stage**: Runs once for every pixel the mesh covers, and outputs that pixel's color. Texture sampling, lighting, reflections, and most effects happen here.

Some shaders add optional stages between the vertex and fragment stages. A **geometry** stage can create or remove triangles, which Uber X's 🔒 [Special Features](Uber-Shader#special-features-) use for effects like clones and wireframe. **Tessellation** splits triangles into smaller ones so the mesh can hold finer detail, which Water (Tessellated) 🔒 uses for its waves.

What a shader costs depends on how often each stage runs:
- Fragment cost grows with how much of the screen the object covers. A cheap shader on a wall that fills the view can cost more than an expensive one on a small prop.
- **Overdraw**: Every layer of transparency is drawn on top of what's behind it, so stacked transparent surfaces like particles, glass, and hair run the fragment stage several times for the same pixel.
- **VR**: The scene is drawn once for each eye, at a high resolution.
- **Passes**: Many objects are drawn more than once per frame (see below), and each draw runs the shader again.

## Forward Rendering

The Built-in Render Pipeline can draw a scene with forward or deferred rendering. VRChat uses forward rendering, where each object is drawn and lit on its own, one light or group of lights at a time. Mochie's shaders are made for forward rendering.

### Passes
A shader is made up of one or more **passes**. Each pass is a separate draw of the object with its own job, and Unity picks which passes to run depending on what it's rendering and which lights are touching the object.
- **ForwardBase**: The main draw, which every visible object runs once per frame. It includes the brightest directional light, ambient light from the skybox, light probes and lightmaps, reflection probes, emission, and up to four extra lights calculated cheaply per vertex instead of per pixel.
- **ForwardAdd**: Runs once for each extra per-pixel light touching the object, like a point or spot light, and adds that light on top of the base pass. An object lit by three realtime point lights is drawn four times.
- **ShadowCaster**: Draws the object into the shadow map of each realtime light that casts shadows, so it can cast shadows onto other objects. Unity also uses it to draw the [camera depth texture](Installation-and-Setup#%EF%B8%8F-depth-texture--the-depth-light-prefab). An object whose shader has no shadow caster pass doesn't cast shadows and doesn't show up in the depth texture.
- **Meta**: Never runs in game. Lightmappers like Unity's and Bakery use it while baking to read the surface's color and emission, which is how emissive materials light up the scene in baked lighting. World shaders with emission, like Standard, Glass, and Water, have a **Global Illumination** setting that controls this.
- **GrabPass**: Copies everything drawn on screen so far into a texture the shader can read, for effects that see through or reflect the scene, like refraction, blur, distortion, and screen space reflections. Glass, Water, Underwater Visuals, and Screen FX all use one. Copying the screen is expensive, especially in VR.

Some shaders add their own passes on top of these. The Uber (Outline) variants draw the mesh a second time, slightly enlarged and inside out, to make the outline.

### Lights
Every realtime light is either a **pixel light**, which runs a ForwardAdd pass and looks the best, or a cheaper **vertex light** or **spherical harmonics** (SH) light, which are blended into the base pass.
- The light's **Render Mode** decides which one it is. `Important` lights are always pixel lights, `Not Important` lights never are, and `Auto` lets Unity choose by brightness and distance.
- The **Pixel Light Count** in the project's Quality settings caps how many pixel lights can touch an object at once. Lights past the cap become vertex lights (up to four, point lights only), and the rest become SH.
- Vertex and SH lights don't cast shadows and give soft, blurry lighting without sharp highlights. Uber's **Vertex Intensity** in [Shading](Uber-Shader#shading) controls how strong vertex lights are.
- Each pixel light redraws every object in its range, so keep their ranges small and use as few as you can. Baked lights cost nothing at runtime, since their light is stored in lightmaps and light probes instead.

### Draw Order
Objects draw in order of their material's **render queue**, from low to high:

| Queue | Used for |
| :--- | :--- |
| `1000` (Background) | Skyboxes and backdrops |
| `2000` (Geometry) | Opaque surfaces |
| `2450` (AlphaTest) | Cutout surfaces, like foliage and chain-link fences |
| `3000` (Transparent) | Blended surfaces, like glass, water, and particles |
| `4000` (Overlay) | Effects drawn over everything, like screen overlays |

- **Opaque** objects (queues up to `2500`) draw roughly front to back, so pixels hidden behind closer surfaces can be skipped. They write to the depth buffer, which records how far away each pixel is.
- **Transparent** objects (queues above `2500`) draw back to front by each object's center, so the ones behind are blended in first. They usually don't write to the depth buffer, and they aren't included in the depth texture.
- Sorting by center can go wrong when transparent objects overlap or one sits inside another. Fix it with the material's **Render Queue Offset**, which pushes it earlier or later in the order.
- Effects that read the opaque scene, like screen space reflections and refraction, need a queue above `2500` so the scene is already drawn when they run. The inspectors set the queue for you; see [Render Queues](Installation-and-Setup#-render-queues).

## Materials

A shader on its own is just a program. To use one, make a material with it and put that material on a renderer. One shader can be used by any number of materials, each with its own settings.

### Making a Material
1. In the Project window, right-click and select **Create > Material**.
2. Select the material. At the top of the inspector, open the **Shader** dropdown and pick one of Mochie's shaders from the **Mochie** submenu. Standard can also be made directly with [Create Material](Utilities#create-material).
3. Set it up in the inspector: assign textures, set colors, and turn on the features you want. See each shader's page for what its settings do, and [Texture Import Settings](PBR-Overview#texture-import-settings) for how to import its textures.

### Assigning Materials
- Drag the material from the Project window onto the object in the Scene view, or onto a slot in the **Materials** list of its Mesh Renderer, Skinned Mesh Renderer, or Particle System's Renderer module.
- A mesh can be split into **submeshes**, and each slot in the Materials list draws one submesh in order. Slots past the number of submeshes draw the last submesh again, which doubles its cost.
- Every object using the same material shares it. Changing the material changes all of them, so duplicate it (**Ctrl+D**) for variations.

### Switching Shaders
Changing a material's shader keeps the settings both shaders have in common, matched by their internal names, and leaves the rest at the new shader's defaults. Expect to go over the material again after switching, especially between shaders from different authors. Within Standard's variants, [Global Standard Settings](Utilities#global-standard-settings) swaps many materials at once and keeps every setting.

### Feature Toggles
Many features in Mochie's shaders are turned on and off with toggles or dropdowns that switch the material to a different version of the shader with only those features compiled in. A feature that's turned off costs nothing, so leave unused features off instead of setting their strength to zero.
- **Animations**: Animating one of these toggles in an animation clip doesn't turn the feature on or off in game. Leave the feature on in the material, and animate its strength, color, or other values instead.
- **Uploads**: Only the versions of the shader your materials use are included when you upload. A feature that's off on every material when you upload isn't available in game, even through animation.
