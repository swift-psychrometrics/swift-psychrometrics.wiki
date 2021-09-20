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

### `+`

``` swift
public static func + (lhs: Self, rhs: Self) -> Self 
```

### `-`

``` swift
public static func - (lhs: Self, rhs: Self) -> Self 
```

### `*`

``` swift
public static func * (lhs: Self, rhs: Self) -> Self 
```

### `*=`

``` swift
public static func *= (lhs: inout Self, rhs: Self) 
```

### `/`

``` swift
public static func / (lhs: Self, rhs: Self) -> Self 
```

### `/=`

``` swift
public static func /= (lhs: inout Self, rhs: Self) 
```

### `<`

``` swift
public static func < (lhs: Self, rhs: Self) -> Bool 
```

### `==`

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```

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
