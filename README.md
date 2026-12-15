# FreeCAD macros

Small [FreeCAD](https://www.freecad.org) macros for everyday 3D printing work.

| Macro | What it does |
|---|---|
| [MeshToBody](MeshToBody.FCMacro) | Turns an STL, OBJ or PLY mesh into an editable Part Design Body in one click |

Tested with FreeCAD 1.1.4 on macOS.

## Installation

FreeCAD shows its macro folder under **Macro → Macros…**. For version 1.1 it is usually:

| System | Folder |
|---|---|
| macOS | `~/Library/Application Support/FreeCAD/v1-1/Macro` |
| Linux | `~/.local/share/FreeCAD/v1-1/Macro` |
| Windows | `%APPDATA%\FreeCAD\v1-1\Macro` |

The folder belongs to one FreeCAD version, so you may need to install the macro again after an upgrade.

### Option 1: Download

1. Download [`MeshToBody.FCMacro`](MeshToBody.FCMacro).
2. Put it in your macro folder.
3. In FreeCAD, open **Macro → Macros…**, select the macro and run it.

### Option 2: Git

Clone the repo and link the macro into the macro folder. FreeCAD then always uses the version in the repo, so `git pull` is all you need to update it.

1. Clone the repo to a place where it can stay:

   ```sh
   git clone https://github.com/afterwork-dev/freecad-macros.git ~/freecad-macros
   ```

2. Link the macro. If you cloned to a different folder, change the first path.

   macOS:

   ```sh
   mkdir -p "$HOME/Library/Application Support/FreeCAD/v1-1/Macro"
   ln -s "$HOME/freecad-macros/MeshToBody.FCMacro" "$HOME/Library/Application Support/FreeCAD/v1-1/Macro/"
   ```

   Linux:

   ```sh
   mkdir -p "$HOME/.local/share/FreeCAD/v1-1/Macro"
   ln -s "$HOME/freecad-macros/MeshToBody.FCMacro" "$HOME/.local/share/FreeCAD/v1-1/Macro/"
   ```

   If you get "File exists", a copy or link is already there. Delete it and run the command again.

   On Windows, copy the file into the macro folder instead, and copy it again after each update.

3. In FreeCAD, open **Macro → Macros…**, select the macro and run it.

To update later:

```sh
git -C ~/freecad-macros pull
```

### Add a toolbar button

1. Open **Tools → Customize → Macros**, select the macro file, give it a name and click **Add**.
2. On the **Toolbars** tab, choose the **Macros** category and add it to a toolbar.

## MeshToBody

Models from sites like Printables often come only as STL files, which FreeCAD can't edit directly. This macro does the usual conversion steps for you:

import → repair → shape → solid → refine → Body

### Usage

- **With nothing selected**, the macro asks for one or more mesh files.
- **With meshes selected in the tree**, it converts those.

You get a Body that you can sketch on, pad and pocket. The original mesh is kept but hidden, and one undo reverts the whole conversion.

If the model page also offers a STEP file, use that instead. It imports as a real solid with true curves.

### Doing it by hand

These are the same steps the macro runs, in case you want to do them yourself or a mesh needs special care:

1. **Import:** choose **File → Import** and pick the mesh file. FreeCAD reads the dimensions as millimetres.
2. **Repair:** in the **Mesh** workbench, select the mesh and open **Meshes → Analyze → Evaluate and Repair Mesh**. Check everything and repair what it finds.
3. **Simplify (optional):** if the mesh has more than about 50,000 triangles, reduce it with **Meshes → Decimation**. Then check it again as in step 2, because this can open up flat parts.
4. **Shape:** in the **Part** workbench, select the mesh and choose **Part → Create Shape From Mesh**. The macro uses a tolerance of 0.01 mm.
5. **Solid:** select the new shape and choose **Part → Convert to Solid**.
6. **Refine:** select the solid and choose **Part → Create a Copy → Refine Shape**. This merges the triangles on flat faces, so you can sketch on them.
7. **Check:** select the refined solid and run **Part → Check Geometry**. It should show a solid without errors.
8. **Body:** in the **Part Design** workbench, select the refined solid and create a new body. The solid becomes its base feature.
9. **Tidy up:** hide the mesh and the shapes from the steps in between.

If the file contains several parts, the macro converts each one separately. It then joins those that overlap and cuts out inner cavities.

### What it handles

- Small holes, flipped or duplicate triangles, and meshes that are inside out
- Inner cavities
- Several parts in one file: overlapping parts are joined, separate parts stay separate inside one Body

If a mesh can't be repaired, the macro says so and doesn't create a Body.

### Limits

- Round holes and curves stay faceted, because a mesh contains no true circles. To get a clean hole, fill it with a pad and cut a new one.
- It works best for mechanical parts. Figurines and other organic shapes convert, but are hard to edit.
- FreeCAD doesn't respond while the macro is running. Above 50,000 triangles, the macro offers to simplify the mesh first. If simplifying would damage the part, it uses all the triangles.

### Settings

These are at the top of the macro file:

| Setting | Default | Meaning |
|---|---|---|
| `SEW_TOLERANCE` | 0.01 mm | How far apart edges may be and still be joined |
| `MANY_TRIANGLES` | 50000 | Number of triangles above which the macro offers to simplify |
| `SIMPLIFY_DEVIATION` | 0.02 mm | Higher means fewer triangles and less accuracy |

## License

[MIT](LICENSE)
