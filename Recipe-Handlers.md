# Recipe Handlers

A recipe handler is the glue that lets JEI understand one recipe class.

## Responsibilities of a recipe handler:

1. Tell JEI about one specific recipe class. (example: `ShapedOreRecipe.class`)
  * The recipe's class.
  * The recipe's [[Recipe Category|Recipe-Categories]].
2. Wrap recipes of that class into recipe wrappers.
3. Validate recipes at runtime to make sure they should be shown to the player.

## Optional Abilities of a recipe handler:

None

## Documentation

See `IRecipeHandler`.