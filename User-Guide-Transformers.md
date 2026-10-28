# Transformers

A transformer changes a raw value into display fields. It can provide:

- `<color>` for text color and formatting
- `<icon>` for a short icon or prefix
- `<label>` for display text

Right now only these three fields work. In the future you will be able to use any field name.

A transformer is useful for values like rarity, gems, or enchantment styles.

## Example

```kdl
transformer "rarity_lookup" {
    entry "common" {
        color "<gray>"
        label "Common"
    }
    entry "uncommon" {
        color "<green>"
        label "Uncommon"
    }
    entry "rare" {
        color "<blue>"
        label "Rare"
    }
    entry "epic" {
        color "<light_purple><bold>"
        label "Epic"
    }
    entry "legendary" {
        color "<gold><bold>"
        label "Legendary"
    }
    fallback {
        color "<gray>"
        label "Unknown"
    }
}
```

Each `entry` matches one raw value. The value must match exactly.

You can use any of the three fields. If a field is missing, it is empty.

## Fallback

The `fallback` is used when no `entry` matches the value.

If there is no fallback:

- a variable is not shown
- a PDC group element is skipped

For builtin groups, the transformer only adds fields. Add a fallback if every value should show something.

## Using a transformer with a variable

Add `transformer "name"` to the variable:

```kdl
variable "rarity" {
    source "pdc" key="rarity" type="string" default="common"
    transformer "rarity_lookup"
}
```

Then add `display` where the variable is used in a template:

```kdl
template "weapon_default" {
    var "rarity" display="<color><label>"
}
```

`display` is required when a variable has a transformer. Without it, the plugin cannot show the transformed fields.

## Using a transformer with a PDC group

For a PDC group, the transformer looks up each stored value. You do not need a `key`:

```kdl
group "gem_sockets" {
    source "pdc" key="gem_sockets" type="string_list"
    value-name "gem_socket"
    transformer "gem_lookup"
}
```

Then use the fields in `each`:

```kdl
group "gem_sockets" each="<color><icon><label>"
```

## Using a transformer with a builtin group

For a builtin group, add `key` to tell the transformer which field to use:

```kdl
group "styled_enchantments" {
    builtin "enchantments"
    transformer "ench_style" key="ench_id"
}
```

The key must be a text field from the builtin group:

- `enchantments`: `ench_id`, `ench_level`, `ench_level_roman`
- `attributes`: `attr_value`, `attr_slot`, `attr_color`

Then use the fields in `each`:

```kdl
group "styled_enchantments" each="<color><icon><ench_name> <ench_level_roman>"
```

## Migrating old configs

Older versions used `lookup` inside a variable and `fallback` as a variable option. These are removed.

Move those entries to a `transformer` definition, then add `transformer "name"` to the variable or group.
