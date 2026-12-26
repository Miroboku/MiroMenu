Find your problem in the first column.

## The menu

| Problem | What to do |
|---|---|
| **F6** does nothing | Load a save first, then press F6 again. Also check that `SB\DNA\DNA.dll` and `SB\DNA\Mods\MiroMenu\manifest.json` exist |
| Still nothing | Open `SB\DNA\Saved\DNA.log` in Notepad and search for `MiroMenu`. If there is no such file, DNA is not running: repeat step 2 of [Install MiroMenu](Install-MiroMenu) |
| The menu disappeared but the mouse still turns the camera | You hid the interface. Press **U** |
| Mouse clicks do nothing | Another window may lie over the game, for example an overlay or a chat window. Close it or move it |
| The menu is too big or too small | Change **Menu size** in [Menu settings](Menu-Settings) |
| Clicking a focus point does nothing | The camera is in the **Free** mode. Switch to **Orbit** |

## Outfits

| Problem | What to do |
|---|---|
| A new outfit is not in the list | Click **All** and clear the search field. Check that its folder is directly in `SB\DNA\Mods` and still has its original name. Restart the game |
| The folder is right, but no outfit | Check that MiroMenu is 0.17.0 or newer. The version is in the top right corner of the menu |
| The card is there, but EVE does not change | One of the three files `_P.pak`, `_P.ucas`, `_P.utoc` is missing from the folder of the outfit. Copy the mod again |
| A CNS outfit is missing | See the table in [CNS outfits](CNS-Outfits) |
| The outfit is gone after loading a save | Turn on **Wear last outfit on start** in [Menu settings](Menu-Settings) |
| A bright color looks dark | See "Change a color" in [Outfit settings](Outfit-Settings) |
| After **Reset** a part stays hidden | Known problem. Click the switch of the part off and on |
| Skin shows through the clothes | Move the body sliders back, or tell the author of the outfit |

## Crashes

| Problem | What to do |
|---|---|
| The game closes with **Material not found** | An outfit mod was built in a wrong way. Remove the outfit you added last and tell its author |
| The game crashes when you pick one outfit | Remove that outfit and check for an update |
| The game does not start, and you added mods today | Move your new folders out of `SB\DNA\Mods`, then put them back one by one |
| Steam does not start the game after a crash | Close the crash report window of the game first |

## Screenshots

| Problem | What to do |
|---|---|
| I cannot find the picture | It is in the **Pictures** folder of your Windows user. The message after the screenshot and the hints (**H**) show the path |
| Only a part of the screen is saved | A frame is on. In **Screenshot**, pick the preset **4K**, or **Pro** > **Area** > **Full screen** |
| The outfit list is gone | The Screenshot panel is open. Click **Screenshot** again |
| 8K or High is slow or fails | Use **4K** with **Standard**. Large pictures need more video memory |

## Known limits

- The menu is in English only.
- Only Latin letters are shown in names.
- MiroMenu changes only body outfits of EVE.

## Report a problem

Open an [issue on GitHub](https://github.com/Miroboku/MiroMenu/issues) and write:

1. The version of MiroMenu (top right corner of the menu).
2. What you clicked and what happened.
3. The name of the outfit and where you got it.
4. Attach `SB\DNA\Saved\DNA.log`. For CNS outfits, attach `SB\Binaries\Win64\ue4ss\UE4SS.log` too.

> Look through the log files before you share them: they can contain folder names with your Windows user name.
