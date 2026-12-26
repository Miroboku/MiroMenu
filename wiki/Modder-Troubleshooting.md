# Modder troubleshooting

The tool shows problems in a small window and in the box at the bottom. If a message says `Details are in the Output Log.`, open **Window > Developer Tools > Output Log** in Unreal and look for `[MiroMenu]`.

## Opening the tool

**There is no "MiroMenu Outfit Tool" in the Window menu.**
The files are not in `Content\Python`, the plugin **Python Editor Script Plugin** is off, or Unreal was not restarted. If you had your own `init_unreal.py`, check that you added the two lines from [[Set up Unreal|Set-Up-Unreal]].

**`Turn on the plugin "Editor Scripting Utilities" (Edit > Plugins) and restart Unreal.`**
Do just that. The tool needs both plugins.

## Choosing the mesh

**`Select a Skeletal Mesh in the Content Browser first`**
Something else was selected, such as the Skeleton, the Physics Asset or a Static Mesh. Click the Skeletal Mesh itself.

**`The materials show no parameters (placeholders?). Add the ones you know with 'Add a row...'.`**
The parents of your materials are empty stand-ins, so Unreal does not know their parameters. Add them by hand with their exact names, for example `Base Color Tint` or `GlobalRoughness`.

**`This mesh is not in the project. Add rows by hand, or choose another mesh.`**
The path in **Mesh** is wrong, or the mesh was moved. Select it again.

## Saving

**`Mod folder name: 3 to 48 letters A-Z, digits or _, starting with a letter, and not 'MiroMenu'.`**
Remove spaces, dashes and letters of other alphabets.

**`Give the outfit a name`** / **`Choose the mesh: ...`**
A required field is empty.

**`File name: use letters A-Z and digits`**
The outfit name has no Latin letters, so no file name could be made from it. Fill in **File name** yourself.

**`These are base materials, and the game CRASHES with new base materials`**
Your outfit uses a new Material. Replace it with a Material Instance of a game material: [[Prepare your outfit|Prepare-Your-Outfit]]. If the listed materials are stand-ins for the game's own, add their folder to **Game folders (not packed)**.

**`... is not clear. Write slots to hide and shape keys to set while this part is visible, for example: 3; 5; TipToes=1`**
There is a mistake in the **Parameter / part: hides** cell of a Part row: [[Hide skin and set shape keys|Hide-Skin-and-Shape-Keys]].

**`... must be a number`** / **`... must be 3 or 4 numbers`** / **`min must be smaller than max`**
A cell of the named row has a wrong value.

**`not in this project, so not packed: ...`**
Your outfit points to an asset that does not exist in the project. If it is a file of the game, that is fine. If it is yours, it will be missing in the game.

**`NOTE: '...' sets ... for every choice of '...'`**
A ticked row hides the difference between your material choices: [[Recolors and options|Recolors-and-Options]].

## Options

**`Select the textures, or the materials, of the choices in the Content Browser first`**
Nothing suitable is selected, or textures and materials are mixed.

**`The material of slot ... has no texture parameter '...'`**
Check the slot number, and choose a name from the list in the message.

**`This group is made of textures`** / **`This group is made of materials`**
A group holds only one kind. Make a second group.

**`There must be ... names`**
When you rename choices, write as many names as there are choices, including **Original**.

## Packaging and collecting

**`pakchunk...-WindowsNoEditor was not found.`**
Check these in order:

1. You packaged the project after **1. Save the outfit**.
2. Packaging finished without errors.
3. **Use Io Store** and **Generate Chunks** are on: [[Set up Unreal|Set-Up-Unreal]].
4. If you packaged to another folder, choose it when the tool asks.

**`WARNING: the mod was changed after this packaging. Package the project again.`**
You saved the outfit after packaging. Package again, then collect.

## Copying to the game

**`SB\DNA\Mods was not found in ...`**
You chose a wrong folder, or DNA is not installed. Choose the `StellarBlade` folder that has `SB` inside.

**`Press '2. Collect' first`**
The mod folder has no packed files yet.

**`The game is running. Close it and press the button again.`**
The game keeps mod files open. Close it completely.

## In the game

| What you see | What to check |
|---|---|
| No card in the menu | The folder is directly in `SB\DNA\Mods`, not in a second folder inside it. It has its original name. MiroMenu is 0.17.0 or newer |
| A card, but the body does not change | The three `_P` files are in the folder. The mesh is not in `/Game/Art`, or it would not be packed |
| The game closes with "Material not found" | A new base material is in the mod |
| No cover picture | The PNG has the same name as the `.json`. Outfit covers are turned on in the menu's settings |
| Letters are missing in a name | The menu font has Latin letters only |
| All choices of an option look the same | A Color row of the same slot sets that color for every choice. Untick it |
| A part does not hide the skin | MiroMenu is older than 0.18.0, or the slot numbers are wrong |
| A shape key set by a part does nothing | The same shape key is also ticked as a **Shape** row. Untick it |
| New defaults are not shown | Your own saved values are used. Press **Reset**, or see the tip in [Package and test](Package-and-Test) |

DNA writes a log to `SB\DNA\Saved\DNA.log`. It helps when a mod is not loaded at all.

## CNS outfits

If a CNS outfit has no card, open `SB\Binaries\Win64\ue4ss\UE4SS.log` and search for `MiroMenuCNS`. It says why an outfit was skipped, for example `its pak file is not installed`, `part ... is not supported` or `it is for ...`.
