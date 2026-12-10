---
icon: wtk/component-spline-container
---

# Spline Container

A :wtk-component-spline-container: **Spline Container** holds one or more splines, which its inspector calls paths. Create one from **GameObject > World Toolkit > Spline Container**, which adds an object with a short two-knot spline, or add the component with **Add Component > World Toolkit > Splines > Spline Container**. You can also draw new ones directly while [editing splines](index.md#where-to-edit-splines).

## :lucide-pen-tool: Drawing splines

1. Click :wtk-new-splines: **Create Splines** on the [Splines Edit toolbar](index.md#splines-edit-toolbar). If you weren't editing splines, this starts editing them. The [New Splines panel](#new-splines-panel) appears while creation is on.
2. **Click** away from other splines to place the first knot. If a Spline Container is selected and **Append to Selected Container** is on in the New Splines panel, the new spline is added to it. Otherwise a new **Spline** object is created.
3. **Click** to add each knot. **Click and drag** to pull out the new knot's handles: it becomes a **Bezier** knot with **Mirrored** handles.
4. Finish the spline in one of these ways:
    - **Right-click**, or press ++enter++ or ++esc++.
    - **Click the knot at the other end** of the spline, usually the first one, to close it into a loop.
    - **Click the end knot of another open spline** to join the new spline to it.

Creation stays on, so the next click starts another spline. Click **Create Splines** again, or press ++esc++ when you aren't drawing, to go back to editing knots.

**Double-click** either end knot of an open spline to continue drawing from it: the new knots take that knot's type. **Double-click** a spline between two knots to insert a knot there.

!!! note "Single-knot splines"
    If you right-click after placing just one knot of a new spline object, the object is removed again. ++esc++ always keeps the knots you placed.

### :wtk-snap: Where new knots land

With **Stick to Surface** on in the [New Splines panel](#new-splines-panel), new knots land on the collider under the cursor and are tilted to match it. With it off, or where there's no collider, they land on the ground plane, at height 0. The colliders of the Spline Container you're drawing into are skipped, so a road's knots don't land on its own mesh.

New knots also use the [snapping](../modelling/transform.md#snapping) options shared by all World Toolkit tools. Turn snapping on in the :wtk-snap: **Snapping** panel of the Scene view, or with ++shift+v++. Both work in the middle of a spline, and while you hold ++v++ the new knots snap even with snapping off.

| Snapping | Where the new knot goes |
|---|---|
| Off | On the collider under the cursor (**Stick to Surface**) or on the ground plane. |
| On, over a snap target | On the target under the cursor, among the ones turned on in the **Snapping** panel: vertices, edges, face surfaces, spline knots, collider surfaces (**Surface (Collider)**) and so on. On a face or collider surface, the knot is also tilted to match it. |
| **Grid** | Away from targets, onto the grid (**Grid Size**). On a face or collider surface, the rounding happens along the surface, so the knot stays on it. |
| **Increment** | After the first knot, a whole number of **Grid Size** steps away from the previous knot, across the ground plane, or along the collider surface with **Stick to Surface**. It wins over **Grid** when both are on. |

The knot you're drawing from is never a snap target, so it can't swallow the next knot. Handles you pull out of a new knot snap the same way, and a highlight shows what the knot is snapping to.

## :wtk-new-splines: New Splines panel

The :wtk-new-splines: **New Splines** panel appears in the Scene view while :wtk-new-splines: **Create Splines** is on, and sets up the splines you draw:

**New Spline Mode**
:   The type of the knots you click: **Auto** creates smooth curves with handles set automatically, **Linear** creates straight segments.

**Stick to Surface**
:   Places clicked knots, freeform strokes and shapes on the collider under the cursor instead of the ground plane. Shapes start on the collider, aligned with it, and the rest of the drag stays on that plane.

**Append to Selected Container**
:   Adds new splines, freeform strokes and shapes to the selected Spline Container instead of creating a new object.

Both are shared by every way of drawing splines, and are on by default.

### :lucide-signature: Freeform drawing

Click **Draw Freeform Spline**, then hold the mouse button and drag in the Scene view to draw a spline like a pencil stroke. The stroke is turned into a smooth curve of **Auto** knots. The tool stays on so you can draw more strokes: click **Exit Freeform Spline** or press ++esc++ to stop.

| Setting | What it does |
|---|---|
| **Minimum Sample Distance** | How far apart the captured points of the stroke are. |
| **Simplification Tolerance** | How much the stroke is simplified. Higher values give fewer knots. |
| **Close Distance** | If the stroke ends this close to where it started, the spline is closed. |

### :lucide-shapes: Shapes

Click a shape button, then drag in the Scene view to draw the whole shape in one go. The shape tool stays on so you can draw several: click its button again, or press ++esc++, to stop. ++esc++ during a drag only cancels that shape.

:lucide-circle: **Circle**
:   Drag corner to corner. Hold ++ctrl++ for a perfect circle.

:lucide-rectangle-horizontal: **Rectangle**
:   Drag corner to corner. Hold ++ctrl++ for a square.

:lucide-pentagon: **Polygon**
:   Drag from the center to set the radius and rotation. **Sides** sets the number of sides, or the number of points for a star. **Inset** pulls every other knot toward the center to make a star, and **Spike Size** rounds the outer points.

:lucide-shell: **Spiral**
:   Drag from the center to set the outer radius and rotation. **Turns** sets the number of revolutions. **Inner Radius** is where the spiral starts, as a fraction of the dragged radius: 0 starts at the center, 1 keeps the radius constant. **Height** lifts the end of the spiral off the surface, so a constant radius with a height makes a spring; a negative height coils downwards. **Radius Bias** and **Height Bias** pack the turns toward the start (negative) or the end (positive) of the radius and of the height.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/splines/spline-shapes.webp">
    <source src="../assets/videos/splines/spline-shapes.mp4" type="video/mp4">
  </video>
  <figcaption>Freeform strokes, circles, rectangles, polygons and stars.</figcaption>
</figure>

## :lucide-download: Importing SVG files

Click **Import SVG…** in the :wtk-splines: **Splines** section of the **Edit** tab of the :wtk-more: [More](../more/index.md) module and pick an `.svg` file: every path and shape in it becomes a spline. Draw a road network, a coastline or a set of building outlines in a vector editor such as Inkscape or Illustrator, then bring it in as splines to build on.

- A new object named after the file holds the import. Each group or layer of the file becomes an empty child object, nested as in the file, and each path or shape becomes a Spline Container inside its group.
- Every object takes the name of its element in the file: the Inkscape label, the Illustrator layer name, or the element's id. Elements without a name are named after their kind, like **Path** or **Rect**.
- Each separate part of a path becomes one path of its Spline Container. Closed parts become closed splines.
- Curves keep their Bézier handles. Knots without handles are **Linear**, knots whose handles line up are **Mirrored** (same length) or **Continuous**, and the rest are **Broken**.
- Paths, rectangles (rounded ones too), circles, ellipses, lines, polylines, polygons and `<use>` copies are imported with all their transforms. Text, images, clipping paths, masks and definitions are skipped. Hidden layers come in as inactive objects.
- **Scale**, next to the button, is the size in metres of one unit of the file: a pixel, or a millimetre in a document set up in millimetres. It starts at 1 and is kept between sessions.
- The center of the drawing's canvas lands on the Scene view pivot, on the ground plane at height 0 and seen from above. In an orthographic side view (Front, Left...) the drawing lands on the plane facing the view instead, as new splines do.
- Each Spline Container's pivot is at the center of its knots. ++ctrl+z++ removes the whole import.

## :lucide-mouse-pointer-click: Editing knots

- Each knot shows as a flat icon facing you whose shape tells the knot type (see the table below), with a darker outline. Selected knots keep their size, ringed in the **Selected Knot** color with a light touch of it in their fill, and show their right (red), up (green) and forward (blue) axes, as does the knot under the pointer. Small arrows halfway along each segment show which way the spline runs.
- **Click** a knot or handle to select it. Hold ++shift++ to add to the selection, ++ctrl++ to remove from it.
- **Drag** across empty space to box-select knots, with the same modifiers. The knots and links inside already show as selected while you drag; the selection changes when you release the mouse, in one undo step, and a box that changes nothing leaves none.
- ++ctrl+a++ selects every knot of the splines you already have knots on, or every visible knot when nothing is selected.
- The Scene view highlights the part of the spline each selected knot shapes: the line on both sides of the knot, fading out halfway to the next knots. Its color is the **Knot Segment Highlight** in the [Spline Settings](settings.md#colors), green by default.
- When a segment of the spline is selected, the knots at its ends show as selected too, since they move with it, and the highlight fades from them into the segments beyond.
- **Click** a spline's line to select its object.
- **Drag** a selected knot or handle to move it. With snapping on, dragged knots snap too.
- Unity's **Move**, **Rotate** and **Scale** tools work on the selected knots. Rotating a single knot turns it in place, and several knots turn around their center.
- The handle rotation dropdown in the Scene view's **Tool Settings**, next to **Center**/**Pivot**, picks what the handles line up with: **Global** (world axes), local axes from the Spline Container's transform (**Object**), the first selected knot (**First Knot**) or the average rotation of the selected knots (**Average**), or, in Unity 7, the Scene view grid (**Grid**). Unity's ++x++ shortcut cycles through them.
- They also work on selected handles: **Move** moves them, **Rotate** and **Scale** turn and scale several handles as a group, their ends about the tool's handle, and a single handle about its own knot, which changes its length (scaling Y to 0 lays it level with its knot). **Mirrored** and **Continuous** knots keep their other handle in line.
- ++f++ frames the selected knots.
- ++delete++ or ++backspace++ deletes the selected knots. Deleting the last knot of a spline removes the spline.

### :wtk-selected-knots: Selected Knots panel

The :wtk-selected-knots: **Selected Knots** panel says how many knots are selected, on how many splines and containers, and edits them all at once:

**Closed**
:   Whether the selected knots' splines are closed loops.

**World Space**
:   Shows and sets **Position** and **Rotation** in world coordinates. Off, they are relative to the knots' Spline Container. The choice is kept between sessions.

**Position** and **Rotation**
:   The knots' position and rotation, relative to their Spline Container or, with **World Space** on, in the world. **R** resets the rotation to (0, 0, 0) in the same space.

:wtk-knot-linear: **Linear**, :wtk-knot-auto: **Auto** and :wtk-knot-bezier: **Bezier**
:   The knot type, see the table below. With a single **Bezier** knot selected, the **Bezier** list picks how its handles behave.

**In** and **Out**
:   The length of the knot's two handles. Expand them to type each handle's position. Typing a handle value turns the knot into a **Bezier** knot with **Broken** handles, unless it is **Mirrored**.

| Type | Curve | Icon |
|---|---|---|
| :wtk-knot-linear: **Linear** | Straight lines in and out of the knot, no handles. | A square. |
| :wtk-knot-auto: **Auto** | Smooth, with handles set automatically. | A circle. |
| :wtk-knot-bezier: **Bezier** | Handles you control. Choose how they behave: **Mirrored** (both sides equal), **Broken** (independent) or **Continuous** (aligned, but different lengths). | A diamond. |

### :lucide-menu: Knot menu

**Right-click** with knots selected for more operations:

**Split**
:   Cuts an open spline in two at each selected knot; both new ends sit on that knot. On a closed spline, opens the loop at the knot. The two end knots of an open spline can't be split.

**Extract**
:   With two or more knots of the same spline selected, moves that stretch into a copy of the spline's object, named after it with **Extracted** added. The original keeps the rest, cut open where the stretch was.

**Join**
:   With two end knots selected, joins two open splines into one, or closes a spline when both ends are its own. The joined knot sits halfway between them.

**Link** and **Link to Selected Knot Link**
:   Make knots of different splines move together. See [Link Groups](link-groups.md).

**Circularize**
:   With three or more knots selected, moves them onto the circle that fits them best, around that circle's own center rather than the knots' midpoint, and turns their handles along it so the curve between selected neighbors is a circular arc. Three knots always sit on their circle, so only their handles change. The circle lies flat across the Spline Container's up (level with the ground, unless the container is rotated) and each knot keeps its height; knots standing in a line seen from above, such as a spline drawn on a wall, use the plane they lie in instead. Knots at different heights get handles that climb between them, so they make a smooth spiral, like a ramp winding up. **Linear** and **Auto** knots become **Bezier** knots with **Continuous** handles, as do **Mirrored** knots whose two arcs differ. Handles towards knots that aren't selected keep their length. Knots in a straight line can't be circularized.

**Drop to Ground** (++alt+shift+d++)
:   Moves the selected knots onto the ground below them: any collider or terrain. Knots buried under the ground move up onto it. The spline's own object is ignored, so a road doesn't land on its own mesh.

**Center Pivot on Selection**
:   Moves the container's pivot to the center of the selected knots, without moving the spline.

## :lucide-move-3d: Moving whole splines

Select Spline Containers and use Unity's **Move**, **Rotate** and **Scale** tools on them. The **Center**/**Pivot** toggle in the Scene view toolbar sets where the handle sits:

- **Center**: at the average position of the containers' knots, so rotating and scaling turn about the middle of the splines rather than their objects' pivots. It applies when only Spline Containers are selected; with other objects in the selection, Unity places the handle as usual.
- **Pivot**: at the active container's own position.

The spline tool's handle for selected containers follows the same toggle.

## :lucide-list-tree: Paths and path data

The inspector lists the container's splines under **Paths**. **Add Spline Path** adds a new short two-knot spline. Each path has:

**Closed**
:   Whether the spline is a closed loop.

**Knots**
:   The knots, usually edited in the Scene view.

**Path Data**
:   Extra values stored along the spline, each with a **Name** that other tools look up. Add an entry and pick its type, for example **Float Curve** (a curve from the start of the spline, 0, to its end, 1) or **Gradient** (colors along it). A [Point Anchor](point-anchors.md) can read a **Float Curve** to scale its object.

**Override Debug Sampling** and **Debug Samples Per Segment**
:   Draw this spline smoother or coarser than the **Samples Per Segment** in the [Spline Settings](settings.md). **Debug Samples Per Segment** shows once **Override Debug Sampling** is on.

**Debug Thickness Data Name** and **Debug Color Data Name**
:   Pick, from the spline's **Path Data**, a **Float Curve** that sets the drawn line's thickness along the spline and a **Gradient** that colors it; each entry is listed with its type, for example "Data (Gradient)". A name that no longer matches an entry of that type shows as "(missing)".

??? info "Editing a Float Curve in the Scene view"
    Set a **Float Curve**'s **Show On Scene As** to draw it along the spline while its object is selected and splines are shown. **Sides Mirrored** draws two lines, one on each side of the spline, half the value away from it, which suits widths. **Sides** draws one line offset to the right, negative values going left. **Vertical Mirrored** and **Vertical** do the same above and below the spline.

    - **Double-click** a line to add a key, and **double-click** a key to delete it.
    - **Drag** a key along the spline to move it, or across it to change its value.
    - **Right-click** a key for **Delete Key**, **Edit Key...** and the curve's tangent options.

## :lucide-settings: Settings

The [Spline Settings](settings.md), in the **Settings** tab of the More module, set how splines and knots are drawn and which containers you can edit.
