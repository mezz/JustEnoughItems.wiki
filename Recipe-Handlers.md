> [!NOTE]
> **Version note:** This page covers recipe handlers for Minecraft 1.12.2.
>
> For newer README-listed versions, recipe handler work moved into recipe registration and category APIs:
> - Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.16.5-to-1.18.2%5D), [Recipe Categories](https://github.com/mezz/JustEnoughItems/wiki/Recipe-Categories-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.21.11-to-26.2%5D), [Recipe Categories](https://github.com/mezz/JustEnoughItems/wiki/Recipe-Categories-%5BMinecraft-1.21.11-to-26.2%5D)

# Recipe Handlers

A recipe handler is the glue that lets JEI understand one recipe class.

## Responsibilities of a recipe handler:

1. Tell JEI about one specific recipe class.
  * The recipe's class. (example: `ShapedOreRecipe.class`)
  * The recipe's [[Recipe Category|Recipe-Categories]].
2. Wrap recipes of that class into recipe wrappers.
3. Validate recipes at runtime to make sure they should be shown to the player.

## Optional Abilities of a recipe handler:

None

# Implementation

This class is short and almost pure boilerplate. Just fill in the blanks with the right information for your recipe in order to connect it with the corresponding [[Recipe Wrapper|Recipe-Wrappers]] and [[Recipe Category|Recipe-Categories]].

When checking if the recipe is valid, it's good practice to log errors you find. That way if a recipe is "missing" because it was invalid, there is at least a reason in the log that can be useful for debugging later.

# Full Documentation

See `IRecipeHandler`.
