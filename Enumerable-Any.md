# `enumerable:any`

Checks whether the enumerable has at least one item, or at least one item matching a predicate.

## Overloads

```lua
enumerable<T>   :any():                                         boolean
enumerable<K, V>:any():                                         boolean

enumerable<T>   :any(predicate: fun(item: T): boolean):         boolean
enumerable<K, V>:any(predicate: fun(key: K, value: V): boolean): boolean

enumerable<T>   :any(predicate: string):                        boolean
enumerable<K, V>:any(predicate: string):                        boolean
```

- `predicate: string` acts as a key/property selector when it does not contain `=>`. If it contains `=>` it is treated as a lambda expression.

## Examples

```lua
local has_items = linq.list(1, 2, 3):any()
```

```lua
local has_large_stack = linq.list({ count = 10 }, { count = 250 })
    :any("item => item.count >= 200")
```
