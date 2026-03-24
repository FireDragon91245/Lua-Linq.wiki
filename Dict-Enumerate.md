# `dict:enumerate`

Wraps a dict as a key/value enumerable.

## Overloads

- `dict:enumerate() -> enumerable`

## Examples

```lua
local enum = linq.dict({ iron = 4, copper = 7 }):enumerate()
```

```lua
local key, value = linq.dict({ iron = 4 }):enumerate():first()
```
