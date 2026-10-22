# Variables

A variable is one value read from an item. For example, `rarity` or `item_level`.

```kdl
variable "rarity" {
    source "pdc" key="rarity" type="string" default="common"
    transformer "rarity_lookup"
}
```

This reads the `rarity` value from the item PDC. If the item has no value, it uses `common`. The transformer then turns the value into display fields like `color` and `label`. See [Transformers](User-Guide-Transformers).

## Source

Every variable needs one `source`.

### PDC source

`source "pdc"` reads a value from the item PDC (Persistent Data Container).

```kdl
variable "item_level" {
    source "pdc" key="item_level" type="int" default=1
}
```

| Option    | Required | Description                                      |
|-----------|----------|--------------------------------------------------|
| `key`     | yes      | The PDC key to read.                             |
| `type`    | yes      | The type of the stored value.                    |
| `default` | no       | Used when the item does not have the PDC value.  |

Supported types:

| Type      | Also accepts        | Example value |
|-----------|---------------------|---------------|
| `string`  |                     | `"common"`    |
| `int`     | `integer`           | `1`           |
| `double`  | `float`             | `1.5`         |
| `boolean` | `bool`              | `true`        |

Use the same type that was used to store the value. The `default` value must also match the type.

### Computed source

`source "computed"` calls a function that a developer registered in code.

```kdl
variable "owner_name" {
    source "computed" fn="owner_name" default="<gray>Unbound"
}
```

| Option    | Required | Description                                      |
|-----------|----------|--------------------------------------------------|
| `fn`      | yes      | The name of the registered function.             |
| `default` | no       | Used when the function returns no value.         |

Most server admins only need the PDC source.

## Transformer

A variable can use a transformer to turn its raw value into display fields:

```kdl
variable "rarity" {
    source "pdc" key="rarity" type="string" default="common"
    transformer "rarity_lookup"
}
```

The transformer can provide `<color>`, `<icon>`, and `<label>`. Read more on the [Transformers](User-Guide-Transformers) page.

## Using a variable in a template

A template shows a variable with `var`:

```kdl
var "rarity" display="<color><label>"
var "item_level" prefix="<gray>Item Level: "
```

If a variable uses a transformer, `display` is required. Without it, the plugin cannot show the transformed fields.

`prefix` and `suffix` add extra text around the value. They are set where the variable is used, not in the variable definition.

## Migrating old configs

Older versions used `lookup` and `fallback` inside a variable. These options are removed.

Move the old `lookup` entries to a `transformer`, then add `transformer "name"` to the variable. See [Transformers](User-Guide-Transformers) for an example.
