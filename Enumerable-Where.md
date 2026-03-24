# `enumerable:where`

Filters items and returns only the entries that match. It supports direct predicates, string expressions, pattern tables, and selector/value comparisons.

## Overloads

- `enum:where(function(...) return true_or_false end)`
- `enum:where("item => ...") or enum:where("k, v => ...")`
- `enum:where({ pattern = value })`
- `enum:where({ pattern = value }, comparer)`
- `enum:where(function(...) return selected_value end, value)`
- `enum:where(function(...) return selected_value end, value, comparer)`
- `enum:where("selector", value)`
- `enum:where("selector", value, comparer)`

## Examples

```lua
local evens = linq.list(1, 2, 3, 4):where("n => n % 2 == 0"):spread()
```

```lua
local heavy = linq.list({ name = "iron", count = 4 }, { name = "copper", count = 12 })
    :where("count", 12)
    :first()
```
