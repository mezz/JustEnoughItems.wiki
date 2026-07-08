> [!NOTE]
> **Version note:** This page covers recipe category crafting items for Minecraft 1.12.2.
>
> For newer README-listed versions, this feature is handled through recipe catalysts or crafting stations:
> - Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.16.5-to-1.18.2%5D), [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.21.11-to-26.2%5D), [Recipe Categories](https://github.com/mezz/JustEnoughItems/wiki/Recipe-Categories-%5BMinecraft-1.21.11-to-26.2%5D)

# Recipe What?

Recipe Category Crafting Items are items that are used for crafting things from a specific [[Recipe Category|Recipe-Categories]].

Examples include the:
 * [Crafting Table](http://minecraft.gamepedia.com/Crafting_Table) for crafting recipes.
 * [Furnace](http://minecraft.gamepedia.com/Furnace) for smelting and fuel recipes.
 * [Brewing Stand](http://minecraft.gamepedia.com/Brewing_stand) for brewing recipes.

[[images/recipe-category-crafting-item.png]]

JEI shows these items at the top of their category. This helps players find the items they need in order to craft a category of recipes. They can click the item directly to see its recipe.

# Implementation

After you [[create a plugin|Creating-Plugins]], you are passed the `IModRegistry` in your plugin's `register` method.  
From there, add your recipe category crafting item with `modRegistry.addRecipeCategoryCraftingItem`.

**Warning:** As of JEI 4.5.0, `modRegistry.addRecipeCategoryCraftingItem` is now deprecated and has been replaced by `modRegistry.addRecipeCatalyst`.
