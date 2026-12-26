# Making outfit mods: overview

You can add your own outfits to MiroMenu. You fill in a form inside Unreal Engine 4.26, package the project, and get one folder that players drop into their game. You do not edit any file of MiroMenu, and you do not write any file by hand.

## Two ways into the menu

|  | MiroMenu mod (recommended) | CNS mod |
|---|---|---|
| Good for | New outfits, and authors who want every feature | Outfits already released for CNS |
| Your work | Fill in a form in Unreal | None |
| Players need | DNA and MiroMenu | DNA, MiroMenu, UE4SS and MiroMenu CNS Support |
| Cover picture | Your own PNG | The image named in the CNS file, if there is one |
| Parts that hide skin or set shape keys | Yes (MiroMenu 0.18.0 or newer) | No |
| When it appears | At the next start of the game | At the next start of the game |

If your outfit is already out for CNS, it can appear in MiroMenu as it is. See [CNS mods](#cns-mods) below.

## What you need

- **Unreal Engine 4.26** and a project for your Stellar Blade content.
- **Your outfit** in that project: a Skeletal Mesh with Material Instances of the game's own materials.
- **MiroMenu Outfit Tool**, from the MiroMenu download page: see [[Install MiroMenu|Install-MiroMenu]].
- **The game with DNA and MiroMenu**, to try the result.

`MiroMenu_Example.zip` is a small finished mod. Install it to see how a working one looks: it puts a blue material on an outfit of the game.

## The path

1. [[Set up Unreal|Set-Up-Unreal]]: plugins, packaging settings and the tool. You do this once.
2. [[Prepare your outfit|Prepare-Your-Outfit]]: mesh, material slots, materials and shape keys.
3. [[Make your first outfit mod|Make-Your-First-Outfit-Mod]]: the whole way, from mesh to game.
4. [[Package and test|Package-and-Test]]: what to check in the game.
5. [[Publish and update|Publish-and-Update]]: what to upload and what to tell players.

When you want more:

- [[Outfit Tool reference|Outfit-Tool-Reference]]: every field, column and button.
- [[Recolors and options|Recolors-and-Options]]: ready recolors made of textures or materials.
- [[Hide skin and set shape keys|Hide-Skin-and-Shape-Keys]]: stop the body from poking through clothes.
- [[Outfit JSON reference|Outfit-JSON-Reference]]: the files behind the form.
- [[Modder troubleshooting|Modder-Troubleshooting]]: messages of the tool and what to do.

## CNS mods

MiroMenu CNS Support reads the `*.dekcns.json` files in `SB\Content\Paks` at every start of the game. It never changes them. Authors and players convert nothing.

**Taken over:** colors, sliders, shape keys, parts that can be hidden, texture options, and outfit variants (each variant gets its own card).

**Left out:** faces, eyes, hair and other separate pieces, outfits for other characters, and outfits whose pak file is not installed.

Names are shown in Latin letters only, because the menu font has no others. If a name has no Latin letters, the file name is used instead.
