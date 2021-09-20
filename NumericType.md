# NumericType

Represents the numeric operations by most of the types the library exposes.  Because a lot of the types also have unit of measure
conversions some of the operations are safe given the units are the same.  If the units are not the same, we try to do the right thing
and convert them to a unified type based on the units for the left side of the operation.  If you are programatically creating values then
it is recommended to work on the underlying raw value of the type.

``` swift
public protocol NumericType: Comparable, Divisible, ExpressibleByFloatLiteral, Hashable, Numeric 
```

## Inheritance

`Comparable`, [`Divisible`](./Divisible), `ExpressibleByFloatLiteral`, `Hashable`, `Numeric`

## Default Implementations

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```

### `+`

See `AdditiveArithmetic`.

``` swift
public static func + (lhs: Self, rhs: Self) -> Self 
```

### `-`

See `AdditiveArithmetic`.

``` swift
public static func - (lhs: Self, rhs: Self) -> Self 
```

### `*`

See `Numeric`.

``` swift
public static func * (lhs: Self, rhs: Self) -> Self 
```

### `*=`

See `Numeric`.

``` swift
public static func *= (lhs: inout Self, rhs: Self) 
```

### `/`

See `Divisible`.

``` swift
public static func / (lhs: Self, rhs: Self) -> Self 
```

### `/=`

See `Divisible`.

``` swift
public static func /= (lhs: inout Self, rhs: Self) 
```

### `<`

``` swift
public static func < (lhs: Self, rhs: Self) -> Bool 
```

  - SeeAlso: `Comparable`.

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```

  - SeeAlso: `Equatable`.

### `magnitude`

``` swift
public var magnitude: Magnitude 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: FloatLiteralType) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: IntegerLiteralType) 
```
