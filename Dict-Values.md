# `dict:values`

Returns an enumerable that yields only values.

## Overloads

- `dict:values() -> enumerable`

## Examples

```lua
local values = linq.dict({ iron = 4, copper = 7 }):values():spread()
```

```lua
local biggest = linq.dict({ iron = 4, copper = 7 }):values():max()
```
