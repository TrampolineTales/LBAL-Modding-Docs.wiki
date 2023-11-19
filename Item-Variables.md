# Item Variables

The following is a list of every variable that can be modified with `value_to_change` in an item effect if the `effect_type` isn't `symbols`:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Bool | destroyed | The item is destroyed if this is `true`. |
| Int | value | The number of coins that the item gives each spin. Resets each spin. |
| Int | reroll_value | The number of Reroll Tokens that the item gives each spin. Resets each spin. |
| Int | removal_value | The number of Removal Tokens that the item gives each spin. Resets each spin. |
| Int | essence_value | The number of Essence Tokens that the item gives each spin. Resets each spin. |
| Int | spins_left | Modifying this variable will increase or decrease the total numbers of spins left before rent is due. |
| Int | item_count | The number of copies of the item in the player's inventory. |
| Dictionary | permanent_bonuses | Modifying this variable will add an essence-style permanent bonus to the related symbols. <br>For example, the following will change the permanent multiplier by 5x of all current and future Rabbits this game:<br>`{"value_to_change": "permanent_bonuses", "diff": {"type": "rabbit", "multiplier": 5}}` |
| Multiple | saved_values | Changes the number in the `saved_values` Array in the index position of the `"value_num"` in the effect.<br>For example, the following will decrease the 5th value in the `saved_values` Array by `23`:<br>`{"value_to_change": "saved_values", "value_num": 4, "diff": -23}` |