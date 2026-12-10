---
icon: wtk/component-editable-mesh
---

# Editable Meshes

Every mesh you edit with the Modelling tools has an :wtk-component-editable-mesh: **Editable Mesh** component. It stores the mesh as faces you can edit (quads and polygons, not only triangles) and rebuilds the Unity mesh whenever you change it.

## :lucide-circle-plus: Getting an Editable Mesh

There are three ways:

- **Create a primitive** from the Modelling **Create** tab, or from **GameObject > World Toolkit > Modelling**. See [Primitives](primitives.md).
- **Convert an existing mesh.** Right-click the **Mesh Filter** component of any object and choose **Convert to WTK Mesh**, or select the object and click **Convert to WTK Mesh** at the top of the **Topology** tab. With a primitive or a Boolean Stack selected, the same button reads **Make Editable**.
- **Add the component** manually: **Add Component > World Toolkit > Modelling > Editable Mesh**.

!!! note
    Skinned meshes and meshes with blend shapes can't be converted. Bake them to a static mesh first.

## :lucide-sliders-horizontal: The inspector

**Source Asset**
:   The `.emesh` asset that holds the mesh data, when it's stored outside the scene. Empty when the data is stored in the component. See [Mesh data and `.emesh` files](#mesh-data-and-emesh-files).

Meshes made by a generator (a primitive, a [Boolean Stack](booleans.md) or a [decal](decals.md)) say so in the inspector: *This mesh is controlled by its generator. Use Make Editable to edit its topology.*

Select several Editable Meshes to change their settings together. A setting they don't share shows a dash (—) until you give it a value, and changing one axis of **Auto UV Scale** keeps each mesh's other axis. A setting that one of the selected meshes can't take, such as **Auto UV** on a primitive, stays locked for the whole selection. Turning **Auto UV** on asks once for all the meshes that would lose their manual UVs, and **Undo** reverts the change on all of them in one step.

### :lucide-blend: Shading

