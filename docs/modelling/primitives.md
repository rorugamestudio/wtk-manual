---
icon: wtk/create-cube
---

# Primitives

Primitives are the starting point for most models. Pick one in the **Create** tab of the Modelling panel, then draw it in the Scene view.

## :lucide-shapes: Available primitives

| | | |
|---|---|---|
| :wtk-create-plane: **Plane** | :wtk-create-cube: **Cube** | :wtk-create-circle: **Circle** |
| :wtk-create-cylinder: **Cylinder** | :wtk-create-cone: **Cone** | :wtk-create-sphere: **Sphere** |
| :wtk-create-torus: **Torus** | :wtk-create-arch: **Arch** | :wtk-create-freeform: **Free-form** |
| :wtk-create-stairs: **[Stair](#stair)** | | |

The buttons under **Spline Based** create meshes from a spline. Select a single object with a spline first:

:wtk-create-spline-stair: **Spline Stair**
:   Creates an editable stair along the selected spline. See [Spline Stair](#spline-stair).

:wtk-create-tube: **Tube**
:   Creates an editable tube along the selected spline.

:wtk-create-surface: **Surface**
:   Creates a surface that fills the area enclosed by the selected spline. See [Surface](#surface).

Spline stairs, tubes and surfaces rebuild whenever you edit their spline. Their settings (steps and caps for spline stairs, sampling, roll, twist and corner rounding for tubes) are in the [Editable Primitive](editable-meshes.md#editable-primitives) inspector.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/tube-primitive.webp">
    <source src="../assets/videos/modelling/tube-primitive.mp4" type="video/mp4">
  </video>
  <figcaption>Drawing a freeform spline and turning it into a tube.</figcaption>
</figure>

## :lucide-pencil-ruler: Drawing a primitive

1. Click a primitive in the **Create** tab.
2. **Drag** in the Scene view to draw its footprint. Hold ++ctrl++ while dragging to keep the footprint proportional.
3. For shapes with height (cube, cylinder, cone and so on), release the mouse, **move it** to set the height, and **click** to finish.

In an orthographic view where the height points straight at the camera (**Top**, or **Front** and **Left**), move the mouse up or down to set it: up pulls it toward you.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/primitive-creation.webp">
    <source src="../assets/videos/modelling/primitive-creation.mp4" type="video/mp4">
  </video>
  <figcaption>Drawing a plane, then a cube on top of it.</figcaption>
</figure>

The **Create Mesh Options** panel appears in the Scene view while you draw. Its title names the primitive (for example **Cube Options**). It shows the dimensions (**Width**, **Depth**, **Height**, **Radius**...) and the detail settings (**Subdivisions**, **Sides**, **Segments**). You can type exact values there.

Some primitives have extra options in that panel:

:wtk-create-cylinder: **Cylinder**
:   **Inner Radius** opens a hole through the center (0 makes a solid cylinder). **Arc Degrees** sets the start and end angles, for a partial cylinder. A **Height** of 0 makes it flat: a single-sided ring with no walls, or a disc when it's solid. Clicking without moving the mouse in the height step draws it flat too. The Editable Primitive inspector accepts 0 as well.

:wtk-create-torus: **Torus**
:   **Radius** goes to the center of the ring, and **Thickness** is the diameter of its round section. **Arc Degrees** works as for the cylinder.

:wtk-create-stairs: **Stair**
:   **Step Mode**, then **Steps** (with **Count**) or **Step Height** (with **Height**): the steps a new stair gets. See [Stair](#stair).

:wtk-create-arch: **Arch**
:   **Radius**, **Wall Margin** (the distance from the opening to the outer border of the wall), **Thickness**, **Arc Degrees** and **Segments**. **Radial Edges** divides the front and back walls into faces between the arch and the border. **Add Front Wall**, **Add Back Wall**, **Add Inner Band** and **Add Wall Caps** choose which parts are built.

**Create** in that panel builds the primitive again at the last footprint you drew. If you haven't drawn one yet, it uses the typed dimensions at the world origin. **Cancel** stops the creation.

### :wtk-create-freeform: Free-form

**Free-form** draws a flat polygon point by point:

- **Click** to add each point.
- Press ++enter++ or **right-click** to finish the shape.

Turn on **Freehand** in the **Create Mesh Options** panel to draw it in one stroke instead: **hold and drag** to trace the outline, then release to create it. The shape closes from the end of the stroke back to its start. Only the first point snaps, and it sets the plane the rest of the stroke is drawn on.

**Sample Distance**
:   The minimum distance between the points captured along the stroke.

**Simplification**
:   On release, points closer than this to the line through their neighbours are removed, so straight stretches keep only their ends. 0 keeps every captured point.

**Snap Following Points to Surface**
:   Places every point after the first on the surface under the cursor, clicked or drawn freehand, to draw a separate mesh over other objects. Where there is no surface under the cursor, the points stay on the plane started by the first point. Turn on **Snap First Point to Surface** too to start on the surface.

## :lucide-sliders-horizontal: Creation options

**Plane**, **Orient**, **Orient to First Step** and **Create from Center** are in the **Create Mesh Options** panel. **Snap First Point to Surface** is there too, and under **Create Options** in the **Create** tab, next to **Material** and **Vertex Color**.

**Plane**
:   The plane the footprint is drawn on: **XZ** (the ground), **XY**, **YZ**, or **Face Surface**, the surface under the cursor. In an orthographic view that looks along that plane, such as **Front** or **Left** with **XZ**, the footprint goes on the plane facing the view instead (**XY** in **Front**, **YZ** in **Left**).

**Orient**
:   How the new object is rotated: aligned with the plane it's drawn on (**Placement Plane**), so its height follows that plane's normal, or upright along the world axes (**World Up**).

**Orient to First Step**
:   The first drag sets the direction of one side, and a second step sets the depth. Useful for drawing boxes that are rotated to match something already in the scene.

**Create from Center**
:   For the round primitives (circle, custom polygon, cylinder, cone, sphere and torus): the first point is the center and the drag sets the radius, out to the cursor. With **Orient to First Step** the drag also sets the rotation, and there is no depth step. A cylinder, cone, sphere or torus drawn this way gets its pivot in the middle of its height (**Pivot** set to **Center** in its Editable Primitive inspector) instead of on its base.

**Snap First Point to Surface**
:   Places the first point on the surface under the cursor, even if snapping is off. The following steps stay on the plane started by that first point.

**Material** and **Vertex Color** (under **Create Options**)
:   The material and vertex color given to new meshes.

## :lucide-mouse-pointer-click: From the GameObject menu

**GameObject > World Toolkit > Modelling** creates primitives without drawing them:

- **Plane**, **Cube**, **Circle**, **Cylinder**, **Cone**, **Sphere**, **Torus**, **Custom Polygon**, **Arch** and **Stair** are created with their default size, at the center of the Scene view, or as a child of the object you right-clicked in the Hierarchy. They get the **Create Options** material.
- **Free Form** starts drawing a [Free-form](#free-form) shape in the Scene view.
- **Spline Stair from Spline**, **Tube from Spline** and **Surface from Spline** work like the **Spline Based** buttons, on the selected spline.
- **Loft from Splines** lofts the selected splines in selection order. See [Loft](loft.md#loft-from-splines).

## :wtk-create-stairs: Stair

**Stair** draws a straight flight of steps that fills a box, like a cube:

1. Click **Stair** in the **Create** tab.
2. **Drag** its footprint: **Width** across the steps, **Depth** along them. The stair climbs away from the corner where you started the drag, toward the opposite side.
3. Release, **move** the mouse to set the **Height**, and **click**.

Its pivot is in the middle of its base, like the cube's. Its settings are in the Editable Primitive inspector:

**Width**, **Depth** and **Height**
:   The box the stair fills. **Height** is the whole rise, from the bottom to the top step.

**Stairs Step Mode**, **Stairs Steps Count** and **Stairs Step Height**
:   As for the [Spline Stair](#spline-stair): **Count** builds a set number of steps, **Height** rounds the height to steps of about **Stairs Step Height** and stretches or squeezes them to fit it. The read-only **Step Height**, **Step Count** and **Actual Step Height** below show what the steps got.

**Stairs Add Bottom Cap**, **Stairs Add Back Cap**, **Stairs Add Left Cap**, **Stairs Add Right Cap**, **Stairs First Step Is Ground Level** and **Stairs Last Step Is Wall Only**
:   As for the [Spline Stair](#spline-stair). With **Stairs First Step Is Ground Level** the first step lies on the ground, so the top step ends one step below **Height**.

In the Scene view, its [handles](editable-meshes.md#scene-view-handles) change the width, depth and height, and the handle on the corner of the first step changes the steps: drag it up or down to set the height of the steps. With **Count** that sets how many steps fit in the stair's height; with **Height** it sets **Stairs Step Height**.

## :wtk-create-spline-stair: Spline Stair

**Spline Stair** builds a staircase along a spline. Select the object with the spline and click **Spline Stair**: the stairs mesh is added to the spline object and follows its first path. The spline traces the stairs from end to end, and its height is the height the stairs climb or descend; draw it either way, from the bottom or from the top.

The knots split the spline into **flights** and **landings**:

- A segment whose two knots are at the same height (within 1 cm) is a **landing**: one flat face that follows the spline, with no steps. A curved landing follows the curve.
- Consecutive segments that climb, or descend, the same way make a **flight**. A flight's steps all have the same height, and each one sits where the spline reaches its height, so a straight segment gets treads of equal depth.

Its settings are in the Editable Primitive inspector:

**Stairs Spline** and **Stairs Spline Index**
:   The spline object, and which of its paths the stairs follow.

**Width**, **Stairs Expand From** and the width anchors
:   How wide the stairs are, and whether they spread from the spline's center, left or right side. **Stairs Start Width Anchor** and **Stairs End Width Anchor** set the width at each end from an object's position.

**Stairs Step Mode**
:   **Count** builds a set number of steps (**Stairs Steps Count**), shared among the flights by how much each one rises. **Height** builds steps of about **Stairs Step Height** (0.18 m for new stairs): each flight rounds its rise to a whole number of steps, then stretches or squeezes them to fit it exactly.

**Step Height**, **Step Count** and **Actual Step Height**
:   Read-only, under the step settings. With **Count**, **Step Height** shows the height the steps got. With **Height**, **Step Count** shows how many steps it made and **Actual Step Height** the height they really got. Flights of different rises can differ by a few millimetres, shown as a range.

**Stairs Add Bottom Cap**, **Stairs Add Back Cap**, **Stairs Add Left Cap** and **Stairs Add Right Cap**
:   Which closing faces are built: under the stairs, at the far end and along each side.

**Stairs First Step Is Ground Level**
:   Puts each tread at the height of the step's near end, so the first step lies on the ground.

**Stairs Last Step Is Wall Only**
:   Leaves the last step as a riser without a tread, for stairs that end against a floor of their own. It has no effect when the stairs end on a landing.

The risers face the lower step whichever way the spline is drawn.

## :wtk-create-surface: Surface

**Surface** fills the area enclosed by a spline path. Select the object with the spline and click **Surface**: the surface is created as a child of the spline object and fills its first path that has at least three knots.

Its settings are under **Surface** in the Editable Primitive inspector:

**Spline** and **Path Index**
:   The spline object, and which of its paths to fill.

**Fill**
:   How the inside is meshed: **Quad** (a grid of square cells **Quad Size** wide, cut to the outline), **Hex** (hexagonal cells of **Hex Size**), **Delaunay Subdivisions** (triangles about **Subdivision Size** wide, with heights interpolated from the outline), or **None** (a single polygon face).

**Curve Samples**
:   Points taken along each spline segment, from 1 to 64. Raise it for smoother curves.

**Flip**
:   Reverses every generated face, turning the surface and its shell inside out.

Under **Shell**, the surface can get a thickness:

**Shell**
:   The distance from the base to the extruded top. Zero keeps a single surface.

**Extrusion Direction**
:   The direction of the shell, in the spline's local space.

**Base Offset**
:   Moves the base along the extrusion direction before the shell is extruded.

**Add Top**, **Add Walls** and **Add Bottom**
:   Which parts of the shell are built.

Under **Materials**, each part can get its own material:

**Top Material**
:   The material of the surface, or of the shell's top. Empty keeps the renderer's first material.

**Wall Material** and **Bottom Material**
:   The materials of the shell's walls and bottom. Empty uses the top material.

When all three are empty, the renderer's materials are left as they are and the whole surface uses the first one.

!!! warning "If the surface doesn't appear"
    When a surface can't be built, the reason is written to the Console as a warning starting with *Surface:*, for example:

    - *Surface requires at least three spline knots.*
    - *Surface contour intersects or touches itself.* The outline crosses itself.
    - *Surface contour limit reached. Reduce curve samples.*

    Outlines don't have to be horizontal: an outline that stands vertical, or that overlaps itself seen from above, is meshed in the plane that fits it best.

## :wtk-component-editable-primitive: After creating

A new primitive keeps its parameters, so you can still change its size or number of segments in its **Editable Primitive** inspector. To edit its vertices, edges and faces, use **Make Editable** first. See [Editable Meshes](editable-meshes.md#editable-primitives).
