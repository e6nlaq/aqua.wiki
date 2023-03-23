
# goto

### Description

`goto` is a function that moves to a specified location.

Basically, use [`label`](https://github.com/e6nlaq/aqua/wiki/label), but you can also specify the line number as it is.

Note that variables are not available to avoid duplication with [`label`](https://github.com/e6nlaq/aqua/wiki/label).

### Format

```
goto [Line: File Line]
goto [Label: Label]
```

### Exception
`17. goto must be greater than or equal to 1` `24. nonexistent label`

### Using
None

### Return value
None

### Version
v1.4.0 Preview 1

### Example
```ruby
goto A

# Skip

label A

```