**Auto Smooth**
:   Smooths the shading across edges whose faces meet at an angle up to **Auto Smooth Angle**, and keeps sharper edges hard. Edges you marked hard stay hard either way (see [Normals and shading](editing-tools.md#normals-and-shading)).

**Auto Smooth Angle**
:   The angle limit, from 0 to 180 degrees. 30 by default.

### :lucide-grid-3x3: UV options

**Auto UV**
:   Generates UVs automatically from the mesh geometry.

**Auto UV Mode**
:   Use local-space or world-space coordinates for the automatic UVs. World space keeps texture scale consistent across objects of different sizes.

**Auto Bake Lightmap UVs**
:   Generates lightmap UVs (UV1) automatically. Unity's unwrapper takes a while on dense meshes, so while a mesh is being rebuilt over and over (a loft as you edit it, or a mesh whose vertices, edges or faces you move, slide or ++shift++-extrude, by dragging or with **Numeric Transform**), they wait until you stop: then they bake as a **Lightmap UVs** task in **Background Tasks**, whose **Cancel** stops after the mesh being baked. Meshes over 20,000 faces wait for the scene to be saved instead. Pending meshes always bake before their scene is saved and before lighting is baked.

See [UVs](uvs.md) for manual UV editing.

## :wtk-component-editable-primitive: Editable Primitives

Primitives keep their parameters in an :wtk-component-editable-primitive: **Editable Primitive** component, next to the Editable Mesh. Its inspector shows the parameters of the primitive's **Kind**: sizes, segments, the vertex color, the UV offset, scale and rotation, and the spline settings of spline stairs, tubes, surfaces and [lofts](loft.md). Changing a value rebuilds the mesh right away: a typed value applies when you press ++enter++ or leave the field, and a slider applies while you drag it. Right-click the component and choose **Force Rebake** to rebuild it from its parameters on demand.

Cylinders, cones, spheres and tori also have a **Pivot**: **Base** puts the pivot on the base they stand on, **Center** in the middle of their height. Changing it in the inspector moves the pivot, not the primitive. Primitives drawn with [Create from Center](primitives.md#creation-options) start with **Center**.

While a mesh is controlled by its primitive, its vertices, edges and faces can't be edited directly. Click **Make Editable** at the top of the **Topology** tab to turn it into a regular Editable Mesh and edit the topology. After that, the primitive parameters are gone.

### :wtk-primitive-handles: Scene view handles

Select primitives with a transform tool (**Move**, **Rotate**, **Scale**, **Rect**, **Transform** or the **View** tool) while the :wtk-modelling: **Modelling** module is active in the World Toolkit window, and small cubes appear on them. Drag one to change a parameter right in the Scene view. Planes, cubes, circles, custom polygons, cylinders, cones, spheres, tori, arches and stairs have them; spline stairs, tubes, surfaces and lofts don't. They are hidden while you draw a new primitive and when the Scene view's gizmos are off.

| Primitive | Handles |
|---|---|
| **Plane** | **Width** and **Depth**, one on each side. |
| **Cube** | **Width** and **Depth** on each side, **Height** on top. The base has none: the pivot and the **Move** handle are there. |
| **Circle**, **Custom Polygon** | **Radius**, on the corner nearest you. |
| **Cylinder** | **Radius** on its side, **Inner Radius** and **Height** on the top cap, and the start and end of **Arc Degrees** on the top rim. |
| **Cone** | **Radius** on the base, **Height** at the tip. |
| **Sphere** | **Radius**, on the equator. |
| **Torus** | **Outer Edge** and **Inner Edge**, each moving one edge of the ring while the other stays: they change **Radius** and **Thickness** together. The start and end of **Arc Degrees**. |
| **Arch** | **Radius** on the opening, **Wall Margin** on the outer border, **Thickness** on the wall's face, and the start and end of **Arc Degrees** on the opening. |
| **Stair** | **Width** on each side, **Depth** on the first step's riser and on the back, **Height** on the top step, and **Steps** (with **Count**) or **Step Height** (with **Height**) on the corner of the first step nearest you. That handle sits at the height the steps got: with **Count**, dragging it sets how many steps of about that height fit, and its field takes a number of steps. |

With the **Pivot** in the **Center**, cylinders and cones have a **Height** handle under the bottom too.

- Hovering a handle makes it grow and shows what it changes, with the current value: *Width 2.00 m*, *Arc Start 45°*. The value follows as you drag.
- Dragging a size keeps the opposite side where it is: the object moves to make up for it. Hold ++alt++ once the drag has started to change both sides evenly, around the middle. A radius, an inner radius and the wall margin grow around the center.
- ++esc++ cancels the drag. Each drag is one undo step.
- **Double-click** a handle to type its value: a field opens on it. ++enter++, or clicking elsewhere, applies the value as one undo step; ++esc++ closes the field without changing anything. A typed size also keeps the opposite side where it is.
- With **Use snapping outside Edit Mode** on in the [snapping](transform.md#snapping) options, the handles snap while snapping is on, or while you hold ++v++. The side you drag lands on the snap targets of the modes you chose, on other objects: the primitive you are changing isn't a target. With **Grid** or **Increment**, sizes go in steps of the **Grid Size**, and the ends of an arc turn in steps of the Scene view's rotation increment.

The :wtk-primitive-handles: **Primitive Handles** overlay shows in the Scene view while primitives that have handles are selected. Turn off its **Show Handles** to hide them.

## :lucide-layers-3: Modifiers

Modifiers build on an Editable Mesh without changing its faces, the way a thickness or a shell would be added in a 3D package. Add **Add Component > World Toolkit > Modelling > Editable Mesh Modifiers** to the object: it holds a stack of modifiers, each working on the result of the ones above it. The object renders and collides with the result, while the Editable Mesh keeps its own faces. You go on editing those in the Scene view, and the result is drawn live around them.

**Filters**
:   Named sets of faces that the modifiers pick from. Add one with **+** and choose its type, then give it a **Name**. A **Normal Direction** filter takes the faces whose normal lies between **Start Angle** and **End Angle** degrees from its **Direction**, measured in the object's **Local** space (the direction turns with the object) or in the **World**.

**Modifiers**
:   Applied from top to bottom. Add one with **+** and choose its type. Each has **Enabled** (off, it's skipped, and its entry turns red) and a **Scope**: the faces it works on, built step by step. Each step adds (**Add**) or removes (**Remove**) the faces of a filter. With no steps the modifier works on every face, and a first step that removes starts from every face.

**Rebuild**
:   Builds the result again now.

**Apply**
:   Makes the result the Editable Mesh's own faces and removes the component. It can be undone.

A warning at the top of the component tells when the result can't be built. The result is stored with the scene's other generated meshes (see [Scene Meshes](settings.md#scene-meshes)). Disable the component to see and render the Editable Mesh's own faces again.

### :lucide-layers-2: Shell

Moves the faces in its scope to give them a thickness. Their UVs, colors, normals and shading carry over.

**Amount**
:   How far the faces move, in the object's units (world units for **Absolute** in **World** space). A negative value grows the shell the other way.

**Direction**
:   **Normals**: every face moves along its own normal. **Absolute**: every face moves along one direction, the **Absolute Direction**, in **Local** or **World** **Space**.

**Even Thickness**
:   With **Normals**, keeps every face **Amount** away from where it was, moving corners further out. Off, corners move **Amount** along their average normal, which thins the shell at sharp corners.

**Keep Source Faces**
:   Keeps the original faces, flipped, so the shell closes a volume: a plane becomes a slab. Off, the faces just move, and the mesh grows (the top of a box rises). On by default.

**Rims**
:   Builds side walls along the open borders of the faces in scope, joining them to where they were.

## :lucide-combine: Combining and splitting objects

In the **Topology** tab, under **Modify**:

- :wtk-modify-merge-meshes: **Merge Meshes** merges the selected Editable Mesh objects into the active one. With two or more of them selected, it's also in the **EditableMesh** menu when you right-click in the Scene view while you aren't editing a mesh, and in the component's menu in the Inspector. Meshes made by a generator take no part until you make them editable.
- :wtk-modify-separate: **Separate** moves the selected faces into a new Editable Mesh object. The new object keeps only the material slots those faces use; the original keeps all of its own.

## :lucide-file-box: Mesh data and .emesh files

An Editable Mesh stores its data in the component, inside the scene, unless it has a **Source Asset**: an `.emesh` file in the project. Right-click the Editable Mesh component for the options:

**Export Mesh... / Import Mesh...**
:   Save the editable topology to a file, or load it back.

**Export to .OBJ...**
:   Save the mesh as a Wavefront `.obj` file for other 3D applications. Faces stay as you modelled them: quads and polygons aren't triangulated and neighbouring faces keep sharing their vertices, with the UVs and normals of each face corner and one material group per material slot. Hidden faces are exported too, and loose edges are kept as lines. Only faces with holes are written as triangles, because the format has no holes. The file is in the object's local space, and no `.mtl` file is written.

**Externalize To .emesh...**
:   Store the mesh data in a separate `.emesh` asset instead of inside the scene. Useful for large meshes, or to reuse the same mesh in several places.

**Embed Data Into Component**
:   The opposite: move the data from the `.emesh` asset back into the component.

To create an object from an `.emesh` asset, right-click the asset in the Project window and choose **Create EditableMesh From .emesh**.

Selecting an `.emesh` asset shows its mesh in the **Mesh Preview** at the bottom of the inspector: drag to orbit, middle-drag to pan, scroll to zoom and press ++f++ to frame it. **Iso** switches to an orthographic camera and **Grid** shows the floor grid. The bottom-left corner gives the mesh's size along **X**, **Y** and **Z** in meters, each letter in its axis color.

To move the data of every mesh in a scene out of the scene file automatically, see [Scene Meshes](settings.md#scene-meshes) in the Modelling settings.

### :lucide-package: Prefabs

When you create a prefab asset from objects whose Editable Meshes store their data in the component, World Toolkit moves each mesh's data into an `.emesh` file in a `<PrefabName>_EMeshes` folder next to the prefab, and links the mesh to it. This runs as a background task, with its progress in Unity's status bar.

!!! info "When `.emesh` files are written"
    Edits to a mesh that uses an `.emesh` asset are written to the file when you save the scene. Applying a prefab instance's overrides also writes them first, so the prefab's **Mesh Filter** keeps using the mesh imported from the `.emesh` file.

    Selecting vertices, edges, faces or UVs of such a mesh doesn't mark the scene as modified: the selection is kept in the `.emesh` asset and written with the next scene save. A mesh that stores its data in the component keeps its selection in the scene, so selecting still marks the scene as modified.

## :wtk-component-editable-mesh: EditableMesh Outliner

The **EditableMesh Outliner** lists every Editable Mesh of the open scenes in one table, to see where each one keeps its data and what needs attention. Open it from **Window > World Toolkit > EditableMesh Outliner**, or with **Open Outliner** under [Scene Meshes](settings.md#scene-meshes) in the Modelling settings.

Each row shows the object's scene, its **Storage** (in the scene or prefab, an `.emesh` in the scene's mesh folder, in another scene's folder, elsewhere in the project, or a missing source), its **Source File** and its size, how many objects use the same `.emesh`, its **Prefab**, what its **Mesh Filter** renders, the generator that made it (roads, junctions, decals, buildings), its vertex and face counts, and **Notes** about anything to look at: a missing source or prefab, unsaved `.emesh` edits, shared sources, prefab overrides. Click a **Source File** or **Prefab** cell to ping it in the Project window.

**Show** filters the rows by storage, or to prefab instances, shared sources or rows with notes, and the search field by object, scene, source file or prefab name. **Scene Meshes** runs **Externalize Now**, **Internalize Now** and **Cleanup Unused** on the loaded scenes. The status bar counts the meshes by storage and what each scene's mesh folder holds.

Rows follow the selection both ways. Double-click a row, or press ++f++, to frame it in the Scene view; right-click a row to ping or reveal its source file, select every object that uses it, or ping its prefab.
