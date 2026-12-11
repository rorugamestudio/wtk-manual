---
icon: lucide/history
---

# Changelog

What changed in each World Toolkit release, newest first.

<div class="wtk-version-picker"></div>

## :lucide-tag: v0.0.9

### :wtk-modelling: Modelling (Editable Mesh)

- :wtk-create-stairs: The [Stair](../modelling/primitives.md#stair) primitive, in the **Create** tab below **Torus** and in **GameObject > World Toolkit > Modelling**: a straight flight of steps drawn like a cube (footprint, then height), climbing away from the corner where the drag started. It takes the step settings of the spline stairs (**Count** or **Height**, caps, first step at ground level, last step as a wall), and its Scene view handles change its width, depth, height and steps.
- :wtk-create-freeform: The [Free-form](../modelling/primitives.md#free-form) primitive can be drawn freehand: turn on **Freehand** in the **Create Mesh Options** panel, then hold and drag to trace the outline and release to create it. **Sample Distance** and **Simplification** set how closely the stroke is followed. Clicking point by point stays the default. **Snap Following Points to Surface** puts the points after the first on the surface under the cursor, to draw a separate mesh over other objects.
- :wtk-create-spline-stair: The stairs built along a spline are now called **Spline Stair**, with an icon of their own: the **Spline Based** button, the **Kind** in the Editable Primitive inspector, and the menu item, now **GameObject > World Toolkit > Modelling > Spline Stair from Spline**. Existing stairs keep their settings, and the `wtk_*` commands still take the kind as `Stairs`. See [Spline Stair](../modelling/primitives.md#spline-stair)
- :wtk-primitive-handles: Selected [Editable Primitives](../modelling/editable-meshes.md#scene-view-handles) have handles in the Scene view, beside the transform tools: drag one to change a width, depth, height, radius, inner radius, torus edge, arch margin or thickness, or an end of the arc. A size keeps its opposite side in place (++alt++ changes both sides), the handles snap with **Use snapping outside Edit Mode** on, and a double-click opens a field to type the value. The **Primitive Handles** overlay hides them.
- **Rewire** (Topology tab, **Transform Options**, off by default): moving vertices past an edge rebuilds the faces around them over where they are, joining them to the vertices nearest to them, with quads where they make good ones, instead of folding the faces over. Only the faces that fold change, the border of the mesh stays, and dragging back brings the faces back. The Scene view shows *Rewire* by the transform handle while it's on. `wtk_modelling_apply` takes it as `--rewire` on translate, rotate and scale. See [Transform Options](../modelling/transform.md#transform-options)
- **Sprout Vertices** now starts with ++ctrl+shift++ (++cmd+shift++ on macOS) and a transform handle in vertex mode, instead of ++shift++ alone, which now just moves the vertices. The keys only count when the drag starts: let go of ++ctrl++ once the handle moves to drag without Unity's incremental snapping. Extruding edges and faces stays on ++shift++. See [Transform](../modelling/transform.md)
- **Sprout Vertices** (++ctrl+shift++ and a transform handle in vertex mode) wires each copy in like **Rewire**: the faces around it are rebuilt so it joins the vertices nearest to it, where it used to split only the face it landed in into triangles. Past the border it takes the border along as before. See [Transform](../modelling/transform.md)
- :wtk-modify-inset: **Auto Merge** for [Inset](../modelling/editing-tools.md#inset), in the **Inset Options** panel and on by default: when the inset is deeper than a face or region is narrow, the new edges that meet merge where they meet and carry on together instead of crossing, until what is left closes up into a point or a line. It works in **Region** and **Individual** modes; in a region, the inner vertices the edges reach are carried along and the faces they sweep away are removed. Where nothing meets, the inset is the same as before. `wtk_modelling_apply` takes it as `--auto_merge` on inset, off by default.
- :wtk-modify-snap-to-grid: **Snap to Grid**, in the Topology tab under Push/Pull and in the [Modelling Tools](../modelling/editing-tools.md#modelling-tools-search) list, moves the selected vertices (or those of the selected edges, faces or objects) to the nearest point of the world grid, using the **Grid Size** of the Snapping options, and shows how many moved: *Snapped 12 vertices to grid (0.5)*. `wtk_modelling_apply` runs it as `snap_to_grid`. See [Deformation](../modelling/editing-tools.md#deformation)
- **UV Projection** has a **World Space** toggle for **Planar** and **Box**, on by default: the projection uses world positions, so the texture keeps its size and lines up across objects whatever their position, rotation and scale. Turn it off to project in the object's own space, as before. See [Projection](../modelling/uvs.md#projection)
- The **UV** tab's **Modify** section opens with a **Tweak UV Islands** card holding **Sew** and **Cut**, then **Join Faces** and **Extract**, and ends with the **Pack UV Islands** card. See [Seams and islands](../modelling/uvs.md#seams-and-islands)
- In the **UV** tab, the **Auto Open UV View** toggle is now **Auto Open**, to the right of **Open UV View**. The Modelling settings keep it as **Auto Open UV View**. See [The UV View](../modelling/uvs.md#the-uv-view)
- The **Mesh Preview** of an `.emesh` asset in the inspector shows the mesh's size along **X**, **Y** and **Z** in meters in its bottom-left corner, each letter in its axis color. See [Mesh data and .emesh files](../modelling/editable-meshes.md#mesh-data-and-emesh-files)

### :wtk-roads: Roads

- Rebuilding a road no longer rewrites thousands of lines of the scene file. With **Auto Externalize Meshes** on, the data a road keeps beside its mesh (each vertex's place along the profile, used by anchored connections and city block floors, and the border outline used to merge overlapping borders) is saved with the mesh in its `Render.asset` in the `<SceneName>_Meshes` folder, as a junction's wear mask already was. In the scene, as when the meshes are internalized, it is written as one compact line per list instead of a line per value, so rebuilding a road shows up as a few changed lines. Existing scenes take the new format on their next save. See [Scene Meshes](../modelling/settings.md#scene-meshes)

### :lucide-ruler: Rulers

- :wtk-ruler-grid: **Grid Ruler** draws a grid of square cells in three clicks: its first corner, the end of its width (which also sets its angle; ++shift++ turns it in angle steps) and its depth. Width and depth come in whole cells unless the point snaps to something or you hold ++ctrl++. **Grid Cell Size** and **Grid Subdivisions** in **Ruler Options** set the cells and the fainter lines inside them. Its lines are edges for the snapping, their crossings vertices and the middles between crossings edge centers. Fields type its width, depth, angle, cell size and subdivisions, in the Scene view, the **Ruler Groups** list and the **Ruler Group** component. See [Drawing rulers](../more/rulers.md#drawing-rulers)

### :lucide-bug: Bug fixes

- Selecting a [Smart Surface](../modelling/smart-surfaces.md) no longer marks the scene as modified. Its inspector refreshed the surface's mesh each time it was shown, and refreshing an Editable Mesh with a `.emesh` source marked it as changed even when nothing had changed
- Saving a scene while the modelling tool is in Edit mode no longer writes a copy of every Editable Mesh with a `.emesh` source into the scene file. Edit mode gives each of them its own copy of the mesh to edit, and the save used to keep those copies whenever the source hadn't changed, so a scene could grow by megabytes. The save now points them back at the mesh imported from their `.emesh`, as it already did for sources it had just written, and the next edit makes a new copy. A mesh whose renderer has more materials than the source has submeshes keeps its own copy, as before. See [Scene Meshes](../modelling/settings.md#scene-meshes)
- **Merge on Contact** opens the passage through a surface the extruded faces aren't parallel to, such as a sloped wall extruded into an upright one: their corners carry on along the extrusion until they reach the surface. The extrusion used to stop where its first corner touched, without merging. See [Extrude](../modelling/editing-tools.md#extrude)
- A ruler tool and spline creation (:wtk-new-splines: **Create Splines**, freeform drawing and shapes) no longer run at the same time: turning one on turns the other off, and a spline being drawn is finished. See [Drawing rulers](../more/rulers.md#drawing-rulers)
- Each mode keeps its own pivot. Leaving modelling puts Unity's **Center**/**Pivot** and **Global**/**Local** back to what you had for GameObjects, where they used to stay as modelling had last set them. The **Topology** and **UV** tabs each have their own **Custom Origin** and **Custom Orient**: setting one in a tab no longer moves the other's. See [Pivot and orientation](../modelling/transform.md#pivot-and-orientation)
- **Strip U**, **Strip V**, **Path U** and **Path V** lay the strip out upright: on a wall, U runs from left to right and V up (**Strip U**). Which end of the strip came first in the mesh used to decide it, so some strips came out turned half a turn, with U running right to left, V down and the texture upside down. See [Layout tools](../modelling/uvs.md#layout-tools)
- Deleting or dissolving edges inside a face, such as part of a [Knife](../modelling/editing-tools.md#knife) cut or of a [Shape](../modelling/editing-tools.md#shapes)'s outline, merges the faces around them even when they go round a hole: two shapes drawn on the same face, a cut beside a shape, a ring cut twice. The other loops become holes of the merged face; it used to do nothing there. The edges inside that you didn't select stay, embedded in the merged face, where they used to disappear too and leave their vertices loose, so deleting part of a cut keeps the rest of it. With **Delete**, a vertex inside left without edges stays in the face, as the ends of a deleted cut do; **Dissolve Edges** removes it. **Dissolve Faces** merges faces around a hole the same way. See [Modify](../modelling/editing-tools.md#modify)
- Edges embedded in a face by a [Knife](../modelling/editing-tools.md#knife) cut that stopped inside it stay in their face after the tools that renumber the mesh's vertices, such as **Dissolve**, **Delete** on faces, **Separate**, **Merge**, **Weld** and **Bevel**: they could lose it and turn into loose edges. A cut inside a closed Knife loop stays in the piece the loop cut out.
- Moving a [Knife](../modelling/editing-tools.md#knife) cut that stopped inside a face out of the face's plane, such as dragging it out of the mesh or into it, folds the face along the cut. The face used to open, leaving parts of it undrawn, and its triangles ran across the cut. Vertices left inside a face without edges, as the ends of a deleted cut are, no longer open it either when moved. See [Knife](../modelling/editing-tools.md#knife)

## :lucide-tag: v0.0.8

!!! warning "Upgrading from v0.0.7"
    - **Origin** **Individual** is now the **Individual Origins** toggle, in the **Pivot Position** card and overlay: a pivot saved as **Individual** comes back as **Center** with **Individual Origins** on, and ++z++ cycles **Center**, **Last** and **Custom**. Vertices shared by the elements no longer go to the average of where each element takes them, but where the elements' planes meet, so connected faces stay flat. See [Individual Origins](../modelling/transform.md#individual-origins).
    - The **Ruler** snapping option no longer snaps by itself: it makes the rulers count as mesh geometry for the other modes. Turn on **Vertex** for their ends, centers and crossings, **Edge Center** for their middles and **Edge** for anywhere along them; each uses its own tolerance, and the Ruler **Tolerance** is gone. See [Snapping](../modelling/transform.md#snapping).
    - **Show Face Orientation** moved from the Modelling Settings (**Misc**) to the **Face Orientation** button of the Modelling Edit toolbar, and keeps its value. See [Face Orientation](../modelling/selection.md#face-orientation).
    - **Backface Picking** moved from the Modelling Settings (**Misc**) to a dropdown of the Modelling Edit toolbar, after the box selection rules, and keeps its value. See [Backface Picking](../modelling/selection.md#backface-picking).
    - In topology editing, the circle in the middle of the **Rect** tool is its pivot and no longer moves the selection: drag inside the rect to move it, and start a box selection outside the rect. See [Rect tool](../modelling/transform.md#rect-tool).
    - In UV editing, the Scene view's **Rect** tool covers the texture tile under the selection instead of the selection's extent, and **Tiles U** / **Tiles V** in **Rect Options** set how many tiles it covers. See [UVs](../modelling/uvs.md).

### :wtk-modelling: Modelling (Editable Mesh)

- **Last**, a new **Origin** in **Pivot Position**, for topology and UV editing: the pivot sits at the center of the last element you clicked. ++shift++-click a selected element to make it the last one, and deselecting it goes back to the one before. It's in the UV View's **Pivot** too. See [The last element](../modelling/transform.md#the-last-element)
- **Last Normal**, a new **Orient** in **Pivot Rotation** for topology editing: **Normal**, of the last element you clicked instead of the whole selection. See [The last element](../modelling/transform.md#the-last-element)
- The UV View's **Pivot** options pick the position in an **Origin** dropdown, in place of the **Custom Pivot** toggle.
- ++q++ switches to the **Select** tool in the UV View too, as it does in the Scene view. See [Selecting UVs](../modelling/uvs.md#selecting-uvs)
- **Individual Origins** for topology editing: **Rotate** and **Scale** work around each selected vertex, edge or face's own center and, with **Orient** **Normal**, **Edges** or **Local**, **Move**, **Rotate** and **Scale** work along each element's own axes. Faces that share edges stay joined where their planes meet, so moving the faces of a box along their normals works like Extrude. See [Individual Origins](../modelling/transform.md#individual-origins)
- A small XYZ gizmo marks each element's own center and axes while **Individual Origins** is on; **Show Individual Origin Gizmos** in the Modelling Settings (**Misc**) hides it. See [Misc](../modelling/settings.md#misc)
- **Transform preview**: while you drag the **Move**, **Rotate**, **Scale** or **Rect** handle in topology editing, the Scene view shows the distance moved, the angle turned or the scale factor, with a ruler like the one of a ++shift++-extrude. **Show Transform Preview** in the Modelling Settings (**Misc**) turns it off. See [Transform preview](../modelling/transform.md#transform-preview)
- **Exploded Faces**, below **X-Ray** in the Modelling Edit toolbar: the selected meshes are shown with each face moved along its normal, the faces turned away from the camera in red, so hidden, overlapping and flipped faces stand out. Its arrow sets the **Distance**. See [Exploded Faces](../modelling/selection.md#exploded-faces)
- **Textureless**, below **Exploded Faces**: the selected meshes in one color, without their textures, shaded by a light that follows the camera. Its arrow sets the **Color** and **Flat Faces**. With **Exploded Faces** or **X-Ray** on, they take its color too. See [Textureless](../modelling/selection.md#textureless)
- **X-Ray**, **Exploded Faces**, **Textureless** and **Face Orientation** are grouped together near the top of the Modelling Edit toolbar, and **X-Ray** has an icon instead of the **XR** label. See [X-Ray](../modelling/selection.md#x-ray)
- The :wtk-topology: Topology / :wtk-uv-grid: UV switch is at the top of the Modelling Edit toolbar, above the views. See [Modelling](../modelling/index.md)
- The face box selection rule (**Touching Box**, **Center Only**, **Fully Inside**) is a dropdown in the Modelling Edit toolbar, followed by the new **Backface Picking** dropdown, with an icon for each choice. See [Box selection rules](../modelling/selection.md#box-selection-rules)
- **Connected Faces**, after **Faces** in the Modelling Edit toolbar (++4++): a face you click or box selects every face connected to it in the mesh, like the UV mode's **Connected 3D**, and the highlight under the cursor shows that whole piece. See [Component modes](../modelling/selection.md#component-modes)
- The UV **Rect** tool in the Scene view covers the texture tile under the selection, whatever the **Orient**, and **Tiles U** / **Tiles V** in **Rect Options** work again: they widen it to more tiles toward +U and +V. See [UVs](../modelling/uvs.md)
- ++shift++ keeps the proportions while you scale with the **Rect** tool, in the Scene view and the UV View.
- The **Rect** tool snaps in the Scene view, for topology and UVs: the corner or side you drag lands on the snap target, as **Move** does, and so does the circle in topology or the center in UV editing when you move the rect; in UV editing the selected faces' own vertices and edges are targets too. See [Snapping](../modelling/transform.md#snapping)
- The **Rect** tool has a **Pivot Anchor** in topology editing: the circle, dragged anywhere in the rect, or **X** and **Y** in **Rect Options**, which no longer shows the UV options there. The handle above the rect rotates around it, and ++alt++ scales from it. See [Rect tool](../modelling/transform.md#rect-tool)
- Two fields by the **Rect** tool's rect in topology editing show the size of the selection, and scale it to the size you type, around the **Pivot Anchor**. See [Rect tool](../modelling/transform.md#rect-tool)
- **Material Palettes**: assets that hold sets of materials, and a window to switch between them, see their materials as tiles or on 3D shapes, inspect one live with a light you can turn, and give it to the selected faces or objects. See [Material Palettes](../modelling/material-palettes.md)
- **Vertex Path**, beside **Connect**: joins the selected vertices in the order you clicked them, cutting straight across the faces between them, with a path for each separate piece of mesh. Used again on vertices already joined, it closes the path. See [Vertex Path](../modelling/editing-tools.md#vertex-path)
- **Target Merge**, beside **Merge**: drag a vertex onto another vertex of the same mesh in the Scene view to merge it there, or drag a selected vertex to merge the whole vertex selection into the target. See [Target Merge](../modelling/editing-tools.md#target-merge)
- The **Topology** tab has one **Dissolve** button in place of three. It follows the component mode and reads **Dissolve Vertices**, **Dissolve Edges** or **Dissolve Faces**. See [Modify](../modelling/editing-tools.md#modify)
- **Connect** on many vertices is much faster: selecting every vertex of a dense mesh no longer stalls the editor, and connecting them takes one rebuild of the mesh instead of one per new edge
- Knife: cuts next to a corner, or across very small faces, no longer leave a face uncut; a cut beside a hole of a face keeps the hole instead of filling it; and a hard edge the cut crosses stays hard on both sides of it
- Knife: two points in a row can be on any two faces, and every visible face between them is cut. Between vertices that share no face, only the faces at the two ends were cut, or none ("no visible faces were cut") when the click landed on another face of the vertex. This includes a vertex the edge of the face runs past without being joined to it: the cut now joins them there. See [Knife](../modelling/editing-tools.md#knife)
- **Normalize**, **U** and **V** fit each selected UV island to 0–1 on its own with **Individual Islands** on, in the **Normalize** card. See [Layout tools](../modelling/uvs.md#layout-tools)
- The **Snapping** toolbar, in the Scene view and the UV View, has an arrow button that shows every snapping option as a toggle, to turn the snap modes on and off without opening the options. See [Snapping](../modelling/transform.md#snapping)
- Dropping a texture that already has a material on the selected faces, or on a material palette, asks whether to use that material or make a new one instead of always making one. **Texture Drop Save In**, in the Modelling Settings (**Misc**), sets where new ones go: the texture's folder or the nearest `Materials` folder. See [Materials](../modelling/editing-tools.md#materials)
- The highlight of the vertex, edge or face under the cursor shows only while the cursor is over the Scene view. With the cursor on another window or application it stayed on, following the cursor along the view's border, and kept the view picking and repainting
- Duplicating or pasting a prefab instance in the scene, or placing another one, keeps the `.emesh` source of its prefab. With the source in the `<SceneName>_Meshes` folder, the copy used to take the mesh data in as an override and lose the source. See [Scene Meshes](../modelling/settings.md#scene-meshes)
- ++ctrl+z++ removes a duplicated or pasted Editable Mesh in one step, and redo brings it back. With its data in the `<SceneName>_Meshes` folder, or after editing a duplicate, undo got stuck on "Make Editable Mesh Unique" and redo was lost; undoing a change of the source `.emesh` got stuck the same way
- The **Modelling Tools** menu (right-click in the Scene View or the UV View) shows each tool's icon beside its name, the same one it has in the Modelling panel and toolbars. See [Modelling Tools search](../modelling/editing-tools.md#modelling-tools-search)
- With **Show Object Pivot** off, moving or rotating an object's pivot shows it for a moment, fading out, so you see where it went. See [Object pivot](../modelling/transform.md#object-pivot)
- **Use snapping outside Edit Mode**: objects dragged with the **Move** tool hold on to the snap target while you drag, instead of jumping to it when you release the mouse, and no longer snap to their own colliders, spline knots and rulers. See [Snapping](../modelling/transform.md#snapping)
- **Separate** (and **Extract** on a Smart Surface) leaves the new object only the materials its faces use, instead of every material of the original. See [Combining and splitting objects](../modelling/editable-meshes.md#combining-and-splitting-objects)
- Redoing **Separate** takes the faces out of the original again. It brought the new object back and left the faces in the original too
- **Separate** on several selected objects leaves every new object selected, instead of only the last one
- **Join Surfaces** keeps the materials where the Smart Surfaces overlap. A piece made with **Extract** or **Separate** and joined back lost its materials, or got back the old ones if you had changed them, and the area two surfaces with the same material share took the first one. See [Splitting and joining surfaces](../modelling/smart-surfaces.md#splitting-and-joining-surfaces)
- **Delete Unused Materials** is also in the **Materials** section, below **Add Material**. See [Materials](../modelling/editing-tools.md#materials)
- The **Materials** section lists the material slots with a large picture of each material on a sphere, the slot's number and the material's field under it, and the slot's buttons beside it. Drop a material on the picture to put it in the slot. **Assign** is now **Apply**. See [Materials](../modelling/editing-tools.md#materials)
- The **Materials** section is in the **UV** tab too, after **Modify**. See [Materials](../modelling/editing-tools.md#materials)
- **Extrude** follows **Preserve UVs**: on a mesh with manual UVs, each side face of an extrusion continues the texture of the face beside it, at the same scale and without a seam, and the extruded faces keep theirs, also while you drag a handle with ++shift++. The side faces used to stretch the UVs of their corners. See [Transform Options](../modelling/transform.md#transform-options)
- **Extrude**: the side faces of an extrusion take the material of the face that stays across their edge, so pulling up the top of a crate raises walls like the crate's. They used to take the material of whichever face touching that edge came first in the mesh, often the extruded face. On an open border they take the extruded face's material. See [Extrude](../modelling/editing-tools.md#extrude)

### :wtk-splines: Splines

- **World Space** in the :wtk-selected-knots: **Selected Knots** panel shows and sets the knots' **Position** and **Rotation** in world coordinates instead of relative to their Spline Container. See [Selected Knots panel](../splines/spline-container.md#selected-knots-panel)
- ++shift+v++ turns snapping on or off in the middle of a spline, and holding ++v++ snaps the new knots while snapping is off. See [Where new knots land](../splines/spline-container.md#where-new-knots-land)

### :lucide-ruler: Rulers

- Snapping takes rulers as mesh geometry while **Ruler** is on: lines, circles and arcs are edges, their ends, centers and crossings vertices and the middles of lines and arcs edge centers, so **Vertex** (and ++v++), **Edge**, **Edge Center** and **Projected Edge** work with them, in Modelling and spline snapping. See [Snapping](../modelling/transform.md#snapping)
- **Projected Edge** onto rulers: a line projects like an edge, a circle or an arc onto its whole circle, landing on the part of the curve under the cursor; **Individual Origins** and **Projection Offset** apply. See [Projected snaps](../modelling/transform.md#projected-snaps)
- **Offset**, in the **Ruler Groups** list (**Line Offset** in the component), draws a group's finite lines some pixels away from the points they measure, with ticks that reach back to them. New groups start at 20; the groups you already have stay at 0. See [Measurements](../more/rulers.md#measurements)
- Rulers have a black outline, so they stand out from edges and other lines
- :wtk-ruler-show: **Show Rulers** shows a ruler with an eye; the **Edit Rulers** tool in Unity's Tools overlay keeps the plain ruler. See [Ruler Tools](../more/rulers.md#ruler-tools)
- While **Line Ruler**, **Circle Ruler** or **Arc Ruler** is on, its icon follows the cursor in the Scene view. See [Drawing rulers](../more/rulers.md#drawing-rulers)
- ++shift+v++ turns snapping on or off in the middle of a ruler, and holding ++v++ snaps its points while snapping is off; the point under the cursor follows right away. See [Drawing rulers](../more/rulers.md#drawing-rulers)
- **Infinite** lines reach the border of the view from every angle; in perspective they could end before it
- Circles and arcs of a **Dashed** group show their dashes at every size; small ones looked solid

### :lucide-bug: Bug fixes

- **Preserve UVs** keeps the texture in place on every face of a crate-like mesh, whose faces each use the whole texture: faces that only shared a UV at a corner, or along an edge where the texture is mirrored, were kept together, so moving that corner stretched the texture on one of them. Faces stay joined only where their UVs continue from one to the other. See [Transform Options](../modelling/transform.md#transform-options)
- **Extrude** with **Shell** keeps the texture: the flipped faces left at the base had their UVs on the wrong corners, and the new caps had none. The base faces now keep their texture and the caps take the texture, shading and UV links of the faces they were extruded from. See [Extrude](../modelling/editing-tools.md#extrude)
- **Inset** keeps the material of the inset face on the ring of faces it adds: each ring face took the material of whichever face touching its edge came first in the mesh, often the neighbouring face outside the inset. See [Inset](../modelling/editing-tools.md#inset)
- ++esc++, ++enter++ and the snapping keys sometimes did nothing while drawing a ruler or a spline: the overlay button that started the tool, or one clicked while drawing, kept the keyboard and took the keys. Drawing takes the keys back when it starts and whenever the cursor is over the Scene view. See [Drawing rulers](../more/rulers.md#drawing-rulers)

## :lucide-tag: v0.0.7

!!! warning "Upgrading from v0.0.6"
    - Road layers have **Is Lane** and **Is Border**, which used to be set on the profile. Layers saved before take them from their profile when their rules or road are opened or edited; save the Road Rules (and scenes with roads that have their own layers) to keep them there. Scripts reading `RoadProfile.IsLane` / `IsBorder` get the old profile values (now obsolete): read `RoadLayer.IsLane` / `IsBorder`. See [Layers](../roads/profiles-and-layers.md#layers).
    - A **centred** layer group now puts the middle of its lane layers on the road's spline, with the layers beside them extending outwards. Roads whose borders differ on each side (a sidewalk wider on one side, by the rules or by a Layer Override) move sideways at their next rebuild so that their lanes are centred on the spline. See [Layer Groups](../roads/profiles-and-layers.md#layer-groups).
    - **Stairs** rebuilt from their parameters (any edit of their settings or spline, or **Force Rebake**) lay their steps out anew: a segment between knots at the same height becomes a landing without steps, and every step of a flight gets the same height. Stairs with a single straight flight keep their shape. See [Spline Stair](../modelling/primitives.md#spline-stair).
    - **Lofts** with a rail that doesn't reach every profile take a new shape at their next rebuild: the rail steers only the profiles it reaches, and past them the surface keeps its own shape instead of bending towards the rail's end. Lofts whose rails reach every profile don't change. See [Loft](../modelling/loft.md#shape).
    - **Lofts** of open profiles made from now on face the side given by their profile order, which can be the other side from before. That includes lofts made by scripts with `wtk_modelling_create_loft`: pass `"facing": "ConvexSide"` for the old side. Lofts saved with v0.0.6 keep facing the way they did. See [Loft](../modelling/loft.md#surface).
    - The **VertexColorLit** shaders (with **Emissive** and **Transparent**) are listed under **WorldToolkit/** in the shader menu instead of **Shader Graphs/**. Materials keep their shader; scripts that find one by name with `Shader.Find` need its new name, such as `WorldToolkit/VertexColorLit`.

### :wtk-modelling: Modelling (Editable Mesh)

- **Stairs** turn a spline segment between two knots at the same height into a landing: one flat face, with no steps
- **Stairs Step Mode** **Height** builds steps of a set height (0.18 m for new stairs), stretched or squeezed so each flight fits its rise; **Count** shares the steps among the flights by their rise
- The Editable Primitive inspector shows the height the stairs' steps got, and with **Height** how many steps it made
- Stairs risers face the right way when the spline is drawn from the top down
- Copies of a vertex or edge on the same spot (split corners, the corner of an object resting on another, a long edge over shorter ones at a T-junction) are told apart by the face under the cursor: hovering the spot from inside a face picks the one that belongs to it, for the highlight and the click alike, also across selected objects. See [Selection](../modelling/selection.md#selecting)
- **Preselection Glow**: the highlighted vertex or edge glows into the faces it belongs to, so a split copy glows on its own face and a shared one on all of them. Its color and size are in the Modelling Settings. See [Preselection Glow](../modelling/settings.md#preselection-glow)
- Snapping tells copies of a vertex or edge on the same spot apart by the face under the cursor too, in every tool that snaps (Move, Knife, creation, pivot): it takes the one of the face being pointed at, and the faces of the vertex or edge it snaps to glow like a highlighted one's. See [Snapping](../modelling/transform.md#snapping)
- Knife: after the first point, ++shift++ locks the cut's direction to steps of **Angle Step** (45° by default) from **Angle Reference** (**Surface**, **Screen** or **Edge**), set in the **Knife Options** overlay. The point slides along the locked line, taking a vertex near it or the spot where it crosses an edge. Before the first point ++shift++ is still the loop cut. See [Knife](../modelling/editing-tools.md#knife)
- Loose edges a Knife cut leaves inside a face can be reconnected: a later cut can start or end on their inner vertex, and **Connect** joins that vertex to a corner of the face or to another one inside it. When the edges inside the face then run from one side of it to another, the face splits along them. Other operations that rebuild the mesh (duplicate, delete, another cut) keep these edges embedded in their face instead of leaving them loose outside it. See [Knife](../modelling/editing-tools.md#knife) and [Connect options](../modelling/editing-tools.md#connect-options)
- Edges a Knife cut leaves inside a face, and their inner vertex, belong to that face instead of counting as loose: they take the usual edge and vertex colors without the loose cross, the **Loose** selection filter and **Delete Loose** leave them alone, and **Mesh Stats** counts them in a new **Malformed** row. See [Mesh Stats](../modelling/settings.md)
- **Vertex Hitbox** and **Edge Hitbox** in the Modelling Settings (**Misc**): how far from the cursor a vertex or an edge is highlighted and selected, the same distance for both. See [Misc](../modelling/settings.md#misc)
- ++m++ in the Scene view enters **WTK: Editable Mesh** when an editable mesh is selected, in the component mode used last; without one it does nothing, and while a Particle System is selected it's left to Unity's particle playback. The key can be changed in **Edit > Shortcuts**, under **World Toolkit**. See [Editing in the Scene view](../modelling/index.md#editing-in-the-scene-view)
- Drag a texture from the Project window onto the selected faces in face mode to give them a new material with that texture: it's saved next to the texture, made with the **Texture Drop Shader** of the Modelling Settings (**Misc**; the render pipeline's default shader when empty), and the Scene view previews it with *Assign new material with (texture) to selection* by the cursor, like a dragged material. See [Materials](../modelling/editing-tools.md#materials)
- **Editable Mesh Modifiers** (**Add Component > World Toolkit > Modelling > Editable Mesh Modifiers**): a non-destructive stack of modifiers on an editable mesh, applied from top to bottom, each to the faces its filters pick (a **Normal Direction** filter takes the faces that face within an angle range of a direction). The **Shell** modifier moves the faces along their normals or along one direction, with rims along their open borders, and can keep the original faces flipped to close a volume. The result is what renders and collides while the mesh keeps its own faces to edit; **Apply** makes the result the mesh's own faces. See [Modifiers](../modelling/editable-meshes.md#modifiers)
- **Sprout Vertices**: hold ++shift++ while you drag the Move, Rotate or Scale handle of selected vertices, and each vertex sprouts a copy that the handle moves, joined into the mesh wherever it lands, live as you drag. Inside a face it splits the face around it, on an edge it splits the edge, and past the border it takes the border along (copies of neighbouring border vertices are joined by quads, like an extruded edge). New corners take the shading, UVs and colors of the face around them; a copy that lands nowhere is dropped
- **Dissolve Vertices** never deletes an edge: an edge running through a dissolved vertex carries on to the next kept vertex, so a whole vertex loop dissolves cleanly. A vertex that could only go by taking an edge with it stays selected, and a notification says how many stayed. ++shift+delete++ on vertices runs **Dissolve Vertices**; ++delete++ still merges the faces around each vertex
- **Preserve UVs** (Topology tab, **Transform Options**, on by default): components you move, rotate, scale or slide on a mesh with manual UVs glide over the texture, which stays in place on the faces around them. See [Transform Options](../modelling/transform.md#transform-options)
- Bevel **Auto Smooth** and **Auto Smooth Angle**: the faces a bevel creates turn smooth, and the edges they touch stay hard from that angle up. See [Bevel](../modelling/editing-tools.md#bevel)
- Knife **Force Snap Vertex** and **Force Snap Edge** snap cut points to the vertices and edges under the cursor whether or not Snapping is on. Points on edges step by their own **Edge Step**; the former **Step**, now **Loop Step**, steps the ++shift++ loop cut. A point placed off the mesh stays pinned to the screen while you orbit, until the next click on the mesh. See [Knife](../modelling/editing-tools.md#knife)
- **Create from Center** (**Create Mesh Options**) for circles, custom polygons, cylinders, cones, spheres and tori: the first point is the center and the drag sets the radius. Cylinders, cones, spheres and tori get a **Pivot** (**Base** or **Center**): the ones drawn from the center start with **Center**, existing ones keep **Base**. See [Creation options](../modelling/primitives.md#creation-options) and [Editable Primitives](../modelling/editable-meshes.md#editable-primitives)
- **Pivot Position** and **Pivot Rotation** are dropdowns in the Scene view's **Tool Settings**, in place of Unity's **Center**/**Pivot** and **Global**/**Local**, and left the Modelling Edit toolbar. Unity's ++z++ and ++x++ cycle them (the toolkit's own pivot cycling shortcuts are gone), and Unity 7 adds **Grid** to **Pivot Rotation**. See [Pivot and orientation](../modelling/transform.md#pivot-and-orientation)
- ++f++ pressed again while the view is still on the selected components frames the handle up close; the next press frames the selection again. See [Keyboard shortcuts](../modelling/selection.md#keyboard-shortcuts)
- Box selection shows what the box takes as selected while you drag, with ++shift++ or ++ctrl++ applied; the selection changes when you let go, and a box that changes nothing leaves no undo step. The UV View, knots, road points and rulers do the same. See [Selecting](../modelling/selection.md#selecting)
- The **Paint** and **Proportional Transform** buttons of the Modelling Edit toolbar have an arrow that opens their options. While painting, hold ++ctrl++ to pick the color under the brush, ++esc++ leaves Paint, and **Hide Overlays** (on by default) shows the mesh as it renders. See [Vertex colors](../modelling/editing-tools.md#vertex-colors)
- **Numeric Transform** is one panel shared by the Topology and UV tabs: fields for the active Move, Rotate or Scale tool and a button named after it. In the UV tab, **Scale Selection** scales U and V separately. See [Numeric Transform](../modelling/transform.md#numeric-transform)
- While a material is dragged over the selected faces, the Scene view shows them with it and *Assign (material) to selection* by the cursor. See [Materials](../modelling/editing-tools.md#materials)
- The Editable Mesh inspector edits every selected mesh: **Auto Smooth**, **Auto UV**, **Auto UV Mode**, **Auto UV Scale** and **Auto Bake Lightmap UVs** apply to all of them, and a value they don't share shows a dash. See [The inspector](../modelling/editable-meshes.md#the-inspector)
- **Auto UV Scale**: a U and V multiplier for an editable mesh's automatic UVs. See [UV options](../modelling/editable-meshes.md#uv-options)
- **Merge Meshes** is in the **EditableMesh** menu when you right-click the Scene view with two or more editable meshes selected, and in the component's menu in the Inspector. See [Combining and splitting objects](../modelling/editable-meshes.md#combining-and-splitting-objects)
- With **Auto Bake Lightmap UVs** on, moving, rotating or scaling components no longer unwraps the lightmap UVs when you let go: they bake once edits settle, as for lofts
- **Select Overlapping** (**Cleanup**, **Overlapping Faces** card) selects faces lying on another face of the same mesh and facing the same way, leaving one face of each stack, so deleting the selection keeps a single face. **Overlap Distance** and **Min Coverage** set how close they must be. See [Cleanup](../modelling/editing-tools.md#cleanup)
- **Reveal All Components** (Topology tab, **Visibility**) shows every hidden vertex, edge and face of the selected meshes at once. See [Hiding components and objects](../modelling/selection.md#hiding-components-and-objects)
- **Surface Cut** moved to a **Boolean (Destructive)** card at the end of the Topology tab's **Modify** section. See [Boolean (Destructive)](../modelling/editing-tools.md#boolean-destructive)
- Components of the other modes show in every component mode: vertices in edge and face modes in the **Inactive Vertices** color, and face centers in vertex and edge modes in **Inactive Faces**. A new **Backfaced Faces** color fills the faces turned away from the camera in face mode. See [Components Colors](../modelling/settings.md#components-colors)
- **Edge Draw Mode** has **Edges - Topology** and **Edges - UV**, so mesh edges can be solid in one and dashed in the other. See [Components Visibility](../modelling/settings.md#components-visibility)
- **Wireframe Opacity in Splines** (Modelling Settings, 0.3 by default) fades the wireframes of the selected objects while you edit splines, so a road's mesh stays in the background
- Faster on large meshes: a selection change (from about 50 ms to under 3 ms on a 40,000-face mesh), **Select All** and other big selections, the result previews of the Knife and other tools (about seven times faster), clicks on meshes stored in `.emesh` files, and transforms and UV drags on meshes with thousands of manual UVs

### :lucide-layers: Loft

- Loft **Facing**: a surface of open profiles faces the side set by the direction of its first profile and the order of its profiles (**Profile Order**), so reshaping it never turns it over and **Reverse Order** does. Lofts made before keep the old rule, now called **Convex Side**
- Lofts rebuild much faster: with **Auto Bake Lightmap UVs** on, the lightmap UVs no longer bake at every change but once edits settle, as a cancellable task in **Background Tasks** (meshes over 20,000 faces when the scene is saved). A 66,000-face loft rebuilds in half a second instead of over a minute. See [Editable Meshes](../modelling/editable-meshes.md#uv-options)
- A loft change that would build over about 400,000 vertices waits two seconds as a task in **Background Tasks**; **Cancel** keeps the loft as it was. **Max Edge Length** and **Max Deviation** apply once typed in, not at every keystroke. See [Editing a loft](../modelling/loft.md#editing-a-loft)
- Loft **Spline from Sides**: click a side of a loft between two profiles to make a spline along it (++shift++-click to take several; segments that meet make one spline), with a knot on each profile and Bezier tangents that follow the side exactly. With **Add as Rail** the splines become the loft's rails. See [Shape](../modelling/loft.md#shape)
- Loft **Rail Pacing**: **Surface**, a new loft's default, walks the rails at the pace the surface has, so a rail drawn along the surface leaves it as it is; **Even** is how lofts made before walk them, and they keep it
- A loft **Rail** can end short of the outer profiles: it steers only the profiles it reaches, and past them the surface carries on smoothly. A rail that reaches fewer than two profiles is left out
- A loft end set to **Tangent** can carry on from the side of another loft: a loft that has the end's profile as a rail along one of its sides. Two lofts meet in an L without a crease. See [Joining a loft to the side of another](../modelling/loft.md#joining-a-loft-to-the-side-of-another)
- A loft end set to **Tangent** has **Match Grid**: the loft's columns land on the neighbour's vertices along the shared spline, so the two meshes meet vertex to vertex. See [Ends](../modelling/loft.md#ends)
- A loft end set to **Tangent** has **Match Normals**: the seam takes the neighbour's shading and blends back into the loft's own over a share of its first span, so no line shows in the light along it. See [Joining lofts without a crease](../modelling/loft.md#joining-lofts-without-a-crease)
- An end's **Cap** is disabled when the profile at that end is open
- With several lofts selected, the **Loft** tab edits them together: an option changed applies to all of them, a field shows **–** while they differ, and what each loft has of its own (profiles, rails, centerline, neighbours) is disabled. The Scene view shows the profiles, rails and seams of every selected loft. See [Several lofts at once](../modelling/loft.md#several-lofts-at-once)
- The options of a loft that's still being set up in the Loft tab (**Shape**, **Alignment**, **Tessellation**, **Surface**) can be changed again before **Create Loft**, and the new loft takes them
- Eyedropper buttons on the loft's rails, **Centerline**, profile **Spline** and **Point**, and an end's **Neighbour** pick them in the Scene view, in the Loft tab and the Inspector. **Neighbour** only offers the lofts that end can carry on from. The eyedropper on **Centerline** replaces **Pick Centerline**. See [Picking in the Scene view](../getting-started/world-toolkit-window.md#picking-in-the-scene-view)

### :wtk-uv-view: UV Editing

- UV editing has pivot modes of its own: **Origin** (**Center**, **Custom**, **Last**) and **Orient** (**Global**, **UV**, **Custom**, with **Custom Gizmo**), in the **UV** tab, the pivot overlays and **Tool Settings**, which ++z++ and ++x++ follow. The Scene view's pivot, UV tile and handles are one: the tile keeps the shape of the texture on the selected faces, the handles move the UVs with it, and with **Orient** **UV** they follow its edges. **Pivot Alignment On Tile** sets where the pivot sits on the tile. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- **Individual Origins** for UVs: each selected island gets its own tile and pivot, **Rotate** and **Scale** turn and scale each island around its own, and **Align UVs To 3D** lines up each island on its own. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- While you drag UV vertices or edges with the handles in the Scene view, the UV tile stretches and skews with the texture on the faces as you drag, instead of moving as a whole and taking its new shape when you let go. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- The Scene view's UV tile follows UV View drags without slowing them down on large meshes
- The Scene view's UV tile sits on one of the texture's tiles and stays there, with **Origin** **Center** too: it follows every UV edit until the face it lies on leaves the selection or you press **Reset** in **Pivot Position** or **Pivot Rotation**. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- Setting a custom UV pivot by hand puts the UV tile on the texture tile under the pivot and sets **Pivot Alignment On Tile** to where the pivot is on that tile, so the pivot stays where you put it
- The **UV** tab has no **Auto Update Custom**: the custom pivot and **Custom Orient** always follow the UVs there. The asterisk that warns about **Individual Origins** with **Origin** **Custom** is now on the **Individual Origins** toggle
- **Align UVs To 3D**, **Align Elements**, **Normalize**, **Pack**, **Gridify**, **Paste World Scale** and **Match World Size** move the Scene view's UV tile to the tile they produced, and the pivot with it, so the tile shows what they did. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- **Texture Grid**, in the **UV** tab's **Pivot Position** card and the Scene view's **Pivot Position** overlay, draws the texture's tiles over the selected faces. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view)
- **Path U** and **Path V**: **Strip U** then **Normalize V** (**Strip V** then **Normalize U**) in one step, each group of faces that shares no edge with the others fitted to 0–1 across on its own. They sit with **Unfold**, **Strip U** and **Strip V** in a new **Unfolding** card of the **UV** tab. See [Layout tools](../modelling/uvs.md#layout-tools)
- **Strip U** and **Strip V** straighten strips with triangles or n-gons too, however they're triangulated (fans, an odd number of triangles): a single row of faces is laid out along its two long borders, each one a straight line, and a strip of several rows as a rectangle. See [Layout tools](../modelling/uvs.md#layout-tools)
- **Flip U** and **Flip V** moved from the **Align Elements** card to a **Flip** card of their own, below **Quick Rotate**, with **Unflip Islands** after them. **Straighten Islands** moved to the end of the **Quick Rotate** card, and **Match World Size** to the end of the **World Scale** card. See [The UV pivot in the Scene view](../modelling/uvs.md#the-uv-pivot-in-the-scene-view) and [Layout tools](../modelling/uvs.md#layout-tools)
- The UV View's **Texture** overlay: **Repeat Texture** shows the texture over the whole view, and a dropdown picks the main texture of any material on the selected meshes, or a **Custom Texture**. The view shows the texture the material's shader really uses. See [The UV View](../modelling/uvs.md#the-uv-view)
- **Align Elements** and **Align UVs To 3D** have **Auto Separate Islands** and **Move Connected Islands**. They're cards at the end of the **UV** tab's **Modify** section, with **Distribute Islands** before them. See [Aligning](../modelling/uvs.md#aligning)
- UV actions run from the **UV** tab, the command palette or ++enter++ no longer open the UV View unless **Auto Open UV View** is on

### :wtk-component-editable-primitive: Smart Surfaces

- **Smart Surfaces** (**GameObject > World Toolkit > Modelling > Smart Surface**): editable meshes whose faces join themselves from their points, as seen from above. **Border** points draw the outline and **Relief** points shape the surface; points are edited like vertices, and the faces follow as they move. See [Smart Surfaces](../modelling/smart-surfaces.md)
- The **Smart Surface** panel adds points (the faces each one would make show before the click), turns points into the other kind, hides faces to make holes, extracts or copies a patch into a new Smart Surface or an editable mesh (**To Mesh**), joins surfaces and types the selected points' position
- ++ctrl+d++ duplicates points; copies pulled out of the surface carry on the faces behind them, like an extrude. **Connect** keeps edges between points, and **Disconnect** lets them go
- Materials, vertex colors and UVs stay on the faces through every change of the points. **Quads** joins pairs of triangles into quads where they make a well-shaped one (**Quad Tolerance**)

### :wtk-roads: Roads

- **Show Width Controls** (Roads panel, under **Show Lane Controls**): a width handle on each layer of the selected roads in the Scene view; drag it, or click it to type the layer's width in metres or its **Width Multiplier**. On a road with rules it changes the layer's width override, offering to turn it on first. See [Layer widths in the Scene view](../roads/creating-roads.md#layer-widths-in-the-scene-view)
- **Show Spline Range Controls**: the spline ranges of the selected roads' groups, layers and sub layers in the Scene view. Drag an end along the road (it keeps its anchor and units), click it to type its value, right-click a range to flip or remove it, and the road to add ranges or mute layers. See [Editing spline ranges in the Scene view](../roads/profiles-and-layers.md#editing-spline-ranges-in-the-scene-view)
- **Layer Overrides** has **Override Spline Ranges** for each layer and each of its sub layers, and the new **Group Overrides** for each group: a road that follows rules can have its own spline ranges. See [Road settings](../roads/creating-roads.md#road-settings)
- The Road Outliner's **Overrides** column counts spline range overrides too
- Range and width handles are small cubes; a selected handle lights up the range or layer line it changes and fades the others; its settings show in the **Spline Range** or **Layer Width** overlay (bottom right by default), and ++f++ frames it
- Right-click a range or width handle and choose **Remove Override** to follow the rules again
- Range ends sit exactly where the ranges start and end (they used to drift up to half a metre along roads whose spline speeds up and slows down), and the selected end's fields set the range type, the anchor (Start, End or Knot), the knot and Units or Percent, keeping the end in place
- Width handles of layers left of a centred road's middle sit on their left edge; each group's handles sit one step further along the road than the previous group's; while dragging, the handles stay put along the road until the mouse is released
- Ranges of different elements drawn over the same stretch move apart sideways instead of covering each other
- The lane and width controls cross the road under the middle of the view (also when looking towards the horizon) and glide along it with the camera instead of jumping between points
- A click on a range or width handle a few pixels off its centre no longer falls through and deselects the road
- Faster: dragging a spline range no longer resolves the junctions again at every step, and roads rebuild faster (about twice as fast in a test crossing) since ranges in percent no longer measure the whole road each time
- **Is Lane** and **Is Border** are set on each layer instead of on its profile, so one profile serves lane and non-lane layers. See [Layers](../roads/profiles-and-layers.md#layers)
- A centred group centres its lane layers on the spline; the layers beside them extend outwards, so borders of different widths on each side no longer shift the lanes. See [Layer Groups](../roads/profiles-and-layers.md#layer-groups)
- Single lanes can be limited to **Spline Ranges** in a road's **Lane Overrides** (also on roads without rules) and in the Scene view; outside them the lane's place stays empty. See [Lanes](../roads/profiles-and-layers.md#lanes)
- **Embed Rules Into Component** on the road component's context menu: the road takes its rules' layers and settings with its overrides built in and lets the rules go, building the same mesh. See [How roads use rules](../roads/creating-roads.md#how-roads-use-rules)
- The **Spline Range** and **Layer Width** overlays list what the selected handle belongs to (Road, Group, Layer, Sublayer, Lane, Range) as read-only lines, and the Spline Range overlay picks the range's **Anchor**
- **Show Mesh Wireframe** (Roads panel, under **Points**) hides the Editable Mesh wireframe of selected roads and junctions when off
- **Add Anchored Connection** is no longer on the road component's context menu: add a Road Anchor Connection component, or drag a road end onto another road's edge
- Junctions rebuild about twice as fast, and roads a fifth faster, in scenes with many junctions: a junction looks for its neighbours along its roads with one search of the scene per rebuild, and what is recorded for Undo after each rebuild no longer reads the whole Road Rules asset again while it hasn't changed. The meshes come out the same
- **Road Access Connection**: connects a road end to another road without a junction, through its borders with kerb returns (**Edge**), or carrying on lanes that end or start (**Lanes**). Drop a road end on another road's edge (a dialog offers **Anchor**, **Access** or **Cancel**) or on a row of lane tips. See [Access Connections](../roads/access-connections.md)
- Connected road ends (anchored and access) take the receiving road's normals along the seam, and their world-space UVs stay put, so the two meshes meet without a line in the light
- Moving a connected road's object as a whole (or a parent of it) removes its anchored and access connections, in the same Undo step; moving both roads together keeps them. See [Connecting a road in the Scene view](../roads/access-connections.md#connecting-a-road-in-the-scene-view)
- Groups and layers can be **Muted**: they keep their place across the road and build nothing. Right-click a road in the Scene view and choose **Mute Layers...**, or set it in the rules or in a road's overrides. See [Layers](../roads/profiles-and-layers.md#layers)
- **Add Spline Range Here** (right-click a road with **Show Spline Range Controls** on) opens the **Add Spline Ranges** panel: one range for several groups, layers, sub layers and lanes at once, added to their ranges or replacing them, previewed along each. See [Editing spline ranges in the Scene view](../roads/profiles-and-layers.md#editing-spline-ranges-in-the-scene-view)
- ++shift++-click selects several width handles or spline range ends; dragging one moves them all, and the **Layer Width** and **Spline Range** overlays edit them together
- Drawing a road: a click anywhere on a junction's surface joins it (its outline shows), and a road drawn on through a junction is connected to it. New junctions and anchored connections are only offered while the Scene view looks down at least 45°, and a knot dropped on a road asks before making a junction there. See [Connecting while drawing](../roads/creating-roads.md#connecting-while-drawing)
- On a road that follows rules, the Scene view lane controls (**+**/**-** and the direction arrows) offer to override the lane instead of changing the rules for every road
- New roads and junctions put their component right below the Transform, so the Hierarchy shows their icon
- Roads with many layers and spline ranges build their strips in about half the time

### :wtk-splines: Splines

- With the **Center** handle position, selected Spline Containers are moved, rotated and scaled about the average of their knots instead of their objects' pivots. See [Moving whole splines](../splines/spline-container.md#moving-whole-splines)
- New splines, roads, stamp outlines and building footprints are drawn with :wtk-new-splines: **Create Splines** on the Splines Edit toolbar, in place of ++shift++-click. Creation stays on for the next spline; ++esc++ with nothing being drawn turns it off, and ++enter++ finishes a spline like a right-click. The **New Splines** panel only shows while creation is on. See [Drawing splines](../splines/spline-container.md#drawing-splines)
- The selected objects' splines, and their children's, are always drawn, even outside spline editing. **Always Show Splines** is now **Always Show All Splines**, also in the Spline Settings
- **Show Splines Toolbar Outside Context** keeps the Splines Edit toolbar in the Scene view outside spline editing. See [Splines Edit toolbar](../splines/index.md#splines-edit-toolbar)
- ++n++ in the Scene view enters spline editing (**WTK: Splines**) whatever is selected (except a Particle System, whose playback keeps ++n++), as picking it in Unity's tool context menu does. The key can be changed in **Edit > Shortcuts**, under **World Toolkit**. See [Where to edit splines](../splines/index.md#where-to-edit-splines)
- The **Splines Edit toolbar**, on the right of the Scene view while you edit splines in any module, holds **Create Splines**, the module's **Edit Selected Only**, **Always Show All Splines** and **Show Knot Indexes**. Each module's editing section also shows **Always Show All Splines** under its **Edit Selected Only**. See [Splines Edit toolbar](../splines/index.md#splines-edit-toolbar)
- Knots are flat icons whose shape tells their type, and small arrows along the splines show which way they run. Selected knots, and the one under the pointer, show their right, up and forward axes (**Knot Axis Length** in the Spline Settings). Link groups are a flat cross, and open end knots take the **Endpoint Knot** color. **Use Tangent Mode Knot Shapes** is gone: knots always show their type. See [Editing knots](../splines/spline-container.md#editing-knots)
- The handle rotation dropdown in the Scene view's **Tool Settings** picks what knot handles line up with: **Global**, **Object** (the Spline Container), **First Knot**, the **Average** of the selected knots, or **Grid** in Unity 7. Unity's ++x++ cycles them. See [Editing knots](../splines/spline-container.md#editing-knots)
- **Rotate** and **Scale** work on selected Bezier handles, turning and scaling several as a group. See [Editing knots](../splines/spline-container.md#editing-knots)
- Segments of a spline can be selected: while a spline is edited, a click on its line selects the segment under the cursor (++shift++ adds, ++ctrl++ removes, ++ctrl+a++ takes them all). Move, Rotate and Scale move a selected segment with its end knots, and **Extract** in the knot menu moves each run of selected segments into a copy of the spline's object, keeping its links
- ++ctrl+d++ duplicates the selected knots in place, along their paths. **Orient Pivot to Selection**, in the knot menu, turns a Spline Container to its selected knots without moving them. An **[R]** button resets the **Rotation** of the selected knots in the **Selected Knots** panel
- With **Edit Selected Only**, a click on another spline's line selects it (++shift++ adds it), also with nothing selected. While you edit the selected objects, a click on empty space deselects them when nothing else is selected
- A selected link group shows the tangents of its own knots only, and not the other knots of the splines it links
- **Debug Thickness Data Name** and **Debug Color Data Name** pick a path data entry from a dropdown; **Debug Samples Per Segment** only shows with **Override Debug Sampling**. See [Paths and path data](../splines/spline-container.md#paths-and-path-data)
- Snapping while you edit splines in scenes with many editable meshes is much faster (about 135 ms down to 0.2 ms per pointer move on a 317-mesh map)

### :lucide-ruler: Rulers

- **Rulers**: construction lines (finite or **Infinite**), circles and arcs in the Scene view, to measure and line things up. The **Ruler Tools** overlay (on the Scene view's left toolbar) has **Show Rulers**, **Edit Rulers**, **Line**, **Circle**, **Arc** and **Ruler Groups**. Rulers are drawn like primitives (press and drag, or click and click), on the surface under the cursor or on a placement plane, with their size and angle shown as you go; ++shift++ turns a line in steps of 45°. See [Rulers](../more/rulers.md)
- Snapping has a **Ruler** mode, in Modelling and spline snapping: the ends, middles, centers and crossings of rulers, and anywhere along them. See [Snapping](../modelling/transform.md#snapping)
- **Edit Rulers** selects ruler points like vertices (click, ++shift++ / ++ctrl++, box), moves, turns and scales them with the transform handle, with snapping, and shows fields to type a line's length and angle, a curve's radius and an arc's turn. ++delete++, ++f++, ++ctrl+a++ and ++ctrl+d++ work on them, and ++esc++ with nothing selected leaves the tool. See [Editing rulers](../more/rulers.md#editing-rulers)
- Rulers belong to **Ruler Group** objects (tagged EditorOnly, so they stay out of builds), in the group's local space. The **Ruler Groups** list picks the group new rulers go to and sets each group's color, name, visibility, dashes and whether sizes and angles always show; open a group to type its rulers' measures, frame them or delete them. See [Ruler groups](../more/rulers.md#ruler-groups)

### :wtk-more: Editor & Tooling

- The World Toolkit window's collapsible sections remember whether they're open or closed, also after the editor restarts. See [Modules](../getting-started/world-toolkit-window.md#modules)
- Text in the Scene view (road names, Scene Labels, plane text) uses the editor's font and stays sharp at any angle and size, and every World Toolkit label in the Scene view has the same look. New Scene Labels start with the labels' size and background
- **WorldToolkit/SimpleLit**: the **VertexColorLit** shader without the vertex color tint, for meshes whose vertex colors shouldn't tint the surface

### :lucide-bug: Bug fixes

- Knife: a cut between two clicks right on the edges of a face skipped that face when each click landed on the neighbouring face across its edge (a band of faces cut with clicks on their shared edges left the middle face uncut)
- Knife: a cut from a point on an edge to a point off the mesh skipped the face it ran across from that edge, in a perspective view, and could add a stray vertex on the edge beside the point
- Knife: a point clicked on an edge shared by two faces cuts into the face the cut runs towards; which of the two was under the cursor (a pixel either side of the edge) no longer decides it, so the face was sometimes left uncut
- Knife: a cut that starts or ends off the mesh lands where the stroke is drawn in a perspective view: on faces seen at an angle it was shifted along their edges, showing up beside the drawn line
- Knife: the faces it cuts keep their texture where it was on meshes with manual UVs: the new vertices take the UV the face had at that point, where the texture used to smear into streaks
- **Backface Picking** applies to the highlight and the click in the Scene view: components on faces turned away from the camera (surfaces seen from behind) were highlighted and selected whatever it was set to, ignoring the **Backface** toggles of Components Visibility under **Respect Component Visibility**
- Vertices and edges are highlighted wherever a click selects them: the highlight used to miss them in spots between components, mostly on surfaces seen at an angle and along edges going away from the camera, while a click there still selected them. Where hitboxes overlap, the highlight now takes the vertex or edge nearest to the cursor, as a click does: at a corner it used to take another edge instead of the sides of the face under the cursor
- **Apply to Selected**, **Create Road Rules From Current Setup** and other copies of road rules keep junction-mouth spline ranges as they are: the copies used to lose their anchor, setback and length, which moved crossings and lane dividers
- Scene view handles and outlines drawn away from the world origin no longer wobble: thick lines turned jagged, dots moved or disappeared, a few pixels off at 1 km from the origin and tens of pixels at 20 km
- **Dissolve Edges** opened holes next to the dissolved edges: dissolving a spoke of a fan cap left a sliver and a hole, and dissolving every spoke collapsed the cap to a triangle
- Selecting components of a mesh stored in an `.emesh` file marked the scene as modified
- **Hide Selected**, **Hide Unselected** and revealing components logged *Failed setting triangles* errors
- Context Tips flickered between a tool's status and the tool's own text
- Toolbar buttons of the UV View and the Scene view showed the overlay's name instead of their own tooltip
- Roads: layers beside a spline range that starts or ends inside a spline segment parted from it along curves
- Roads: the lane guides of a newly created junction stayed drawn after it was deselected
- Roads: deleting a road that left a junction with a single road could stop the next road and junction rebuilds with an error
- Unity 7: the tool context menu of the Tools overlay stretched across the whole Scene view

## :lucide-tag: v0.0.6

!!! warning "Upgrading from v0.0.5"
    - **Terrain Stamp Targets** no longer keep a copy of their terrains as the base for the stamps: the base is now flat ground at one height, painted with one terrain layer, with no holes, details or trees. A target saved with v0.0.5 gets a base flat at the bottom of each terrain (the terrain object's height), painted with its first terrain layer, at the next rebuild. Set its **Base Height** and click **Apply Base**, and rebuild any relief you sculpted by hand with stamps. See [Setting up a Stamp Target](../terrain/stamps.md#setting-up-a-stamp-target).
    - **Building Blocks** whose knots aren't all on one plane get new lot heights, so their buildings regenerate when their scene opens.

### :wtk-terrain: Terrain

- Stamps apply over a flat base set on the target with **Base Height**, **Base Layer** and **Apply Base**, in place of **Capture Base** and **Restore Base**. Scenes with many terrains get much smaller, and a selected stamp target no longer slows the editor down
- **Building Block** and **Building Lots** masks, and the **Area Mask** height source, to level the terrain under a building block or under each of its lots. Two sample presets set it up. See [Level the ground under a building block](../terrain/height.md#level-the-ground-under-a-building-block)
- Progressive rebuilds can be canceled, from Unity's **Background Tasks** window or with **Cancel Rebuild** on the stamp target
- A stamp drawn with **Edit Terrain Stamps** rebuilds only what it covers, instead of the whole target

### :wtk-buildings: Buildings

- Building block lots follow the heights of the block's knots, instead of one plane fitted through them, so a block drawn across uneven ground follows it
- Lots are drawn flat at the height their building stands on
- **Lot Overlays** settings: **Draw Occluded** and **Occluded Opacity** for lot lines and their handles behind geometry. See [Buildings Settings](../buildings/settings.md#lot-overlays)
- Lot, floor, corner and row height handles say what they adjust when you hover them, and show their value while you drag

### :wtk-modelling: Modelling (Editable Mesh)

- **Individual Origins** and **Projection Offset** for the **Projected Edge** and **Projected Face** snaps. See [Projected snaps](../modelling/transform.md#projected-snaps)
- **Projected Face** lands on the face as it's drawn, also on faces that aren't flat, and only inside the face
- **Edge Draw Mode**: mesh edges, UV seams and border edges can be solid or dashed. See [Modelling Settings](../modelling/settings.md#components-visibility)
- **Apply to Selection** in **Vertex Color** colors whole meshes when Editable Mesh objects are selected outside the editing context
- Cycling the pivot origin (++z++) or orientation (++x++) briefly shows the new choice in the Scene view
- The **Object Pivot** overlay becomes a dropdown when docked in a toolbar
- The hover highlight treats other objects like a click does: objects you aren't editing no longer hide the component under the cursor

### :wtk-splines: Splines & Roads

- Deleting a road, a spline or a linked knot takes its knots out of their link groups in the same undo step. A **Spline Link** left with fewer than two knots is deleted, and a road junction left with a single road is removed. See [Deleting linked splines](../splines/link-groups.md#deleting-linked-splines)

### :wtk-more: Editor & Tooling

- **Scene Label** component: a line and a label that name an object in the Scene view. See [Scene Labels](../more/scene-labels.md)
- The Snapping and pivot dropdowns and the Modelling Edit and UV editor toolbar buttons fit vertical toolbars and are rounded like Unity's own toolbar buttons

### :lucide-bug: Bug fixes

- Unity 7: component and tool icons were blank in the Inspector, Hierarchy and Project windows, on the Modelling and Splines context buttons and on the module windows' buttons
- Unity 7: the Modelling box selection rectangle hid everything under it
- Terrain: a rebuild that stopped early left terrain tiles drawn at full detail, slowing the Scene view down on large terrains. Scenes saved that way are fixed when they open
- Terrain: deleting a stamp that covers the whole terrain could run the editor out of graphics memory while the terrains rebuilt
- Terrain: every stamp edit during a progressive rebuild left a failed item in **Background Tasks**
- Terrain: **Mesh** masks applied from a preset didn't pick up the mesh on the stamp's object again
- Modelling: snapping while dragging one arrow of the **Move** handle could move the selection along every axis, far from the world origin
- Modelling: right-clicking opened the **Modelling Tools** menu only about every other time, and after picking a tool from it, the hover highlight and some shortcuts could stop working until the next right-click
- Modelling: the hover highlight went blank for a moment after every operation
- Modelling: the hover highlight could stop working for the rest of the session
- Splines: deleting a road or spline object left **Missing Container** entries in its link group, and deleting a knot from a two-knot link left a link, and its junction, with a single knot

## :lucide-tag: v0.0.5

Released: Nov 18, 2026

### :wtk-splines: Splines

- WTK's own spline system with knots, paths, link groups, pivots and anchors
- Shape modes: Circle, Rectangle, Polygon/Star, Spiral
- Free-form drawing, inserting knots mid-path, extracting to knots, and editing only selected knots
- Selection pivot controls and float curves shown in the Scene View
- Linking more than two knots at once, and editing the handles of linked knots
- **Circularize** in the knot menu
- Importing SVG files as splines
- Drawing splines in orthographic side views, and a highlight of the part of the spline each selected knot shapes

### :wtk-roads: Roads & Junctions

- Mesh roads with a rules system, plus a graph editor for road profiles and per-span materials
- Lanes: overrides per lane, divisions based on direction, one-way anchors, lane guides
- Road roll, curve quality, maximum and minimum strip lengths
- Junctions: several intersection modes, distances per mouth, biased S transitions, auto-rounded corners
- Junction markings (box markings included), wear masks, border merge
- Junction heights: **Plane** and **Spline Blend**, and neighbouring junctions sharing the road between them
- City blocks: automatic discovery of block floors from the road network
- Road materials with normal and mask maps, and UV unfold for trim sheets
- Create roads and junctions from a selection
- **Road Outliner**: the roads of the open scenes in an editable table
- Width overrides for the rules' layers on each road, and lane overrides for new roads
- Road names in the Scene view, and a **Show Lane Controls** toggle

### :wtk-buildings: Buildings

- Procedural buildings made of floor rows, foundation rows and procedural rows
- Multiple independent row lists, curved walls, max piece count
- Building blocks: lots cut along the block's streets by **Lot Rules**, setbacks, an overall inset, chance rules
- Automatic mesh baking, snapshots, a piece pool, and corner post-processing
- 3D previews for rules and walls
- Sample kits: Villa and Dublin Georgian terrace

### :wtk-modelling: Modelling (Editable Mesh)

- Primitives: Cylinder (with inner radius), radial with angle ranges, Arch, Tube, and a Surface primitive built from a spline
- Primitives drawn in orthographic side views, and flat cylinders with a height of 0
- **Loft**: surfaces lofted through spline profiles
- Boolean stack, mesh deformation, several face fill types
- Shading: Smooth by Angle and flat faces
- Vertex paint that can target face corners
- Vertex and edge slide, rectangle transforms, X-Ray preview, a pivot toolbar
- Edge **Connect** with **Segments**, **Slide** and **Pinch**
- Tool search in the Scene View
- Mesh Decals in stroke and area modes
- Binary externalization of mesh data, with optional per-scene auto-externalize
- **EditableMesh Outliner**: every Editable Mesh of the open scenes and where its data is stored

### :wtk-uv-view: UV Editing

- 2D UV editor with snapping and a custom pivot
- Flip, rotate, Normalize U/V, align, join faces
- Island gridify and straighten, strip unwrapping, tile alignment grid
- Lightmap UV generation
- Exporting the UV layout to PNG or SVG

### :wtk-terrain: Terrain

- Stamps: height, smoothing, erosion, holes, trees and details
- Masks: noise, mesh, height/slope (with incidence-based alpha), blur
- Snapping terrain to splines, with baking
- Support for multiple terrains and a mute option on stamps

### :wtk-component-spline-spawner: Spawners

- Spline Spawner, Spline Array Spawner (slots, corners, lattice, prefab chance) and Spline Area Spawner

### :wtk-more: Editor & Tooling

- Module windows (Roads, Buildings, Terrain, More), all built in UI Toolkit with SVG icons
- Snapping and Object Pivot overlays
- Debounce controls for rebuilds in each module
- Settings catalog that loads its defaults from `WorldToolkit.settings.initial.json`
- About window
- `wtk_*` CLI and MCP commands available
- Scene View performance overlay
- **Scene View Modes**: Geometry Height colours the scene by its height
- Camera menu (hold ++space++): the opposite views **Bottom**, **Right** and **Back**, and axis views that open with the rotation locked
