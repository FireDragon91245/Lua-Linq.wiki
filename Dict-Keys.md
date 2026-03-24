# `dict:keys`

Returns an enumerable that yields only keys.

## Overloads

```lua
dict<K, V>:keys(): enumerable<K>
```

## Examples

```lua
local keys = linq.dict({ iron = 4, copper = 7 }):keys():tolist()
```

```lua
local first_key = linq.dict({ iron = 4, copper = 7 }):keys():first()
```
