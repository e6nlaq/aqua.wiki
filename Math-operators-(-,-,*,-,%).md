
# Math operators (+,-,*,/,%)

### Description

The mathematical operators (+,-,*,/,%) are essential functions for basic calculations.

They represent addition, subtraction, multiplication, division, and remainder, respectively.

### Format

```
(+,-,*,/,%) [Arg1: Num] [Arg2: Num]
```

### Exception
`11. Division by zero is not allowed` `20. Strings are invalid for this function.`

### Using
None

### Return value
`Num`

### Version
v1.2.0

### Example
```ruby
# 4.3
outf :
+ 1.2 3.1

# 3
outf :
- 10 7

# 10000
outf :
* 100 100

# 1.5
outf :
/ 3 2

# 1
outf :
% 3 2

# Error
outf :
/ 1 0

```
