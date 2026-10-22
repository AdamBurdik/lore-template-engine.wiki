# Templates

A template arranges variables, groups, text, and blank lines into a lore layout.

## Node types

| Node                                  | Purpose                                                          |
|---------------------------------------|------------------------------------------------------------------|
| `text "..."`                          | A line with only text and MiniMessage formatting.                |
| `var "name"`                          | Shows a variable. Supports `display`, `prefix`, and `suffix`.    |
| `group "name" each="..." empty="..."` | Shows the values of a group.                                     |
| `blank`                               | An empty lore line.                                              |
| `section "name" { ... }`              | A named block that another template can reuse with `insert`.     |

If a variable uses a transformer, add `display`:

```kdl
var "rarity" display="<color><label>"
```

## Example

```kdl
template "weapon_default" {
    text "<red>Hello, World"

    blank collapse-if-empty="enchantments"
    text "<gold>Enchantments:" collapse-if-empty="enchantments"
    group "enchantments" each="<yellow><ench_name> <ench_level_roman>" empty="skip"
    text "<gold>-------------" collapse-if-empty="enchantments"

    blank collapse-if-empty="attributes"
    text "<gray>When in Main Hand:" collapse-if-empty="attributes-main-hand"
    group "attributes-main-hand" each=" <attr_color><attr_value> <attr_name>" empty="skip"

    text "<red>This is footer!"
}
```

If the item has no enchantments, the blank line, the header, the group, and the divider are all skipped. No empty gap is left behind.

## Conditional lines with `collapse-if-empty`

Any node can use `collapse-if-empty="<group-id>"`.

If that group has no values, the node is skipped. This is useful for headers, blank lines, and dividers that should only appear when there is something to show.

```kdl
blank collapse-if-empty="description"
text "<gray>Description:" collapse-if-empty="description"
group "description" each="<gray><line>" empty="skip"
```

## A vanilla-style template

```kdl
template "vanilla" {
    group "enchantments" each="<gray><ench_name> <ench_level_roman>" empty="skip"

    blank collapse-if-empty="attributes"
    text "<gray>When in Main Hand:" collapse-if-empty="attributes-main-hand"
    group "attributes-main-hand" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When in Off Hand:" collapse-if-empty="attributes-off-hand"
    group "attributes-off-hand" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When Equipped:" collapse-if-empty="attributes-any"
    group "attributes-any" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When on Head:" collapse-if-empty="attributes-head"
    group "attributes-head" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When on Chest:" collapse-if-empty="attributes-chest"
    group "attributes-chest" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When on Legs:" collapse-if-empty="attributes-legs"
    group "attributes-legs" each=" <attr_color><attr_value> <attr_name>" empty="skip"
    text "<gray>When on Feet:" collapse-if-empty="attributes-feet"
    group "attributes-feet" each=" <attr_color><attr_value> <attr_name>" empty="skip"
}
```

## Sections

A `section` gives a block of template nodes a name. Another template can then reuse that block with `insert`.

```kdl
template "vanilla" {
    section "enchantments" {
        group "enchantments" each="<gray><ench_name> <ench_level_roman>" empty="skip"
    }

    section "attributes" {
        blank collapse-if-empty="attributes"
        text "<gray>When in Main Hand:" collapse-if-empty="attributes-main-hand"
        group "attributes-main-hand" each=" <attr_color><attr_value> <attr_name>" empty="skip"
        ...
    }
}
```

A template with sections works the same as one without sections. The section content renders in the same place where the section is written.

Sections only matter when another template extends this template.

## Extending templates

Use `extends` to reuse another template.

```kdl
template "vanilla_extended" extends="vanilla" {
    blank collapse-if-empty="description"
    group "description" each="<gray><line>" empty="skip"
    var "rarity" display="<color><label>"
}
```

If the child does not use `insert`, the parent content comes first, then the child content.

If the child uses `insert`, only the sections it inserts are added:

```kdl
template "vanilla_extended" extends="vanilla" tooltip-style="simple" {
    var "rarity" display="<color><label>"

    insert "enchantments"

    blank collapse-if-empty="description"
    group "description" each="<gray><line>" empty="skip"

    insert "attributes"
}
```

This shows rarity first, then the enchantments section, then the description, then the attributes section.

In this mode, parent content outside a section is not added. `insert` only works when the template uses `extends`.

A grandchild template can also use sections from a parent. If the grandchild defines a section with the same name, its own section is used.

## Resource pack integration

`tooltip-style` applies a tooltip-style data component to the item:

```kdl
template "vanilla_extended" extends="vanilla" tooltip-style="simple" {
    blank collapse-if-empty="description"
    group "description" each="<gray><line>" empty="skip"
    var "rarity" display="<color><label>"
}
```

If both a child and a parent set `tooltip-style`, the child value wins.

## Applying a template to an item

Items store their template ID in a PDC tag (`template_id`).

When the item changes in a way that should update lore (enchanted, crafted, repaired, or set by command), the plugin rebuilds the lore from the current template and item data.

```kdl
/lte set template weapon_default
/lte set variable rarity epic
/lte group set description Example description.\nThis will be on second line\nThird line
```

Use `\n` (or real newlines in the command) to add many lines. `/lte group set` accepts any number of values.
