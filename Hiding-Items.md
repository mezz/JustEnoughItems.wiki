# Hiding Items

To hide items from JEI, you have to first [[create a plugin|Creating-Plugins]].  

In the `register` method of your plugin, it is passed the `IModRegistry`.  
From there, you can get the item blacklist:
```java
IItemBlacklist itemBlacklist = modRegistry.getJeiHelpers().getItemBlacklist()
```
Any item added with `IItemBlacklist.addItemToBlacklist` will not be shown to the player in the item list.  

Blacklisted items will still show up in recipes.