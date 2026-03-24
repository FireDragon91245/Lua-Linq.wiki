# `dict:values`

Returns an enumerable that yields only values.

## Overloads

```lua
dict<K, V>:values(): enumerable<V>
```

## Examples

```lua
local values = linq.dict({ iron = 4, copper = 7 }):values():spread()
```

```lua
local biggest = linq.dict({ iron = 4, copper = 7 }):values():max()
```
