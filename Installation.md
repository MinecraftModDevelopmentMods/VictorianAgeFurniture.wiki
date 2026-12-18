These instructions cover **Victorian Age Furniture 0.1.0.110021** for **Minecraft 1.10.2** on **Forge**.

## What you need

| Component | Version | Where it goes |
| --- | --- | --- |
| Minecraft Forge | 1.10.2, tested with 12.18.3.2511 | The Minecraft profile and the server |
| [Sky’s Furniture Core](https://www.curseforge.com/minecraft/mc-mods/skysfurniturecore/files/10394577) | 0.1.0.110021 | `mods/skys-furniture-core-0.1.0.110021.jar` |
| Victorian Age Furniture | 0.1.0.110021 | `mods/victorian-age-furniture-0.1.0.110021.jar` |

Use the regular JARs for playing. Files ending in `-deobf.jar`, `-sources.jar` or `-javadoc.jar` are for developers.

## Single player

1. Start the Forge 1.10.2 profile once, then close Minecraft.
2. Open that instance’s folder. Put the two mod JARs in its `mods` folder. If another furniture mod already installed the matching Core, keep just one copy.
3. Start Forge and check the **Mods** screen for Victorian Age Furniture and Sky’s Furniture Core.
4. In a Creative world, search for **Victorian**. In Survival, try the [Short Stool](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Crafting-recipes#short-stool) with two planks, one carpet and two sticks.

## Multiplayer

Install the same versions of both mods on the server and on each player’s client. Keep optional wood mods, [configuration](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Configuration) and pack scripts in sync. Back up the world before changing its mod list.

## Optional extras

- [Iron Age Furniture](https://github.com/MinecraftModDevelopmentMods/IronAgeFurniture/wiki) adds a separate collection. Installing it alone leaves the four Victorian recipes unchanged.
- [Biomes O’ Plenty, Natura, Forestry and Immersive Engineering](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Woods-and-upholstery#extra-woods) supply more planks. Each works independently.
- **Just Enough Items (JEI)** lets you [look up recipes](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Crafting-recipes#finding-recipes-in-jei) in game.
- [CraftTweaker](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/CraftTweaker) lets pack authors customise recipes.

## Common problems

| What you see | What to check |
| --- | --- |
| Forge asks for `skysfurniturecore` | Check that the active instance has exactly one copy of Core 0.1.0.110021. |
| No seats from a particular wood mod | Check that the wood mod is loaded and its [integration](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/wiki/Configuration#wood-integrations) is enabled on both sides. |
| A seat appears in Creative but has no recipe | Check the pack’s recipe switches and scripts. They can remove crafting while keeping the item. |
| You can’t find a red seat by name | Search for the wood and design, such as **Oak Victorian Armchair**. Red is the default and has no colour prefix. |

Still stuck? [Open an issue](https://github.com/MinecraftModDevelopmentMods/VictorianAgeFurniture/issues) with your Minecraft, Forge, Core and VAF versions. Include the wood, colour, design and steps to reproduce the problem. For a crafting issue, a screenshot of the grid helps.
