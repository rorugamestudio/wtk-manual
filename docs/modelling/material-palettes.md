---
icon: wtk/materials
---

# Material Palettes

A **Material Palette** is an asset that holds a set of materials you work with: the walls of a level, the surfaces of a street, the materials of one building. The **Material Palettes** window shows them, switches between palettes with one click and gives their materials to what you have selected.

Open the window with **Open Material Palettes** in the **Materials** section of the **Topology** and **UV** tabs, from the [Modelling Tools](editing-tools.md#modelling-tools-search) menu, from **Window > World Toolkit > Material Palettes**, or by double-clicking a palette asset.

## :lucide-swatch-book: Palettes

Each palette of the project is a tab at the top of the window.

- **+** makes a new palette and lets you type its name. It is saved beside the palette in use, or in `Assets/Material Palettes` for the first one.
- Click a tab to use that palette, or press ++page-up++ and ++page-down++ in the grid to go through them. The window remembers the palette you used last.
- Double-click a tab to rename it. Right-click it for **Rename**, **Duplicate**, **Select in Project** and **Delete**.

You can also make a palette from the Project window, with **Create > World Toolkit > Modelling > Material Palette**. A palette's changes are saved to its asset right away, and can be undone.

## :lucide-plus: Filling a palette

- Drag materials from the Project window into the grid, where you want them, or onto a palette's tab.
- Drag a texture to add a material made from it, the same as when you [drop a texture on faces](editing-tools.md#materials): when the texture already has materials, you pick one of them or make a new one. With several textures, you choose between the materials they already have and new ones.
- **Palette > Add Materials of the Selection** adds the materials of the selected objects and their children, and the ones selected in the Project window.

A palette holds each material once: adding one it already has selects it instead. Drag a material inside the grid to move it, and press ++delete++ to take it out of the palette (the material stays in the project). **Palette > Remove Missing Materials** takes out the entries whose material was deleted.

## :lucide-layout-grid: Tiles and 3D

**Tiles** shows each material as a flat tile with each of its textures once, whatever tiling the material gives them. **3D** shows it on a shape, the one picked in the inspection panel. The slider next to them sets how large the materials are.

## :lucide-paintbrush: Applying a material

Double-click a material, or press ++enter++, to give it to the selection:

- While you edit a mesh's faces, to the selected faces.
- With objects selected, to every material slot of the objects.

You can also drag a material out of the grid, onto an object, onto the [selected faces](editing-tools.md#materials) or into any material field, as you would from the Project window.

Right-click a material for **Apply** and **Select** (the same as the buttons under the inspection panel), **New Meshes**, which makes it the **Material** of the **Create** tab, and **Delete**, which takes it out of the palette (the material stays in the project).

## :lucide-search: Inspecting a material

Click a material to see it in the inspection panel, which works like Unity's own material preview. **Inspect**, in the toolbar, shows and hides the panel; it sits beside the grid in a wide window and below it in a tall one.

To make the preview larger or smaller, drag its title bar when the panel is below the grid, or the border between them when it is beside it. The window remembers a size for each.

The buttons in the panel's title bar, from left to right:

**Animate**
:   Keeps the view rendering, so materials that move with time, such as water or scrolling textures, are seen moving. It pauses while Unity is in the background.

**Shape**
:   Goes to the next shape: sphere, cube, cylinder, torus, capsule and plane. Right-click it for the list.

**Lights**
:   One light or two.

**Reflections**
:   What the material reflects: **None**, **Scene Sky** (the open scene's) or one of the scene's baked reflection probes. Metals look black with **None**.

The menu at the end has **Reset View**, which turns the shape and the light back and undoes the zoom.

| Action | What it does |
| --- | --- |
| Drag | Turns the shape. |
| Drag with the right button, or with ++shift++ | Turns the light. A yellow dot shows where it comes from. |
| Scroll | Zooms. |

**Apply** does the same as a double click, and **Select** selects the material in the Project window.
