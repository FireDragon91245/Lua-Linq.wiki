# `enumerable:spread`

Unpacks an enumerable into multiple return values. For key/value data you can choose keys only, values only, or an interwoven key/value sequence.

## Overloads

- `enum:spread()`
- `enum:spread("Keys")`
- `enum:spread("Values")`
- `enum:spread("Interwoven")`

## Examples

```lua
local a, b, c = linq.list(10, 20, 30):spread()
```

```lua
local k1, v1, k2, v2 = linq.dict({ iron = 4, copper = 7 }):spread("Interwoven")
```
