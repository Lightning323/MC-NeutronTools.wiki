Create a file named `tab_items.json` (under the `neutron` resourcepack directory that the other files go to), and you can specify what items to add or remove in a specific tab


| Key | Description |
| -------- | -------- |
| `hide_old_tab`  | is a property that allows you to decide if an item should be removed from all other tabs |

## Matching items
A match accepts tags, name regex or both. A tag match will only match to an item if all conditions specified in the match are true.

# Example:

```
{
  "tabs": [
    {
      "tab_name": "itemGroup.redstone",
      "items_to_add": [
        {
          "name": "minecraft:grass_block"
        },
        {
          "name": "minecraft:oak_log"
        },
        {
          "name": "minecraft:soul_torch",
          "nbt": "{customName: \"Oi Govener!\"}"
        }
      ],
      "items_to_remove": [
        "minecraft:redstone",
        "minecraft:redstone_torch"
      ],
      "matches_to_add": [
        {
          "name_regex": "minecraft:.*soul.*"
        },
        {
          "hide_old_tab": true,
          "name_regex": ".*red.*",
        },
        {
          "hide_old_tab": true,
          "tags": [
            "minecraft:logs"
          ]
        }
      ],
      "matches_to_remove": [
        {
          "name_regex": "minecraft:redstone*"
        }
      ]
    }
  ]
}
```