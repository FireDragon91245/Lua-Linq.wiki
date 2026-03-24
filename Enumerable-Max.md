# `enumerable:max`

Returns the biggest item or projected value. You can use a selector and optionally a custom comparison rule.

## Overloads

```lua
enum<T>:max(): T
enum<K, V>:max(): V
enum<T>:max(selector: fun(item: T): R): R
enum<T>:max(selector: string): any
enum<T>:max(selector: fun(item: T): R, is_bigger: fun(a: R, b: R): boolean): R
enum<T>:max(selector: string, is_bigger: fun(a: any, b: any): boolean): any
enum<T>:max(selector: fun(item: T): R, is_bigger: string): R
enum<T>:max(selector: string, is_bigger: string): any
```

## Examples

```lua
local biggest = linq.list(4, 12, 7):max()
```

```lua
local winner = linq.list({ score = 4 }, { score = 12 }, { score = 7 })
    :max("score")
```
