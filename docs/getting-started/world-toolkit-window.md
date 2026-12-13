---
icon: wtk/world
---

# The World Toolkit Window

Most of World Toolkit is driven from one window. Open it from **Window > World Toolkit > Open**, and dock it next to the Inspector so it stays at hand.

## :lucide-layout-grid: Modules

The bar at the top of the window switches between modules:

| Module | What it's for |
|---|---|
| :wtk-modelling: [Modelling](../modelling/index.md) | Create primitives and edit meshes in the Scene view. |
| :wtk-roads: [Roads](../roads/index.md) | Draw roads and junctions. |
| :wtk-buildings: [Buildings](../buildings/index.md) | Generate and edit modular buildings. |
| :wtk-terrain: [Terrain](../terrain/index.md) | Shape terrains with stamps. |
| :wtk-more: [More](../more/index.md) | Splines, spawners and other extra tools. |

!!! info "One module at a time"
    The active module decides what you can click and edit in the Scene view: switching to **Roads** lets you work on road splines, switching to **Terrain** lets you work on stamps, and so on. Closing the window turns all module tools off. Maximizing another view (++shift+space++) hides the window without closing it: the active module's tools and the Scene view's gradient background, grid coordinates and world origin lines stay on until you restore the view.

The window remembers the last module you used while the editor stays open. Its collapsible sections remember whether you left them open or closed, even after you restart the editor.

## :wtk-context-tips: Context tips

While a module is active, a small panel in the Scene view shows tips for what you're doing right now: which tool is active, what clicking and dragging will do, and which keys are available. When you're not sure what a click will do, look there first.

You can turn the tips off in the Modelling **Settings** tab, under **Scene View Overlays > Show Context Tips**.

## :lucide-pipette: Picking in the Scene view

Fields that hold a scene object or a spline, such as a loft's rails or its **Neighbour**, have a small eyedropper button after them. Click it, then click in the Scene view to fill the field with what's under the cursor:

- Spline fields pick a spline path by its line. Every path you can pick shows faintly, and the one under the cursor is highlighted.
- Object fields pick the clicked object, or the component of the field's type on it or on one of its parents. A field of a component type, or one that only accepts some objects, offers just those: they're tinted, objects in front of them don't get in the way, and empty objects show as dots you can click. Some fields also say why an object can't be picked: under the cursor it turns red, with the reason next to it, and when nothing in the scene fits, the context tips say so.

A label next to the cursor names what a click would pick. While you pick, the move, rotate and scale handles are hidden so they don't take the click, and the context tips say what to click. Press ++esc++, or click the eyedropper again, to stop without picking. The change can be undone like any other edit of the field.

!!! tip "In your own scripts"
    Add `[PickInScene]` (namespace `WorldToolkit.Common`) to a serialized field to give it the eyedropper in the Inspector. It works on references to GameObjects and components, on spline references (`SplineRef`), and on lists of them.

## :lucide-timer: Rebuild settings

Roads, buildings, terrain stamps, spawners and Boolean Stacks rebuild as you edit them, and splines redraw. Each module's **Settings** tab has its own **Rebuilds** section that controls how often that happens while you drag, so a heavy module can wait while a light one updates live:

**Rebuild Debounce**
:   While the mouse is held down, waits until you stop moving before rebuilding. Releasing the mouse always applies the pending rebuild.

**Mouse Down Idle (s)**
:   How long you have to hold still, while dragging, before a rebuild happens. 1.5 seconds by default. Only used with **Rebuild Debounce** on.

**Update Interval (ms)**
:   With debounce off, the minimum time between rebuilds (16.6 ms by default, about once per frame). Zero rebuilds on every editor update.

!!! tip "Live feedback or smooth dragging"
    Turn debounce off for live feedback on small scenes, and keep it on for heavy roads, buildings or large terrains.

## :lucide-settings: Settings

Your World Toolkit preferences can be moved between machines or shared with your team. The commands are available in the window tab's menu (the three dots or right-click menu on the window title) under **Settings**, and in the **Settings Files** section of the [More](../more/index.md) module's **Settings** tab:

| Command | What it does |
|---|---|
| :lucide-upload: **Export Settings…** | Saves all World Toolkit settings to a `.json` file. |
| :lucide-download: **Import Settings…** | Loads settings from a `.json` file. Settings this version doesn't know are skipped, and the Console says how many. |
| :lucide-rotate-ccw: **Restore Default Settings** | After asking for confirmation, replaces all World Toolkit settings with the defaults that ship with World Toolkit. |

!!! note
    Import and restore reload the editor scripts, so every module picks up the new settings.

## :wtk-world: About World Toolkit

The **About World Toolkit** window opens by itself once, the first time the editor loads World Toolkit in a project. Open it again at any time from **Window > World Toolkit > About**, or from **About World Toolkit** in the window tab's menu.

It shows the installed version, links to this manual, to [@rorugamestudio on X](https://x.com/rorugamestudio) and to the Unity Asset Store, and a set of quick tips. Page through the tips with **Previous** and **Next**, by clicking the dots between them, or with ++left++ and ++right++. Each time the window opens it starts on the next tip.

**Show on startup**
:   Opens the window every time the editor starts. Off by default. The choice is saved in the project's `UserSettings` folder, so it only applies to you.
