# Make your first outfit mod

This is the whole way from a mesh in Unreal to a card in the menu.

**Before you start:** finish [[Set up Unreal|Set-Up-Unreal]] and [[Prepare your outfit|Prepare-Your-Outfit]].

## Step 1. Open the form

In Unreal, choose **Window > MiroMenu Outfit Tool**.

![Opening the form from the Window menu](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-open-tool.png)

## Step 2. Choose your mesh

1. Click your Skeletal Mesh in the Content Browser.
2. In the form, press **Use selected mesh**.

The table fills with everything players could change. At the bottom you see a line like `Found: 3 parts, 76 colors, 141 sliders, 3 shape keys.`

## Step 3. Describe the outfit

![The fields at the top of the form](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-top.png)

1. **Mod folder name**: put your name in it, for example `YourName_OutfitName`. Use only letters A-Z, digits and `_`, and start with a letter.
2. **Author**, **Outfit name** and **Version**: these are on the card in the menu.
3. **Category**: `suits` or `bikini`.
4. **Cover (PNG)**: press **Choose...** and pick your picture.

Use Latin letters in names. The menu font has no others.

## Step 4. Pick what players can change

![The table of settings](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-table.png)

Only rows with a tick in **Use** get into the menu. Start with a few:

1. Find the **Part** row of a piece of clothing. Double-click its **Label in the menu**, type a clear name such as `Jacket` and press Enter. The row is ticked for you.
2. Type `color tint` in **Find**. Tick **Base Color Tint** for the slots players may recolor, and label them `Jacket color` and so on.
3. Type `rough` in **Find** to add a roughness slider in the same way.
4. Choose **Shape** in the list next to **Find** to see shape keys.
5. Clear **Find** and choose **Used** in the list to check your selection.

## Step 5. Add ready recolors (optional)

Do you have a red and a blue version of the jacket? Make them choices in one group: [[Recolors and options|Recolors-and-Options]]. You can skip this now and add it later.

## Step 6. Save the outfit

Press **1. Save the outfit**.

![The buttons and the message area](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-buttons.png)

The box at the bottom reports what was saved, for example:

```
Saved. Outfits in YourName_OutfitName: MyOutfit.json
Chunk 201, own files packed: 17, taken from the game: 3
```

Read it to the end. Lines that begin with `NOTE:` or `not in this project, so not packed:` need your attention.

## Step 7. Package the project

1. In Unreal, choose **File > Package Project > Windows (64-bit)**.
2. Choose a folder. The project folder is a good choice, because the tool looks there first.
3. Wait for Unreal to say that packaging is complete. The first time takes much longer than the next ones.

![File, Package Project, Windows (64-bit)](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-package-menu.png)

## Step 8. Collect the mod

Press **2. Collect the packaged mod**. If you packaged to a folder the tool does not know, it asks for it.

You now have two things in `<YourProject>\MiroMenuMods`: the finished mod folder, and a zip to share.

## Step 9. Try it in the game

1. Close the game.
2. Press **3. Copy to the game**. The first time, choose the `StellarBlade` folder (the one with `SB` inside).
3. Start the game, load a save and press **F6**.

Your outfit is in the list. Click its card to wear it, then open its settings with the button on the right side of the card.

![The parts of an outfit in the menu](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/menu-outfit-parts.jpg)

**Next:** test it properly with [[Package and test|Package-and-Test]], then [[publish it|Publish-and-Update]]. Something went wrong? See [[Modder troubleshooting|Modder-Troubleshooting]].

## A second outfit in the same mod

One mod can hold several outfits. Keep the same **Mod folder name**, choose the other mesh, give it a different **Outfit name** and **File name**, and press **1. Save the outfit** again. Package once, after all outfits are saved.
