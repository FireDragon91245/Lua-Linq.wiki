# `enumerable:tolist`

Materializes the current enumerable into a `list`.

## Overloads

```lua
enumerable<T>:tolist(): list<T>
```

## Examples

```lua
local values = linq.list(1, 2, 3):where("n => n >= 2"):tolist()
```

```lua
local list_copy = linq.dict({ iron = 4, copper = 7 }):values():tolist()
```
