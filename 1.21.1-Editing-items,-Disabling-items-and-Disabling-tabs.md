
# Disabling items
We can create a disabled_items.json to blacklist an item. For example, if we wanted to blacklist all bamboo from the creative tabs, we could do it as follows: 
```json
{
  "items": [
    "minecraft:bamboo",
    "minecraft:bamboo_block",
    "minecraft:bamboo_button",
    "minecraft:bamboo_chest_raft",
    "minecraft:bamboo_door",
    "minecraft:bamboo_fence",
    "minecraft:bamboo_fence_gate",
    "minecraft:bamboo_hanging_sign",
    "minecraft:bamboo_mosaic",
    "minecraft:bamboo_mosaic_slab",
    "minecraft:bamboo_mosaic_stairs",
    "minecraft:bamboo_planks",
    "minecraft:bamboo_pressure_plate",
    "minecraft:bamboo_raft",
    "minecraft:bamboo_sign",
    "minecraft:bamboo_slab",
    "minecraft:bamboo_stairs",
    "minecraft:bamboo_trapdoor",
    "minecraft:stripped_bamboo_block"
  ]
}
```

> [!NOTE]
> By default, the config is set to disable all items marked in the JEI blacklist as hidden from creative tabs as well, You can disable this in the configs.

# Unbreakable items
The JSON format is the same, put all item ids into `unbreakable_items.json`

# Reloading
Using `/reload` will reload
* disabled items
* unbreakable items




# Disabling a creative tab
To disable a tab, create a file named `disabled_tabs.json` inside your resource pack.

This file needs to be in the same location as the files used to define custom tabs.

An example of a disabled tab file would look like this:

```json
{
  "disabled_tabs": ["itemGroup.redstone", "itemGroup.spawnEggs"]
}
```

The file in this example, disables the "Brewing" and "Decoration" tabs.

This will completely remove the tab from the inventory, and all other tabs will be re-ordered to fill the empty slots.

Items from disabled tabs still show up in the Search Tab.

> [!WARNING]
> The only tab that cannot be disabled for safety reasons, is the "Survival Inventory" tab and Custom Creative Tabs.

***

## Finding the name of tabs

Finding the name of the tab you wish to disable is simple.

While in the game, execute the command `/neutron creativetabs showTabNames true`. When opening your creative inventory, you will see the tiles of the tab changed. This is the value you put inside the disabled tabs file.

To enable the normal titles again, simply do `/neutron creativetabs showTabNames false`.