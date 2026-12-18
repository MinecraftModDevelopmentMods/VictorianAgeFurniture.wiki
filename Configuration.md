Open `config/victorianagefurniture.cfg` in your Forge 1.10.2 instance after the first launch. For a server, use the `config` folder alongside the server’s `mods` folder. Stop the game or server before editing, keep settings in sync and restart to apply changes.

**To change how players make furniture, use the recipe switches.** Changing a wood integration can remove blocks from an existing world.

## Built-in recipes

The `recipes` section controls all woods and colours for each design. The defaults are shown below.

```
recipes {
    B:armchair=true
    B:parlour=true
    B:stool_short=true
    B:stool_tall=true
}
```

| To remove the standard recipes for… | Change this line |
| --- | --- |
| Victorian Armchairs | `B:armchair=false` |
| Victorian Parlour Chairs | `B:parlour=false` |
| Victorian Short Stools | `B:stool_short=false` |
| Victorian Tall Stools | `B:stool_tall=false` |

For example, set `B:armchair=false` if a pack should unlock Armchairs through a custom recipe. Placed Armchairs stay in the world, existing items keep their colours and the designs remain in Creative. Recipes added by scripts still work.

To restore the standard recipes, change the switch back to `true` and restart. Remove any conflicting custom recipes at the same time.

**Changing one wood or colour?** Leave the design enabled. Use [CraftTweaker](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/CraftTweaker#change-one-armchair-recipe) to replace just the output you want.

## Wood integrations

```
integrations {
    B:BiomesOPlenty=true
    B:forestry=true
    B:immersiveengineering=true
    B:natura=true
}
```

Each switch allows VAF to register furniture for the matching mod’s [wood types](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Woods-and-upholstery#extra-woods) when that mod is present. Leave the defaults in place if you only play with vanilla woods.

**Back up an existing world before changing these settings.** Disabling a wood integration or removing its mod can leave missing furniture blocks and items. To keep your existing seats, keep their wood mod installed and enabled. Test any changes on a copy of the world first.

## Check your changes

1. Restart the game and server with matching settings.
2. Find an affected seat in Creative and check its [recipe in JEI](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Crafting-recipes#finding-recipes-in-jei).
3. Check another design that should be unaffected. If a custom recipe is missing, see [script troubleshooting](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/CraftTweaker#checking-a-script).
