# Comparison Variables

The following is a list of every variable that can used in an effect comparison:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Multiple | a | Will be replaced with a value at runtime and compared to `b` to see if the comparison is `true`. |
| Multiple | b | Will be replaced with a value at runtime and compared to `a` to see if the comparison is `true`. |

Examples:

* `{"a": "destroyed", "b": true}` - `true` if the symbol/item is destroyed
* `{"a": "times_displayed", "b": 5, "greater_than": true}` - `true` if the symbol has appeared more than 5 times

## `"a"` variables

The following are variables that can be referenced in a comparison under the `"a"` field:

| Type | Variable | Notes |
| ----------- | ----------- | ----------- |
| Dictionary | counted_symbols | Becomes equal to the total number of displayed symbols (of the specified type) at runtime.<br>Example: `{"a": {"counted_symbols": "coin"}, "b": 5, "greater_than": true}`<br>This comparison will be considered `true` if there are at least 5 displayed Coin symbols. |
| String | void_check | Becomes true if a symbol is ever adjacent to 0 Empty symbols. Cannot be used on Items. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |
| String | spins_left | Becomes the total number of spins left before rent is due. |