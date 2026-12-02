---
icon: wtk/component-editable-primitive
---

# Smart Surfaces

A **Smart Surface** is an editable mesh whose faces are made for you from its points. Each point joins the points nearest to it, as seen from above, so you shape ground, paths, terraces and other open surfaces by adding and moving points instead of building faces one by one. Materials, vertex colors and UVs stay on the faces as the points move.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/smart-surface.webp">
    <source src="../assets/videos/modelling/smart-surface.mp4" type="video/mp4">
  </video>
  <figcaption>Duplicating and moving points of a Smart Surface, pulling copies up into a ledge, then giving a path and the ledge their own material and UVs.</figcaption>
</figure>

## :lucide-circle-plus: Creating a Smart Surface

Choose **GameObject > World Toolkit > Modelling > Smart Surface**, or right-click in the Hierarchy and pick the same item. You get a 10 m square with a border point at each corner, ready to take more points. Right-clicking an object in the Hierarchy creates the surface as its child.

The surface is an [Editable Mesh](editable-meshes.md) with a :wtk-component-editable-primitive: **Smart Surface** component that joins its points into faces.

## :lucide-circle-dot: Points

A Smart Surface has two kinds of points, drawn in the Scene view while Unity's tool context is **WTK: Editable Mesh** (see [Editing in the Scene view](index.md#editing-in-the-scene-view)):

**Border**
:   Orange squares, with the border line through them. Border points are the corners of the surface's outline, a closed loop around it.

**Relief**
:   Cyan circles. Every point inside the border is relief: it shapes the surface between the border points.

Points are the mesh's vertices. Click :wtk-select-vertex: **Edit Points** in the inspector, or switch to vertex mode, and they select, move, rotate, scale and snap like any [vertices](selection.md). The surface joins them again as you move them, and the faces follow while you drag. ++delete++ removes the selected points.

!!! info "Seen from above"
    Points join the ones nearest to them as seen from above, in the surface's own horizontal plane. A Smart Surface can rise and fall, but it can't fold over itself: for an overhang or a wall that leans out, extract that part with **To Mesh** and model it as an ordinary mesh.

### :lucide-plus: Adding points

The **Smart Surface** panel shows in the Scene view while a Smart Surface is selected in the **WTK: Editable Mesh** tool context.

1. Under **Add points**, click **Border** or **Relief**.
2. Move the pointer over the Scene view. Before you click, the faces the new point would make are tinted in its color.
3. Click to add the point. It lands on the surface under the pointer. Outside the surface, or inside a hole, it lands level with the border. A border point goes into the border between the two ends of the border edge nearest to it.
4. Press ++esc++ to stop adding. The surface stays in point editing.

### :lucide-sliders-horizontal: The Smart Surface panel

