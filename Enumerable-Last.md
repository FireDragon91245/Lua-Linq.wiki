# `enumerable:last`

Returns the last item in the sequence, or the last projected value when you pass a selector.

## Overloads

```lua
enumerable<T>   :last():                                        T
enumerable<K, V>:last():                                        K, V

enumerable<T>   :last(selector: fun(item: T): R):               R
enumerable<K, V>:last(selector: fun(key: K, value: V): R):      R

enumerable<T>   :last(selector: string):                        any
enumerable<K, V>:last(selector: string):                        any
```

- `selector: string` acts as a key/property selector when it does not contain `=>`. If it contains `=>` it is treated as a lambda expression.

## Examples

```lua
local last = linq.list(4, 12, 7):last()
```

```lua
local score = linq.list({ score = 4 }, { score = 12 }):last("score")
```
