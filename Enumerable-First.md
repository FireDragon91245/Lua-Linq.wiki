# `enumerable:first`

Returns the first item in the sequence, or the first projected value when you pass a selector.

## Overloads

```lua
enumerable<T>   :first():                                       T
enumerable<K, V>:first():                                       K, V

enumerable<T>   :first(selector: fun(item: T): R):              R
enumerable<K, V>:first(selector: fun(key: K, value: V): R):     R

enumerable<T>   :first(selector: string):                       any
enumerable<K, V>:first(selector: string):                       any
```

## Examples

```lua
local first = linq.list(4, 12, 7):first()
```

```lua
local name = linq.list({ name = "iron" }, { name = "copper" }):first("name")
```
