# cobblesmp-resource-pack

## How players get the pack

The `cobblesmp_core` mod (1.67 and newer) downloads `CobbleSMP-ResourcePack.zip` from this repo when the game starts, only when the file here has changed, and switches it on by itself. Nothing has to be set in `server.properties`, and nobody waits for a server pack on join.

To update the pack for everyone: replace `CobbleSMP-ResourcePack.zip` on the `main` branch. Players get it the next time they open the game (GitHub can take about 5 minutes to serve the new file).

Direct download:

```
https://raw.githubusercontent.com/officialcobblesmp/cobblesmp-resource-pack/main/CobbleSMP-ResourcePack.zip
```

If you ever want it as a server resource pack again, put that link in `resource-pack=` and this in `resource-pack-sha1=` (it changes with every upload):

```
31803809eeb3d83aa918a0d504aa60514e5faf98
```

## What is in the zip

- `assets/` - the models, textures and sounds.
- `assets/cobblesmp_economy/aspects/` - the Shadow, Light, Cosmic and Inferno looks for the 81 starter-line Pokemon. Each file is a recipe: the mod paints the look in game from the textures the player already has, so there are no look textures in the pack. The matching `300_cobblesmp_aspects.json` files under `assets/cobblemon/bedrock/pokemon/resolvers/` tell Cobblemon when to use them. Edit a recipe here to change a look without a mod update.
- `data/` - must also be installed as a datapack on the server.
