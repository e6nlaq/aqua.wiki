
# ord

### Description
The `ord` returns the ASCII code of the argument character.

Therefore, the number of characters must be 1.

### Format

```
ord [C: Char]
```

### Exception
`2 Invalid argument.`  `10 Non-existent variable` `27 Variables of invalid type` `28 The length of the string must be 1.`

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
