> [!NOTE]
> **Version note:** This page covers example plugin implementations for Minecraft 1.12.2–26.3.

# List of Plugin Implementations

It can be helpful to get started by reading a working plugin implementation.
Use examples from the Minecraft version you target: registration method names, Minecraft types, package names, and loader setup change between version families.

> [!TIP]
> Version links point to source folders or focused plugin files on the matching branch.

## Minecraft 1.21.11–26.3

 * Vanilla Minecraft - [1.21.11](https://github.com/mezz/JustEnoughItems/tree/1.21.11/Library/src/main/java/mezz/jei/library/plugins/vanilla), [26.1.2](https://github.com/mezz/JustEnoughItems/tree/26.1/Library/src/main/java/mezz/jei/library/plugins/vanilla), [26.2](https://github.com/mezz/JustEnoughItems/tree/26.2/Library/src/main/java/mezz/jei/library/plugins/vanilla), [26.3](https://github.com/mezz/JustEnoughItems/tree/26.3/Library/src/main/java/mezz/jei/library/plugins/vanilla)
   * JEI's built-in vanilla integration with categories, recipes, catalysts, GUI handlers, vanilla extensions, subtypes, aliases, and recipe transfer.
 * JEI Test Plugin - [1.21.11](https://github.com/mezz/JustEnoughItems/blob/1.21.11/NeoForge/src/test/java/mezz/jei/test/lib/TestPlugin.java), [26.1.2](https://github.com/mezz/JustEnoughItems/blob/26.1/NeoForge/src/test/java/mezz/jei/test/lib/TestPlugin.java), [26.2](https://github.com/mezz/JustEnoughItems/blob/26.2/NeoForge/src/test/java/mezz/jei/test/lib/TestPlugin.java), [26.3](https://github.com/mezz/JustEnoughItems/blob/26.3/NeoForge/src/test/java/mezz/jei/test/lib/TestPlugin.java)
   * Compact custom ingredient registration example.
 * Mekanism - [1.21.11](https://github.com/mekanism/Mekanism/tree/1.21.11/src/main/java/mekanism/client/recipe_viewer/jei), [26.1](https://github.com/mekanism/Mekanism/tree/26.1/src/main/java/mekanism/client/recipe_viewer/jei), [26.2](https://github.com/mekanism/Mekanism/tree/26.2/src/main/java/mekanism/client/recipe_viewer/jei)
   * Machine recipe categories, catalysts, ingredients, and transfer handlers.

## Minecraft 1.21–1.21.1

 * Vanilla Minecraft - [1.21.1](https://github.com/mezz/JustEnoughItems/tree/1.21.1/Library/src/main/java/mezz/jei/library/plugins/vanilla)
   * JEI's built-in vanilla integration with categories, recipes, catalysts, GUI handlers, vanilla extensions, subtypes, aliases, and recipe transfer.
 * JEI Test Plugin - [1.21.1](https://github.com/mezz/JustEnoughItems/blob/1.21.1/NeoForge/src/test/java/mezz/jei/test/lib/TestPlugin.java)
   * Compact custom ingredient registration example.
 * AE2 JEI Integration - [1.21.1](https://github.com/Tamaized/AE2-JEI-Integration/tree/master/src/main/java/tamaized/ae2jeiintegration/integration/modules/jei)
   * AE2 integration with JEI categories, ingredient conversion, ghost ingredients, terminal search sync, and recipe transfer.
 * Mekanism - [1.21](https://github.com/mekanism/Mekanism/tree/1.21.x/src/main/java/mekanism/client/recipe_viewer/jei), [1.21.1](https://github.com/mekanism/Mekanism/tree/1.21.x/src/main/java/mekanism/client/recipe_viewer/jei)
   * Machine recipe categories, catalysts, ingredients, and transfer handlers.
 * Create - [1.21.1](https://github.com/Creators-of-Create/Create/tree/mc1.21.1/dev/src/main/java/com/simibubi/create/compat/jei)
   * Custom recipe categories and processing displays.
 * Immersive Engineering - [1.21.1](https://github.com/BluSunrize/ImmersiveEngineering/tree/1.21.1/src/main/java/blusunrize/immersiveengineering/common/util/compat/jei)
   * Machine categories, catalysts, and GUI integration.
 * Botania - [1.21.1](https://github.com/VazkiiMods/Botania/tree/1.21.1-porting/Xplat/src/main/java/vazkii/botania/client/integration/jei)
   * Custom recipe categories, ingredient layouts, and item information.

## Minecraft 1.18.2–1.20.1

 * Vanilla Minecraft - [1.18.2](https://github.com/mezz/JustEnoughItems/tree/1.18/Common/src/main/java/mezz/jei/common/plugins/vanilla), [1.19.2](https://github.com/mezz/JustEnoughItems/tree/1.19/Library/src/main/java/mezz/jei/library/plugins/vanilla), [1.20.1](https://github.com/mezz/JustEnoughItems/tree/1.20.1/Library/src/main/java/mezz/jei/library/plugins/vanilla)
   * JEI's built-in vanilla integration with categories, recipes, catalysts, GUI handlers, vanilla extensions, subtypes, aliases, and recipe transfer.
 * JEI Test Plugin - [1.18.2](https://github.com/mezz/JustEnoughItems/blob/1.18/Common/src/test/java/mezz/jei/test/lib/TestPlugin.java), [1.19.2](https://github.com/mezz/JustEnoughItems/blob/1.19/Forge/src/test/java/mezz/jei/test/lib/TestPlugin.java), [1.20.1](https://github.com/mezz/JustEnoughItems/blob/1.20.1/Forge/src/test/java/mezz/jei/test/lib/TestPlugin.java)
   * Compact custom ingredient registration example.
 * Mekanism - [1.18.2](https://github.com/mekanism/Mekanism/tree/1.18.x/src/main/java/mekanism/client/jei), [1.19.2](https://github.com/mekanism/Mekanism/tree/1.19.x/src/main/java/mekanism/client/jei), [1.20.1](https://github.com/mekanism/Mekanism/tree/1.20.x/src/main/java/mekanism/client/jei)
   * Machine recipe categories, catalysts, ingredients, and transfer handlers.
 * Applied Energistics 2 - [1.18.2 Fabric](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/fabric/1.18.2/src/main/java/appeng/integration/modules/jei), [1.18.2 Forge](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/forge/1.18.2/src/main/java/appeng/integration/modules/jei), [1.19.2 Fabric](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/fabric/1.19.2/src/main/java/appeng/integration/modules/jei), [1.19.2 Forge](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/forge/1.19.2/src/main/java/appeng/integration/modules/jei), [1.20.1 Fabric](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/fabric/1.20.1/src/main/java/appeng/integration/modules/jei), [1.20.1 Forge](https://github.com/AppliedEnergistics/Applied-Energistics-2/tree/forge/1.20.1/src/main/java/appeng/integration/modules/jei)
   * Storage UI integration and recipe transfer patterns.
 * Create - [1.18.2](https://github.com/Creators-of-Create/Create/tree/mc1.18/0.5.1/src/main/java/com/simibubi/create/compat/jei), [1.19.2](https://github.com/Creators-of-Create/Create/tree/mc1.19/0.5.1/src/main/java/com/simibubi/create/compat/jei), [1.20.1](https://github.com/Creators-of-Create/Create/tree/mc1.20.1/dev/src/main/java/com/simibubi/create/compat/jei)
   * Custom recipe categories and processing displays.
 * Immersive Engineering - [1.18.2](https://github.com/BluSunrize/ImmersiveEngineering/tree/1.18.2/src/main/java/blusunrize/immersiveengineering/common/util/compat/jei), [1.19.2](https://github.com/BluSunrize/ImmersiveEngineering/tree/1.19.2/src/main/java/blusunrize/immersiveengineering/common/util/compat/jei), [1.20.1](https://github.com/BluSunrize/ImmersiveEngineering/tree/1.20.1/src/main/java/blusunrize/immersiveengineering/common/util/compat/jei)
   * Machine categories, catalysts, and GUI integration.
 * Botania - [1.18.2](https://github.com/VazkiiMods/Botania/tree/1.18.x/Forge/src/main/java/vazkii/botania/client/integration/jei), [1.19.2](https://github.com/VazkiiMods/Botania/tree/1.19.2/Xplat/src/main/java/vazkii/botania/client/integration/jei), [1.20.1](https://github.com/VazkiiMods/Botania/tree/1.20.x/Xplat/src/main/java/vazkii/botania/client/integration/jei)
   * Custom recipe categories, ingredient layouts, and item information.
 * Caged Mobs - [1.18.2](https://github.com/Corgam/CagedMobs/tree/1.18.2/src/main/java/com/corgam/cagedmobs/addons/jei), [1.19.2](https://github.com/Corgam/CagedMobs/tree/1.19.2/src/main/java/com/corgam/cagedmobs/addons/jei), [1.20.1](https://github.com/Corgam/CagedMobs/tree/1.20.1/src/main/java/com/corgam/cagedmobs/addons/jei)
   * Compact custom recipe category examples.
 * Blood Magic - [1.18.2](https://github.com/WayofTime/BloodMagic/tree/1.18.2/src/main/java/wayoftime/bloodmagic/compat/jei), [1.20.1](https://github.com/WayofTime/BloodMagic/tree/1.20.1/src/main/java/wayoftime/bloodmagic/compat/jei)
   * Custom categories and supporting recipe data.

## Minecraft 1.16.5

 * Vanilla Minecraft - [1.16.5](https://github.com/mezz/JustEnoughItems/tree/1.16/src/main/java/mezz/jei/plugins/vanilla)
   * JEI's built-in vanilla integration with categories, recipe wrappers, ingredient helpers, subtypes, and GUI handlers.
 * JEI Test Plugin - [1.16.5](https://github.com/mezz/JustEnoughItems/blob/1.16/src/test/java/mezz/jei/test/lib/TestPlugin.java)
   * Compact custom ingredient registration example.
 * Mekanism - [1.16.5](https://github.com/mekanism/Mekanism/tree/1.16.x/src/main/java/mekanism/client/jei)
   * Machine recipe categories, catalysts, ingredients, and transfer handlers.
 * Create - [1.16.5](https://github.com/Creators-of-Create/Create/tree/mc1.16/dev/src/main/java/com/simibubi/create/compat/jei)
   * Custom recipe categories and processing displays.
 * Caged Mobs - [1.16.5](https://github.com/Corgam/CagedMobs/tree/1.16.5/src/main/java/com/corgam/cagedmobs/addons/jei)
   * Compact custom recipe category examples.
 * Immersive Engineering - [1.16.5](https://github.com/BluSunrize/ImmersiveEngineering/tree/1.16.5/src/main/java/blusunrize/immersiveengineering/common/util/compat/jei)
   * Machine categories, catalysts, and GUI integration.
 * Botania - [1.16.5](https://github.com/VazkiiMods/Botania/tree/1.16.x-forge/src/main/java/vazkii/botania/client/integration/jei)
   * Custom recipe categories, ingredient layouts, and item information.
 * Forestry - [1.16.5](https://github.com/ForestryMC/ForestryMC/tree/dev-1.16.5/src/main/java/forestry/factory/recipes/jei)
   * Machine and item processing integrations.

## Minecraft 1.12.2

Minecraft 1.12.2 uses the legacy JEI plugin API. These examples are useful for the old `IRecipeCategory`, wrapper, handler, and plugin shape, but should not be used as modern API references.

 * Vanilla Minecraft - [1.12.2](https://github.com/mezz/JustEnoughItems/tree/1.12/src/main/java/mezz/jei/plugins/vanilla)
   * JEI's built-in vanilla integration for the legacy plugin API.
 * Blood Magic - [1.12.2](https://github.com/WayofTime/BloodMagic/tree/1.12/src/main/java/WayofTime/bloodmagic/compat/jei)
   * Custom categories and legacy wrappers.
 * Botania - [1.12.2](https://github.com/VazkiiMods/Botania/tree/1.12-final/src/main/java/vazkii/botania/client/integration/jei)
   * Custom recipe categories, ingredient layouts, and item information.
 * Draconic Evolution - [1.12.2](https://github.com/Draconic-Inc/Draconic-Evolution/tree/1.12.2/src/main/java/com/brandon3055/draconicevolution/integration/jei)
   * Machine and item recipe displays.
 * Ender IO - [1.12.2](https://github.com/SleepyTrousers/EnderIO-1.5-1.12/tree/release/1.12.2/enderio-machines/src/main/java/crazypants/enderio/machines/integration/jei)
   * Machine categories and GUI integration.
 * Forestry Machines - [1.12.2](https://github.com/ForestryMC/ForestryMC/tree/mc-1.12/src/main/java/forestry/factory/recipes/jei)
   * Legacy machine recipe categories.
 * Iron Backpacks - [1.12.2](https://github.com/gr8pefish/IronBackpacks/tree/1.12-port/src/main/java/gr8pefish/ironbackpacks/integration/jei)
   * Backpack upgrade recipe categories and item information.
 * Refined Storage - [1.12.2](https://github.com/refinedmods/refinedstorage/tree/support/1.6.x/src/main/java/com/raoulvdberge/refinedstorage/integration/jei)
   * Storage UI integration and legacy transfer-related examples.
 * RFTools - [1.12.2](https://github.com/McJtyMods/RFTools/tree/1.12/src/main/java/mcjty/rftools/compat/jei)
   * Recipe transfer handlers and legacy storage integration.
