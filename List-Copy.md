# `list:copy`

Creates a shallow copy of the list.

## Overloads

- `list:copy() -> list`

## Examples

```lua
local original = linq.list(1, 2, 3)
local clone = original:copy()
```

```lua
local snapshot = linq.list({ name = "iron" }):copy()
```
