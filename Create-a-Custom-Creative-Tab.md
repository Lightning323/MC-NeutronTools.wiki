
Creating or configuring a custom tab, is done through JSON through a Resource pack.

> [!NOTE]
> You can now reload edited tabs by running the `/neutron reloadTabs` command.

> [!NOTE]
> To reload Language files, you need to use the standard `F3 + T` key combo

> [!NOTE]
> You can define multiple tabs inside a single pack. You do not need to create a pack for each one


***

### Getting Started
The first thing you want to do is, create a new, empty resource pack. To save you some time, you can also download the SKELETON packs below with all the base files already created.

#### Downloads:
[1.19.3+](https://github.com/Lightning323/MC-NeutronTools/blob/main/wiki/skeleton_pack_1.19.zip)

Inside your resource pack, you will need the following folder layout:

```
|-- Pack Folder
    |-- assets
        |-- minecraft
            |-- lang
                |-- en_us.json
            |-- neutron
                |-- new_tabs
                    |-- my_tab.json
    |-- pack.mcmeta
``` 

> [!NOTE]
> When using the SKELETON PACK, these files/folders will already be created for you

---

### Creating your first tab
To create a new creative tab, create a file inside the `neutron/new_tabs` directory. You can call this `whateveryouwant.json`. This file will tell the mod how to configure the creative tab.

You will also need a lang file inside the `lang` folder. For this example, we will use `en_us.json` which is the english version of the tab names.

Below is a sample config file, with an explanation at the bottom:

```json
{
  "tab_enabled": true,
  "tab_name": "test_tab",
  "tab_stack": { "name": "minecraft:light", "nbt": "{BlockStateTag: {level:\"4\"}}"},
  "tab_items": [
    {
      "name": "minecraft:light",
      "hide_old_tab": true,
      "nbt": "{BlockStateTag: {level:\"10\"}}"
    },
    {
      "name": "minecraft:torch",
      "hide_old_tab": true
    },
    {
      "name": "minecraft:soul_torch",
      "nbt": "{customName: \"Oi Govener!\"}"
    },
    {
      "name": "minecraft:candle"
    }
  ],
  "matches_to_add": [
    {
      "hide_old_tab": true,
      "tags": [
        "minecraft:logs"
      ]
    }
  ]
}


```

Explanation:
| Item / Variable        | Purpose                                                                                                                                                             |
|------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **"tab_enabled"** | Boolean determining if this custom tab should be loaded by the mod.                                                                                                 |
| **"tab_name"** | The translation key for the `lang` file. Example: `lighting_tab`. Automatically prefixed to become `neutron.lighting_tab`.                                          |
| **"tab_stack"** | The registry name and optional NBT of the item to use as the tab icon.                                                                                              |
| **"tab_items"** | A list containing references to all specific items to be included in the tab.                                                                                      |
| **"name"** | The registry name of the item (format `modid:itemname`). Can be found in-game using **F3 + H** or looking at an item with **F3** active.                            |
| **"hide_old_tab"** | *(Optional)* When enabled, the item is removed from its original tab and only shown in the custom tab.                                                              |
| **"nbt"** | *(Optional)* Allows you to set specific NBT values (like custom names or enchantments) on an item inside the tab.                                                   |
| **"matches_to_add"** | *(Optional)* Allows adding many items at once by matching against **Regex** patterns or **Tags**.                                                                   |

> [!WARNING]
> "tab_enabled", "tab_name", "tab_stack" and "tab_items" must always be present, or the file will not load


---

### Changing the name of an item
You can  override the name of an item in a custom tag. To do this, add the following to your NBT tag:

```
customName: \"Your Custom Name Here\"
```