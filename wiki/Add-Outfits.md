Outfits made for MiroMenu are simple to install: one outfit mod is one folder.

You need [[MiroMenu|Install-MiroMenu]] first. You do not need UE4SS for these outfits.

## Install an outfit

1. Close the game.
2. Extract the zip of the outfit mod.
3. Copy the whole folder into `SB\DNA\Mods`.
4. Start the game.
5. Load a save.
6. Press **F6**. The outfit is in the list.

The result looks like this:

```
SB\DNA\Mods\
  MiroMenu\
  AuthorName_OutfitName\
    manifest.json
    AuthorName_OutfitName_P.pak
    AuthorName_OutfitName_P.ucas
    AuthorName_OutfitName_P.utoc
    Outfits\
```

> **Do not rename the folder.** MiroMenu finds the outfit by the folder name. A renamed folder means no outfit in the list.

One mod can contain several outfits. Each one gets its own card.

## Which kind of mod do I have?

| You see in the zip | Kind | What to do |
|---|---|---|
| `manifest.json` and a folder `Outfits` | MiroMenu outfit | Follow this page |
| A file that ends with `.dekcns.json` | CNS outfit | Follow [CNS outfits](CNS-Outfits) |
| Only `.pak`, `.ucas` and `.utoc` files | It replaces a suit of the game | It does not appear in MiroMenu. Follow the page of that mod |

## Update an outfit

1. Close the game.
2. Copy the new folder over the old one.
3. Let Windows replace the files.

Your colors and choices stay.

## Remove an outfit

1. Close the game.
2. Delete its folder from `SB\DNA\Mods`.

**Outfit not in the list?** See [[Player troubleshooting|Player-Troubleshooting]].

**Want to make your own?** The wiki has a separate part for mod authors, see the [[home page|Home]].
