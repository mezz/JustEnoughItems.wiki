> [!NOTE]
> **Version note:** This page covers Minecraft 1.12.2. Other related pages: [Minecraft 1.16.5 and 1.18.2 essential extras](https://github.com/mezz/JustEnoughItems/wiki/Essential-Extras-%5BMinecraft-1.16.5-to-1.18.2%5D).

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
