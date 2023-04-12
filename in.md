
# ~~in~~

> **WARNING⚠️**
>
> This function is deprecated in v1.6.0 and left for compatibility.
>
> Please use [`cin`](https://github.com/e6nlaq/aqua/wiki/cin/) instead.

### Description
`in` is a function that manages standard input.

Assigns the value of the input, separated by spaces, to the argument variable.

### Format

```
in [A: Variant]
```

### Exception
`10. Non-existent variable`

### Using
None

### Return value
None

### Version
v1.1.0

### Example
```ruby

# A B
var string S
var string T
in S
in T

# S: A,T: B
outf :
& "S: " S ",T: " T

```
