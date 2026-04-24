# Editing items in a creative tab
Create a file named `tab_items.json` or create a file under `neutron/tab_items/` if you want to specify more than one file.

## Addition / removal entries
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

## Example:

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



This feature allows you to replace an existing Creative Tab, with your own custom one. This is an alternative to disabling a tab.

# Replacing a creative tab
* To get started, run `/neutron nameMode translation_key` or `/neutron nameMode resource_location` to display the internal names of the tabs.
* Open your inventory, and click the tab you wish to replace.
* You can see the internal name of the tab, we can use it to replace it with our new tab


Now, inside your resource pack, create a new tab named `neutron/yourTab.json`. 

---

### Example layout of a replaced Tab

In this example, we replace the `Building Blocks` tab, with a custom one.

```json
{
  "tab_enabled": true,
  "tab_name": "building_new",
  "replace_tab": "minecraft:building_blocks",
  "tab_stack": { "name": "minecraft:torch" },
  "tab_items": [
    {
      "name": "minecraft:soul_torch",
      "nbt": "{customName: \"Oi Govener!\"}"
    }
  ]
}
```

Now, you will notice this layout is almost exactly the same as the layout for Custom Tabs.

But look closely, the important thing here is this: `"replace": true`

This setting, replaces the `Building Blocks` tab with the content of this one. If this setting is not present, or set to false, it will be loaded as a normal Custom Tab

---

### Example layout of a Replaced Tab, With Existing and Custom Items
In this example, we replace the `Building Blocks` tab, with a custom one, while still keeping the old items, and adding some of our own.
> [!NOTE]
> The "Existing" entry also supports index. We can specify the index to tell neutron where to put the existing items in the tab.

```json
{
  "tab_enabled": true,
  "tab_name": "building_new",
  "replace_tab": "minecraft:building_blocks",
  "tab_stack": { "name": "minecraft:torch" },
  "tab_items": [
    {
      "name": "minecraft:soul_torch",
      "nbt": "{customName: \"Oi Govener!\"}"
    },
    {
      "name": "existing"
    }
  ],
  "items_to_remove": [
    {
      "name": "minecraft:torch"
    },
  ]
}
```

Again, this file looks very similar to the previous example.

The catch here, is the addition of this:

```json
{
  "name": "existing"
}
```

This entry, is a custom entry that tells the mod, that it should add back all the items of the original tab, along with the custom items


> [!WARNING]
> Please note that the following tabs cannot be replaced:

* Survival Inventory
* Search
