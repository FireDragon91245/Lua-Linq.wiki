# `linq.list`

Creates or clones a list. A list keeps order, supports direct item access, and inherits the full enumerable pipeline API.

## Constructor overloads

- `linq.list()`
- `linq.list(a, b, c, ...)`
- `linq.list(existing_list)`
- `linq.list(enumerable)`
- `linq.list(iter)`
- `linq.list(table)`

## Inherited API

`list` inherits all enumerable methods such as `distinct`, `where`, `select`, `collect`, `any`, `max`, `min`, `fork`, `spread`, `first`, `last`, `iter`, and `tolist`. The pages in this section only cover list-specific behavior.

## Unique methods

- `list:enumerate()` wraps the list as an enumerable.
- `list:copy()` clones the list.
- `list:add(item)` appends an item in-place.
- `list:add_transform(item)` appends and returns the same list.
- `list:iter()` returns a direct iterator.

## Examples

```lua
local values = linq.list(4, 8, 15, 16, 23, 42)
```

```lua
local from_enum = linq.list(linq.list(1, 2, 3):where("n => n >= 2"))
```
