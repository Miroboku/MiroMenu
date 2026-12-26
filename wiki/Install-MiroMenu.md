This page takes you from a clean game to an open MiroMenu. You only do it once.

![MiroMenu open in the game](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/hero.jpg)

## What you need

| File | What it does | Where to get it |
|---|---|---|
| Stellar Blade on PC | The game | Your game library |
| DNA (DNA:UE by Dekita) | Loads MiroMenu into the game | Comes inside the [CNS download on Nexus Mods](https://www.nexusmods.com/stellarblade/mods/1496), version 3.1 or newer |
| MiroMenu | The menu | Not published yet. The link will be here |

You do not need UE4SS for MiroMenu. You need it only if you want [[CNS outfits|CNS-Outfits]] in the menu.

## Step 1. Find the game folder

1. Open Steam.
2. Right-click **Stellar Blade** in your library.
3. Choose **Manage > Browse local files**.
4. Check that you see a folder named `SB`. This is the game folder, and it is called `StellarBlade`.

Every path in this wiki starts from this folder.

## Step 2. Install DNA

Skip this step if you already use CNS 3.1 or newer: you have DNA.

1. Close the game.
2. Open the [CNS page](https://www.nexusmods.com/stellarblade/mods/1496).
3. Download the newest version from the **Files** tab.
4. Extract the zip.
5. Copy the extracted `SB` folder into the game folder.
6. Let Windows merge the folders.
7. Check that the file `SB\DNA\DNA.dll` exists.

If you still have the old CNS 2.x, follow the upgrade notes of CNS first.

## Step 3. Install MiroMenu

1. Close the game.
2. Extract the MiroMenu zip.
3. Copy the folder `MiroMenu` into `SB\DNA\Mods`.
4. Check that the result looks like this:

```
StellarBlade\
  SB\
    DNA\
      DNA.dll
      Mods\
        MiroMenu\
          manifest.json
          MiroMenu_P.pak
          MiroMenu_P.ucas
          MiroMenu_P.utoc
          Outfits\
```

> Do not rename the `MiroMenu` folder, and do not put it inside a second `MiroMenu` folder.

## Step 4. Check that it works

1. Start the game.
2. Load a save.
3. Press **F6**.

The menu slides in from the right. Its version number is in the top right corner.

If nothing happens, open [[Player troubleshooting|Player-Troubleshooting]].

## Update

1. Close the game.
2. Copy the new `MiroMenu` folder over the old one.
3. Let Windows replace the files.

Your settings and colors stay, because they are saved in another folder: `SB\DNA\Saved\Mods\MiroMenu`.

## Remove

1. Close the game.
2. Delete the folder `SB\DNA\Mods\MiroMenu`.
3. To delete your settings too, delete `SB\DNA\Saved\Mods\MiroMenu`.

**Next:** [[Using the menu|Using-the-Menu]]
