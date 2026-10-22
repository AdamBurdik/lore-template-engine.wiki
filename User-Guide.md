> [!WARNING]
> This wiki is for the beta version. Breaking changes can happen. The [default resources on GitHub](https://github.com/AdamBurdik/lore-template-engine/tree/main/src/main/resources) always have the newest examples.

The Lore Template Engine lets you define custom item lore and tooltips through config files.

An item is tagged with a template ID (saved in PDC). The plugin rebuilds its lore from that template whenever the item changes (crafting, enchanting, admin commands, ...).

The config has four parts:

- **[Variables](User-Guide-Variables)** = single values read from an item (`rarity`, `item_level`)
- **[Groups](User-Guide-Groups)** = lists of values read from an item (`enchantments`, `tags`)
- **[Transformers](User-Guide-Transformers)** = turn values into `color`, `icon`, and `label` fields
- **[Templates](User-Guide-Templates)** = arrange variables, groups, and transformer fields into a lore layout

Each part has its own page. When you know the basics, read how to **[apply a template to an item](User-Guide-Templates#applying-a-template-to-an-item)**.

## KDL

All config files use the KDL document language.

More info at https://kdl.dev

## Config errors

LTE reads the config with kidl. When something is wrong, you get a clear error instead of a generic "invalid config" message.

The error shows:

- the file, line, and column
- the line that has the problem
- a marker under the exact part that is wrong
- a short tip that tells you what to fix

Example:

```text
error: unknown variable source `config`
 --> plugins/LTE/variables.kdl:2:2
  |
2 |     source "config" key="rarity"
  |     ^^^^^^^^^^^^^^^ use `pdc` or `computed`
```

The plugin stops loading the config until you fix the error. This way a typo cannot silently break every item.

## Command overview

All commands start with `/lte`. Most commands work on the item in your main hand.

| Command                                      | Permission                       | Description                                              |
|----------------------------------------------|----------------------------------|----------------------------------------------------------|
| `/lte reload`                                | `lte.command.reload`             | Reloads config and rebuilds all templated items          |
| `/lte rebuild [player]`                      | `lte.command.rebuild`            | Rebuilds your (or a target player's) templated items     |
| `/lte set template <id>`                     | `lte.command.set.template`       | Tags the item in hand with a template                    |
| `/lte set variable <name> <value>`           | `lte.command.set.variable`       | Sets a variable value on the item in hand                |
| `/lte group set <name> <values...>`          | `lte.command.group.set`          | Replaces all values of a group on the item in hand       |
| `/lte group add <name> <values...>`          | `lte.command.group.add`          | Adds value(s) to a group on the item in hand             |
| `/lte group setslot <name> <index> <value>`  | `lte.command.group.setslot`      | Sets one value in a group (index starts at 1)            |
| `/lte group removeat <name> <index>`         | `lte.command.group.removeat`     | Removes one value from a group (index starts at 1)       |
| `/lte group remove <name> <value>`           | `lte.command.group.remove`       | Removes the first matching value from a group            |
| `/lte group clear <name>`                    | `lte.command.group.clear`        | Removes all values from a group on the item in hand      |

The base permission for the command is `lte.command`.
