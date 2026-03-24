# `enumerable:collect`

Consumes an enumerable and builds a result. You can collect directly from the iterator or use constructor/consumer/finalizer style accumulation.

## Overloads

- `enum:collect(function(iter) return result end)`
- `enum:collect(function() return acc end, function(acc, ...) ... end)`
- `enum:collect(function() return acc end, function(acc, ...) ... end, function(acc) return final end)`

## Examples

```lua
local sum = linq.list(1, 2, 3, 4):collect(function(iter)
    local total = 0
    for value in iter do
        total = total + value
    end
    return total
end)
```

```lua
local csv = linq.list("iron", "copper", "steel")
    :collect(function() return {} end, function(acc, item)
        acc[#acc + 1] = item
    end, function(acc)
        return table.concat(acc, ", ")
    end)
```
