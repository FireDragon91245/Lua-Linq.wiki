# `list:iter`

Returns a direct iterator over list values.

## Overloads

- `list:iter() -> iter`

## Examples

```lua
for value in linq.list(4, 8, 12):iter() do
    print(value)
end
```

```lua
local next_value = linq.list("a", "b"):iter()
```
