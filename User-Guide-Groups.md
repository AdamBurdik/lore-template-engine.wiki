# Groups

A group is a list of values read from an item.

There are two kinds:

- **Builtin**: the plugin reads the values directly from the item (for example enchantments or attributes).
- **PDC**: the values are stored in the item PDC (for example tags or description lines).

A group definition only describes where the data comes from. The template decides how it looks.

## Builtin groups

```kdl
group "enchantments" {
    builtin "enchantments"
// exposes: <ench_name>, <ench_level>, <ench_level_roman>
}

group "attributes" {
    builtin "attributes"
// exposes: <attr_name>, <attr_value>, <attr_slot>, <attr_color>
}
```

Attribute groups can be filtered by equipment slot. This is useful for a vanilla-style tooltip:

```kdl
group "attributes-main-hand" {
    builtin "attributes" slot="main-hand"
}

group "attributes-off-hand" {
    builtin "attributes" slot="off-hand"
}

group "attributes-any" {
    builtin "attributes" slot="any"
}

group "attributes-head" {
    builtin "attributes" slot="head"
}

group "attributes-chest" {
    builtin "attributes" slot="chest"
}

group "attributes-legs" {
    builtin "attributes" slot="legs"
}

group "attributes-feet" {
    builtin "attributes" slot="feet"
}
```

## PDC groups

`source "pdc"` reads a list from the item PDC.

```kdl
group "tags" {
    source "pdc" key="tags" type="string_list"
    value-name "tag"
// exposes: <tag>
}

group "description" {
    source "pdc" key="description" type="string_list"
    value-name "line"
// exposes: <line>
}
```

`value-name` sets the placeholder name used in a template `each` string. For `tags`, that is `<tag>`.

## Group transformers

A group can also use a transformer.

For a PDC group, the transformer looks up each stored value. You do not need a `key`:

```kdl
group "gem_sockets" {
    source "pdc" key="gem_sockets" type="string_list"
    value-name "gem_socket"
    transformer "gem_lookup"
// exposes: <gem_socket>, <color>, <icon>, <label>
}
```

For a builtin group, you must add `key` to tell the transformer which field to use:

```kdl
group "styled_enchantments" {
    builtin "enchantments"
    transformer "ench_style" key="ench_id"
// exposes: <color>, <icon>, <ench_name>, <ench_level>, <ench_level_roman>
}
```

The key must be a text field from the builtin group:

- `enchantments`: `ench_id`, `ench_level`, `ench_level_roman`
- `attributes`: `attr_value`, `attr_slot`, `attr_color`

A transformer can provide `<color>`, `<icon>`, and `<label>`. Read more on the [Transformers](User-Guide-Transformers) page.

If no entry matches, the transformer uses its `fallback`. If there is no fallback, a PDC group element is skipped.

## Using a group in a template

```kdl
group "enchantments" each="<gray><ench_name> <ench_level_roman>" empty="skip"
```

| Option   | Description                                                                                     |
|----------|-------------------------------------------------------------------------------------------------|
| `each`   | Format string rendered once for each value. It can use group placeholders and MiniMessage tags. |
| `empty`  | What to do when the group has no values. Currently: `skip`.                                     |
| `joiner` | Optional separator, used with `inline`.                                                         |
| `inline` | If `true`, all values are joined into one lore line instead of one line per value.              |
