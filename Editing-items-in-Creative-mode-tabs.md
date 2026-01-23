Create a file named `tab_items.json` or create a file under `neutron/tab_items/` if you want to specify more than one file.

# Addition / removal entries
| Key | Description |
| -------- | -------- |
| `hide_old_tab`  | is a property that allows you to decide if an item should be removed from all other tabs |
| `name`  | specify the name of the item |
| `names`  | specify the names of multiple items (String list instead of string). Useful for adding items in bulk |
| `nbt`  | NBT data for the item |
| `match_name`  | Match against all items with regex (Makes this entry a match) |
| `match_tags`  | Match against all tags (Makes this entry a match) (When used together, match_name and match_tags are matched only if all matches intersect) |
| `match_tab`  | Match all items in a creative tab (takes its original state before modifications) |
| `index`  | The position of the new items, (If index is negative, the items will be placed relative to the end of the tab contents) |

# Example:

```json
{
  "tabs": [
    {
      "tab_name": "itemGroup.redstone",
      "items_to_add": [
        {
          "name": "minecraft:diamond_pickaxe",
          "hide_old_tab": true
        },
        {
          "name": "minecraft:soul_torch",
          "nbt": "{customName: \"Oi Govener!\"}"
        },
        {
          "name": "minecraft:torch"
        },
        {
          "match_tab": "minecraft:combat"
        },
        {
          "match_name": "minecraft:.*soul.*"
        },
        {
          "hide_old_tab": true,
          "match_name": ".*red.*",
          "match_tags": [
            "minecraft:wool"
          ]
        },
        {
          "hide_old_tab": true,
          "match_name": ".*m.*",
          "match_tags": [
            "minecraft:logs"
          ]
        }
      ],
      "items_to_remove": [
        {
          "name": "minecraft:redstone"
        },
        {
          "match_name": "minecraft:redstone.*"
        }
      ]
    }
  ]
}
```