# FreeCAD macros

Small [FreeCAD](https://www.freecad.org) macros for everyday 3D printing work.

| Macro | What it does |
|---|---|
| [MeshToBody](MeshToBody.FCMacro) | Turns an STL, OBJ or PLY mesh into an editable Part Design Body in one click |

Tested with FreeCAD 1.1.4 on macOS.

## Installation

1. Download [`MeshToBody.FCMacro`](MeshToBody.FCMacro).
2. Put it in your FreeCAD macro folder. The folder is shown under **Macro → Macros…** in FreeCAD. For version 1.1 it is usually:

   | System | Folder |
   |---|---|
   | macOS | `~/Library/Application Support/FreeCAD/v1-1/Macro` |
   | Linux | `~/.local/share/FreeCAD/v1-1/Macro` |
   | Windows | `%APPDATA%\FreeCAD\v1-1\Macro` |

3. Open **Macro → Macros…**, select the macro and run it.

The folder belongs to one FreeCAD version, so you may need to copy the macro again after an upgrade.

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
