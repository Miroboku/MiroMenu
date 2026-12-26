# Outfit Tool reference

This page describes MiroMenu Outfit Tool 1.2. Open it with **Window > MiroMenu Outfit Tool**. For a guided walk-through, see [[Make your first outfit mod|Make-Your-First-Outfit-Mod]].

## Fields at the top

![The fields at the top of the form](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-top.png)

| Field | What to enter |
|---|---|
| **Mod folder name** | The name of the mod and its folder. 3 to 48 letters A-Z, digits or `_`, starting with a letter. Put your name in it, so it differs from other mods. The list shows mods you already saved |
| **Open a saved outfit...** | Opens the `.json` of an outfit you saved before, to edit it |
| **Author** | Your name, shown on the card. The tool remembers it |
| **Outfit name** | The title of the card |
| **Version** | The version on the card, for example `1.0.0` |
| **File name** | The name of the outfit's files. Letters A-Z, digits and `_`. It must be different for each outfit in a mod |
| **Category** | The tab in the menu: `suits` or `bikini` |
| **Mesh** | The path of the Skeletal Mesh. **Use selected mesh** fills it in |
| **Description** | A short text saved with the outfit |
| **Cover (PNG)** | The picture on the card. Square, 512x512 is enough. **Choose...** opens a file window |
| **Game folders (not packed)** | Folders with stand-ins for files of the game. `/Game/Art` by default; separate several with commas |
| **NSFW** | Tick it if the outfit is for adults |

> [!WARNING]
> **Use selected mesh** starts a new table: rows and option groups you set up before are cleared. To load changes of the same mesh, use **Read the mesh again**.

## The table

![The table of settings](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-table.png)

### Types of rows

| Type | What it is | Tab in the menu |
|---|---|---|
| **Part** | A material slot that can be hidden | Outfit |
| **Color** | A color parameter of a material | Colors |
| **Slider** | A number parameter of a material, such as roughness | Material |
| **Shape** | A shape key (morph target) of the mesh | Body sliders |

### Columns

| Column | Meaning |
|---|---|
| **Use** | Click to tick. Only ticked rows get into the menu |
| **Type** | Part, Color, Slider or Shape |
| **Slot** | The material slot, counted from 0 |
| **Parameter / part: hides** | The name of the material parameter or shape key. In a Part row: what this part hides or sets, see [Hide skin and set shape keys](Hide-Skin-and-Shape-Keys) |
| **Label in the menu** | The text players see |
| **Default** | The value at the start. Part: `1` visible, `0` hidden. Color: red, green, blue and alpha, for example `1, 0.5, 0.5, 1`. Slider and Shape: a number |
| **Min**, **Max** | The ends of a slider. Only for Slider rows |

Double-click a cell to change it. **Enter** keeps the change and ticks the row; **Esc** cancels.

### One row for several materials

Give several **Color** rows the same label, for example `Fur color`, and players see one row that changes all of them together. The same works for **Slider** rows. Use the same default, minimum and maximum in all of them. This needs MiroMenu 0.19.0 or newer; older versions show each row on its own.

### Finding a row

- The list shows **All**, **Used**, **Part**, **Color**, **Slider** or **Shape** rows.
- **Find** searches parameters and labels.

### Buttons under the table

| Button | What it does |
|---|---|
| **Read the mesh again** | Adds rows for new slots, parameters and shape keys. Your existing rows stay |
| **Add a row...** | Adds a row by hand. It asks for the type and the exact name of the parameter or shape key |
| **Remove the row** | Removes the selected row |

You need **Add a row...** when the parent of your materials is an empty stand-in: Unreal then cannot list its parameters.

## Options

![Option groups](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-options.png)

An option group lets players choose between ready recolors. See [[Recolors and options|Recolors-and-Options]].

| Button | What it does |
|---|---|
| **New group from selected assets...** | Makes a group from the textures or materials selected in the Content Browser |
| **Add selected assets to the group** | Adds more choices to the group selected in the list |
| **Remove the group** | Removes the selected group |

Double-click a group to rename its choices.

![The questions for a new option group](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-dialogs.png)

## Buttons at the bottom

![The buttons at the bottom and the message area](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-buttons.png)

| Button | What it does |
|---|---|
| **1. Save the outfit** | Checks the outfit, writes its files to `<YourProject>\MiroMenuMods`, and prepares the packaging in `/Game/Mods/<Mod folder name>` |
| **2. Collect the packaged mod** | After **File > Package Project**: takes the three packed files, completes the mod folder and makes a zip |
| **3. Copy to the game** | Copies the finished mod into `SB\DNA\Mods` of your game. The game must be closed |
| **Open the mod folder** | Opens the folder of this mod in Windows |

The box under the buttons shows results and notes.

## What the tool creates

**In your project folder:**

```
<YourProject>\MiroMenuMods\
  tool_settings.json              settings of the tool
  YourName_OutfitName\            the finished mod
  YourName_OutfitName.zip         the same, to share
```

**In the Content Browser**, in `/Game/Mods/YourName_OutfitName`:

- `ModActor`: a small actor with tags that tell MiroMenu which outfits the mod has.
- `PAL_YourName_OutfitName`: the packaging label. It lists your assets and gives the mod its own pak file.

Do not rename or delete these two.