**Selected points**
:   **To Border** and **To Relief** turn the selected points into the other kind. **Delete Points** deletes them. **Disconnect** drops the edges [Connect](#connecting-points) kept between them, so the faces join them as they like again.

**Faces**
:   **Select Faces** switches to face mode. **Hide**, **Unhide** and **Unhide All** make [holes](#holes). **Extract**, **Copy** and **To Mesh** take the selected faces out of the surface (see [Splitting and joining surfaces](#splitting-and-joining-surfaces)).

**Surfaces**
:   **Join Surfaces** joins the selected Smart Surfaces into one.

**Position**
:   The **X**, **Y** and **Z** of the selected points, in world coordinates or in the surface's own (the **World** / **Local** button). Where the points differ on an axis the field shows a dash. A value typed there goes to all of them when you press ++enter++ or leave the field, and the other two axes stay as they are.

With edges or faces selected, the panel's point actions and **Position** work on their corners.

### :wtk-modify-duplicate: Duplicating points

++ctrl+d++ copies the selected points in place and selects the copies, ready to be moved. With edges or faces selected it copies their corners and switches to vertex mode. A copy keeps the kind of its source:

- A relief point gives a relief point.
- A copy of a single border point goes into the border beside it, on whichever side keeps the border from folding once you move it.
- A copied stretch of the border pulled out of the surface takes the border with it: the border runs through the copies, and the points it used to run through become relief. Pushed into the surface instead, the border stays where it was and the copies run across the surface as relief.

Faces that the copies add where the surface didn't reach before carry on the face behind them, as an extrude would: they take its material and continue its texture. Pull a row of points up and you get a ledge whose side looks like the ground it came from.

### :wtk-modify-connect: Connecting points

**Connect** in the **Topology** tab keeps edges between points, so the faces always run along them: a ridge, the edge of a path, a line the surface must follow.

- With points selected, it joins them in a line from one end of the selection to the other, whatever order you picked them in.
- **Vertex Path** joins the selected points in the order you clicked them instead, and the last one to the first when the others are joined already. Points selected with a box or **Select All** join as with **Connect**.
- With edges selected, every face with two of the selected edges gets a new edge between them, as Connect does across a ring of faces. Each selected edge gets **Segments** new points, placed by **Slide** and **Pinch** (see [Connect options](editing-tools.md#connect-options)), and the new edges are selected.

**Disconnect** in the panel lets the selected points join freely again. A connected edge that would cross the border or the outline of a hole is left out, and the inspector warns about it.

## :lucide-eye-off: Holes

A hole in a Smart Surface is a group of hidden faces. Select faces, or the points around them, and click **Hide** in the panel: the faces, or the triangles between the selected points, are hidden, and the hole keeps its place as the points around it move. **Hide Selected** and **Hide Unselected** in the **Topology** tab do the same on a Smart Surface; they never hide its points.

While the surface is edited, every hidden face shows a small dot. In face mode, click a dot to select its hidden face (++shift++ adds, ++ctrl++ removes) or box-select the dots, then click **Unhide** to show those faces again. **Unhide All** shows every hidden face of the surface.

## :lucide-palette: Materials, colors and UVs

The faces of a Smart Surface take [materials](editing-tools.md#materials) (assigning one, the material slots, selecting faces by material), [vertex colors](editing-tools.md#vertex-colors) and [UV editing](uvs.md) (the UV View, **Unfold**, **Pack**...) like any editable mesh.

They keep them through every change of the points:

- A face made by a join takes the material of the region its middle lies in.
- Each corner follows the UV mapping and colors of the faces of its own material that were there before, so the texture stays in place as points move.
- A drag that changes the faces and then comes back gives them back the materials and UVs they had.

Shading tools (flat faces, hard edges) aren't available: a Smart Surface is shaded smooth.

## :lucide-combine: Splitting and joining surfaces

**Extract**
:   Moves the selected faces, or the triangles between the selected points, into a new Smart Surface bordered by their outline. In the original surface they're hidden, so **Join Surfaces** can put them back. Hidden faces selected with them (by their dots) go along as holes and keep the faces around them in one surface. A patch made of pieces that only touch at corners gives a surface per piece. Each new surface has only the materials its faces use, hidden ones included. :wtk-modify-separate: **Separate** in the **Topology** tab does the same on a Smart Surface.

**Copy**
:   Like **Extract**, but the original surface stays whole and the new one has all of its materials.

**To Mesh**
:   Copies the selected faces into a new, ordinary editable mesh.

**Join Surfaces**
:   Joins the selected Smart Surfaces into the active one. Points in the same place (within 1 mm) become one, and the border goes round all of them. Where the surfaces overlap, new points go where their borders cross. What none of them covers inside the new border becomes hidden faces. A Smart Surface has one border, so surfaces that neither share an edge nor overlap aren't joined, and the panel says why. :wtk-modify-merge-meshes: **Merge Meshes** on a selection of Smart Surfaces joins them the same way.

## :lucide-sliders-horizontal: Inspector

**Quads**
:   Joins pairs of triangles into quads where together they make a well-shaped one; triangles stay where they don't. Quads never cross a hole's outline. On by default.

**Quad Tolerance**
:   How far from a right angle each corner of a quad may be, in degrees: lower keeps only near-rectangles, 90 takes any convex pair. 45 by default.

Below them, a summary counts the points (border and relief), the faces (quads, triangles and hidden ones) and the connected edges. A warning shows when the border, the outline of the hidden faces or a connected edge crosses itself or another one.

**Edit Points**
:   Edits the points of the selected Smart Surfaces in the Scene view.

**Join Again**
:   Joins the points into faces again.

**Make Editable**
:   Keeps the mesh as it is and removes the Smart Surface component: the points stop joining, and every face becomes editable with all the [editing tools](editing-tools.md).
