# `list:enumerate`

Wraps a list as an enumerable so it can be consumed by enumerable pipeline methods.

## Overloads

```lua
list<T>:enumerate(): enumerable<T>
```

## Examples

```lua
local enum = linq.list(1, 2, 3):enumerate()
```

```lua
local first = linq.list(10, 20, 30):enumerate():first()
```
