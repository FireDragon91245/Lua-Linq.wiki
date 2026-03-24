# `enumerable:last`

Returns the last item in the sequence, or the last projected value when you pass a selector.

## Overloads

- `enum:last()`
- `enum:last(function(...) return projected end)`
- `enum:last("selector")`

## Examples

```lua
local last = linq.list(4, 12, 7):last()
```

```lua
local score = linq.list({ score = 4 }, { score = 12 }):last("score")
```
