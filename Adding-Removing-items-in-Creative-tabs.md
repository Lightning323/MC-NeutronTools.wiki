Create a file named `tab_items.json` (under the `neutron` resourcepack directory that the other files go to), and you can specify what items to add or remove in a specific tab


| Key | Description |
| -------- | -------- |
| `hide_old_tab`  | is a property that allows you to decide if an item should be removed from all other tabs |
| `name`  | specify the name of the item |
| `nbt`  | NBT data for the item |
| `match_name`  | Match against all items with regex (Makes this entry a match) |
| `match_tags`  | Match against all tags (Makes this entry a match) (When used together, match_name and match_tags are matched only if all matches intersect) |
| `match_tab`  | Match against all items in a creative tab (Makes this entry a match) |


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