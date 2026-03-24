# `enumerable:distinct`

Returns a new enumerable that removes duplicates. You can compare items directly, pick a key to compare by, or supply a custom comparer.

## Overloads

- `enum:distinct()`
- `enum:distinct(comparer)`
- `enum:distinct(function(...) return key end)`
- `enum:distinct(function(...) return key end, comparer)`
- `enum:distinct("selector")`
- `enum:distinct("selector", comparer)`

## Examples

```lua
local result = linq.list(1, 1, 2, 3, 3):distinct():spread()
```

```lua
local unique = linq.list({ id = 1 }, { id = 1 }, { id = 2 })
    :distinct("id")
    :tolist()
```
