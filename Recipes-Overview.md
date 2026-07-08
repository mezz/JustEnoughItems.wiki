> [!NOTE]
> **Version note:** This page covers recipe integration for Minecraft 1.12.2.
>
> Other recipe overview pages:
> - Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.21.11-to-26.2%5D)

# Vanilla Recipes

JEI has built-in handling for recipes from the following classes:   
* Crafting: 
 * `ShapedOreRecipe`, `ShapedRecipes`, 
 * `ShapelessOreRecipe`, `ShapelessRecipes`
* Brewing
 * `VanillaBrewingRecipe`, 
 * `AbstractBrewingRecipe`, `BrewingRecipe`, `BrewingOreRecipe`  
 * Items that satisfy `PotionHelper.isReagent`
* Smelting
 * Anything registered in `FurnaceRecipes` 
* Fuels
 * Items that satisfy `TileEntityFurnace.isItemFuel`.

Support for all of these is added in the `VanillaPlugin`, using the same API as any other mod plugin.

If your recipe is not one of those listed above, it is a Modded Recipe.

# Modded Recipes

To add support for your Modded Recipes to JEI, you have to [[create a plugin|Creating-Plugins]].  
Next, it's time to fill out your plugin's `register` method.  
In `register`, the plugin is passed the `IModRegistry` which can be used to add recipes to JEI.

There are three important classes for recipes:

1. [[Recipe Categories|Recipe-Categories]]
 * Represents a category of recipe, like "Crafting" or "Smelting".
 * Draws the recipe background and any category-specific information on the screen.
 * Sets recipe layout information for clickable ingredients on the screen.
2. [[Recipe Wrappers|Recipe-Wrappers]]
 * Represents a single recipe in a format that JEI can understand.
 * Draws recipe-specific information on the screen.
3. [[Recipe Handlers|Recipe-Handlers]]
 * Ties a recipe class to a recipe category.
 * Turns normal recipes into recipe wrappers.
 * Checks that recipes are valid.

# Modded Recipe Implementation

### Adding a description page for an item:

[[images/description-page.gif]]

1. JEI has built-in support for recipes that serve as item descriptions.  
Simply register your item and its description with `IModRegistry.addDescription`.  


### Adding Modded Recipes to a new recipe category:

1. Implement a [[Recipe Category|Recipe-Categories]], [[Recipe Wrapper|Recipe-Wrappers]], and [[Recipe Handler|Recipe-Handlers]].

2. Register your [[Recipe Category|Recipe-Categories]] using `IModRegistry.addRecipeCategories` and register your [[Recipe Handler|Recipe-Handlers]] with `IModRegistry.addRecipeHandlers`.  

3. Add your regular recipes with `IModRegistry.addRecipes`. They will be converted to [[Recipe Wrapper|Recipe-Wrappers]] by your [[Recipe Handler|Recipe-Handlers]] at runtime by calling `IRecipeHandler.getRecipeWrapper`.  

### Adding Modded Recipes to an existing category:
1. Only implement a [[Recipe Wrapper|Recipe-Wrappers]] and a [[Recipe Handler|Recipe-Handlers]]. 
 * Use an existing UID for the recipe category UID in your [[Recipe Handler|Recipe-Handlers]].  
The UIDs for recipe categories added by JEI are listed in `VanillaRecipeCategoryUid`.
Other mods should list their usable category UIDs in their own API somewhere.
 * If you are adding to the Vanilla Crafting Recipe Category in particular, your [[Recipe Wrapper|Recipe-Wrappers]] must implement `ICraftingRecipeWrapper` or `IShapedCraftingRecipeWrapper`.

2. Register your [[Recipe Handler|Recipe-Handlers]] by using `IModRegistry.addRecipeHandlers`. 

3. Add your regular recipes with `IModRegistry.addRecipes`. They will be converted to [[Recipe Wrapper|Recipe-Wrappers]] by your [[Recipe Handler|Recipe-Handlers]] at runtime by a call to `IRecipeHandler.getRecipeWrapper`.
