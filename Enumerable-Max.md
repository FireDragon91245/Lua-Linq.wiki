# `enumerable:max`

Returns the biggest item or projected value. You can use a selector and optionally a custom comparison rule.

## Overloads

- `enum:max()`
- `enum:max(function(...) return comparable end)`
- `enum:max("selector")`
- `enum:max(function(...) return comparable end, function(a, b) return a > b end)`
- `enum:max("selector", function(a, b) return a > b end)`
- `enum:max(function(...) return comparable end, "a, b => a > b")`
- `enum:max("selector", "a, b => a > b")`

## Examples

```lua
local biggest = linq.list(4, 12, 7):max()
```

```lua
local winner = linq.list({ score = 4 }, { score = 12 }, { score = 7 })
    :max("score")
```
