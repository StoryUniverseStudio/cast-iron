# Cast iron: notes for AI agents

Dark, slightly rough cast iron for Blender and Cycles. There are no models here. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Cast iron.blend", link=True, relative=False) as (src, dst):
    dst.materials = ['Cast iron']
material = dst.materials[0]
```

## What to rely on

- **Materials:** **Cast iron**. The names are the same in every file.
- **UVs:** it reads a UV map called `UVMap`, where 1 unit is 1 metre. It repeats every 0.4 m.
- **Object scale** should be 1, because stains use object coordinates.
- **Optional point attributes, 0 to 1:** `soot`, `wear`, `rust`, `grime` and `cavity`.

## Change it

- There's no build script. Edit the material in Blender, in all three files, so they stay the same apart from their images.
- Test on [Cooking pot](https://github.com/StoryUniverseStudio/cooking-pot), close up and from a few metres away.
- Keep the material names the same, because other scenes link to them by name.
