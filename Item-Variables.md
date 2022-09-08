# Item Variables

The following is a list of every variable that can be modified with `value_to_change` in an item effect:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Bool | destroyed | The item is destroyed if this is `true`. |
| Int | value | The number of coins that the item gives each spin. Resets each spin. |
| Int | reroll_value | The number of Reroll Tokens that the item gives each spin. Resets each spin. |
| Int | removal_value | The number of Removal Tokens that the item gives each spin. Resets each spin. |
| Int | essence_value | The number of Essence Tokens that the item gives each spin. Resets each spin. |
| Float | permanent_multiplier | Changing this value will make the symbol permanently give extra coins multiplicatively. |
| Int/Float | saved_value | Changing this value won't do anything unless there is an effect that uses `saved_value`. Some existing symbols already use this variable for their effects. |
| Bool | indestructible | The symbol cannot be destroyed if this is `true`. |
| Int | spins_left | Modifying this variable will increase or decrease the total numbers of spins left before rent is due. |
| Multiple | saved_values | Changes the number in the `saved_values` Array in the index position of the `"value_num"` in the effect.<br>For example, the following will decrease the 5th value in the `saved_values` Array by `23`:<br>`{"value_to_change": "saved_values", "value_num": 4, "diff": -23}` |