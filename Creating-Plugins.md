> [!NOTE]
> **Version note:** This page covers Minecraft 1.12.2.
>
> Other plugin pages:
> - Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1: [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Creating Your Plugin](https://github.com/mezz/JustEnoughItems/wiki/Creating-Plugins-%5BMinecraft-1.21.11-to-26.2%5D)

# Creating a JEI Plugin
Now that you're done with gradle in [[Getting Started|Getting-Started]], it's time to create your plugin.

JEI plugins implement the `IModPlugin` and are annotated with `@JeiPlugin` .  
JEI uses the annotation to find your mod plugin class, and then creates an instance at runtime.

# Annotation Loading

Loading this way has the advantage that you can keep all references to JEI in your plugin, separate from your other code.  
The plugin code will only get called when JEI is there, so it will never crash from missing classes.

# Implementation

Plugins are broken into several stages.

1. `registerItemSubtypes`
 * This is where plugins tell JEI how to handle items that have subtypes that depend on NBT or capabilities instead of meta.     
 * See the page on [[Item Subtypes|Item-Subtypes]].
2. `registerIngredients`
 * This is an advanced section where plugins tell JEI about ingredients. 
 * The Vanilla plugin registers `ItemStack` and `FluidStack` as ingredients here. 
 * Just about anything can be an ingredient. To add your own, see [[Non-Item Ingredients|Non-Item-Ingredients]].
3. `register`
 * The bulk of item and recipe registration is done here.
 * See the page on [[Recipes Overview|Recipes-Overview]]
4. `onRuntimeAvailable`
 * Mods that interact directly with JEI at runtime will get an instance of the `IJeiRuntime` here.
