| Variable Name     | Type    | Description                                                                         |
|-------------------|---------|-------------------------------------------------------------------------------------|
| [strictness](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Filter-Strictness) | Number | Degree of overall filter strictness, ranges from 0 to 100 |
| [goldStrict](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Gold-Filtering) | Number | Degree of filter strictness on gold, ranges from 0 to 100 |
| bookStrict        | Number  | Degree of filter strictness on books, ranges from 0 to 100                          |
| scrollStrict      | Number  | Degree of filter strictness on scrolls, ranges from 0 to 100                        |
| fixedLevel        | Number  | Forced character level, ranges from 0 to 60 (overrides automatic level scaling)     |
| [scaleToLevel](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Strictness-Scaling-to-Character-Level) | Boolean/String | Determines if strictness increases as you level instead of being fixed |
| [goldLimit](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Gold-Filtering) | Number | Lowest visible size of gold piles (overrides automatic scaling if set to any value) |
| showNormal        | Boolean | Are normal items are allowed to be visible (does not force them to be visible)      |
| showMagic         | Boolean | Are magic items are allowed to be visible (does not force them to be visible)       |
| showRare          | Boolean | Are rare items are allowed to be visible (does not force them to be visible)        |
| hideNormal        | Boolean | Are normal items hidden (can still be made forcibly visible)                        |
| hideMagic         | Boolean | Are magic items hidden (can still be made forcibly visible)                         |
| hideRare          | Boolean | Are rare items hidden (can still be made forcibly visible)                          |
| filterEquipment   | Boolean | Is equipment filtered by level/strictness                                           |
| filterGold        | Boolean | Is gold filtered by level/strictness                                                |
| filterBooks       | Boolean | Are books filtered by level/strictness                                              |
| filterScrolls     | Boolean | Are scrolls filtered by level/strictness                                            |
| trapWarning       | Boolean | Traps will show up as "! TRAPPED !" to be more obvious                              |
| alwaysHide        | Table   | List of items to always hide                                                        |
| alwaysHideType    | Table   | List of item types to always hide                                                   |
| alwaysHideUnique  | Table   | List of unique items to always hide                                                 |
| alwaysHideSet     | Table   | List of set items to always hide                                                    |
| alwaysShowNormal  | Boolean | Are normal items always visible (priority over hide)                                |
| alwaysShowMagic   | Boolean | Are magic items always visible (priority over hide)                                 |
| alwaysShowRare    | Boolean | Are rare items always visible (priority over hide)                                  |
| alwaysShow        | Table   | List of items to always show (priority over hide)                                   |
| alwaysShowType    | Table   | List of item types to always show (priority over hide)                              |
| alwaysShowUnique  | Table   | List of unique items to always show (priority over hide)                            |
| alwaysShowSet     | Table   | List of set items to always show (priority over hide)                               |
| highValue         | Table   | List of items to always show, and recolor purple (highest priority)                 |
| highValueJewelry  | Boolean | Always show unique jewelry, and recolors them purple (highest priority)             |
| highValueUnique   | Table   | List of unique items to always show, and recolor purple (highest priority)          |
| highValueSet      | Table   | List of set items to always show, and recolor purple (highest priority)             |
| typeFilterUniques | Boolean | Whether or not type filtering effects unique/set items                              |
| renameItemList    | Table   | List of items to rename, and what to                                                |
| renameSubList     | Table   | List of parts of item names, and what to change them to                             |
| recolorEquipment  | Boolean | Low level normal equipment is recolored grey (overridden by recolorItemList)        |
| recolorPotions    | Boolean | Potions will be recolored for clarity and value (overridden by recolorItemList)     |
| recolorBooks      | Boolean | Books will be recolored for clarity and value (overridden by recolorItemList)       |
| recolorScrolls    | Boolean | Scrolls will be recolored for clarity and value (overridden by recolorItemList)     |
| recolorShrines    | Boolean | Shrines will be recolored for clarity and value (overridden by recolorItemList)     |
| recolorItemList   | Table   | List of items to recolor, and what to                                               |