# `enumerable:min`

Returns the smallest item or projected value. You can use a selector and optionally a custom comparison rule.

## Overloads

- `enum:min()`
- `enum:min(function(...) return comparable end)`
- `enum:min("selector")`
- `enum:min(function(...) return comparable end, function(a, b) return a < b end)`
- `enum:min("selector", function(a, b) return a < b end)`
- `enum:min(function(...) return comparable end, "a, b => a < b")`
- `enum:min("selector", "a, b => a < b")`

## Examples

```lua
local smallest = linq.list(4, 12, 7):min()
```

```lua
local cheapest = linq.list({ price = 40 }, { price = 12 }, { price = 25 })
    :min("price")
```
