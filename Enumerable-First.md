# `enumerable:first`

Returns the first item in the sequence, or the first projected value when you pass a selector.

## Overloads

```lua
enum<T>:first(): T
enum<K, V>:first(): K, V
enum<T>:first(selector: fun(item: T): R): R
enum<K, V>:first(selector: fun(key: K, value: V): R): R
enum<T>:first(selector: string): any
enum<K, V>:first(selector: string): any
```

## Examples

```lua
local first = linq.list(4, 12, 7):first()
```

```lua
local name = linq.list({ name = "iron" }, { name = "copper" }):first("name")
```
