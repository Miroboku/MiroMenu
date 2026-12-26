# Package and test

## Package

1. Press **1. Save the outfit** in the form. Save every outfit you changed.
2. In Unreal, choose **File > Package Project > Windows (64-bit)** and choose a folder.

   ![File, Package Project, Windows (64-bit)](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-package-menu.png)

3. Wait until Unreal says that packaging is complete. **Show Output Log** shows the progress.

   ![Unreal is packaging the project](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-packaging-progress.png)

4. Press **2. Collect the packaged mod**.
5. Close the game and press **3. Copy to the game**.

The tool looks for the packed files in the project folder. If you packaged somewhere else, choose that folder when it asks; the tool remembers it.

### Do I have to package again?

| You changed | What to do |
|---|---|
| Mesh, materials or textures | Save, package, collect, copy |
| A new option with new textures or materials | Save, package, collect, copy |
| A new outfit in the mod | Save, package, collect, copy |
| Only labels, defaults, sliders or the cover | The packed files are still good, but the tool warns you: every save also updates the packaging label. Packaging again is the safe choice before you publish |

The warning is `WARNING: the mod was changed after this packaging. Package the project again.`

## Where the mod is in the game

```
StellarBlade\SB\DNA\Mods\YourName_OutfitName\
  manifest.json
  YourName_OutfitName_P.pak
  YourName_OutfitName_P.ucas
  YourName_OutfitName_P.utoc
  Outfits\
    MyOutfit.json
    MyOutfit.png
```

## Test

Start the game, load a save and press **F6**.

**The card**
- [ ] The outfit is in the list, with the right name, author, version and cover.
- [ ] It is in the right category.

**The outfit**
- [ ] EVE wears it, and no material looks wrong.
- [ ] Every part hides and comes back.
- [ ] No skin pokes through, with every combination of parts.
- [ ] Colors, sliders and choices change the right thing.
- [ ] Body sliders work.

**Movement**
- [ ] Close the menu. Run, jump and fight for a minute.
- [ ] Try some poses in the menu, for example **Squat** and **Yoga**.

**Saving**
- [ ] Change a color, restart the game and load the save. The color is still there.

## Test like a player

Your own project can hide mistakes. Before you publish, delete your mod folder from `SB\DNA\Mods`, unpack the zip from `MiroMenuMods` there instead, and start the game again.

> [!TIP]
> MiroMenu saves your choices for each outfit in `SB\DNA\Saved\Mods\MiroMenu\Outfits`. If an outfit does not look like your new defaults, that is why. Press **Reset** in the outfit's settings, or close the game and delete the `.user` file of this outfit.

**Next:** [[Publish and update|Publish-and-Update]]
