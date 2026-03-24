# `enumerable:distinct`

Returns a new enumerable that removes duplicates. You can compare items directly, pick a key to compare by, or supply a custom comparer.

## Overloads

```lua
enum<T>:distinct(): enumerable<T>
enum<T>:distinct(comparer: equality_comparer): enumerable<T>
enum<T>:distinct(keySelector: fun(item: T): K): enumerable<T>
enum<T>:distinct(keySelector: fun(item: T): K, comparer: equality_comparer): enumerable<T>
enum<T>:distinct(keySelector: string): enumerable<T>
enum<T>:distinct(keySelector: string, comparer: equality_comparer): enumerable<T>
```

## Examples

```lua
local result = linq.list(1, 1, 2, 3, 3):distinct():spread()
```

```lua
local unique = linq.list({ id = 1 }, { id = 1 }, { id = 2 })
    :distinct("id")
    :tolist()
```
