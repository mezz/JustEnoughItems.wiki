# Item Descriptions
Version note: this page covers Minecraft 1.16.5 to 1.18.2. For Minecraft 1.21.11, 26.1.2, and 26.2, use [Ingredients and Visibility for Minecraft 1.21.11, 26.1.2, and 26.2](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21.11-to-26.2%5D).

JEI supports adding descriptions for items so players can easily learn what an items does. To add a description, inside of your plugin's `registerRecipes()` function, call `IRecipeRegistration.addIngredientInfo(ItemStack item, IIngredientType type, Component... description)`. Note that in this case, `type` is the type of ingredient. If you haven't added your own type, this should either be `VanillaTypes.ITEM_STACK` or `ForgeTypes.FLUID`.
