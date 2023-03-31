
# download🛠️

### Description

Download files from the Internet.

### Format

```
download [URL: String] [Path: String]
```

### Exception
`21. No access rights` `36. Requires Aqua Tools to run.` `37. In JavaScript, you can use "http://... " is not supported.` `38. Spaces are not allowed at the end of file or folder names.`

### Using
- tools
- network

### Return value
None

### Version
v1.6.0 Preview 1

### Example
```ruby

using tools
using network

# -> Generate example.html
download "https://example.com" "example.html"

# -> Aqua Logo
download "https://e6nlaq.github.io/aqua/image/aqua.png" "logo.png"

```
