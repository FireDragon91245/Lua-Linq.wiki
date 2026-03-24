# `enumerable:where`

Filters items and returns only the entries that match. It supports direct predicates, string expressions, pattern tables, and selector/value comparisons.

## Overloads

```lua
enum<T>:where(predicate: fun(item: T): boolean): enumerable<T>
enum<K, V>:where(predicate: fun(key: K, value: V): boolean): enumerable<K, V>
enum<T>:where(predicate: string): enumerable<T>
enum<K, V>:where(predicate: string): enumerable<K, V>
enum<T>:where(pattern: table): enumerable<T>
enum<T>:where(pattern: table, comparer: equality_comparer): enumerable<T>
enum<T>:where(selector: fun(item: T): R, value: R): enumerable<T>
enum<T>:where(selector: fun(item: T): R, value: R, comparer: equality_comparer): enumerable<T>
enum<T>:where(selector: string, value: any): enumerable<T>
enum<T>:where(selector: string, value: any, comparer: equality_comparer): enumerable<T>
```

## Examples

```lua
local evens = linq.list(1, 2, 3, 4):where("n => n % 2 == 0"):spread()
```

```lua
local heavy = linq.list({ name = "iron", count = 4 }, { name = "copper", count = 12 })
    :where("count", 12)
    :first()
```
