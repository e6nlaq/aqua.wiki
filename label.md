
# label

### Description

The `label` is the [`goto`](https://github.com/e6nlaq/aqua/wiki/goto) marker.

### Format

```
label [Name: Name]
```

### Exception
`2. Invalid argument.` `15. You can't use : here.` `22. Duplicate labels` `23. Invalid label name`

### Using
None

### Return value
None

### Version
v1.4.0

### Example
```ruby
goto A

# Skip

label A

```
