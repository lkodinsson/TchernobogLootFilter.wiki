While most customization options to filters are relatively simple, filter strictness is not. The premise, however, is simple:

As you level up, items of lower value will filter out leaving only the best items visible. Primarily the variable `strictness` is used to filter out items based on their base item and rarity, but it also partially effects dynamic filtering of spell items (books/staves/scrolls) and gold (assuming that these things are allowed to be filtered in this way by your filter profile). This page will not explain the filtering of spell items or gold.

By default, `strictness` only filters normal, magic, and rare items. This behaviour can be toggled by the variable `filterEquipment`. Unique and set items will never be filtered out by strictness in this way.

Assuming that `strictness = 0` we can determine the baseline for how equipment is filtered:

If `Player Level >= Item Level * Rarity Multiplier` then that item will be filtered out.

Each base item's level in this context is its base level requirement (as if it was a white item). Exceptions to this are made for level 1 items so that they don't get filtered out immediately for new characters. That item level then gets increased by a multiplier depending on its rarity, even normal items. Normal items get increased for the same reason that some normal items have their item level inflated in the filter: so that low level characters can still find low level normal items. You can view the exact values for both the base level and the multipliers in [data/data_items.lua](https://github.com/lkodinsson/TchernobogLootFilter/blob/main/data/data_items.lua).

For example:

A falchion has a base level of 5. As a normal item this gets multiplied by 4 to 20. When you become level 20, all normal falchions will be filtered out. Magic falchions will become filtered when you hit level 35 (the multiplier is 7), and rare ones will become filtered when you hit level 50 (the multiplier is 10).

This is all well and good but we still have to introduce filter strictness. Basically, how it works is that if you set `strictness = 100` then that will be just enough to filter all items. It treats your player level as if it was a higher number. Since the highest base level of an item is 42 and the rare multiplier is 10, then at the maximum level of 60 with a strictness of 100, it is as if your player level is treated as being 420.

The formula for determining your level multiplier based on strictness:

`Level Multiplier = 1 + Strictness / 100 * (420 / 60 - 1)`

This means: if `Player Level * Level Multiplier >= Item Level * Rarity Multiplier` then that item will be filtered out.

Due to the immediately non-obvious value of strictness it is recommended to experiment until you find a value you like, or set some kind of benchmark. You can do this by deciding on a character level, an item, and a rarity, determining if those combinations of things make sense, then using that to set strictness.

If you find that the strictness value you set with your benchmark does not provide a consistent experience then you may need to use the variable `scaleToLevel`. The use of which can be explained [here](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Strictness-Scaling-to-Character-Level).