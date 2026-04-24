# Editing tabs in 1.21.1
Tab editing has changed significantly since 1.20, now, tab replacements and tab edits occur in the same place.

Here is an example of a JSON file, demonstrating how a creative mode tab can be modified:

```
{
  "minecraft:colored_blocks": {
    "tab_icon": {
      "name": "minecraft:apple",
      "nbt": ""
    },
    "tab_name_key": "test_tab",
    "items_to_add": [
      {
        "index": 0,
        "names": [
          "minecraft:apple",
          "minecraft:bamboo"
        ],
        "nbt":"{customName: 'testing'}"
      },
      {
        "index": 0,
        "names": [
          "minecraft:potion"
        ],
        "nbt": "{potion:'minecraft:swiftness'}"
      },
      {
        "index": 0,
        "match_tags": ["minecraft:planks"]
      },
      {
        "index": 0,
        "match_name": ".*spawn_egg"
      },
      {
        "index": 0,
        "match_tab": "minecraft:ingredients"
      }
    ],
    "items_to_remove": [
      {
        "names": [
          "minecraft:black_wool",
          "minecraft:orange_wool"
        ]
      },
      {
        "match_name": ".*wool"
      }
    ]
  }
}
```