To use any of the plugin methods you need `LoreTemplateAPI` instance.

You can get it like this:

```java
Plugin plugin = Bukkit.getPluginManager().getPlugin("LoreTemplateEngine");
if (!(plugin instanceof LoreTemplateAPI api) || !plugin.isEnabled()) {
    throw new IllegalStateException("LoreTemplateEngine is missing or failed to enable");
}
```
Thats it basically. Whole api is accessed through this one LoreTemplateAPI class.

Check the source to see all methods: [LoreTemplateAPI.java](https://github.com/AdamBurdik/lore-template-engine/blob/main/src/main/java/me/adamix/lte/api/LoreTemplateAPI.java)
