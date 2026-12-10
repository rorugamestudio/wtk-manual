---
title: Modelling
icon: wtk/modelling
---

# Modelling

The Modelling module lets you build and edit meshes directly in the Scene view, without leaving Unity. It's meant for blockouts, level geometry, props and any mesh you'd like to tweak in place.

Open it from the **Modelling** tab of the [World Toolkit window](../getting-started/world-toolkit-window.md).

## :lucide-panels-top-left: The Modelling tabs

The Modelling panel has five tabs:

:wtk-create-cube: **Create**
:   Create [primitives](primitives.md) (cubes, cylinders, stairs and more) and [Boolean Stacks](booleans.md).

:wtk-topology: **Topology**
:   Edit the selected mesh: [select](selection.md) vertices, edges and faces, [transform](transform.md) them and use the [editing tools](editing-tools.md). It also holds vertex color painting, materials, normals and cleanup tools.

:wtk-uv-grid: **UV**
:   Edit [texture coordinates](uvs.md).

:lucide-layers: **Loft**
:   Make and edit [lofts](loft.md), surfaces through a series of splines.

:lucide-settings: **Settings**
:   Colors, sizes and visibility of everything Modelling draws in the Scene view, snapping, and a few behavior options. See [Modelling Settings](settings.md).

The panel follows what you're doing: picking a primitive switches to **Create**, and starting to edit a mesh switches to **Topology**.

## :wtk-modelling-context: Editing in the Scene view

When you edit a mesh's vertices, edges or faces, Unity switches its **Tool Context** to **WTK: Editable Mesh**. A **Modelling Edit** toolbar appears in the Scene view with a :wtk-topology: Topology / :wtk-uv-grid: UV switch at the top, the component modes (vertices, edges, faces), the selection tool, vertex painting, and the X-Ray, Exploded Faces, Textureless and Face Orientation views.

To get there from the keyboard, select an editable mesh and press ++m++ in the Scene view: you edit it in the component mode you used last. Without an editable mesh selected, ++m++ does nothing. You can change the key in **Edit > Shortcuts**, under **World Toolkit**. While a Particle System is selected, ++m++ is left to Unity's particle playback.

Many tools also show an options panel in the Scene view (for example **Extrude Options**), where you tweak the operation and then press **Apply** or **Cancel**.

<figure class="wtk-video">
  <video controls muted loop playsinline preload="none" poster="../assets/videos/modelling/basic-mesh-edit.webp">
    <source src="../assets/videos/modelling/basic-mesh-edit.mp4" type="video/mp4">
  </video>
  <figcaption>Making a primitive editable, then moving and scaling its faces.</figcaption>
</figure>

!!! tip "Every tool, one right-click away"
    While editing a mesh, **right-click** in the Scene view (without dragging) to open **Modelling Tools**, a searchable list of every tool. See [Editing Tools](editing-tools.md#modelling-tools-search).

## :lucide-book-open: In this section

<div class="grid cards" markdown>

-   :wtk-component-editable-mesh:{ .lg .middle } **[Editable Meshes](editable-meshes.md)**

    ---

    The component behind every mesh you edit: getting one, its inspector, primitives and `.emesh` files.

-   :wtk-create-cube:{ .lg .middle } **[Primitives](primitives.md)**

    ---

    Draw cubes, cylinders, arches, stairs and other shapes in the Scene view, or build stairs, tubes and surfaces along splines.

-   :lucide-layers:{ .lg .middle } **[Loft](loft.md)**

    ---

    Surfaces through a series of profile splines, guided by rails or a centerline.

-   :wtk-component-editable-primitive:{ .lg .middle } **[Smart Surfaces](smart-surfaces.md)**

    ---

    Ground and open surfaces whose faces join themselves from points you add and move.

-   :wtk-select:{ .lg .middle } **[Selection](selection.md)**

    ---

    Pick vertices, edges and faces, grow and filter the selection, and hide what's in the way.

-   :wtk-transform-options:{ .lg .middle } **[Transform](transform.md)**

    ---

    Move, rotate and scale components, set pivots, type exact values and snap.

-   :wtk-modify-extrude:{ .lg .middle } **[Editing Tools](editing-tools.md)**

    ---

    Extrude, bevel, inset, knife and every other topology, shading, cleanup and material tool.

-   :wtk-uv-view:{ .lg .middle } **[UVs](uvs.md)**

    ---

    Automatic UVs, the UV View, seams, layout, projection and lightmap UVs.

-   :wtk-materials:{ .lg .middle } **[Material Palettes](material-palettes.md)**

    ---

    Sets of materials to switch between, inspect in 3D and give to faces and objects.

-   :wtk-component-boolean-stack:{ .lg .middle } **[Booleans](booleans.md)**

    ---

    Combine and cut meshes non-destructively with Boolean Stacks.

-   :wtk-component-mesh-decal-area:{ .lg .middle } **[Decals](decals.md)**

    ---

    Painted lines and patterned areas that follow splines and the surface below them.

-   :lucide-settings:{ .lg .middle } **[Modelling Settings](settings.md)**

    ---

    How meshes are drawn while you edit, snapping, where mesh data is stored, and rebuild timing.

</div>
