---
icon: wtk/select
---

# Selection

To edit a mesh you select its **components**: vertices, edges or faces.

## :lucide-component: Component modes

Pick the component type in the **Modelling Edit** toolbar in the Scene view, or with the keyboard:

| Key | Mode |
|---|---|
| ++1++ | :wtk-select-vertex: Vertices |
| ++2++ | :wtk-select-edge: Edges |
| ++3++ | :wtk-select-face: Faces |
| ++4++ | :wtk-modelling: Connected Faces |

**Connected Faces** works like **Faces**, but a face you click or box selects every face connected to it through the mesh's edges: a whole separate piece of the mesh at once, like the UV mode's **Connected 3D**. The highlight under the cursor already shows the whole piece a click selects. The selection is made of faces, so everything that works on faces works on it. Double-clicks don't apply in this mode.

Choosing a component mode switches Unity's tool context to **WTK: Editable Mesh**, where clicks select components instead of objects. ++m++ in the Scene view switches to it too, in the current mode, when an editable mesh is selected (see [Editing in the Scene view](index.md#editing-in-the-scene-view)).

## :wtk-select: Selecting

- **Click** a component to select it. The rest of the selection is cleared.
- **Drag** across empty space to box-select. While you drag, the components the box takes already show as selected, as they will be when you let go, with ++shift++ or ++ctrl++ applied. The selection itself only changes when you release the mouse, in one undo step, and a box that changes nothing leaves no undo step.
- **Click** empty space to deselect the components of the current mode.
- Hold ++shift++ to add to the selection, or ++ctrl++ to remove from it. Both work with clicks, double-clicks and box selection, and with either key held a click on empty space leaves the selection alone.
- With ++alt++ held, clicks go to the Scene view camera instead of selecting.
- ++q++ switches to the :wtk-select: **Select** tool.

