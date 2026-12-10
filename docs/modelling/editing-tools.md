---
icon: wtk/modify-extrude
---

# Editing Tools

All editing tools live in the **Topology** tab of the Modelling panel. They act on the current [selection](selection.md).

Many of them also work with whole Editable Mesh objects selected, outside component editing: they then act on every visible component of the mesh. For example, **Extrude** and **Inset** use all the faces, **Bevel** all the edges, and **Fill**, **Grid Fill** and **Bridge** the open borders of the mesh. The shading buttons shade the whole mesh.

!!! tip "Quick tool search"
    **Right-click** in the Scene view (without dragging) while editing a mesh to open **Modelling Tools**, a searchable list of every tool. It shows your **Recent** and **Pinned** tools at the top. See [Modelling Tools search](#modelling-tools-search).

## :lucide-sliders-horizontal: Tools with options

These tools show an options panel in the Scene view. Adjust the options, check the preview, then press **Apply**, or **Cancel** to leave without changing anything. The **...** button next to each tool in the panel shows or hides its Scene view options.

### :wtk-modify-extrude: Extrude

Pulls the selected faces or edges out to create new geometry.

**Distance**
:   How far to extrude.

**Keep faces together**
:   Extrudes connected faces as one region. Turn it off to extrude each face separately.

**Follow normals average**
:   Moves the extruded geometry along the average direction of the faces.

**Shell**
:   Keeps the original faces, flipped, as an inner cap. Useful to give thickness to an open surface.

**Merge on Contact**
:   On by default. Stops the extrusion at the first surface of the same mesh it reaches and merges with it: the covered part of that surface is removed and the edges are welded, opening a passage. Useful for windows and doors through walls. When the extruded faces aren't parallel to that surface, such as an opening in a sloped wall pushed into an upright one, their corners carry on along the extrusion until they all reach it, so the passage opens along the surface. This happens only when they land entirely on one flat face; otherwise the extrusion stops where it first touches.

**Hard Edge Angle**
:   Edges created by the extrusion are marked hard (sharp shading) when the angle between their faces reaches this value. Flatter edges stay smooth.

!!! tip
    In edge or face mode, you can also extrude by holding ++shift++ when you start dragging a move, rotate or scale handle. See [Transform](transform.md).

When you extrude faces, each new side face takes the material of the face that stays across its edge, so pulling up the top of a box raises walls like the box's. Where no face stays across the edge (an open border, or a face extruded on its own next to another selected face), it takes the material of the face it was extruded from.

On a mesh with manual UVs and [Preserve UVs](transform.md#transform-options) on, the new side faces continue the texture of the faces beside them instead of stretching it, and the extruded faces keep theirs.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/smart-extrude.webp">
    <source src="../assets/videos/modelling/smart-extrude.mp4" type="video/mp4">
  </video>
  <figcaption>Drawing a rectangle on a wall with Shapes, then extruding it inwards to open a doorway.</figcaption>
</figure>

### :wtk-modify-inset: Inset

Creates a smaller copy of the selected faces inside them, for panels, windows and borders.

**Inset Mode**
:   **Region** insets the selection as one area. **Individual** insets each face on its own.

**Distance**
:   How far inward the new edges are.

**Auto Merge**
:   On by default. When the inset is deeper than a face or region is narrow, its new edges run into each other. With **Auto Merge**, corners that meet merge into one vertex where they meet and carry on together, so the inset never crosses or folds over itself; a larger distance keeps shrinking what is left until it closes up into a point or a line, where the border faces meet and no inset face is left. In **Region** mode, the inner vertices the new edges reach are carried along with them, and faces they sweep away entirely are removed. Faces where nothing meets get the usual inset, and so do faces with holes and regions too bent to lie roughly flat (faces turned more than about 25° from the region's average direction). Turn it off to keep every new edge at the full distance, even where they cross.

### :wtk-modify-bevel: Bevel

Rounds or cuts the selected edges or vertices.

**Distance**
:   The width of the bevel.

**Segments**
:   How many faces make up the bevel. Use 1 for a flat cut, more for a rounded edge.

**Profile** and **Profile Shape**
:   The curvature of the bevel.

**Junctions**
:   How corners where several beveled edges meet are filled: with segmented faces (**Segmented**) or with a single polygon (**Ngon**).

**Auto Smooth**
:   Off by default. Shades the faces the bevel creates smooth and marks each edge they touch, including the borders with the old faces, hard (sharp shading) when the angle between its faces reaches **Auto Smooth Angle**. Flatter edges stay smooth, so a rounded bevel with enough segments shades as one curve. Without it, the new faces keep the flat or smooth shading of the faces they came from. The rest of the mesh keeps its shading either way.

**Auto Smooth Angle**
:   The angle, from 0 to 180 degrees, at which the edges of the new faces become hard. 30 by default.

### :wtk-modify-bridge: Bridge

Connects two selected face groups, edge chains or edge loops with new faces. Handy for joining two parts of a mesh or closing a gap between them.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/merge-and-bridge.webp">
    <source src="../assets/videos/modelling/merge-and-bridge.mp4" type="video/mp4">
  </video>
  <figcaption>Merging two objects with Merge Meshes, then bridging their faces.</figcaption>
</figure>

### :wtk-modify-merge: Merge

Merges the selected vertices.

**Variant**
:   - **Center**: all selected vertices become one, at their center.
    - **Cursor**: all selected vertices become one, at the custom pivot position (see [Transform](transform.md#custom-pivots)).
    - **Collapse**: each connected group of selected vertices becomes its own vertex.
    - **Distance**: only selected vertices closer than **Distance** are merged.

### :wtk-modify-target-merge: Target Merge

Merges vertices by dragging them in the Scene view. Drag a vertex onto another vertex of the same mesh: it merges into that vertex, where the target is. Drag a selected vertex instead and the whole vertex selection of its mesh merges into the target. The faces around them come out as with [Merge](#merge).

- The tool switches to vertex mode, and leaving it goes back to the mode you were in.
- Clicking a vertex still selects it, and dragging from empty space draws a box selection.
- ++esc++ cancels a drag; pressed again, it leaves the tool.

### :wtk-modify-knife: Knife

Cuts new edges across faces by hand.

- **Click** on surfaces or edges to place cut points.
- **Click** off the mesh to place a point pinned to the screen: while you orbit the view it stays where it is on screen, and the cut it makes follows the view. The next click on the mesh fixes these points to the view of that moment, so their cuts stay as they are when you orbit again. ++backspace++ on that click pins them to the screen again.
- Before the first point, hold ++shift++ over an edge for a **loop cut** all around the mesh, then click to apply.
- After the first point, hold ++shift++ to lock the cut's direction to steps of **Angle Step** from **Angle Reference**: the point slides along the locked line. A vertex near the point on the line is taken instead, so no new vertex lands right beside it; otherwise the point lands where the line crosses an edge, when the Knife snaps to vertices and edges (Snapping's **Vertex** and **Edge**, or **Force Snap**).
- Press ++enter++ or **right-click** to apply the cut.
- ++backspace++ removes the last point, ++esc++ cancels.

Two points in a row don't have to be on the same face: the cut follows the surface from one to the other, through every visible face between them. Faces turned away from the view, hidden faces and, with **Selected Only**, unselected faces are not cut, so when the way between the points goes through one of them the cut only reaches part of the way.

The two points can also be on sides of the mesh that meet without sharing vertices, as where the long edge of a face runs past a vertex of its neighbours. A cut that ends on that vertex goes through it and joins the two sides there; the seam keeps its hard look.

A cut that stops inside a face leaves its edges embedded in that face: they belong to the face but don't split it, so they aren't loose geometry, and **Mesh Stats** counts them as **Malformed**. A later cut can start or end on their inner vertex (with vertex snapping), going through it rather than beside it. As soon as the embedded edges and the new cut together run from one side of the face to another, the face splits along them; parts that still stop inside it stay embedded in it. [Connect](#connect-options) can link such a vertex to the face's corners too. Other tools that rebuild the mesh keep these edges embedded in their face. Moving them out of the face's plane, such as dragging the cut out of the mesh or into it, keeps them in the face too: the face folds along the cut.

**Selected Only**
:   Only cuts the selected edges or faces.

**Force Snap Vertex**
:   Snaps cut points to the vertices under the cursor, even with [Snapping](transform.md#snapping) off. Uses the vertex tolerance of the **Snapping** overlay.

**Force Snap Edge**
:   Snaps cut points to the edges under the cursor, even with Snapping off. Uses the edge tolerance of the **Snapping** overlay.

**Edge Step**
:   Snaps the cut points on edges in steps along the edge. 0 is continuous; 0.25 snaps to quarters of the edge. While Snapping's **Grid** or **Increment** is on, they set the steps instead.

**Loop Step**
:   Snaps the ++shift++ loop cut in steps along its edge the same way.

**Angle Step**
:   The angle, in degrees, between the directions ++shift++ locks the cut to after its first point. 45 by default.

**Angle Reference**
:   What the locked angle is measured from. **Surface**: the world's horizontal on the face being cut (the world X axis on a floor), so a 90° cut on a wall seen in perspective is square on the wall. **Screen**: the Scene view's horizontal. **Edge**: the edge the previous point is on (the world's horizontal when it isn't on an edge). A previous point off the mesh always uses **Screen**.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/knife.webp">
    <source src="../assets/videos/modelling/knife.mp4" type="video/mp4">
  </video>
  <figcaption>Cutting faces by hand and adding loop cuts with the Knife.</figcaption>
</figure>

### :wtk-modify-slide: Slide

Slides the selected vertices or edges along the surrounding edges, without changing the shape of the surface. **Step** snaps the slide amount. With [Preserve UVs](transform.md#transform-options) on, the texture stays in place while they slide.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/edge-slide.webp">
    <source src="../assets/videos/modelling/edge-slide.mp4" type="video/mp4">
  </video>
  <figcaption>Sliding an edge along its neighbours.</figcaption>
</figure>

### :wtk-modify-subdivide: Subdivide

Splits the selected faces or edges. **Cuts** sets how many times.

## :lucide-waves: Deformation

Clicking one of these buttons applies it right away with the current amount; its **...** button shows its options in the Scene view instead, where you set the amount and press **Apply**. The amount is shared with the **Distance** of Extrude and Inset.

:wtk-modify-smooth: **Smooth**
:   Smooths the selected vertices. **Strength** from 0 to 1.

:wtk-modify-relax: **Relax**
:   Evens out the spacing of the selected vertices along the surface, without flattening it. **Strength** from 0 to 1.

:wtk-modify-shrink-fatten: **Shrink/Fatten**
:   Moves the selected vertices along their normals by **Distance**. Positive values inflate, negative values deflate.

:wtk-modify-push-pull: **Push/Pull**
:   Moves the selected vertices away from or toward the transform pivot by **Distance**.

:wtk-modify-snap-to-grid: **Snap to Grid**
:   Moves each selected vertex to the nearest point of the world grid, whose cells are the **Grid Size** of the [Snapping](transform.md#snapping) options. The grid starts at the world origin and follows the world axes, whatever the object's rotation or the pivot orientation. In edge or face mode it moves the vertices of the selected edges or faces; with whole objects selected, all their vertices. It has no options and applies at once, without needing snapping to be on. The Scene view then shows how many vertices moved and the grid size, for example *Snapped 12 vertices to grid (0.5)*: vertices already on the grid don't count. Vertices that land on the same point stay separate; join them with [Merge](#merge).

**Preserve Borders**, in the Smooth and Relax options, keeps the vertices on open borders of the mesh in place.

## :wtk-topology: Modify

| Tool | What it does |
|---|---|
| :wtk-modify-duplicate: **Duplicate** | Duplicates the selected components inside the same mesh. |
| :wtk-modify-connect: **Connect** | Connects the selected vertices, or pairs of edges, with new edges across the face. See [Connect options](#connect-options). |
| :wtk-modify-vertex-path: **Vertex Path** | Joins the selected vertices with edges, in the order you clicked them, cutting across the faces between them. See [Vertex Path](#vertex-path). |
| :wtk-modify-merge-meshes: **Merge Meshes** | Merges the selected objects into the active one. |
| :wtk-modify-separate: **Separate** | Moves the selected faces into a new object, with only the materials they use. |
| :wtk-modify-rip: **Rip** | Tears the selection open, so it can be pulled apart. In face mode the button reads **Extract**: the faces are detached as their own island. |
| :wtk-modify-rip-fill: **Rip Fill** | Tears the selection open and fills simple gaps. |
| :wtk-modify-dissolve-vertices: **Dissolve** | One button that follows the component mode. **Dissolve Vertices** removes the selected vertices but keeps the surrounding faces, **Dissolve Edges** removes the selected edges but keeps the surrounding faces, and **Dissolve Faces** merges the selected connected faces into one. |
| :wtk-modify-triangulate: **Triangulate** | Splits the selected faces into triangles. |
| :wtk-modify-tris-to-quads: **Tris to Quads** | Joins pairs of adjacent triangles into quads. |
| :wtk-modify-poke: **Poke** | Splits each selected face into triangles around a new center vertex. |
| :wtk-modify-fill: **Fill** | Creates a face from the selected vertices or edge loop. |
| :wtk-modify-grid-fill: **Grid Fill** | Fills a closed edge loop with a grid of quads. |
| :wtk-modify-join-edges: **Join Edges** | Welds two open edge chains with the same number of edges. |

### :wtk-modify-connect: Connect options

In vertex mode, Connect joins two selected vertices of the same face with an edge across it. One of them can also be a vertex embedded in the face (the inner end of a [Knife](#knife) cut that stopped inside it), joined to a corner of that face or to another embedded vertex: when the new edge completes a chain of embedded edges from one side of the face to another, the face splits along the chain; otherwise the edge stays embedded in the face.

In edge mode, Connect cuts every face that has two selected edges, from one edge to the other. Its **...** button shows these options in the Scene view, with a preview; the **Connect** button itself applies them right away.

**Segments**
:   How many new edges are inserted between each pair of selected edges.

**Slide**
:   Where the new edges sit along the selected edges, from 0 to 1. 0.5 keeps them centered.

**Pinch**
:   The gap between the outer edges and the new edges, from 0 to 1. 0.5 spaces them evenly, lower values push them out toward the outer edges and higher values gather them at the center. It needs at least two segments.

In vertex mode the options don't apply: the selected vertices are joined by a single edge.

### :wtk-modify-vertex-path: Vertex Path

In vertex mode, click two or more vertices (with ++shift++ after the first) and click **Vertex Path**: each one is joined to the next, in the order you clicked them. Where the two don't share a face, the path cuts straight across the faces between them, adding a vertex on every edge it crosses. Edges that already run along the way are used as they are.

- The edges of the path are selected, in edge mode. The vertices stay selected too: press ++1++ to go back to them.
- When every vertex is already joined to the next, **Vertex Path** joins the last one to the first. To close a path, go back to its vertices and use the tool again.
- Separate pieces of mesh, in one object or several, each get a path of their own, through their own vertices.
- Vertices selected with a box, **Select All** or any other selection tool have no order, so a piece with any of them is connected as [Connect](#connect-options) does: every pair that shares a face. Two vertices need no order, and always get a path.
- Hidden faces are not cut. A message tells you when there is no straight way between two vertices, for example across a gap.

On a [Smart Surface](smart-surfaces.md#connecting-points) the path keeps edges between its points instead of cutting faces.

### :lucide-scissors: Boolean (Destructive)

The **Boolean (Destructive)** card closes the **Modify** section.

**Surface Cut**
:   Cuts the active mesh with the other selected meshes. The cutting meshes are kept. Select the mesh to be cut **last**.

For non-destructive booleans, see [Booleans](booleans.md).

## :wtk-shape-freeform: Shapes

The **Shapes** section of the **Topology** tab draws new edges onto the faces of the selected mesh, like a stencil:

| Shape | Draws |
|---|---|
| :wtk-shape-freeform: **Freeform** | A free stroke that follows the cursor. End it near its start to close it. |
| :wtk-select-edge: **Line** | A straight line from where you press to where you release. |
| :wtk-shape-ellipse: **Ellipse** | An ellipse inside the box you drag. |
| :wtk-select-face: **Rectangle** | A rectangle from corner to corner. |

1. Click a shape.
2. Press on a face of the selected mesh and drag. Hold ++shift++ to keep a **Rectangle** or **Ellipse** at 1:1.
3. Release the mouse: the stroke is cut into the faces it crosses.

++esc++ cancels. The **Shape Settings** panel in the Scene view has the options:

**Projection**
:   **Visible Surfaces** projects the stroke through the camera onto the faces under it. **Initial Face Plane** keeps the stroke on the plane of the face you started on.

**Simplification Tolerance**
:   How much a **Freeform** stroke is simplified, in world units. Zero keeps every captured point.

**Ellipse Segments**
:   The number of segments of an **Ellipse**.

## :lucide-flip-horizontal-2: Mirror and Subdivision Surface

These two whole-mesh tools are run from the [Modelling Tools search](#modelling-tools-search). They rebuild every face of the selected meshes, whatever components are selected, in a single undo step.

**Mirror X**, **Mirror Y** and **Mirror Z**
:   Adds a mirrored copy of the mesh across the object's local X, Y or Z plane, through its pivot. Vertices lying on that plane are shared by both halves, so half a model joins up into a whole one. Materials, flat faces and hard edges are mirrored too.

**Subdivision Surface**
:   Smooths the whole mesh by one level: each face with *n* corners becomes *n* quads, and the shape is rounded toward a smooth surface. Hard edges and open borders stay sharp. Faces keep their material and flat shading.

!!! note
    Both tools skip meshes with faces that have holes. Vertex colors and custom normals aren't kept, and a mesh with manual UVs switches to automatic UVs.

## :wtk-normals: Normals and shading

**Modify Normals**
:   **Flip Normals** reverses the selected faces. **Recalc Outside** and **Recalc Inside** make the selected faces point away from or toward their center.

**Modify Shading**
:   **Flat Faces** and **Smooth Faces** set flat or smooth shading. **Smooth by Angle** smooths everything except edges sharper than **Smooth by Angle Limit**. **Mark Hard** and **Clear Hard** set sharp shading on individual edges. **Set Custom Normals** and **Clear Custom Normals** store or remove the current face normals.

For automatic smoothing of the whole mesh by angle, see **Auto Smooth** in the [Editable Mesh inspector](editable-meshes.md#shading).

## :wtk-mesh-cleanup: Cleanup

| Tool | What it does |
|---|---|
| **Weld** | Under **Weld Doubles**: welds the selected vertices that are closer than **Weld Distance**. With whole objects selected, it welds every visible vertex of each mesh. |
| **Delete Loose** | Deletes selected vertices and edges that don't belong to any face. Edges embedded in a face (a [Knife](#knife) cut that stopped inside it) belong to that face and are kept. |
| **Remove Degenerate** | Removes broken, zero-area faces and edges. |
| **Dissolve** | Under **Limited Dissolve**: removes the selected interior edges between faces that are nearly flat, under **Limited Angle**. |
| **Create Support Edge** | Adds an edge between exactly two selected vertices. |
| **Validate Mesh** | Writes a report of topology problems to the Console. |
| **Delete Unused Materials** | Removes material slots no face uses. |
| **Select Overlapping** | Under **Overlapping Faces**: selects faces that lie on top of another face of the same mesh, facing the same way. One face of each stack stays unselected (the largest, or the first of faces the same size), so pressing Delete leaves a single face where the stack was. |

**Overlapping Faces** compares the visible faces of each selected mesh in pairs. It replaces the current selection and switches to face selection.

**Overlap Distance**
:   How far apart two faces can be along their normal and still count as lying on the same plane. Raise it to catch copies that were nudged slightly off the surface.

**Min Coverage**
:   How much of the larger face the shared area must cover, from 0 to 1. At **1** only exact copies are selected. The default **0.9** also takes faces that are nearly the same. Lower values take faces that overlap only partly, and **0** takes any overlap, such as a small face lying on a larger one.

Faces that touch only along an edge, and faces back to back (facing opposite ways), are never selected.

## :wtk-brush: Vertex colors

Click :wtk-brush: **Paint** in the Modelling Edit toolbar to paint vertex colors by dragging over the mesh. Click it again, or press ++esc++, to stop (the next ++esc++ leaves the editing context). The arrow beside the button opens the paint options in a panel, the same ones as in the **Vertex Color** section of the **Topology** tab:

**Color**
:   The paint color. White visually erases painted color.

**Radius** and **Strength**
:   The brush size (in screen pixels) and how much each stroke blends in.

**Face Corners**
:   Paints only the corners of the face under the cursor. Turn it off to paint every face inside the brush.

**Hide Overlays**
:   On by default: while **Paint** is on, the mesh shows as it renders, without the vertices, edges, faces and views (X-Ray, Exploded Faces, Textureless) of the editing context drawn over it, so you see the colors as you paint them.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/vertex-paint.webp">
    <source src="../assets/videos/modelling/vertex-paint.mp4" type="video/mp4">
  </video>
  <figcaption>Painting vertex colors with the brush.</figcaption>
</figure>

While painting, hold ++ctrl++ (++cmd++ on macOS) to pick a color from the mesh: the brush turns into an eyedropper with a swatch of the color under it, and a click (or a drag) takes the color of the face corner nearest the cursor as the paint color.

**Apply to Selection** fills the selection with the current color, and **Pick from selection** takes the color from the selection. With Editable Mesh objects selected outside the editing context, **Apply to Selection** colors each whole mesh, hidden faces included, and **Pick from selection** takes the color of the first face.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/vertex-color.webp">
    <source src="../assets/videos/modelling/vertex-color.mp4" type="video/mp4">
  </video>
  <figcaption>Filling the selected faces with Apply to Selection.</figcaption>
</figure>

## :wtk-materials: Materials

The **Materials** section lists the mesh's material slots, one entry each: the slot's material on a sphere with the slot's number, the material's field under it, and the slot's **Apply**, **Select** and **Delete** buttons beside it. The picture grows with the window's width. Pick another material with the field, or drop one from the Project window on the picture, to change the slot's material. A click on the picture finds the material in the Project window, a double click opens it. The section is in the **UV** tab too, after **Modify**.

- **Add Material** adds a slot.
- **Apply** gives the slot's material to the selected faces.
- **Select** adds the faces that use that slot to the selection.
- **Delete** removes the slot.
- **Delete Unused Materials** removes the slots no face uses; hidden faces count as using theirs. It's also in the **Modify Cleanup** section.
- **Open Material Palettes** opens the [Material Palettes](material-palettes.md) window, to pick materials from sets you put together, inspect them in 3D and apply them.

!!! tip "Drag and drop"
    In face mode, drag a material from the Project window onto one of the selected faces in the Scene view to give it to all the selected faces. While it's over them, the selected faces show the material, only the outline of the selection stays drawn, and *Assign (material) to selection* appears by the cursor; drop to apply it.

    You can drag a texture the same way. Dropping it makes a new material with the texture as its main texture (**Base Map** in URP and HDRP, **Albedo** in Standard), saves it and gives it to the selected faces. While it's over them, the selected faces show the texture and *Assign material with (texture) to selection* appears by the cursor. The material's shader and where it is saved are the **Texture Drop Shader** and **Texture Drop Save In** of the [Modelling Settings](settings.md#misc).

    When the project already has materials with that main texture, the drop asks which one to use: a list by the cursor shows them, with **Create New Material** below. Press ++esc++ or click elsewhere to drop nothing. Undoing the drop gives the faces their material back but keeps the new material file.

## :lucide-search: Modelling Tools search

**Right-click** in the Scene view (without dragging) while editing a mesh to open **Modelling Tools**, a searchable list of every Modelling tool. It also has tools without a button in the panel, such as [Mirror and Subdivision Surface](#mirror-and-subdivision-surface).

- Type to filter the list, pick a tool with the arrow keys and press ++enter++ to run it. ++esc++ closes the list.
- The pin button next to a tool pins it. **Pinned** and **Recent** tools are listed above **All Tools**; **Recents first** decides which of the two comes first.
- The **…** button next to a tool opens its options in the Scene view instead of running it.

## :lucide-repeat: Repeating the last action

Press ++enter++ in the Scene view to run the last operation again on the current selection: an extrude, bevel, inset, bridge or slide, most buttons of the **Topology** tab, a move, rotation or scale (also a ++shift++ extrude-and-move), or a tool run from the Modelling Tools search. A message in the Scene view confirms it (*Repeated: Extrude*) or says it can't (*Cannot repeat Extrude on this selection*).

It doesn't apply while the Knife is active or while you create a primitive, where ++enter++ finishes the cut or the shape.

While you edit UVs (the **UV** tab), ++enter++ repeats the last UV action instead, both in the Scene view and in the [UV View](uvs.md#the-uv-view): a button of the **UV** tab such as **Sew**, **Normalize** or **Pack**, a typed **Move Selection**, **Rotate Selection** or **Scale Selection**, or a move, rotation, scale or rect drag of UVs in either view. A repeated drag applies the same offset, angle or factor to the current selection, around its own pivot.
