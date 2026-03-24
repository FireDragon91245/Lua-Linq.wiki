# `enumerable:min`

Returns the smallest item or projected value. You can use a selector and optionally a custom comparison rule.

## Overloads

```lua
enum<T>:min(): T
enum<K, V>:min(): V
enum<T>:min(selector: fun(item: T): R): R
enum<T>:min(selector: string): any
enum<T>:min(selector: fun(item: T): R, is_smaller: fun(a: R, b: R): boolean): R
enum<T>:min(selector: string, is_smaller: fun(a: any, b: any): boolean): any
enum<T>:min(selector: fun(item: T): R, is_smaller: string): R
enum<T>:min(selector: string, is_smaller: string): any
```

## Examples

```lua
local smallest = linq.list(4, 12, 7):min()
```

```lua
local cheapest = linq.list({ price = 40 }, { price = 12 }, { price = 25 })
    :min("price")
```
