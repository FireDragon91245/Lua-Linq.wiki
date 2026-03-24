# `list:iter`

Returns a direct iterator over list values.

## Overloads

```lua
list<T>:iter(): iter<T>
```

## Examples

```lua
for value in linq.list(4, 8, 12):iter() do
    print(value)
end
```

```lua
local next_value = linq.list("a", "b"):iter()
```
