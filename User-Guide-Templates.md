# Templates

A template arranges variables, groups, literal text, and blank lines into a lore layout.

## Node types

| Node                                  | Purpose                                                          |
|---------------------------------------|------------------------------------------------------------------|
| `text "..."`                          | A literal line. MiniMessage formatting only, no data lookup.     |
| `var "name"`                          | Renders a declared variable's value. Supports `prefix`/`suffix`. |
| `group "name" each="..." empty="..."` | Renders a declared group's elements.                             |
| `blank`                               | An empty lore line.                                              |

## Conditional lines with `collapse-if-empty`

Any node can take `collapse-if-empty="<group-id>"`. If that group rendered zero elements, the node itself is skipped.
This lets you write section headers and separators that only appear when there's actually something to show:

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

If the item has no enchantments, the header, group, and divider all vanish. Only "Hello, World" and "This is footer!"
remain, with no leftover gap.

## A full "vanilla-style" tooltip template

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

## Extending templates

`extends` reuses another template's nodes and appends new nodes after them:

```kdl
template "vanilla_extended" extends="vanilla" {
    blank collapse-if-empty="description"
    group "description" each="<gray><line>" empty="skip"
    var "rarity"
}
```

This renders everything from `vanilla`, then the description block, then rarity, in that order, since new nodes are
appended at the end.

## Resourcepack integration

`tooltip-style` applies a tooltip-style data component to the item:

```kdl
template "vanilla_extended" extends="vanilla" tooltip-style="simple" {
	blank collapse-if-empty="description"
	group "description" each="<gray><line>" empty="skip"
	var "rarity"
}
```

## Applying a template to an item

Items reference their template via a single PDC tag (`template_id`). Whenever that item changes in a way that should
affect lore (enchanted, crafted, repaired, or set manually via command), the plugin rebuilds the lore from the current
template + current PDC/item data.

```kdl
/lore set template weapon_default
/lore set variable rarity epic
/lore set group description Example description.\nThis will be on second line\nThird line
```

Use `\n` (or actual newlines in the command) to write a group with multiple lines. `/lore set group` accepts any number
of values.