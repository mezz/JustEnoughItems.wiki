> [!NOTE]
> **Version note:** This page covers the plugin shape for Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1. Use the API Javadocs for exact class and method names on the version you target.
>
> Other plugin pages:
> - Minecraft 1.12.2: [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.21.11-to-26.2%5D)

# Creating a JEI Plugin
Now that you're done with gradle in [Getting Started for Minecraft 1.16.5](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D) or [Getting Started for Minecraft 1.18.2, 1.19.2, and 1.20.1](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.18.2-to-1.20.1%5D), it's time to create your plugin.

JEI plugins implement the `IModPlugin` and are annotated with `@JeiPlugin`.  

Under Forge, JEI uses the `@JeiPlugin` annotation to find your mod plugin class, and then creates an instance at runtime.

Under Fabric, JEI uses `fabric.mod.json` entrypoints. Add your plugin's location to a "jei_mod_plugin" entrypoint. In this example, three plugins are added:
```json
  "entrypoints": {
    "main": [
      "mezz.jei.fabric.JustEnoughItems"
    ],
    "client": [
      "mezz.jei.fabric.JustEnoughItemsClient"
    ],
    "jei_mod_plugin": [
      "mezz.jei.common.plugins.vanilla.VanillaPlugin",
      "mezz.jei.common.plugins.jei.JeiInternalPlugin",
      "mezz.jei.common.plugins.debug.JeiDebugPlugin"
    ]
  },
```

Loading this way has the advantage that you can keep all references to JEI in your plugin, separate from your other code.  
The plugin code will only get called when JEI is there, so it will never crash from missing classes.

# Implementation

Plugins are broken into many stages, each with a specific purpose. Although there are many stages to a JEI plugin, not all of them are necessarily needed for your plugin!

1. `registerItemSubtypes`
 * This is where plugins tell JEI how to handle items that have subtypes that depend on NBT or capabilities instead of meta.     
 * See the page on [Item Subtypes](https://github.com/mezz/JustEnoughItems/wiki/Item-Subtypes-%5BMinecraft-1.16.5-to-1.18.2%5D).
2. `registerIngredients`
 * This is an advanced section where plugins tell JEI about ingredients. 
 * The Vanilla plugin registers `ItemStack` and `FluidStack` as ingredients here. 
 * Just about anything can be an ingredient. Non-item ingredient setup is not covered by this Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1 page.
3. `registerCategories`
 * This is where plugins tell JEI about custom recipe categories.
 * The Vanilla plugin uses this to register all of the Vanilla crafting categories (regular crafting, smelting, etc.)
4. `registerVanillaCategoryExtensions`
 * This is where plugins can tell JEI about any extensions to pre-existing Vanilla categories.
5. `registerRecipes`
 * This is where recipes for any recipe categories (whether modded or vanilla) are registered.
 * More precisely, this is where you should register any custom recipes that JEI does not automatically handle (custom machine recipes, etc.).
6. `registerRecipeTransferHandlers`
 * This is where you should register any custom transfer handlers.
 * Put simply, a transfer handler is what allows the + button in JEI to transfer items to the appropriate slots.
7. `registerRecipeCatalysts`
 * This is where you should register any items that are used to craft recipes.
 * For example, if your mod introduces a custom machine that has its own recipes, you should register your machine here to be the catalyst in making said recipes.
8. `registerGuiHandlers`
 * Used to register custom GUIs to be used in JEI.
9. `registerAdvanced`
 * This is where a mod should register recipe managers.
 * This is generally not needed to have basic JEI integration, but it's here in case if you do!
10. `onRuntimeAvailable`
 * Allows mods to interact with the JEI runtime directly through the IJeiRuntime interface