When several components are under the cursor, a component on a face turned toward the camera wins over one on a face turned away. After that, the vertex or edge closest to the cursor wins, within its **Vertex Hitbox** or **Edge Hitbox** (see [Modelling Settings](settings.md#misc)), or the face closest to the camera. Components on faces turned away from the camera can only be picked when **Backface Picking** allows it (see [Backface Picking](#backface-picking)). Hidden components can't be selected.

Copies of a vertex or edge on the same spot, such as the separate vertices each face of an imported mesh keeps at a corner, the corner of a block resting on the ground, or a long edge running over shorter ones on the other side (a T-junction), are equally close to the cursor. Then the face under the cursor decides: hover the spot from inside a face to pick the vertex or edge that belongs to that face, in the same object or in another selected one. Away from their faces, the pick stays as above. The highlight and the click always agree.

The highlighted vertex or edge also **glows** into the faces it belongs to, fading away from it, so you can see which copy a click takes: a vertex or edge shared by several faces glows on all of them, a split copy only on its own face. Turn the glow off or change its color and size under [Preselection Glow](settings.md#preselection-glow).

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../../assets/videos/modelling/preselection-glow.webp">
    <source src="../assets/videos/modelling/preselection-glow.mp4" type="video/mp4">
  </video>
  <figcaption>At the foot of a wall, the edge or vertex under the cursor glows into the face it belongs to, the floor's or the wall's, and a click selects that one.</figcaption>
</figure>

### :lucide-mouse-pointer-click: Double-click

A double-click selects a whole group of components at once. What it selects depends on the component mode, and on whether you clicked another component of the same mesh first:

| Mode | Double-click | Click one, then double-click another |
|---|---|---|
| :wtk-select-vertex: Vertices | Just the vertex | The shortest path of vertices between the two |
| :wtk-select-edge: Edges | The edge loop through the edge. On an open border, the whole border | The edge ring when the two edges are opposite sides of the same face; the part of the ring between them when they lie further apart on the same ring; otherwise the shortest path of edges between them |
| :wtk-select-face: Faces | Every face linked to it | The face loop through both faces when they share an edge; otherwise the shortest path of faces between them |

- The result replaces the selection. Hold ++shift++ to add it to the selection, or ++ctrl++ to remove it, for example ++shift++ + double-click to add a second edge loop.
- **Vertices:** the first vertex must still be selected when you double-click the second one, so hold ++shift++ for the double-click: click the first vertex, then ++shift++ + double-click the second.
- **Edges:** the first edge must be picked with a single click, not a box selection. It doesn't need to stay selected.
- **Faces:** the path starts from the face that was selected on its own, or else from the last face you clicked if it's still selected.
- The first click is remembered until you box-select, click empty space or switch component mode.
- **Path Diagonal** in the **Topology** tab ([Advanced Selection](#advanced-selection)) also applies to vertex and face paths made by double-clicking. Edge paths always follow the edges.

!!! info "Selecting UV islands from the Scene view"
    When the **Modelling Edit** toolbar shows its UV controls and the UV selection mode is **Islands** or **Connected 3D** (see [UVs](uvs.md#selecting-uvs)), clicking a face in the Scene view selects its whole island, and face double-clicks don't apply. **Connected Faces** does the same with the topology controls.

### :lucide-box-select: Box selection rules

The toolbar lets you decide what a box selection includes:

**Edges**
:   :wtk-box-intersect: **Intersecting** (any edge the box touches), :wtk-box-center: **Midpoint** (edges whose middle is inside the box) or :wtk-box-inside: **Fully Inside**.

**Faces**
:   A dropdown whose icon shows the current rule: :wtk-box-intersect: **Touching Box**, :wtk-box-center: **Center Only** (faces whose center is inside the box) or :wtk-box-inside: **Fully Inside**.

:wtk-supporting-edges: **Support Edges**, also in the toolbar, lets edge selection pick the support edges made with **Create Support Edge** (see [Cleanup](editing-tools.md#cleanup)). It turns on by itself when you create one.

### :wtk-backface-picking-visibility: Backface Picking

The **Backface Picking** dropdown, after the box selection rules in the Modelling Edit toolbar, says whether you can pick vertices, edges and faces on faces turned away from the camera. Its icon shows the current choice:

:wtk-backface-picking-off: **Off**
:   Never.

:wtk-backface-picking-visibility: **Respect Component Visibility**
:   As the **Backface** toggle of the vertex, edge or face row in [Components Visibility](settings.md#components-visibility) says. The default.

:wtk-backface-picking-always: **Always True**
:   Always, whatever the visibility settings.

It applies to the highlight and to the click alike, in every component mode of topology editing.

## :lucide-keyboard: Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ++ctrl+a++ | Select all |
| ++ctrl+i++ | Invert the selection |
| ++shift+period++ | Grow the selection |
| ++shift+comma++ | Shrink the selection |
| ++ctrl+d++ | Duplicate the selected components |
| ++delete++ or ++backspace++ | Delete the selected components |
| ++f++ | Frame the selected components. Pressed again while the view is still on them, it frames the handle (the pivot) up close, 1 m away; the next press frames the selection again. Topology and UV editing alike |

On macOS, use ++cmd++ instead of ++ctrl++.

## :wtk-selection-add: Advanced Selection

Found in the **Topology** tab:

**Loop**
:   Selects the loop that runs through the current selection.

**Ring**
:   Selects the ring of edges or faces around the current selection.

**Linked**
:   Selects everything connected to the current selection.

**Path**
:   Selects the shortest path between the first and the last selected components. Enable **Path Diagonal** to let the path cross faces diagonally, for straighter paths.

**Grow / Shrink**
:   Expands or reduces the selection by one step.

**Invert**
:   Selects everything that isn't selected, and deselects the rest.

**Similar**
:   Selects components similar to the current selection.

### :lucide-repeat: Convert Selection

**Convert Selection**, in its own section of the **Topology** tab, turns the current selection into another component type, for example from faces to their edges:

**Convert To**
:   The component type you want, out of the two you're not in.

**Approach**
:   Which components count:

    - From faces: **All** of their components, only the **Boundary** of the selected group (inner loops included), or only the **Interior**, leaving the group's boundary out.
    - From vertices or edges: components **Touching** the selection, or only those **Fully Contained** in it (all of their vertices or edges selected). Converting to vertices takes **All**.

Then click **Convert Selection**.

## :wtk-selection-filter: Selection Filter

Selects components by their properties:

| Filter | Selects |
|---|---|
| **Visible** | Components that aren't hidden. |
| **Unselected** | Everything currently not selected. |
| **Manifold** | Components that are part of a closed, clean surface. |
| **Non-Man.** | Non-manifold components, often the source of shading or export problems. |
| **Loose** | Vertices and edges that don't belong to any face. Edges embedded in a face by a Knife cut that stopped inside it, and their inner vertices, belong to that face and aren't selected. |
| **Boundary** | Components on an open border of the mesh. |
| **Interior** | Components that aren't on a border. |

## :wtk-visibility: Hiding components and objects

Hide parts of a mesh to reach what's behind them. Under **Visibility** in the **Topology** tab, the **Components** card has:

- **Hide Selected Components** and **Hide Unselected Components**.
- **Select *n* Hidden** selects the hidden components of the current type, and **Reveal *n* Selected** shows the selected hidden components again. The buttons count the components they affect, for example **Select 4 Hidden Faces**.
- **Reveal All Components** shows every hidden vertex, edge and face of the selected meshes at once, whatever the component type.

For whole objects, the **Mesh** card has:

- **Hide Mesh** hides or shows the selected objects, the same as the eye icon in the Hierarchy.
- **Isolate** shows only the selected objects.
- **Reveal** shows the other hidden objects again.

## :wtk-x-ray: X-Ray

The views of the selected meshes are grouped near the top of the Modelling Edit toolbar, under the Topology / UV switch: :wtk-x-ray: **X-Ray**, :wtk-exploded-faces: **Exploded Faces**, :wtk-textureless: **Textureless** and :wtk-face-orientation: **Face Orientation**. Each one is its own toggle, so you can turn on several at once.

The **X-Ray** button turns on an X-Ray view of the selected meshes. You can see and select components on the far side.

<figure markdown="span" class="wtk-ui-wide">
  ![A W-shaped mesh seen through in X-Ray](../assets/images/modelling/x-ray.webp){ loading=lazy }
  <figcaption>X-Ray: the selected mesh is see-through, so the edges and vertices on its far side show, as does what stands behind it.</figcaption>
</figure>

X-Ray only shows while you're editing a mesh, but it stays on: leave the editing context and come back, or restart Unity, and it's still active until you click **X-Ray** again.

## :wtk-exploded-faces: Exploded Faces

The **Exploded Faces** button, below **X-Ray** in the Modelling Edit toolbar, shows the selected meshes with their faces pulled apart: each face moves away from its place along its own normal. Faces hidden behind others, faces lying on top of each other and faces turned the wrong way become easy to spot.

<figure markdown="span" class="wtk-ui-wide">
  ![A W-shaped mesh with its faces pulled apart](../assets/images/modelling/exploded-faces.webp){ loading=lazy }
  <figcaption>Exploded Faces: the faces looking at the camera keep their material, the backs of the faces show in red through the gaps.</figcaption>
</figure>

- Faces looking at the camera keep the mesh's materials.
- Faces turned away from the camera are filled in red, with an outline. A face flipped the wrong way, or a copy of a face turned the other way, shows up in red. Through the gaps between the faces you also see the backs of the faces on the far side, in red too.

Only the view changes: the vertices, edges and selection stay where the mesh really is, and that's where you click and edit.

The arrow next to the button opens its options:

**Activate**
:   Turns the view on or off, like the button.

**Distance**
:   How far each face moves along its normal, in world units (0 to 1).

Like X-Ray, Exploded Faces only shows while you're editing a mesh, and it stays on until you turn it off. You can use both at once.

## :wtk-textureless: Textureless

The **Textureless** button, below **Exploded Faces** in the Modelling Edit toolbar, shows the selected meshes in one color, without their materials and textures, shaded by a light that follows the camera. With the textures out of the way the shape reads at a glance: faces turned toward the light are bright, the others darker, whatever their materials.

The arrow next to the button opens its options:

**Activate**
:   Turns the view on or off, like the button.

**Color**
:   The color the meshes are shown in.

**Flat Faces**
:   Shades each face by its own plane, so every face stands apart. Off, the shading follows the mesh's normals, smooth where the mesh renders smooth.

It works with the other views:

- With **Exploded Faces**, the faces pulled apart take the Textureless color instead of the mesh's materials.
- With **X-Ray**, the see-through meshes take the Textureless color, shaded, instead of the X-Ray blue.

Like the other views, Textureless only shows while you're editing a mesh, and it stays on until you turn it off.

## :wtk-face-orientation: Face Orientation

The **Face Orientation** button, the last of the views, draws the visible faces blue when you see them from the front and red when you see them from the back: a quick way to spot flipped faces. It stays on until you click it again.
