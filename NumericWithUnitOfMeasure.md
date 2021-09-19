# NumericWithUnitOfMeasure

``` swift
public protocol NumericWithUnitOfMeasure: NumericType 
```

## Inheritance

[`NumericType`](./NumericType)

## Default Implementations

### `clone(_:)`

``` swift
public func clone(_ newValue: Double) -> Self 
```

### `init(_:)`

``` swift
public init(_ value: Double) 
```

### `zero`

``` swift
public static var zero: Self 
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: Double) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `magnitude`

``` swift
public var magnitude: Self 
```

### `subscript(units:)`

``` swift
public subscript(units: Units) -> Double 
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

### units

``` swift
var units: Units 
```

### init(\_:​units:​)

``` swift
init(_ value: Double, units: Units)
```
