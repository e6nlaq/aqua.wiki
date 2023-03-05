
# throw

### Description
`throw` is a function that intentionally throws an exception.

### Format

```
throw [errorcode = 4: Intenger]
```

### Exception
`5 Invalid error code`

### Using
None

### Return value
None

### Example
```ruby

# -> Error: 4 User-defined exception thrown
throw

# -> Error: 11 Division by zero is not allowed
throw 11

# -> Error: 5 Invalid error code
throw -1
```
