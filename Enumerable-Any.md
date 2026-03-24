# `enumerable:any`

Checks whether the enumerable has at least one item, or at least one item matching a predicate.

## Overloads

```lua
enum<T>:any(): boolean
enum<K, V>:any(): boolean
enum<T>:any(predicate: fun(item: T): boolean): boolean
enum<K, V>:any(predicate: fun(key: K, value: V): boolean): boolean
enum<T>:any(predicate: string): boolean
enum<K, V>:any(predicate: string): boolean
```

## Examples

```lua
local has_items = linq.list(1, 2, 3):any()
```

```lua
local has_large_stack = linq.list({ count = 10 }, { count = 250 })
    :any("item => item.count >= 200")
```
