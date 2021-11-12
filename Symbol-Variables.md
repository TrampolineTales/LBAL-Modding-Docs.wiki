# Symbol Variables

The following is a list of every variable that can be modified with `value_to_change` in a symbol effect:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| String | destroyed | The symbol is destroyed if this is `true` (and the symbol is not indestructible). |
| String | removed | The symbol is removed (not destroyed) if this is `true`. |
| String | type | Changing this value will change what type the symbol is. |
| String | value_bonus | Changing this value will add to the symbol's additive bonus value this spin. |
| String | value_multiplier | Changing this value will add to the symbol's multiplicative bonus value this spin. |
| String | permanent_bonus | Changing this value will make the symbol permanently give extra coins additively. |
| String | permanent_multiplier | Changing this value will make the symbol permanently give extra coins multiplicatively. |
| String | saved_value | Changing this value won't do anything unless there is an effect that uses `saved_value`. Some existing symbols already use this variable for their effects. |
| String | indestructible | The symbol cannot be destroyed if this is `true`. |