# `enumerable:fork`

Branches one source enumerable into multiple downstream consumers. This is useful when you want to compute several results from the same source flow.

## Overloads

```lua
enum<T>:fork(): enumerable<T>, enumerable<T>
enum<K, V>:fork(): enumerable<K, V>, enumerable<K, V>
enum<T>:fork(
    fork1: fun(enum: enumerable<T>): R1,
    fork2: fun(enum: enumerable<T>): R2
): enumerable<R1 | R2>
enum<T>:fork(fork1: fun(enum: enumerable<T>): R1, ..., fork10: fun(enum: enumerable<T>): R10): enumerable<R1 | ... | R10>
```

## Notes

- Up to 10 fork callbacks are supported by the current overload set.

## Examples

```lua
local sum, has_even = linq.list(1, 2, 3, 4):fork(
    function(enum)
        return enum:collect(function(iter)
            local total = 0
            for value in iter do
                total = total + value
            end
            return total
        end)
    end,
    function(enum)
        return enum:any("n => n % 2 == 0")
    end
):spread()
```

```lua
local left, right = linq.list(1, 2, 3):fork()
```
