> [!NOTE]
> **Version note:** This page covers Minecraft 1.12.2. Other ingredient pages: [Minecraft 1.16.5 and 1.18.2 adding and hiding items](https://github.com/mezz/JustEnoughItems/wiki/Adding-and-Hiding-Items-%5BMinecraft-1.16.5-to-1.18.2%5D), [Minecraft 1.21.11, 26.1.2, and 26.2 ingredients and visibility](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21.11-to-26.2%5D).

# Hiding Ingredients

To hide ingredients from JEI, you have to first [[create a plugin|Creating-Plugins]].  

In the `register` method of your plugin, it is passed the `IModRegistry`.  
From there, you can get the ingredient blacklist:
```java
IIngredientBlacklist blacklist = modRegistry.getJeiHelpers().getIngredientBlacklist()
```
Any ingredient added with `IIngredientBlacklist#addIngredientToBlacklist` will not be shown to the player in the ingredient list.  

Blacklisted ingredients will still show up in recipes.
