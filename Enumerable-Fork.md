# `enumerable:fork`

Branches one source enumerable into multiple downstream consumers. This is useful when you want to compute several results from the same source flow.

## Overloads

- `enum:fork() -> enum_a, enum_b`
- `enum:fork(fork1, fork2)`
- `enum:fork(fork1, fork2, ..., fork10)`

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
