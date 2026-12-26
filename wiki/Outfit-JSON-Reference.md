# Outfit JSON reference

The [[Outfit Tool|Outfit-Tool-Reference]] writes all of this for you. This page is for authors who want to do it by hand or understand the files.

## Three things make a mod

1. `manifest.json`, which tells DNA what to load.
2. An actor `ModActor` with tags, which tells MiroMenu which outfits the mod has.
3. One `.json` for each outfit, in the folder `Outfits`.

```
SB\DNA\Mods\YourName_OutfitName\
  manifest.json
  YourName_OutfitName_P.pak
  YourName_OutfitName_P.ucas
  YourName_OutfitName_P.utoc
  Outfits\
    MyOutfit.json
    MyOutfit.png        (cover: same name as the json)
```

## manifest.json

```json
{
    "name": "YourName_OutfitName",
    "version": "1.0.0",
    "author": "YourName",
    "games": ["Stellar Blade"],
    "worldActor": "/Game/Mods/YourName_OutfitName/ModActor.ModActor_C",
    "contentRoot": "/Game/Mods/YourName_OutfitName"
}
```

## ModActor

Make an empty **Actor** Blueprint at `/Game/Mods/YourName_OutfitName/ModActor`. In **Class Defaults > Actor > Tags**, add:

- `MiroMenu`
- one tag for each outfit: `YourName_OutfitName/Outfits/MyOutfit.json`

The first part of that tag is the folder name in `SB\DNA\Mods`. This is why the folder must not be renamed.

## Packaging label

Make a **Primary Asset Label** in the same folder:

- **Chunk ID**: a number no other label in your project uses. The tool starts at 200.
- **Cook Rule**: Always Cook.
- **Label Assets in My Directory**: on.
- **Explicit Assets**: your mesh, materials, textures and the other assets they need. Do not add stand-ins of game files.

Package the project, take `pakchunk<ID>-WindowsNoEditor` (`.pak`, `.ucas`, `.utoc`) and rename the three files to `YourName_OutfitName_P`.

## The outfit file

Keep every list, also the ones you do not use: leave them empty (`[]`).

### General

| Key | Meaning |
|---|---|
| `FormatVersion` | `1` |
| `Id` | Name of the outfit, the same as the file name without `.json` |
| `Name`, `Author`, `Version` | Text on the card. Latin letters only |
| `Description` | A short text |
| `Character`, `Part` | `"EVE"` and `"Body"` |
| `Category` | `"suits"` or `"bikini"` |
| `Tags` | Leave empty, or see [Icon without a cover](#icon-without-a-cover) |
| `Nsfw` | `true` or `false` |
| `Thumbnail` | Path of a game texture, used when there is no PNG. May be empty |
| `Mesh` | Full path of the Skeletal Mesh, with the name twice: `/Game/Folder/Mesh.Mesh` |

### Lists

Lists of one family have the same length and the same order: the third label belongs to the third slot. Slots are counted from 0.

| Keys | Meaning |
|---|---|
| `HideSlots` | Slots hidden at the start |
| `PartSlots`, `PartLabels`, `PartVisible` | Parts that can be hidden. If `PartVisible` is `false`, add the slot to `HideSlots` too |
| `PartLinks` | What each part does while it is visible, see below. Needs 0.18.0 |
| `ColorSlots`, `ColorParams`, `ColorLabels`, `ColorValues` | Color parameters. A value is `{"R": 1.0, "G": 1.0, "B": 1.0, "A": 1.0}` |
| `ScalarSlots`, `ScalarParams`, `ScalarLabels`, `ScalarValues`, `ScalarMin`, `ScalarMax` | Number parameters |
| `MorphNames`, `MorphLabels`, `MorphValues` | Shape keys |
| `VarSlots`, `VarLabels`, `VarParams`, `VarIndex` | Option groups. `VarParams` is the texture parameter; empty means the choices are materials. `VarIndex` is the choice at the start, usually 0 |
| `VarStart`, `VarCount` | Where the choices of each group begin in the next two lists, and how many there are |
| `VarNames`, `VarAssets` | The choices of all groups, one after another. An empty asset is the original look |

Color entries with the same text in `ColorLabels` show as one row and change together. The same is true for `ScalarLabels`. Needs 0.19.0.

### PartLinks

One text for each part, with entries separated by `;`:

- `3=` hides slot 3. In the file the `=` is needed, in the form you write only `3`.
- `TipToes=1` sets a shape key.

To make something that always applies, add one more entry at the end of `PartVisible` (`true`) and of `PartLinks`, without a slot and a label.

## Full example

A jacket (slot 0) and a bodysuit (slot 1) over split skin (slots 2 to 5), with raised feet at all times, one color, one slider, one shape key and one group of ready recolors:

```json
{
  "FormatVersion": 1,
  "Id": "MyOutfit",
  "Name": "My Outfit",
  "Author": "YourName",
  "Version": "1.0.0",
  "Description": "Jacket and bodysuit",
  "Character": "EVE",
  "Part": "Body",
  "Category": "suits",
  "Tags": [],
  "Nsfw": false,
  "Thumbnail": "",
  "Mesh": "/Game/YourName_Mods/MyOutfit/MyOutfit.MyOutfit",
  "HideSlots": [],
  "PartSlots": [0, 1],
  "PartLabels": ["Jacket", "Bodysuit"],
  "PartVisible": [true, true, true],
  "PartLinks": ["3=;5=", "4=;5=", "TipToes=1"],
  "ColorSlots": [1],
  "ColorParams": ["Base Color Tint"],
  "ColorLabels": ["Bodysuit color"],
  "ColorValues": [{"R": 1.0, "G": 1.0, "B": 1.0, "A": 1.0}],
  "ScalarSlots": [1],
  "ScalarParams": ["GlobalRoughness"],
  "ScalarLabels": ["Bodysuit roughness"],
  "ScalarValues": [0.45],
  "ScalarMin": [0.0],
  "ScalarMax": [1.0],
  "MorphNames": ["Zipper"],
  "MorphLabels": ["Open zipper"],
  "MorphValues": [0.0],
  "VarSlots": [0],
  "VarLabels": ["Jacket style"],
  "VarParams": [""],
  "VarStart": [0],
  "VarCount": [3],
  "VarIndex": [0],
  "VarNames": ["Original", "Blue", "Red"],
  "VarAssets": ["", "/Game/YourName_Mods/MyOutfit/MI_Jacket_Blue.MI_Jacket_Blue", "/Game/YourName_Mods/MyOutfit/MI_Jacket_Red.MI_Jacket_Red"]
}
```

## Icon without a cover

An outfit without a PNG shows an icon. To choose one of the game's Nano Suit icons, add a tag with the end of its texture name: `"Tags": ["icon:bs_21"]` uses `NanoSuit_Icon_BS_21`.

## Notes

- Files written by hand can do things the form cannot show. The tool then says `Option group '...' was written by hand and cannot be shown in the form`.
- If you change a file and see no difference in the game, the player file may hold older values: see the tip in [[Package and test|Package-and-Test]].
