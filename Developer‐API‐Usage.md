To use the plugin API, you need a `LoreTemplateAPI` instance.

You can get it like this:

```java
Plugin plugin = Bukkit.getPluginManager().getPlugin("LoreTemplateEngine");
if (!(plugin instanceof LoreTemplateAPI api) || !plugin.isEnabled()) {
    throw new IllegalStateException("LoreTemplateEngine is missing or failed to enable");
}
```

That is all you need. The whole API is available through this `LoreTemplateAPI` class.

Check the source for all methods: [LoreTemplateAPI.java](https://github.com/AdamBurdik/lore-template-engine/blob/main/src/main/java/me/adamix/lte/api/LoreTemplateAPI.java)
