# `list:add_transform`

Appends an item and returns the same list, which makes it convenient inside a chain or transformation.

## Overloads

- `list:add_transform(item) -> list`

## Examples

```lua
local values = linq.list(1, 2):add_transform(3)
```

```lua
local updated = linq.list("iron"):add_transform("copper"):add_transform("steel")
```
