# NumericWithUnitOfMeasure

``` swift
public protocol NumericWithUnitOfMeasure: NumericType 
```

## Inheritance

[`NumericType`](./NumericType)

## Default Implementations

### `init(_:)`

``` swift
public init(_ value: Number) 
```

### `zero`

``` swift
public static var zero: Self 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: IntegerLiteralType) 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Number.FloatLiteralType) 
```

### `subscript(units:)`

``` swift
public subscript(units: Units) -> Number 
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

## Requirements

### Units

``` swift
associatedtype Units: UnitOfMeasure
```

### Number

``` swift
associatedtype Number: NumericType
```

### rawValue

``` swift
var rawValue: Number 
```

### units

``` swift
var units: Units 
```

### init(\_:​units:​)

``` swift
init(_ value: Number, units: Units)
```
