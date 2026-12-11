---
icon: wtk/transform-options
---

# Transform

Move, rotate and scale the selected components with Unity's regular **Move**, **Rotate** and **Scale** tools. The handle appears at the selection's pivot.

!!! tip "Extrude while you drag"
    In edge or face mode, hold ++shift++ when you start dragging a **Move**, **Rotate** or **Scale** handle: the selection is extruded first, and the new geometry follows the handle. Extrude and transform are a single undo step, and the **Move** tool shows the extruded distance in the Scene view.

    In vertex mode, hold ++ctrl+shift++ (++cmd+shift++ on macOS) instead to sprout the selected vertices: each one leaves a copy that the handle moves, joined into the mesh wherever it lands, live as you drag. Inside the mesh the faces around the copy are rebuilt as [Rewire](#transform-options) does, so it joins the vertices nearest to it; past the border it takes the border along. A copy that lands nowhere is dropped when you release the mouse. ++shift++ alone moves the vertices without sprouting them.

    The keys only count when the drag starts. Once the handle moves you can let go of ++ctrl++ to drag freely: while you hold it, Unity's incremental snapping moves the copies in steps.

## :lucide-ruler: Transform preview

While you drag the handle of the selected vertices, edges or faces, the Scene view shows how far it has gone since the drag started, with a ruler like the one of a ++shift++-extrude. It's the value the selection gets, snapping and **Lock on axis** included, and it goes away when you release the mouse.

| Tool | What it shows |
|---|---|
| **Move** | The distance from where the handle started, in world units: `0.75 u`. |
| **Rotate** | The angle turned, on an arc outside the handle: `-30°`. On the **X**, **Y** and **Z** rings it has the sign **Numeric Transform** would take, and counts past a full turn. |
| **Scale** | The factor along each axis that scales: `×1.5`. Axes scaled by the same factor share one ruler. |
| **Rect** | The distance, the angle or the factor, depending on what you drag. |

It shows in topology editing. **Show Transform Preview**, in the Modelling Settings' [Misc](settings.md#misc), turns it off; the ruler of an extrude with ++shift++ and **Move** stays.

## :lucide-crosshair: Pivot and orientation

Both are in the Scene view's **Tool Settings**, in place of Unity's **Center**/**Pivot** and **Global**/**Local** dropdowns, while a modelling transform tool is active. Unity's own setting stays yours for GameObjects: when you leave modelling, **Center**/**Pivot** and **Global**/**Local** go back to what you had chosen.

**Origin** sets where the handle sits:

| Origin | Pivot |
|---|---|
| :wtk-pivot-origin-center: **Center** | The center of the whole selection. |
| :wtk-pivot-origin-last: **Last** | The center of the [last vertex, edge or face you clicked](#the-last-element). |
| :wtk-pivot-origin-custom: **Custom** | A position you stored with **Set Custom**. |

**Orient** sets how the handle is rotated:

| Orient | Axes |
|---|---|
| :wtk-pivot-orientation-global: **Global** | World axes. |
| :wtk-pivot-orientation-local: **Local** | The object's axes. |
| :wtk-pivot-orientation-normal: **Normal** | Aligned to the selection's surface direction. |
| :wtk-pivot-orientation-lastnormal: **Last Normal** | Aligned to the surface direction of the [last element you clicked](#the-last-element) instead of the whole selection's. |
| :wtk-pivot-orientation-edges: **Edges** | Aligned to the selected edges. |
| :wtk-pivot-orientation-custom: **Custom** | A rotation you stored with **Set Custom**, or set with **Point to**, which aims from the custom pivot toward the selection. |
| **Grid** | Unity 7 only: aligned to the Scene view grid. |

Unity's own shortcuts cycle them: ++z++ through the origins and ++x++ through the orientations. The Scene view briefly shows the new choice, such as *Pivot Origin: Custom*.

### :wtk-pivot-origin-last: The last element

**Origin** **Last** and **Orient** **Last Normal** follow the last vertex, edge or face you clicked, across all the meshes you're editing. Use either on its own or both together, for example to turn a group of faces around one of them, or to move them along its normal.

- Only clicks count. Box selection, **Select All**, **Grow** and the like don't change which element is the last, as long as it stays selected. After a double click on an edge loop, it's the edge you clicked.
- ++shift++-click an element that is already selected to make it the last one, for example after a box selection.
- Deselect the last element and the one clicked before it takes its place. Undo and redo bring it back too.
- When no selected element was clicked, as after a box selection, **Last** works like **Center** and **Last Normal** like **Normal**.
- With **Connected Faces**, **Last** is the center of the whole piece you clicked, and **Last Normal** the normal of the face under the click.

**Last** also works in UV editing, in the Scene view and the UV View: see [The UV pivot in the Scene view](uvs.md#the-uv-pivot-in-the-scene-view). **Last Normal** is for topology only.

### :wtk-pivot-origin-individual: Individual Origins

**Individual Origins**, in the **Pivot Position** card of the Modelling Toolkit window and the Scene view's **Pivot Position** overlay, transforms each selected vertex, edge or face on its own instead of the selection as one piece:

- **Rotate** and **Scale** turn and scale each element around its own center.
- With **Orient** set to **Normal**, **Edges** or **Local**, each element also moves, turns and scales along its own axes: its own normal, its own edges, or the axes of its own object. Moving all the faces of a box along **Z** with **Orient** **Normal** pushes each face out along its own normal, the way Extrude does. With **Global**, **Last Normal**, **Custom** or **Grid** every element shares the handle's axes, so **Move** moves the selection as usual.

The handle stays on the **Origin**, turned as the whole selection; what you do with it, each element does in its own axes. While you drag **Move**, the handle follows the pointer and each element moves as far as the handle does, even when the elements move apart and leave the center of the selection where it was, as two opposite faces do. Elements that share vertices stay joined: a shared vertex goes where the planes of the faces around it meet after each one's move, as with Extrude, so faces stay flat. Where the planes leave it free, such as between faces side by side in one plane, it goes to the average of where each element would take it. **Numeric Transform**, repeats and [Proportional Transform](#transform-options) follow it too.

A small XYZ gizmo at each element's own center shows the axes it works along. **Show Individual Origin Gizmos**, in the Modelling Settings' [Misc](settings.md#misc), hides them.

### :wtk-pivot-origin-custom: Custom pivots

With **Origin** set to **Custom**:

- **Set Custom** stores the center of the current selection in **Custom Origin**, or the center of the last element when **Origin** was **Last**.
- **Edit** moves the stored pivot with a handle in the Scene view.
- **Auto Update Custom** moves the stored pivot along with the selection when you use **Move**. The **UV** tab doesn't have it: there the pivot always follows the UVs.
- **Reset** sets **Origin** back to **Center** and the stored pivot to the center of the selection.

**Custom Orient** works the same way, with its own **Auto Update Custom** following **Rotate**; its **Reset** sets **Orient** back to **Global** and **Custom Orient** to zero. The **Pivot Position** and **Pivot Rotation** cards of the Modelling Toolkit window and the Scene view's pivot overlays have the same settings.

While **Origin** or **Orient** is **Custom**, the Scene view shows its icon at the top right of the transform handle: :wtk-pivot-origin-custom: for a custom pivot, :wtk-pivot-orientation-custom: for a custom orientation, both when both are. It shows in the **UV** tab too.

You can also press ++d++ in the Scene view to edit the pivot, starting from where the handle is: the first press edits its position with a handle, the second its rotation, and the third finishes. ++esc++ cancels.

!!! note "Editing UVs"
    In the **UV** tab the pivot sits on the UV tile, and **Origin** and **Orient** have modes of their own: Center, Last and Custom; Global, UV and Custom. Its **Custom Origin** and **Custom Orient** are its own too: setting them in one tab leaves the other's as they were. See [The UV pivot in the Scene view](uvs.md#the-uv-pivot-in-the-scene-view).

## :wtk-transform-options: Transform Options

**Preserve UVs**
:   On by default. Keeps the texture in place on the faces around the components you move, rotate, scale or [slide](editing-tools.md#slide), so they glide over it instead of stretching it. A UV island that moves as a whole, such as a detached part or a face with its own island, keeps its UVs: its texture travels with it. Faces belong to one island where their UVs continue across the edge they share; faces that only overlap in the texture, like the sides of a crate that each use all of it, keep their textures separately. Only meshes with manual UVs change; [automatic UVs](uvs.md#automatic-uvs) follow the geometry by themselves. It also applies to **Numeric Transform**, repeats and **Drop to Ground**. A vertex pulled straight off the surface keeps its UVs. It applies to [extrusions](editing-tools.md#extrude) too, with the tool or with ++shift++ and a handle: the extruded faces keep their texture, and each new side face continues the texture of the face beside it, at the same scale and without a seam. A side on an open border continues the extruded face, and a side grown from an edge continues that edge's face.

**Rewire**
:   Off by default. In vertex mode, when a vertex you move goes past an edge and a face around it folds over, the faces around the vertex are rebuilt over where it is now: it joins the vertices nearest to it, with triangles paired into quads where they make good ones. Only the faces that need it change; until a face folds, the mesh keeps its faces. The border of the mesh stays: a vertex on the border keeps its border edges. The faces are rebuilt from the ones the drag started with, so dragging the vertex back brings them back, and the drag stays a single undo step. It works with **Move**, **Rotate**, **Scale**, the [Rect tool](#rect-tool) and [Proportional Transform](#transform-options). The new faces take the material, shading, UVs and colors of the faces they lie over, and with **Preserve UVs** on the texture stays in place. Faces next to a hidden face stay as they are, and [Smart Surfaces](smart-surfaces.md) don't rewire: they join their points by themselves. While it's on, the Scene view shows *Rewire* at the top right of the transform handle in vertex mode.

**Lock on axis**
:   Restricts the transform to the chosen axes.

:wtk-proportional-transform: **Proportional Transform**
:   Also moves nearby unselected components, fading with distance, for smooth soft edits. Turn it on with **Activate**, or with :wtk-proportional-transform: in the Modelling Edit toolbar, whose arrow opens these same options in a panel, then set the **Radius** of the effect and its **Falloff** shape: **Smooth**, **Sphere**, **Root**, **Sharp**, **Linear**, **Constant**, or a **Custom** curve. **Domain** decides what counts as "nearby": everything within the radius (**World**), or only components connected to the selection (**Connected**).

:wtk-proportional-2-axis: **Proportional 2-Axis Scaling**
:   A toolbar toggle. When you drag one of the **Scale** tool's plane handles, which scale two axes at once, both axes scale by the same amount.

## :lucide-square-dashed: Rect tool

The **Rect** tool frames the selected vertices, edges or faces with a rect on the **X** and **Y** axes of **Orient**: set it to **Normal** for a rect that lies on the selected faces. When editing UVs the rect works on the texture tile instead, see [UVs](uvs.md#the-uv-pivot-in-the-scene-view).

| Drag | What it does |
|---|---|
| A corner or a side | Scales away from the opposite corner or side. Hold ++shift++ to keep the proportions. Hold ++alt++ once the drag has started to scale from the **Pivot Anchor** instead (pressed before, it orbits the view). |
| Inside the rect | Moves the selection. A click there still selects the component under the cursor; start a box selection outside the rect. |
| The circle | Moves the **Pivot Anchor** anywhere in the rect, without changing the selection. |
| The handle above the rect | Rotates around the **Pivot Anchor**. |

++esc++ cancels the drag.

Two fields in the Scene view, below the rect and to its left, show the size of the selection along **X** and **Y**, in world units. Type a size and press ++enter++ to scale the selection to it, around the **Pivot Anchor**. A side with no size, such as the width of a vertical edge, can't be typed.

**Pivot Anchor**
:   In the **Rect Options** overlay. Where the circle is on the rect, from 0 to 1: **X** from the left to the right and **Y** from the bottom to the top, as seen from the side the selection faces. 0.5 and 0.5, the center, by default. It's kept from one selection to the next.

When the circle is on a corner or on the middle of a side, drag right on it to move the pivot, or just beside it to take the handle under it.

While you drag, [snapping](#snapping) and ++ctrl++ work as described there, and the [transform preview](#transform-preview) shows how far you've gone.

## :wtk-transform-numeric: Numeric Transform

Type exact values instead of dragging:

1. Choose **Move**, **Rotate** or **Scale**. The section follows the active tool: its button reads **Move Selection**, **Rotate Selection** or **Scale Selection**, and each tool keeps its own values.
2. Enter the **X**, **Y** and **Z** values and press that button. **Reset** clears them.

With any other tool active, or while you edit a pivot, the section is grayed out. The **UV** tab has the same section for UVs, see [Transforming UVs](uvs.md#transforming-uvs).

**Absolute**
:   Moves the pivot to the typed world position, instead of moving by that amount.

**Flip Normals**
:   When a scale mirrors the faces (one or three negative axes), flips them so they keep facing outward.

**Flip UVs**
:   When a scale is negative, mirrors the UVs too. Faces with automatic UVs become manual.

!!! tip "Repeat it"
    Press ++enter++ in the Scene view to repeat the last move, rotation or scale, dragged or typed, on the current selection. See [Repeating the last action](editing-tools.md#repeating-the-last-action).

## :wtk-pivot: Object pivot

The **Object Pivot** overlay in the Scene view works on the selected Editable Mesh object's own pivot, its Transform. Docked in a Scene view toolbar, it becomes a dropdown with the pivot icon that opens the same options. Its buttons move or rotate that pivot without moving the mesh:

**Show Object Pivot**
:   Draws the selected object's pivot in the Scene view. While it is off, the pivot still shows for a moment when you move or rotate it, with these buttons or by editing it in the Scene view, and then fades out.

**Align To Selection Pivot**
:   Moves the object's pivot to the pivot of the current component selection.

**Orient To Selection Pivot**
:   Rotates the object's pivot to the orientation of the current component selection pivot.

**X**, **Y** and **Z**
:   Move the object's pivot to the start, middle or end of the mesh's bounds on that axis: **Left**, **Center** or **Right**; **Bottom**, **Middle** or **Top**; **Back**, **Center** or **Front**.

**Bake Transform**
:   **Position**, **Rotation**, **Scale** or **All** bakes that part of the object's transform into the mesh, while the mesh and its child objects stay where they are.

## :lucide-arrow-down-to-line: Drop to Ground

With components selected, **Drop to Ground** (++alt+shift+d++) moves every vertex of the selection straight down onto the surface below it, so the selection follows the ground. The mesh's own colliders are ignored. With objects selected instead, the same command drops the whole objects; see [Drop to Ground](../more/ground-snap.md#drop-to-ground).

## :wtk-snap: Snapping

Press ++shift+v++ to turn snapping on or off. The :wtk-snap: **Snapping** overlay in the Scene view (its title reads **Snapping: On** or **Snapping: Off**) sets what the selection snaps to and how close it has to be. The same options are in the **Snapping** section of the [Modelling settings](settings.md#snapping), for the Scene view and for the UV View.

The :wtk-toolbar-expand: arrow button after the overlay's toggle shows every option as a toggle in the toolbar, with the icons below, so you turn the snap modes on and off from there; the same button hides them again. The options panel, with tolerances and the rest, still opens from the arrow next to the magnet. The UV View's toolbar has the button too, with its own modes, and each view remembers whether they show.

| Option | What it does |
|---|---|
| **Activate Snapping** | Turns all the chosen snap modes on or off at once, without changing them. Same as ++shift+v++. |
| :wtk-snap-selected-only: **Snap To Selected Only** | Only uses the selected objects as snap targets. |
| :wtk-snap-outside-edit: **Use snapping outside Edit Mode** | Allows snapping while using tools outside their main edit mode. |
| :wtk-snap-grid: **Grid** | Snaps to the grid, every **Grid Size**. |
| :wtk-snap-vertex: **Vertex**, :wtk-snap-edge: **Edge**, :wtk-snap-face-surface: **Face Surface** | Snaps to vertices, to edges, or to any point on a face. |
| :wtk-snap-edge-center: **Edge Center**, :wtk-snap-face-center: **Face Center** | Snaps to the middle of edges and faces. |
| :wtk-snap-spline-knot: **Spline Knot** | Snaps to spline knots. |
| :wtk-snap-ruler: **Ruler** | Uses the [rulers](../more/rulers.md) shown as if they were mesh geometry, snapped to by the other modes: their lines, circles and arcs are edges (**Edge**, **Projected Edge**), their ends, centers and crossings are vertices (**Vertex**, and ++v++), and the middles of lines and arcs are edge centers (**Edge Center**). On its own it snaps to nothing, and it has no tolerance of its own. |
| :wtk-snap-increment: **Increment** | Moves in fixed steps. |
| :wtk-snap-surface: **Surface (Collider)** | Snaps to the colliders in the scene. |
| :wtk-snap-projected-edge: **Projected Edge**, :wtk-snap-projected-face: **Projected Face** | Snaps to visible edges or faces projected along an axis. **Automatic** follows the axis of the handle you drag, or the normal of a plane handle; dragging freely needs **X**, **Y** or **Z**. |

Most modes have a **Tolerance**: how close the cursor has to get before that target catches it. The UV View has fewer modes: the UV grid, vertices, edges, and edge and face centers.

When several copies of a vertex or edge sit on the same spot (split corners, faces that keep their own vertices, the corner of an object resting on another, a long edge over shorter ones at a T-junction), the snap takes the one that belongs to the face under the cursor, as [selecting](selection.md#selecting) does. The faces of the vertex or edge it snaps to glow like a highlighted one's, with the [Preselection Glow](settings.md#preselection-glow) settings, so you can see which copy it took. This applies to every tool that snaps to vertices and edges, the Knife included.

While you drag one arrow of the **Move** handle, snapping only moves the selection along that arrow's axis; a plane handle snaps along its two axes.

With **Use snapping outside Edit Mode** on, whole objects snap as you drag them with the **Move** tool: their pivot stays on the target until the cursor leaves it, and releasing the mouse keeps them where you see them. Dragged objects don't snap to themselves: their own meshes, colliders, spline knots and rulers are left out.

The **Rect** tool snaps too, in the Scene view, when editing vertices, edges and faces and when editing UVs: the handle you drag lands on the snap target, seen on the rect's plane. Drag a corner or a side to stretch the rect to a target. To move it onto one, drag inside the rect when editing vertices, edges and faces: the **Pivot Anchor**'s circle is what lands on the target; when editing UVs, drag the center. The circle itself snaps too as you drag it, also to the vertices and edges of the selection, and ++ctrl++ puts it on the nearest corner, side middle or center of the rect. Like **Move**, it leaves out the components you are moving; when editing UVs nothing moves in 3D, so it snaps to the selected faces' own vertices and edges too, and you can fit the rect, and the UVs with it, to a selected face. The rotation handle doesn't snap; hold ++ctrl++ to turn it in steps. When nothing is in reach, ++ctrl++ still moves and scales in steps.

### :lucide-arrow-down-to-dot: Projected snaps

With **Ruler** on, **Projected Edge** projects onto rulers too: a line ruler like an edge (its whole line), a circle or an arc onto its whole circle. Where the circle offers two places to land, the snap takes the one on the part of the curve under the cursor, and the rest of an arc's circle shows dashed.

**Projected Face** lands on the surface of the face as it's drawn, even when the face isn't flat. The point has to fall inside the face: when the pivot isn't over the face under the cursor, it lands on the face of that mesh it is over, and with nothing of the mesh on its axis there's no snap. Faces that move with the selection aren't targets.

**Projected Edge** and **Projected Face** each have two more options, shown right under them in the snapping options:

**Individual Origins**
:   Projects every selected element from its own origin, so each one lands on the target: a vertex, the middle of an edge or the center of a face. Off, the whole selection moves as one with the projection of its pivot. It applies when you move components with the **Move** tool; with [Proportional Transform](#transform-options), and for pivots and objects, the selection still moves as one.

**Projection Offset**
:   Leaves a gap, in meters, between what is projected and the target, along the projection axis and on the side it started from. It stops short of the target however far you drag; negative values go past it. The dashed line of the snap highlight spans the gap.
