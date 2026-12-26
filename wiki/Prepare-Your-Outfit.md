# Prepare your outfit

The tool works with an outfit that is already in Unreal. This page covers what the outfit must have. For modeling, weights and importing, see the community's [Stellar Blade Modding Guide](https://github.com/Stellar-Blade-Modding-Team/Stellar-Blade-Modding-Guide/wiki).

## Checklist

- [ ] The outfit is one **Skeletal Mesh** for EVE's body.
- [ ] It is in your own folder, **not** in `/Game/Art`.
- [ ] Every material is a **Material Instance** of a game material.
- [ ] Every part players may hide or recolor has its own **material slot**.
- [ ] Shape keys were imported as morph targets, if you use them.

![An outfit folder in the Content Browser](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-content-folder.png)

## Where to keep your files

Use a folder of your own, for example `/Game/YourName_Mods/OutfitName`.

Everything in `/Game/Art` is treated as a file of the game and is **never packed**. If your mesh or textures are there, they will be missing in the mod.

## Materials: instances only

> [!CAUTION]
> A new base Material crashes the game with "Material not found". Use Material **Instances** whose parent is a material of the game.

An example of a good parent:

```
/Game/Art/Character/PC/CH_P_EVE_31/Materials/MI_CH_P_EVE_31_Suit
```

Your project needs something at that path so that your instance can point to it. This is a **stand-in**: an asset with the same path and name as the one in the game. It is not packed; in the game, the real material is used.

- Stand-ins in `/Game/Art` work without any setup.
- If you keep stand-ins in other folders, add those folders to **Game folders (not packed)** in the form, separated by commas.

The tool checks this for you and refuses to pack a new base material.

## Material slots

A slot is one material of the mesh. The first slot is **0**. Players hide, recolor and tune an outfit slot by slot, so slots decide what is possible:

- A jacket that comes off needs its own slot.
- A belt with its own color needs its own slot.
- Two pieces in one slot are always hidden and colored together.

To see the slots, open the mesh in Unreal and look at **Material Slots** in Asset Details.

## Split the skin

Skin under clothes often pokes through when EVE moves. The clean fix is to hide it while the clothes are on, so give the hidden skin its own slots. For an outfit with a jacket and a bodysuit:

| Slot | Content |
|---|---|
| 0 | Jacket |
| 1 | Bodysuit |
| 2 | Skin that is always visible |
| 3 | Skin under the jacket only |
| 4 | Skin under the bodysuit only |
| 5 | Skin under both |

Then tell the tool which part hides which skin: [[Hide skin and set shape keys|Hide-Skin-and-Shape-Keys]].

## Shape keys

Shape keys (Unreal calls them **morph targets**) become sliders in the **Body sliders** tab. Turn on **Import Morph Targets** when you import the mesh.

Avoid a space at the end of a shape key name. The tool handles it, but it is easy to miss when you type the name yourself.

## Cover picture

Prepare a square PNG; 512x512 is enough. It is shown on the outfit's card.

**Next:** [[Make your first outfit mod|Make-Your-First-Outfit-Mod]]
