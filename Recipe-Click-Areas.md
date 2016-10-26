# Recipe Click Area

Recipe Click Areas are invisible areas on your GUIs that link to recipe categories in JEI.  
>Example, clicking the arrow on a crafting table opens up all the Crafting recipes in JEI.

# Implementation

After you [[create a plugin|Creating-Plugins]], you are passed the `IModRegistry` in your plugin's `register` method.  
From there, add your recipe click area with `modRegistry.addRecipeClickArea`.