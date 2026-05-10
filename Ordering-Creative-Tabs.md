To do this, you need to create a file named `ordered_tabs.json`.

### Example Layout
You can use language keys or resource IDs to identify the tabs
```json
{
  "ordered_tabs": ["redstone", "combat", "minecraft:ingredients", "neutron.test_tab", "itemGroup.foodAndDrink",  "existing"]
}
```

As with all the other features of this mod, you need to use the Tab Name, as shown when `showTabNames` are enabled.

> [!WARNING]
> When the name of a tab is missing from the `tabs` list, it will be hidden from the inventory.

> [!NOTE]
> Now, you obviously don't want to specify EACH AND EVERY single tab, especially in big modpacks. so you can use "Existing" to specify all other tabs



So, to add in all other, non-disabled tabs, without ordering them, add an entry named `existing` to the `tabs` list.