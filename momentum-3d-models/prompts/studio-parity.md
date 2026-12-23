# Studio parity card (Blender to Roblox Studio)

The builder reads this before making materials and before every export. The BUILD critic reads it before judging.

Looks great in Blender, falls apart in Studio = usually a translation problem, not a modeling problem. The two use different shaders, lighting and limits. Treat the export as a contract: every line below is checked, not hoped for.

## 1. Before export: geometry and shading
- [ ] Scale and rotation applied. Faces point outward, checked by script. No doubles, no loose bits.
- [ ] Shading is decided, not left to auto-smooth: weighted normals or bevels applied, custom normals exported with the mesh.
- [ ] Triangulated in Blender, then checked: no diagonals flipped across curved panels. Re-check the normals after.
- [ ] Tangents exported (FBX: Tangent Space on). Roblox expects them for normal maps.
- [ ] Split by material and job: glass, trim, glowing parts and body are separate meshes. One SurfaceAppearance covers a whole MeshPart.

## 2. Textures: only what Studio reads
| Map | Rule |
|---|---|
| Color | sRGB. No baked light or shadow, unless the style is painted on purpose |
| Normal | OpenGL, tangent space (+Y up, same as Blender), non-color. Keep the strength modest |
| Roughness | its own grayscale image, non-color. Avoid 0.0: it turns plastic into a mirror and shows every seam |
| Metalness | its own grayscale image, non-color |
| Emissive mask | its own grayscale image. Black = no glow |

- **AlphaMode, the four real choices:** `Opaque` for solid bodies · `Transparency` for grilles, feathers and leaves · `Overlay` lets the part's own color show through the clear areas, it does **not** cut holes · `TintMask` for recolorable areas. There is no "Cutout" mode.
- **See-through edges:** with `Transparency`, keep the MeshPart's own Transparency at 0 for crisp cutouts that sort properly. Set it to 0.02 or more only for soft fades; those can layer wrong.
- UV islands get extra margin, and detail density stays even across parts, so seams don't bleed at a distance.
- Size textures to the object: about 256 for 5 studs, 512 for 10, 1024 for 20. Go bigger only for a hero seen up close.
- Blender-only looks (clearcoat, real refraction, procedural nodes) get baked into these maps or dropped.

## 3. SurfaceAppearance or MaterialVariant
- **MaterialVariant:** tiling surfaces used across a map, such as road, trim, brushed metal, base coats.
- **SurfaceAppearance:** hero props, rigged accessories, panels with their own wear, decals or direction.

## 4. Import settings
- Scale Unit = Studs. Merge Meshes off. Pivot checked.
- `DoubleSided` off unless a thin part truly needs it: it costs speed and can turn leaves dark. Two real sides is the safer fix.
- `RenderFidelity`: Automatic drops detail past 250 studs and again past 500. Use Precise on hero parts and small round shapes.

## 5. Judge under two lights
1. **Neutral test light first:** no haze, no color grade, soft sun. Write down the Lighting settings: LightingStyle, EnvironmentDiffuseScale, EnvironmentSpecularScale, exposure, sky.
2. **Then the real game's lighting** and time of day.
Put the place's own Lighting back afterwards.

## 6. Parity proof sheet (required)
- The same 4-6 angles in Blender and Studio, side by side: clay plus full material, matched light, same field of view. Roblox's FieldOfView is vertical, so match Blender's vertical angle.
- Wait until textures have loaded before the Studio capture. A gray first picture is not a fault.
- Zoom in on the four places it breaks first: **curved seams and normals · alpha edges · reflections at a low angle · shadow banding.**
- File names say which is which: `parity/<angle>-blender.png`, `parity/<angle>-studio.png`.

**Critic rule:** report only mismatches visible in the Studio capture, each with the angle and crop. Name the likely cause: geometry, normals, map, alpha, import setting or lighting. Never ask for a Blender shader change that Studio can't show.

**Fix order:** import setting → map or AlphaMode → normals → geometry. Change one thing, then re-shoot that same angle.
