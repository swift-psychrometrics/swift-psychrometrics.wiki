# NumericWithUnitOfMeasureRepresentable

Represents a number that also has a unit of measure associated with it.  It should have the ability
to convert the raw value to a different unit of measure for the type.

``` swift
public protocol NumericWithUnitOfMeasureRepresentable: NumericType 
```

## Inheritance

[`NumericType`](./NumericType)

## Default Implementations

### `init(_:)`

``` swift
public init(_ value: Number) 
```

### `subscript(units:)`

``` swift
public subscript(units: Units) -> Number 
```

### `+`

Add the values with the lhs units.

``` swift
public static func + (lhs: Self, rhs: Self) -> Self 
```

> 

### `-`

Subtract the values with the lhs units.

``` swift
public static func - (lhs: Self, rhs: Self) -> Self 
```

> 

### `*`

Multiply the values with the lhs units.

``` swift
public static func * (lhs: Self, rhs: Self) -> Self 
```

> 

### `*=`

Multiply the values with the lhs units.

``` swift
public static func *= (lhs: inout Self, rhs: Self) 
```

> 

### `/`

Divide the values with the lhs units.

``` swift
public static func / (lhs: Self, rhs: Self) -> Self 
```

> 

### `/=`

Divide the values with the lhs units.

``` swift
public static func /= (lhs: inout Self, rhs: Self) 
```

> 

### `<`

Compare the values with the lhs units.

``` swift
public static func < (lhs: Self, rhs: Self) -> Bool 
```

> 

### `==`

Compare the values with the lhs units.

``` swift
public static func == (lhs: Self, rhs: Self) -> Bool 
```

> 

## Requirements

### Units

``` swift
associatedtype Units: UnitOfMeasureRepresentable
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

### keyPath(for:​)

``` swift
static func keyPath(for units: Units) -> WritableKeyPath<Self, Number>
```
