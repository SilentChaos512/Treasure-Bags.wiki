Bag types are treasure bag variants. They are defined by JSON files. You can any number of bag types across any number of data packs. This defines the properties of the bag, but does not allow you to set a way to obtain the bag. For that, you must use loot tables.

Bag type files should be placed in `data/*/treasurebags/bag_types`, where `*` is your data pack's namespace. No further action is needed to register bag types, just make sure they are in the right folder. You also do _not_ need to restart you game for this. You can either reload your world, or just use the `/reload` command.

> If you are not familiar with creating data packs, read about them [here](https://minecraft.gamepedia.com/Data_pack).

# JSON Format

* `displayName` - The name of the item
* `lootTable` - The loot table the bag uses
* `bagColor` - The main color of the bag (see color notes)
* `bagOverlayColor` - The color of the design on the bag (see color notes)

## Colors

The color properties can be hex codes or CSS color names. For hex codes, the "#" symbol is optional. For [CSS color names](https://www.w3schools.com/cssref/css_colors.asp), use only letters, no spaces, case-insensitive (example: "aliceblue"). **This behavior is universal across all my mods** (1.13.2+).

## An Example

...is worth a thousand words.

```json
{
    "displayName": "My Treasure Bag",
    "lootTable": "my_data_pack:my_loot_table",
    "bagColor": "#FFFFFF",
    "bagOverlayColor": "#FFFFFF"
}
```