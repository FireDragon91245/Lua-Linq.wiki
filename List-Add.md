# `list:add`

Appends an item to the end of the list in-place.

## Overloads

```lua
list<T>:add(item: T)
```

## Examples

```lua
local values = linq.list(1, 2)
values:add(3)
```

```lua
local names = linq.list("iron")
names:add("copper")
```
