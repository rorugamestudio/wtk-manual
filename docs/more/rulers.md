---
icon: wtk/ruler
---

# Rulers

Rulers are construction lines, circles, arcs and grids that you draw in the Scene view to measure lengths and angles and to line things up. Mesh components, spline knots and other rulers snap to them. They're guides for the editor only: they belong to :wtk-component-ruler-group: **Ruler Group** objects tagged **EditorOnly**, so builds leave them out.

With the **Ruler** option of [Snapping](../modelling/transform.md#snapping) on, the snapping takes rulers as mesh geometry: their lines, circles and arcs are edges, their ends, centers and crossings are vertices, and the middles of lines and arcs are edge centers. A grid's lines are edges too, every crossing of its lines (subdivisions included) is a vertex, and the middle between two neighbouring crossings is an edge center; its center is a vertex, and other rulers cross it at its border. The **Vertex**, **Edge**, **Edge Center** and **Projected Edge** modes snap to them with their own tolerances, so turn on the modes you want along with **Ruler**.

## :wtk-ruler: Ruler Tools

The **Ruler Tools** overlay sits on the Scene view's left toolbar by default and works in every tool context:

:wtk-ruler-show: **Show Rulers**
:   Draws the rulers of the visible ruler groups and lets the snapping use them (the **Ruler** option of [Snapping](../modelling/transform.md#snapping)). On by default.

:wtk-ruler-edit: **Edit Rulers**
:   Turns on the **Edit Rulers** tool to select and change rulers. See [Editing rulers](#editing-rulers).

:wtk-ruler-line: **Line Ruler**, :wtk-ruler-circle: **Circle Ruler**, :wtk-ruler-arc: **Arc Ruler**, :wtk-ruler-grid: **Grid Ruler**
:   Draw a new ruler. See [Drawing rulers](#drawing-rulers).

:wtk-ruler-groups: **Ruler Groups**
:   The list of ruler groups. See [Ruler groups](#ruler-groups).

:wtk-more: **Ruler Options**
:   **Placement Plane**: the plane new rulers are drawn on when nothing under the cursor is snapped to, shared with [Create Primitive](../modelling/primitives.md#creation-options). **Face Surface** uses the surface under the cursor, and an orthographic side view uses the plane facing it. **Line Angle Lock (Shift)**: the angle step a line turns in while ++shift++ is held, 45° by default. **Arc Angle Step**: the step an arc's sweep turns in, 15° by default. **Grid Cell Size**: the side of the square cells of the next grids, 1 by default. **Grid Subdivisions**: how many parts each cell side is divided into by fainter lines, 4 by default (1 for none).

## :lucide-pencil-ruler: Drawing rulers

Click **Line Ruler**, **Circle Ruler**, **Arc Ruler** or **Grid Ruler**, then press and drag in the Scene view, or click and click. While the tool is on, its icon follows the cursor in the Scene view, so you can see which kind of ruler a click starts:

- A **line** goes from its first point to its second. Hold ++shift++ while you place or drag its end to turn it in steps of **Line Angle Lock (Shift)**, in the placement plane.
- A **circle** goes from its center out to a point on it.
- An **arc** goes from its center to where it starts, then around to where it ends, in steps of **Arc Angle Step** unless the point snaps to something or you hold ++ctrl++. A half turn makes a semicircle.
- A **grid** takes three points: its first corner, then the end of its width, which sets both its width and its angle (++shift++ turns it in steps of **Line Angle Lock (Shift)**, as for a line), then a click to either side of that line for its depth. Its width and depth come in whole cells of **Grid Cell Size** unless the point snaps to something or you hold ++ctrl++; a grid can then end part way into a cell. The cells start at its first corner, with **Grid Subdivisions** drawn fainter inside them. A very large grid leaves out its subdivisions, and then some cell sides, so its lines stay readable.

Points snap like the rest of the toolkit (vertices, edges, other rulers, the grid and increments). With nothing to snap to, they land on the surface under the cursor or on the placement plane. Labels show the ruler's size and angle as you draw it.

You can change the snapping in the middle of a ruler: ++shift+v++ turns it on or off, and while you hold ++v++ the points snap even with snapping off. The point under the cursor follows right away.

++esc++ drops the ruler being drawn, and with none, stops drawing. Otherwise the tool stays on for the next ruler. New rulers go to the group picked in [Ruler Groups](#ruler-groups); with no group yet, the first ruler makes one named **Rulers**.

A ruler tool and spline creation don't run at the same time. Turning on a ruler tool turns off :wtk-new-splines: **Create Splines**, [freeform drawing and shapes](../splines/spline-container.md#freeform-drawing), and the spline being drawn is finished. Turning any of them on turns the ruler tool off.

## :lucide-ruler-dimension-line: Measurements

The ruler under the pointer shows its measurements, also when you aren't editing rulers: **L:** a line's length, **R:** a circle's or an arc's radius, **W:** and **D:** a grid's width and depth, and **A:** a line's or a grid's angle or an arc's turn. On an infinite line the label follows the pointer. A group's **Size** and **Angle** options show them on every ruler all the time.

A line's angle is measured in its group's space: degrees from the group's X axis about its Y axis, turning the way a Y rotation does (0 along +X, 90 along -Z). A grid's angle is the turn of its width side about its normal, measured the same way on a grid lying flat in its group. Finite lines have a short tick through each end, and arcs draw their radii from the center to both ends.

A group's **Offset** draws its finite lines away from the points they measure, by that many pixels whatever the zoom, with ticks that reach back to the points, so the ruler doesn't cover what it measures. It goes to the side the group's up axis points to on screen, and a negative offset to the other side. You pick the ruler along the line and its ticks, while its points and the snapping stay where the ruler measures. New groups start at 20 and groups saved by earlier versions at 0.

## :wtk-ruler-edit: Editing rulers

**Edit Rulers** is a tool like Unity's **Create Spline**: it sits in the **Tools** overlay of every tool context, and switching to it keeps the context you're in (GameObjects, **WTK: Editable Mesh**, **WTK: Splines**...). While it's on:

- **Click** a point to select it, or click a ruler along its line (a grid along a cell side) to select all its points. A grid has three: its first corner, the end of its width and the end of its depth. ++shift++ or ++ctrl++ adds or removes. **Drag** on empty space to select the points in a rectangle; they show as selected while you drag.
- The transform handle moves, turns and scales the selected points about the pivot, following the Scene view's **Center**/**Pivot** and handle rotation: **Local** lines it up with the first selected ruler, **Global** with the world. Moving with the handle snaps like the Modelling **Move** tool, and ++v++ forces it.
- **Drag** a selected point or ruler to move the selection, with snapping. Dragging only a grid's width end or depth end resizes the grid in its plane, in whole cells as when you draw it, and ++shift++ turns its width in angle steps.
- Fields on the selected rulers let you type a line's length and angle, a circle's or an arc's radius, an arc's turn, and a grid's width (**W**), depth (**D**), angle (**A**), cell size (**C**) and subdivisions (**S**); press ++enter++ to apply. A line keeps its start, a curve keeps its center and start, and a grid keeps its first corner. An **Infinite** toggle next to a line's angle makes it carry on past both points, as far as the view goes, or end at them again.
- ++delete++ removes the rulers with selected points, ++ctrl+d++ duplicates them in place and selects the copies, ++f++ frames the selection and ++ctrl+a++ selects every ruler point.
- ++esc++ cancels a drag or clears the selection. With nothing selected, ++esc++ leaves the tool, as do another tool (++w++, ++e++, ++r++...) and **Edit Rulers** on the overlay.

Outside this tool, rulers only change through their [Ruler Group](#ruler-group-component) component.

## :wtk-ruler-groups: Ruler groups

**Ruler Groups** on the overlay opens the list of the ruler groups in the scene (or in the open prefab). Each row has:

| Column | What it does |
|---|---|
| Arrow | Opens the list of the group's rulers. |
| Radio button | New rulers go to this group. |
| Color | The color the group's rulers are drawn in. |
| **Group** | The group's GameObject name: type to rename it. |
| **Rulers** | How many rulers the group holds. |
| **Visible** | Draws the group's rulers and snaps to them. Off, they're kept but hidden. |
| **Size**, **Angle** | Always show the rulers' sizes and angles, not only on the ruler under the pointer. |
| **Dashed** | Draws the group's rulers dashed instead of solid. |
| **Offset** | How far from their points the group's finite lines are drawn, in pixels, from -200 to 200. See [Measurements](#measurements). |
| Trash | Deletes the group and its rulers (its GameObject too, when it holds nothing else). |
| Select | Selects the group's GameObject and pings it in the Hierarchy. |

Open a group to list its rulers: each shows its number and kind, and fields for its measures (a line's length, angle and **Infinite**, a curve's radius, an arc's turn, a grid's width, depth, angle, cell size and subdivisions), with a button that frames it in the Scene view and one that deletes it. **New Group** adds an empty group at the origin, and new rulers go to it. Every change can be undone.

## :wtk-component-ruler-group: Ruler Group component

A **Ruler Group** holds rulers in its own local space, so moving, turning or scaling its object moves its rulers with it. Add one with **New Group** in the list, or with **Add Component > World Toolkit > Ruler Group**. Its GameObject is tagged **EditorOnly**.

**Color**, **Visible**, **Always Show Measurements**, **Dashed**, **Always Show Angle**, **Line Offset**
:   The same options as in the [Ruler Groups](#ruler-groups) list.

**Rulers**
:   The group's rulers. Each has a **Kind** (**Line**, **Circle**, **Arc** or **Grid**) and the fields of its kind: a line's **Start**, **End**, **Infinite**, **Length** and **Angle**; a curve's **Center**, **Start Point** (a point on the curve, which sets the radius and where an arc starts), **Normal** (the axis it turns about) and **Radius**; an arc's **Sweep (degrees)** (negative turns the other way); a grid's **Origin** (its first corner), **Width End** (the end of its width side), **Normal** (the side its plane faces), **Depth** (how far it reaches from its width side; negative reaches to the other side), **Cell Size**, **Subdivisions**, **Width** and **Angle**.
