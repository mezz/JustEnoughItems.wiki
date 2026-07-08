> [!NOTE]
> **Version note:** This page covers Minecraft 1.21.11, 26.1.2, and 26.2.
>
> Related pages for other README-supported versions:
> - Minecraft 1.21 and 1.21.1: [Getting Started](https://github.com/mezz/JustEnoughItems/wiki/Getting-Started-%5BMinecraft-1.21-and-1.21.1%5D), [Ingredients and Visibility](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21-and-1.21.1%5D), [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.21-and-1.21.1%5D)
> - Minecraft 1.18.2, 1.19.2, and 1.20.1: [Adding/Hiding Items](https://github.com/mezz/JustEnoughItems/wiki/Adding-and-Hiding-Items-%5BMinecraft-1.16.5-to-1.18.2%5D), [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.16.5: [Adding/Hiding Items](https://github.com/mezz/JustEnoughItems/wiki/Adding-and-Hiding-Items-%5BMinecraft-1.16.5-to-1.18.2%5D), [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.12.2: [Adding Items](https://github.com/mezz/JustEnoughItems/wiki/Adding-Items), [Hiding Ingredients](https://github.com/mezz/JustEnoughItems/wiki/Hiding-Ingredients), [Recipes Overview](https://github.com/mezz/JustEnoughItems/wiki/Recipes-Overview)

# Runtime JEI Integration

Most JEI work should happen in registration methods. Use runtime integration when information changes after JEI has finished loading, such as server-defined recipes, progression locks, or UI buttons that open JEI.

Store `IJeiRuntime` when it is available and clear it when it becomes unavailable.

```java
public final class ExampleJeiPlugin implements IModPlugin {
  private static IJeiRuntime runtime;

  @Override
  public void onRuntimeAvailable(IJeiRuntime jeiRuntime) {
    runtime = jeiRuntime;
  }

  @Override
  public void onRuntimeUnavailable() {
    runtime = null;
  }
}
```

Always handle `runtime == null`. JEI can unload and reload during client lifecycle changes.

# Opening JEI

Use `IRecipesGui` to show whole categories, focused lookups, or specific recipe lists.

```java
public static void showCrusherRecipes() {
  if (runtime == null) {
    return;
  }

  runtime.getRecipesGui().showTypes(List.of(ExampleJeiPlugin.CRUSHING));
}
```

To focus on an ingredient, create an `IFocus` with `IJeiHelpers#getFocusFactory`.

```java
ItemStack output = new ItemStack(ModItems.CRUSHED_ORE);
IFocus<ItemStack> focus = runtime.getJeiHelpers()
  .getFocusFactory()
  .createFocus(RecipeIngredientRole.OUTPUT, VanillaTypes.ITEM_STACK, output);

runtime.getRecipesGui().show(focus);
```

# Runtime Recipes

If recipes become available after JEI registration, add them through the recipe manager.

```java
runtime.getRecipeManager()
  .addRecipes(ExampleJeiPlugin.CRUSHING, serverCrusherRecipes);
```

For progression or server rules, hide and unhide recipes instead of removing and re-adding everything.

```java
runtime.getRecipeManager()
  .hideRecipes(ExampleJeiPlugin.CRUSHING, lockedRecipes);

runtime.getRecipeManager()
  .unhideRecipes(ExampleJeiPlugin.CRUSHING, unlockedRecipes);
```

You can also hide or unhide a whole category with `hideRecipeCategory` and `unhideRecipeCategory`.

# Runtime Ingredients

Use `IIngredientManager` when ingredients are created or removed while the game is running.

```java
runtime.getIngredientManager()
  .addIngredientsAtRuntime(VanillaTypes.ITEM_STACK, generatedStacks);

runtime.getIngredientManager()
  .removeIngredientsAtRuntime(VanillaTypes.ITEM_STACK, removedStacks);
```

Use this for real runtime changes. If the ingredient list is known during startup, prefer `registerExtraIngredients`.

# Search Filter

Mods can read or set JEI's current ingredient filter.

```java
String previousFilter = runtime.getIngredientFilter().getFilterText();
runtime.getIngredientFilter().setFilterText("@examplemod");
```

Set the filter only in direct response to player action. Avoid changing a player's search text automatically during normal gameplay.

# Advanced Registration

`registerAdvanced` is for uncommon integrations such as recipe manager plugins, category decorators, recipe buttons, or disabling JEI features that conflict with large vanilla behavior changes.

Prefer normal registration hooks first:

- `registerRecipes` for recipes and info pages.
- `registerRecipeCatalysts` for crafting stations.
- `registerGuiHandlers` for screen integration.
- `registerRecipeTransferHandlers` for transfer support.
- Runtime APIs for data that actually changes after JEI loads.
