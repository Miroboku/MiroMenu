# Publish and update

## What to upload

Upload the zip that the tool made: `<YourProject>\MiroMenuMods\YourName_OutfitName.zip`. It holds the complete mod folder.

- **Do not rename the folder in it.** MiroMenu finds the outfit by that name.
- **Do not add files of the game, DNA or MiroMenu.** Link to their pages instead. The licence of DNA does not allow uploading it again.
- Ask for permission if you use another author's models or textures.

## Text for your mod page

You can copy this and change the names:

```
REQUIREMENTS
- DNA (comes with CNS 3.1 or newer)
- MiroMenu 0.18.0 or newer

INSTALL
1. Close the game.
2. Unpack the zip into StellarBlade\SB\DNA\Mods
   You should get StellarBlade\SB\DNA\Mods\YourName_OutfitName
   Do not rename this folder.
3. Start the game, load a save and press F6.
4. Click the outfit to wear it.

UNINSTALL
Delete the folder YourName_OutfitName from StellarBlade\SB\DNA\Mods
```

Which version of MiroMenu to name:

| Your outfit uses | Oldest version |
|---|---|
| Parts, colors, sliders, shape keys, options | 0.17.0 |
| The same, with recolors in the Colors tab | 0.17.1 |
| Parts that hide skin or set shape keys | 0.18.0 |
| Several Color or Slider rows with the same label that work as one | 0.19.0 |

Your mod does not need UE4SS.

## Release an update

1. In the form, press **Open a saved outfit...** and choose the outfit's `.json` in `<YourProject>\MiroMenuMods\YourName_OutfitName\Outfits`.
2. Make your changes. If the mesh changed, press **Read the mesh again**.
3. Raise the **Version**.
4. Save, package, collect and test: [[Package and test|Package-and-Test]].

Players replace the old folder with the new one.

## Keep the names between versions

Players keep their own colors, sliders and choices when you update. MiroMenu matches them **by label**, so:

- **Keep labels the same.** With a new label, the player's value for that row is lost and your default is used.
- **Keep the mod folder name and the file name.** With new names, the outfit is a new one for the menu, and an old copy may stay in the player's game.
