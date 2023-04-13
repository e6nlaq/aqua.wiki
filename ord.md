
# ord

### Description
The `ord` returns the ASCII code of the argument character.

Therefore, the number of characters must be 1.

### Format

```
ord [C: Char]
```

### Using
None

### Return value
None

### Version
v1.5.0 Preview 2

### Example
```ruby

# -> 65
outf :
ord "A"

# -> 10
outf :
ord "\n"

# Note that characters longer than two bytes will return an error.
# -> Error
outf :
ord "😔"

```
