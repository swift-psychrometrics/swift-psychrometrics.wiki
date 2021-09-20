# Divisible

A type that supports division.

``` swift
public protocol Divisible 
```

## Requirements

### /

Divide the values, returning the result.

``` swift
static func / (lhs: Self, rhs: Self) -> Self
```

### /=

Divide the value by the rhs value.

``` swift
static func /= (lhs: inout Self, rhs: Self)
```
