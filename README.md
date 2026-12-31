# Cast iron

Dark, slightly rough cast iron for Blender and Cycles. Use it for pots, stoves, firebacks and grates.

This repository has materials only, with no models.

![A cast iron pot close up](images/preview.jpg)

## Files

| File | Textures |
|---|---|
| `Cast iron.blend` | 8K, for close-ups |
| `Cast iron - 4K.blend` | 4K, for normal shots |
| `Cast iron - 1K.blend` | 1K, for backgrounds |

## How to use it

Keep the `maps` folder beside the files.

1. Link or append **Cast iron** from one of the files.
2. Give your model a UV map called `UVMap`, scaled so that 1 UV unit is 1 metre.

[Cooking pot](https://github.com/StoryUniverseStudio/cooking-pot) is an adjustable model that already has everything set up.

**Scale:** the texture repeats every 40 cm. That size was chosen by eye.

### Optional: wear and dirt

If your model has these point attributes, from 0 to 1, the material responds to them. Without them, it looks clean.

| Attribute | Shows |
|---|---|
| `soot` | Smoke black, with no shine |
| `wear` | Paler, rubbed iron |
| `rust` | Orange-brown rust |
| `grime` | Dirt |
| `cavity` | Darker seams and corners |

The maker doesn't label the texture as cast iron. It was chosen because it looks like it. The grain of the casting has to be modelled.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and texture sources are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

The 8K images are unchanged apart from their file names, and one that was saved again slightly smaller, to fit on GitHub. The smaller sizes were made from them. The colour is adjusted, and the soot and rust are added, in the material.

All textures were made by [ambientCG](https://ambientcg.com/) and released under CC0. No credit is required, but they deserve it.

| Used for | Texture | Original | Also listed at | Download used |
|---|---|---|---|---|
| Cast iron | Metal 046B | [ambientCG](https://ambientcg.com/a/Metal046B) | [CC0 Textures](https://cc0-textures.com/t/cc0t-metal-046-b) | [8K JPG](https://ambientcg.com/get?file=Metal046B_8K-JPG.zip) |

See [ambientCG's licence page](https://docs.ambientcg.com/license/) for their terms.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, chose the textures, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.
- **What isn't from this process:** the texture images, which are ambientCG's work, as credited above.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.2:** `asset.json` now lists every material and its settings. The materials are the same
- **1.0.1:** adds tags and a thumbnail to asset.json. The Blender files are the same
- **1.0.0:** first version
