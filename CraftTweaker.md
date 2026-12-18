**CraftTweaker 3.0.26** is optional on Forge 1.10.2. Use it to change a specific wood or colour, or to make one piece of furniture from another. For an entire design, a [recipe switch](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Configuration#built-in-recipes) may be enough.

Place the `.zs` files you want in the instance’s `scripts` folder. Include the same scripts and settings on clients and the server. The examples below are opt-in. The [standard recipes](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Crafting-recipes) stay in place until you change them.

## Change one Armchair recipe

This [Armchair script](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/blob/master-1.10/examples/crafttweaker/armchair.zs) turns a **white-upholstered oak Parlour Chair** into an Armchair. Put one oak plank on either side of the chair in a single row. All other colours and woods keep their original recipes.

```zenscript
import mods.victorianagefurniture.Seating;

val armchair = Seating.get("armchair", "oak", "white");
val chair = Seating.get("parlour", "oak", "white");
recipes.remove(armchair);
recipes.addShaped(armchair, [[<minecraft:planks:0>, chair, <minecraft:planks:0>]]);
```

Keep the built-in Armchair recipes enabled for this example. The script removes only the named output.

## Upholster Iron Age Furniture

The [IAF upgrade script](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/blob/master-1.10/examples/crafttweaker/iaf-upgrades.zs) requires Iron Age Furniture with its oak Classic Chair and both oak stools enabled. Save it as `scripts/iaf-upgrades.zs`. It replaces 48 recipes across three designs and all sixteen carpet colours.

| Iron Age Furniture ingredient | Add | Victorian result |
| --- | --- | --- |
| Oak Classic Chair | 1 carpet | Oak Parlour Chair |
| Oak Short Stool | 1 carpet | Oak Short Stool |
| Oak Tall Stool | 1 carpet | Oak Tall Stool |

The ingredients can go in any two slots. The carpet sets the colour. Other woods and the Armchair keep their usual recipes unless another script changes them.

![JEI shows an Iron Age Furniture oak Tall Stool and red carpet making a red Victorian Tall Stool](https://raw.githubusercontent.com/wiki/MinecraftModDevelopmentMods/VictorianAgeFurniture/images/iaf-stool-upgrade.png)

*The red Tall Stool recipe with the optional upgrade script loaded.*

## Names for scripts

Import `mods.victorianagefurniture.Seating` in each script that uses these helpers.

| Helper | What it gives you |
| --- | --- |
| `Seating.get(design, wood, colour)` | One seat with the correct item metadata and upholstery tag |
| `Seating.carpet(colour)` | One matching vanilla carpet |
| `Seating.styles()` | `parlour`, `armchair`, `stool_short` and `stool_tall` |
| `Seating.woods()` | Wood IDs enabled in this instance |
| `Seating.colours()` | All sixteen upholstery names |

**Woods.** The vanilla IDs are `oak`, `spruce`, `birch`, `jungle`, `acacia` and `big_oak` (dark oak). Modded woods include the provider in their names. The spelling matters, particularly for `immersiveengineering_treatedWood`.

**Colours.** Use `red`, `orange`, `magenta`, `light_blue`, `yellow`, `lime`, `pink`, `gray`, `light_gray`, `cyan`, `purple`, `blue`, `brown`, `green`, `white` or `black`.

Use the helpers to pair a seat with its carpet. A red seat uses item value 0 while a red carpet uses 14. For white the values are reversed.

To print the wood IDs in your pack, use this small script and check `minetweaker.log`.

```zenscript
import mods.victorianagefurniture.Seating;

for wood in Seating.woods() {
    print(wood);
}
```

## Checking a script

1. Join a test world. After editing a script, run `/mt reload` with command permission.
2. Open JEI and press **R** over the affected seat. Check a second colour that should still use the standard recipe.
3. If the recipe is missing, look for the script filename in `minetweaker.log`. Unknown designs, disabled woods and misspelt colours produce errors.
4. To undo an example, move the script out of `scripts` and reload. If the file is in use, comment out its contents, save and reload instead. Config changes require a restart.

CraftTweaker 3.0.26 can log `JEI is already defined in that package` during client startup. Check your script’s own messages and the in-game recipe before diagnosing a failed reload.
