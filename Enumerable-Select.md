# `enumerable:select`

Projects each item into a new shape. For key/value enumerables you can return just a value or return a new key and value pair.

## Overloads

- `enum:select(function(item) return new_value end)`
- `enum:select(function(key, value) return new_value end)`
- `enum:select(function(key, value) return new_key, new_value end)`
- `enum:select("item => ...") or enum:select("k, v => ...")`

## Examples

```lua
local doubled = linq.list(2, 4, 6):select("n => n * 2"):spread()
```

```lua
local renamed = linq.dict({ iron = 4 })
    :select(function(key, value)
        return key .. "-ore", value * 10
    end)
```
