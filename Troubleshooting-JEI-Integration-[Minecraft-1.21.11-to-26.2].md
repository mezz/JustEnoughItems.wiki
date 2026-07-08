> [!NOTE]
> **Version note:** This page covers Minecraft 1.21.11, 26.1.2, and 26.2.
>
> Related pages for other README-supported versions:
> - Minecraft 1.21 and 1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D), [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.21-and-1.21.1%5D), [Ingredients and Visibility](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.18.2, 1.19.2, and 1.20.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.18.2-to-1.20.1%5D), [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.16.5-to-1.18.2%5D), [Essential Extras](https://github.com/mezz/JustEnoughItems/wiki/Essential-Extras-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.16.5: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.16.5%5D), [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.16.5-to-1.18.2%5D), [Essential Extras](https://github.com/mezz/JustEnoughItems/wiki/Essential-Extras-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.12.2: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started), [Create your plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins), [Recipe Categories](https://github.com/mezz/JustEnoughItems/wiki/Recipe-Categories)

# Troubleshooting JEI Integration

Use this checklist when your plugin compiles but JEI does not show the expected ingredients, recipes, buttons, or transfer behavior.

# Plugin Not Loading

Check that:

- The class is annotated with `@JeiPlugin`.
- The class is on the client runtime classpath.
- `getPluginUid` returns a stable, unique ID.
- The mod declares the correct JEI dependency for the target Minecraft version and loader.

Add a temporary log line in `getPluginUid` or `registerRecipes` to confirm JEI discovers the plugin.

# Wrong Version Range

If a method exists in `26.2` but not in `1.21.11` or `26.1.2`, do not use it in a page or code path that claims all three latest versions.

For these latest pages, prefer APIs that exist across `1.21.11`, `26.1`, and `26.2`. Examples:

- `addCraftingStation` instead of deprecated catalyst names.
- `IClickableIngredientFactory#createBuilder(...).buildWithArea(...)` for custom clickable ingredients.
- `addAlias(ItemStack, ...)` or typed alias overloads instead of `addAlias(Item, ...)`.

# Recipes Not Visible

Check that:

- The same `IRecipeType<T>` is used in `registerCategories`, `registerRecipes`, `registerRecipeCatalysts`, GUI click areas, and transfer handlers.
- The category's recipe class matches the objects passed to `addRecipes`.
- `isHandled` is not returning false for the recipe.
- Inputs and outputs are added through `setRecipe`.
- Recipe data is available on the client when `registerRecipes` runs.

If recipes are added after login or server sync, use `IRecipeManager#addRecipes` at runtime.

# Category Opens But Looks Empty

Check that:

- Slot positions are inside the category width and height.
- Slots use `addInputSlot`, `addOutputSlot`, or `addSlot` with the right `RecipeIngredientRole`.
- Item and fluid amounts are valid.
- Custom ingredients have a registered type, helper, renderer, and codec.
- The renderer's size matches the slot area.

For focus bugs, make sure input and output lists that should rotate together are linked with `createFocusLink`.

# Ingredients Missing From Search

Check that:

- Normal items are not hidden by tags such as `hidden_from_recipe_viewers`.
- Extra variants are registered with `registerExtraIngredients`.
- Runtime variants are added with `addIngredientsAtRuntime`.
- Item subtype interpreters include the data that makes variants distinct.
- Custom ingredient helpers return stable UIDs and useful display names.

Do not use `IEditModeConfig` for normal mod-driven hiding. It is for player-controlled edit mode.

# GUI Integration Not Working

Check coordinate systems:

- `addRecipeClickArea` uses GUI-relative coordinates.
- `getGuiExtraAreas` returns absolute screen coordinates.
- `getClickableIngredientUnderMouse` receives screen coordinates and should return a clickable ingredient with an absolute screen-coordinate area.
- Ghost ingredient target areas are absolute screen coordinates.

If JEI overlaps your screen, add `getGuiExtraAreas` before trying more complex handlers.

# Recipe Transfer Not Working

Check that:

- The menu slot indexes are correct.
- The recipe input range does not include output or upgrade slots.
- The inventory range includes the player inventory slots JEI can use.
- The menu type matches the actual menu type when provided.
- Server-side validation accepts the requested transfer.

Use the simple `addRecipeTransferHandler` overload for contiguous slot ranges. Use `IRecipeTransferInfo` for uneven slot lists. Use `IRecipeTransferHandler` only when you need full control.

# Runtime Bugs

Check that:

- `onRuntimeAvailable` has run before you access `IJeiRuntime`.
- Runtime references are cleared in `onRuntimeUnavailable`.
- Runtime changes happen on the client where JEI is loaded.
- Server-defined recipes and ingredients are synchronized before you add them to JEI.

If the data is known during startup, register it normally instead of adding it at runtime.
