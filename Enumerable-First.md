# `enumerable:first`

Returns the first item in the sequence, or the first projected value when you pass a selector.

## Overloads

- `enum:first()`
- `enum:first(function(...) return projected end)`
- `enum:first("selector")`

## Examples

```lua
local first = linq.list(4, 12, 7):first()
```

```lua
local name = linq.list({ name = "iron" }, { name = "copper" }):first("name")
```
