# Recipe Wrappers

A recipe wrapper takes a recipe an "wraps" it, and exposes properties that JEI needs in order to understand the recipe.

Responsibilities of a recipe wrapper:
1. `IRecipeWrapper.getIngredients` fills out a list of ingredients with a standard format.  
This is used by JEI to figure out what the recipe's inputs and outputs are, for ingredient lookups.
2. 

# Details

See `IRecipeWrapper`.