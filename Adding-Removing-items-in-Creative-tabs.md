Create a file named `tab_items.json` (under the `neutron` resourcepack directory that the other files go to), and you can specify what items to add or remove in a specific tab like so:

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