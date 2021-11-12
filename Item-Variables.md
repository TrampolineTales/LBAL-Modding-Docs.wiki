# Item Variables

The following is a list of every variable that can be modified with `value_to_change` in a symbol effect:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| String | destroyed | The item is destroyed if this is `true`. |
| String | value | The number of coins that the item gives each spin. Resets each spin. |
| String | reroll_value | The number of Reroll Tokens that the item gives each spin. Resets each spin. |
| String | removal_value | The number of Removal Tokens that the item gives each spin. Resets each spin. |
| String | essence_value | The number of Essence Tokens that the item gives each spin. Resets each spin. |
| String | permanent_multiplier | Changing this value will make the symbol permanently give extra coins multiplicatively. |
| String | saved_value | Changing this value won't do anything unless there is an effect that uses `saved_value`. Some existing symbols already use this variable for their effects. |
| String | indestructible | The symbol cannot be destroyed if this is `true`. |