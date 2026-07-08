> [!NOTE]
> **Version note:** This page covers adding item ingredients for Minecraft 1.12.2.
>
> Other ingredient pages:
> - Minecraft 1.16.5, 1.18.2, 1.19.2, and 1.20.1: [Adding/Hiding Items](https://github.com/mezz/JustEnoughItems/wiki/Adding-and-Hiding-Items-%5BMinecraft-1.16.5-to-1.18.2%5D), [Item Subtypes](https://github.com/mezz/JustEnoughItems/wiki/Item-Subtypes-%5BMinecraft-1.16.5-to-1.18.2%5D)
> - Minecraft 1.21, 1.21.1, 1.21.11, 26.1.2, and 26.2: [Ingredients and Visibility](https://github.com/mezz/JustEnoughItems/wiki/Ingredients-and-Visibility-%5BMinecraft-1.21.11-to-26.2%5D)

# Overview

JEI automatically adds items from the following sources:

1. [Creative Tabs](http://minecraft.gamepedia.com/Creative#Creative_inventory)
2. Item Registry
3. Block Registry (using `Item.getItemFromBlock(block)`)

# Adding Items

 * If you want to add items to JEI, just make sure they are registered with the game correctly.  

 * If a subtype of your item is missing, make sure it is in your mod's creative tabs.
  * If it's in the creative tab but still missing, JEI probably thinks the item is a duplicate of a similar item.  
 To resolve this issue see the section on [[Item Subtypes|Item-Subtypes]].

# Removing Items

See the section on [[Hiding Ingredients|Hiding-Ingredients]].

# Details

See `ItemStackListFactory` for the implementation.
