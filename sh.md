
# sh

### Description
`sh` is a function to operate directly on the OS.

Therefore, operation depends on the environment.

### Format

```
sh [S: String]
```

### Exception
`2 Invalid argument.`
`21 No access rights`

### Using
`sh` or `shell`

### Return value
None

### Version
v1.4.0 Preview 1

### Example
```ruby

# Required by default
using shell

# -> Hello, world!
sh "echo Hello, world!"
```
