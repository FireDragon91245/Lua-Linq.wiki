# `enumerable:iter`

Returns an iterator object so you can manually pull values or use a Lua `for` loop.

## Overloads

```lua
enumerable<T>   :iter(): iter<T>
enumerable<K, V>:iter(): iter<K, V>
```

## Examples

```lua
for value in linq.list(1, 2, 3):iter() do
    print(value)
end
```

```lua
local next_item = linq.list("a", "b"):iter()
print(next_item())
print(next_item())
```
