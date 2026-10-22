# Nexo

[Nexo](https://nexomc.com)

Place a config like this in your items folder, for example `items/flame_sword.yml`:

```yml
flame_sword:
  material: NETHERITE_SWORD
  itemname: Flame Sword
  Mechanics:
    lte:
      # Which LTE template builds this item's lore.
      template: vanilla_extended
      # One entry per variable the template reads.
      variables:
        rarity: legendary
        item_level: '1'
      # One entry per group the template reads.
      groups:
        tags:
        - fire
        - unique
        description:
        - <gold>A blade forged in the depths
        - <gold>of the nether, still smoldering.
```

## How it maps to LTE

The `lte:` block contains the same data you would normally set with `/lte`:

| LTE concept | Command equivalent                      | `lte:` block |
|-------------|-----------------------------------------|--------------|
| Template    | `/lte set template vanilla_extended`    | `template`   |
| Variable    | `/lte set variable rarity legendary`    | `variables`  |
| Group       | `/lte group set tags fire unique`       | `groups`     |

Variable values must match the transformer entries. For example, `rarity: legendary` matches `entry "legendary"` in the `rarity_lookup` transformer.

## Using your own template

`vanilla_extended` is only a starter template. You can use any template from your [template config](User-Guide-Templates).

The variables and groups under `lte:` must match the `var` and `group` nodes in that template. See [Variables](User-Guide-Variables) and [Groups](User-Guide-Groups) for how to define them.
