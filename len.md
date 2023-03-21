
# len

### Description
`len` is a function that returns the length of a string.

### Format

```
len [S: String]
```

### Exception
`10 Non-existent variable` `27 Variables of invalid type` `29 Numerical values are invalid.`

### Using
None

### Return value
`Integer`

### Version
v1.5.0 Preview 2

### Example
```ruby

# -> 3
outf :
len "ABC"

# -> environment-dependent
outf :
len "🫠"

var string S
set S "ABCDEFG"

# -> 7
outf :
len S

# -> Error
outf :
len 777

```
