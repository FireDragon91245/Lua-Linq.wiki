# `dict:iter`

Returns a direct key/value iterator for Lua `for` loops or manual iteration.

## Overloads

```lua
dict<K, V>:iter(): iter<K, V>
```

## Examples

```lua
for key, value in linq.dict({ iron = 4, copper = 7 }):iter() do
    print(key, value)
end
```

```lua
local next_pair = linq.dict({ iron = 4 }):iter()
```
