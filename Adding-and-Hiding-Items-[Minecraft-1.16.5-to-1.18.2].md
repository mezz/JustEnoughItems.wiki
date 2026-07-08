> [!NOTE]
> **Version note:** This page covers Minecraft 1.16.5 and 1.18.2. Other ingredient pages: [Minecraft 1.12.2 adding items](https://github.com/mezz/JustEnoughItems/wiki/Adding-Items), [Minecraft 1.12.2 hiding ingredients](https://github.com/mezz/JustEnoughItems/wiki/Hiding-Ingredients), [Minecraft 1.21.11, 26.1.2, and 26.2 ingredients and visibility](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21.11-to-26.2%5D).

# Overview
JEI automatically adds items automatically from multiple sources, including:
* Creative Tabs
* The Item Registry
* The Block Registry

# Adding Items

1. Make sure your item is registered properly. If you can't `/give` it to yourself, odds are it isn't registering!

2. If a subtype of your item is missing, make sure it's in a creative tab. If it's still missing afterwards, JEI might think it's a duplicate of another item, you can register it during `registerItemSubtypes`.

# Removing/Hiding Items

Assuming you [already have a JEI plugin created](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.16.5-to-1.18.2%5D), you can hide items by using `IRecipeRegistration.getIngredientManager().removeIngredientsAtRuntime()` during `registerRecipes()`.
