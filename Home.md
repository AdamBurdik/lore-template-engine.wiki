# Welcome to the lore-template-engine wiki!

The **Lore Template Engine** is a Paper plugin. It lets you build custom item lore and tooltips from config files.

An item is tagged with a template ID (saved in PDC). The plugin rebuilds its lore from that template whenever the item changes (crafting, enchanting, admin commands, ...).

The config has four parts:

- **Variables** = single values read from an item (`rarity`, `item_level`)
- **Groups** = lists of values read from an item (`enchantments`, `tags`)
- **Transformers** = turn values into `color`, `icon`, and `label` fields
- **Templates** = arrange variables, groups, and transformer fields into a lore layout

If a config file has a mistake, the plugin shows a clear error with the file, line, column, and a short tip. See [Config errors](User-Guide#config-errors).

## Getting started

If you run a server and want to configure the plugin, start with the **[User Guide](User-Guide)**.

If you are a plugin developer and want to use LTE from your own plugin, see the **[Developer API](Developer‐API‐Usage)**.
