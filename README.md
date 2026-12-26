<div align="center">

# MiroMenu

**An in-game outfit menu for Stellar Blade (PC).**
Change outfits, hairstyles, colors, body shape, camera, poses and faces without leaving the game.

[I want to play](https://github.com/Miroboku/MiroMenu/wiki/Install-MiroMenu) · [I make mods](https://github.com/Miroboku/MiroMenu/wiki/Modder-Overview) · [Wiki](https://github.com/Miroboku/MiroMenu/wiki)

![MiroMenu in the game: outfits, recoloring and materials](images/menu-preview.webp)

</div>

> [!NOTE]
> This repository has no mod files. It holds the description, pictures, videos and the [wiki](https://github.com/Miroboku/MiroMenu/wiki).

## What it does

Press **F6** in the game and the menu slides in. Every change shows on EVE right away and is saved for the next start.

### Outfits

All outfits in one list, with covers, search by name and category tabs. One click puts an outfit on.

![The outfit list](images/menu-outfits.jpg)

### Hair

All 23 hairstyles of the game, to wear with any outfit. Many have four colors and a ponytail you can make long, short or hide.

![The In-game hair list](images/menu-hair.jpg)

### Colors

Ready palettes (Natural, Vivid, Pastel), hue, saturation and brightness sliders, and the recolors made by the outfit's author.

![The Colors tab with palettes and sliders](images/menu-colors.jpg)

### Parts, body sliders and materials

What you can change depends on the outfit: hide a jacket, move a body slider, make the fabric matte or glossy. **Reset** brings sliders and colors back to the author's values.

| Parts you can hide | Material sliders |
| --- | --- |
| ![The Outfit tab with switches for two parts](images/menu-outfit-parts.jpg) | ![The Material tab with a roughness slider](images/menu-material.jpg) |

### Camera, poses, faces and screenshots

- **Camera:** Front, Orbit and Free modes, with focus on the body, head, chest, hips, legs or feet.
- **Pose and Face:** 17 poses and 21 faces, plus the default ones.
- **Tools:** freeze EVE and hide the interface.
- **Screenshots:** eight ready presets, or your own resolution (up to 8K), quality and part of the screen.

![The Pose list on the left side of the screen](images/menu-pose.jpg)

### Settings

Accent color, menu size, background, camera distance, and switches for the ponytail and the folded sword that EVE wears as a hairpin.

![The Settings tab](images/menu-settings.jpg)

## How it works

- MiroMenu is a Blueprint mod. The [DNA:UE](https://www.nexusmods.com/stellarblade/mods/1496) loader by Dekita starts it together with the game.
- Each outfit mod is its own folder: the packed model, a small JSON description and a cover picture.
- MiroMenu finds these folders when the game starts. Players and authors never edit MiroMenu's files.
- Outfits made for CNS can appear in the menu too, through the optional CNS Support add-on.

## Requirements

| For | You need |
| --- | --- |
| The menu and MiroMenu outfits | Stellar Blade on PC, DNA:UE, MiroMenu |
| CNS outfits in the menu | The same, plus UE4SS and MiroMenu CNS Support |
| Making outfit mods | Unreal Engine 4.26, MiroMenu Outfit Tool, your outfit as a Skeletal Mesh |

DNA:UE comes in the same download as [CNS 3.1](https://www.nexusmods.com/stellarblade/mods/1496).

## Quick start for players

1. Install DNA:UE and MiroMenu: [step-by-step guide](https://github.com/Miroboku/MiroMenu/wiki/Install-MiroMenu).
2. Put outfit mod folders into `StellarBlade\SB\DNA\Mods`. Do not rename them. [More about adding outfits](https://github.com/Miroboku/MiroMenu/wiki/Add-Outfits)
3. Start the game, load a save and press **F6**. [How to use the menu](https://github.com/Miroboku/MiroMenu/wiki/Using-the-Menu)

Something is wrong? See [Troubleshooting](https://github.com/Miroboku/MiroMenu/wiki/Player-Troubleshooting).

## Quick start for mod authors

You fill in a form inside Unreal Engine. The Outfit Tool writes the description, the packaging settings and the finished mod folder for you.

1. [Set up Unreal](https://github.com/Miroboku/MiroMenu/wiki/Set-Up-Unreal) (once).
2. [Prepare your outfit](https://github.com/Miroboku/MiroMenu/wiki/Prepare-Your-Outfit). Use Material Instances of the game's own materials: a new base material crashes the game.
3. [Make your first outfit mod](https://github.com/Miroboku/MiroMenu/wiki/Make-Your-First-Outfit-Mod).
4. [Package and test it](https://github.com/Miroboku/MiroMenu/wiki/Package-and-Test), then [publish it](https://github.com/Miroboku/MiroMenu/wiki/Publish-and-Update).

## Videos

### Menu and settings tour (2 min)

Outfits, hair, colors, materials, settings, camera, poses and faces. With captions and no sound.

[![Preview of the menu tour](images/menu-preview.webp)](videos/menu-tour.mp4)

[Watch the menu tour](videos/menu-tour.mp4)

### How to make an outfit mod (3 min)

From a mesh in Unreal Engine to an outfit in the menu, with captions and no sound.

[![Preview of the guide for mod authors](images/guide-preview.webp)](videos/outfit-mod-guide.mp4)

[Watch the full video](videos/outfit-mod-guide.mp4)

## Credits

- **MiroMenu:** [Miroboku](https://github.com/Miroboku)
- **DNA:UE loader and CNS:** Dekita. They are not included here; get them from the [official page](https://www.nexusmods.com/stellarblade/mods/1496).
- **Icons:** [Lucide](https://github.com/lucide-icons/lucide) and [Lucide Lab](https://github.com/lucide-icons/lucide-lab) (ISC); [Keyline Icons](https://github.com/keyline-icons/keyline-icons), [UIX Icons](https://github.com/mdrakibshekh/uix-icons), [IconOven](https://iconoven.com/icons) and [Nodo Icons](https://github.com/NodoIcons/nodoicons) (MIT)
- **Fonts:** Rajdhani and Google Sans (SIL Open Font License)

## Disclaimer

MiroMenu is an unofficial fan project. It is not affiliated with or endorsed by SHIFT UP or Sony Interactive Entertainment. Stellar Blade and its content belong to their owners.
