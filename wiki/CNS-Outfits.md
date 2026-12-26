CNS outfits are mods with a file that ends with `.dekcns.json`. With a small add-on, **MiroMenu CNS Support**, they appear in MiroMenu too. You do not convert anything.

## What you need

- [[MiroMenu|Install-MiroMenu]] 0.17.0 or newer
- UE4SS that works with Stellar Blade
- MiroMenu CNS Support (get it at the same place as MiroMenu)

## Install CNS Support

1. Close the game.
2. Extract the CNS Support zip.
3. Copy the folder `MiroMenuCNS` into `SB\Binaries\Win64\ue4ss\Mods`.
4. Check that this file exists: `SB\Binaries\Win64\ue4ss\Mods\MiroMenuCNS\enabled.txt`.
5. Start the game.
6. Load a save.
7. Press **F6**. Your CNS outfits are in the list.

## Add a CNS outfit

1. Close the game.
2. Install the outfit the way its author describes. Its files go somewhere inside `SB\Content\Paks`, usually in `~mods`.
3. Start the game.

New and removed CNS outfits are noticed only when the game starts.

## What works

| Works | Does not appear |
|---|---|
| Body outfits for EVE | Faces, eyes and hair |
| Colors, sliders and body shapes | Outfits for other characters |
| Parts that can be hidden | Outfits whose `.pak` files are missing |
| Texture choices | The list of game outfits that comes with CNS |
| Outfit versions (one card for each) | |

Your CNS files are only read. They are never changed.

## Good to know

- The menu can show only Latin letters. If the name of an outfit is written in another alphabet, you see the name of its file.
- If the same outfit is also in MiroMenu's own list, you see it once.

## An outfit is missing

1. Open the file `SB\Binaries\Win64\ue4ss\UE4SS.log` in Notepad.
2. Press **Ctrl+F**.
3. Search for `MiroMenuCNS`.

| The log says | What it means |
|---|---|
| `its pak file is not installed` | The `.pak`, `.ucas` and `.utoc` files of the outfit are not in `SB\Content\Paks`. Install the outfit again |
| `part ... is not supported` | It is a face, hair or another part, not a body outfit |
| `it is for ...` | The outfit is for another character |
| `the file could not be opened` | The file or folder name has letters other than A-Z. Rename the folder with English letters |
| `could not write` | MiroMenu is not in `SB\DNA\Mods\MiroMenu`. See [Install MiroMenu](Install-MiroMenu) |
| Nothing is found | UE4SS did not load the add-on. Check steps 3 and 4 above |
