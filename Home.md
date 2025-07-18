Welcome to the MC-UtilsMod wiki!

# Configuration
You will find a `mp-utils-config.toml` with configuration options

# Commands
* `neutron listall` command (op only)
   * Can be used to list all items, entities, blocks etc in your modpack
* `neutron creativetabs` command
   * Used to reload creative tabs, or display creative tab internal names
* `neutron crash` and `neutron overload` (op only)
   * Only visible when configured in the configuration toml file, crashes or overloads the game. (for testing purposes only).

# Modifying Creative mode tabs
Currently, this mod includes More Creative Tabs mod (With a few modifications) The documentation is identical to the original mod and can be found here:
https://morecreative.fdd-docs.com/

## Adding / Removing items in tabs
One feature added in this mod is the ability to add and remove items in creative tabs. Simply create a file named `tab_items.json` (under the `morecreativetabs` directory that the other files go to), and you can specify what items to add or remove in a specific tab like so:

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
          "name": "minecraft:soul_torch",
          "nbt": "{customName: \"Oi Govener!\"}"
        }
      ],
      "items_to_remove": [
        "minecraft:redstone",
        "minecraft:redstone_torch"
      ]
    }
  ]
}
```