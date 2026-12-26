# Recolors and options

There are two ways to let players change the look of a part:

| | Color row | Option group |
|---|---|---|
| Players get | Color palettes and sliders for any color | A choice between looks you made |
| You prepare | Nothing | Textures or Material Instances |
| Best for | Plain fabrics | Patterns, prints, different fabrics |

![Colors and an option group in the Colors tab](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/menu-colors.jpg)

## Color rows

Tick a **Color** row in the table. For most outfit materials the useful one is **Base Color Tint**.

The color is multiplied with the texture. A white texture takes the color exactly, a dark one stays dark. If your fabric is dark, give players a bright or plain texture as an option.

Does the same fabric use several material slots? Give the Color rows of these slots the same label: players see one row that colors them all (MiroMenu 0.19.0 or newer).

## Make an option group

1. In the Content Browser, select the **textures** or the **materials** of the choices. Do not mix the two.
2. In the form, press **New group from selected assets...**.
3. Enter the name of the option in the menu, for example `Jacket style`.
4. Enter the material slot. The **Slot** column of the table shows the numbers.
5. Only for textures: enter the exact name of the texture parameter. The window lists the names the material has.

![The questions for a new option group](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-tool-dialogs.png)

The group appears in the list, with **Original** as the first choice. **Original** is the look of the mesh itself; the tool adds it for you.

The other choices are named after the assets. To give them better names, double-click the group and write all names in the same order, separated by commas:

```
Original, Blue, Red
```

## Textures or materials?

- **Textures** change one picture and keep everything else. Color rows of the same slot go on working on top.
- **Materials** change the whole look: color, roughness and pattern together. They must be Material Instances of game materials.

> [!IMPORTANT]
> A ticked row wins over a material choice. If your choices are materials with different colors, do not tick the Color row they change: it would give every choice the same color. The tool warns you when you save, with a line like
> `NOTE: 'Jacket color' sets Base Color Tint for every choice of 'Jacket style', so their own values are not seen. Untick one of them.`

## Where the group appears in the menu

Everything about color is in the **Colors** tab, so option groups go there. There is one exception: groups for gloss and similar maps go to **Material**. The menu decides by names: `gloss` or `rough` in the parameter or the label, or `ORM`, `ORSS`, `metal`, `mask` or `spec` in the parameter.

This needs MiroMenu 0.17.1 or newer.

![A slider in the Material tab](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/menu-material.jpg)
