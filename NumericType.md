# NumericType

``` swift
public protocol NumericType: Divisible, Comparable, ExpressibleByFloatLiteral, Numeric 
```

## Inheritance

`Comparable`, [`Divisible`](./Divisible), `ExpressibleByFloatLiteral`, `Numeric`

## Default Implementations

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```
