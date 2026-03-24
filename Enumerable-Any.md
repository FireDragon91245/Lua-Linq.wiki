# `enumerable:any`

Checks whether the enumerable has at least one item, or at least one item matching a predicate.

## Overloads

- `enum:any()`
- `enum:any(function(...) return true_or_false end)`
- `enum:any("item => ...") or enum:any("k, v => ...")`

## Examples

```lua
local has_items = linq.list(1, 2, 3):any()
```

```lua
local has_large_stack = linq.list({ count = 10 }, { count = 250 })
    :any("item => item.count >= 200")
```
