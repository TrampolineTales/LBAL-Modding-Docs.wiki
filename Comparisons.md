# Comparisons

Comparisons are used to determine if an effect will trigger or not.

If every comparison returns `true` (or if there are no comparisons in the Array) the effect will trigger.

### Comparison Variables:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Multiple | a | Will return a value at runtime and be compared to `b` to see if the comparison is `true`. |
| Multiple | b | Will return a value at runtime and be compared to `a` to see if the comparison is `true`. |
| String | currency | If `a` is `"value"`, `"value_bonus"`, or `"value_multiplier"` then `a` returns the currency value of the specified currency.<br>Accepted Varaibles: `"reroll_token"`/`"removal_token"`/`"essence_token"` |
| Bool | not_prev | If `true`, the symbol will only take its current variables into account. In other words, this effect will not apply retroactively. Is `false` by default. |
| Bool | less_than | If `true`, the comparison will be considered `true` if `a` is less than `b`. |
| Bool | less_than_eq | If `true`, the comparison will be considered `true` if `a` is less than or equal to `b`. |
| Bool | greater_than | If `true`, the comparison will be considered `true` if `a` is greater than `b`. |
| Bool | greater_than_eq | If `true`, the comparison will be considered `true` if `a` is greater than or equal to `b`. |
| Bool | target_self | If `true`, the `"a"` variable will check for replacement variables on the originating symbol/item. Useful if the effect containing this Dictionary is applied to a symbol/item other than the originating one. |
| Int | value_num | Used when the `"a"` variable is `"saved_values"` to determine the specific instance to compare in the `saved_values` Array. |

Examples:

* `{"a": "destroyed", "b": true}` - `true` if the symbol/item is destroyed
* `{"a": "times_displayed", "b": 5, "greater_than": true}` - `true` if the symbol has appeared more than 5 times

## `"a"` variables

The following are variables that can be referenced in a comparison under the `"a"` field:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Dictionary | counted_symbols | Returns the total number of displayed symbols (of the specified type) at runtime.<br>Example: `{"a": {"counted_symbols": "coin"}, "b": 5, "greater_than": true}`<br>This comparison will be considered `true` if there are at least 5 displayed Coin symbols.<br>Symbols with the group `"eachother"` will have their `counted_symbols` value reduced by 1 (but will not be less than 0). |
| Bool | void_check | Returns `true` if a symbol is ever adjacent to 0 Empty symbols. Cannot be used on Items. |
| Bool | destroyed | Returns `true` if a symbol was destroyed this spin. |
| Bool | removed | Returns `true` if a symbol was removed this spin. |
| String | type | Returns the `type` that the symbol or item is. |
| String | groups | Returns the groups that the symbol or item belongs to. The comparison will be `true` if `b` is any of the groups. |
| String | rarity | Returns the `rarity` that the symbol or item is. |
| Int | value | Returns the base value of the symbol/item. |
| Int | value_bonus | Returns the additive bonus value of the symbol. Cannot be used on Items. |
| Float | value_multiplier | Returns the multiplicative bonus value of the symbol. Cannot be used on Items. |
| Int | permanent_bonus | Returns the permanent additive bonus value of the symbol. Cannot be used on Items. |
| Float | permanent_multiplier | Returns the permanent multiplicative bonus value of the symbol. Cannot be used on Items. |
| Int | coins_earned | Returns the total number of coins a symbol has earned. Cannot be used on Items. |
| Int | times_coins_given | Returns the total number of a symbol has given 1 coin or more. Cannot be used on Items. |
| Int | times_displayed | Returns the total number of times a symbol has been displayed. Cannot be used on Items. |
| Int | saved_value | A value that can be increased/decreased with other effects.<br>For example, Light Bulb uses this value to keep track of the number of times its given out a multiplier (with an effect not shown here).<br>It checks to destroy itself with the following comparison:<br>`					{"a": "saved_value", "b": 5, "greater_than_eq": true}`|
| Bool | indestructible | Returns whether or not the symbol is indestructible. Cannot be used on Items. |
| Int | grid_position_x | Returns the x position of the symbol, starts counting at 0. Cannot be used on Items. |
| Int | grid_position_y | Returns the y position of the symbol, starts counting at 0. Cannot be used on Items. |
| Int | hotfix_num | Returns the total number of hotfixes the game has received since the last Content Patch. |
| Int | multiple_of | Checks if the end-of-spin coins gained is a multiple of `b`. If so, the comparison returns `true`. |
| Multiple | saved_values | Returns the number in the `saved_values` Array in the index position of `"value_num"`.<br>For example, the following will be `true` if the 3rd value in the `saved_values` Array is equal to `7`:<br>`{"a": "saved_values", "b": 7, "value_num": 2}` |
| Int | sprite_after_anim | Returns the sprite index of a symbol after it is done animating. Will always be `0` on symbols without additional sprites. Cannot be used on Items.<br>For example, since the `d5` symbol has 5 additional sprites (one for each possible roll), the following comparison would be `true` if a `d5` rolls a `2`:<br>`[{"a": "type", "b": "d5"}, {"a": "sprite_after_anim", "b": 2}]` |