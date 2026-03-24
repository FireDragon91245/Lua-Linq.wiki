# `linq.dict`

Creates or clones a dictionary-style collection. A dict stores key/value pairs and inherits the full enumerable pipeline API.

## Constructor overloads

- `linq.dict()`
- `linq.dict(table)`
- `linq.dict(existing_dict)`
- `linq.dict(enumerable)`
- `linq.dict(iter)`

## Inherited API

`dict` inherits all enumerable methods such as `distinct`, `where`, `select`, `collect`, `any`, `max`, `min`, `fork`, `spread`, `first`, `last`, `iter`, and `tolist`. The pages in this section only cover dict-specific behavior.

## Unique methods

- `dict:keys()` returns an enumerable of keys.
- `dict:values()` returns an enumerable of values.
- `dict:enumerate()` returns the key/value enumerable wrapper.
- `dict:iter()` returns a direct key/value iterator.

## Examples

```lua
local resources = linq.dict({ iron = 30, copper = 45 })
```

```lua
local from_iter = linq.dict(linq.dict({ iron = 4, copper = 7 }):iter())
```
