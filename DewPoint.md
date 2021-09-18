# DewPoint

Represents / calculates the dew-point.

``` swift
public struct DewPoint 
```

## Inheritance

`AdditiveArithmetic`, `Comparable`, `Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Numeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

## Initializers

### `init(temperature:humidity:)`

Creates a new `DewPoint` for the given temperature and humidity.

``` swift
public init(temperature: Temperature, humidity: RelativeHumidity) 
```

#### Parameters

  - temperature: The temperature.
  - humidity: The relative humidity.

### `init(temperature:)`

Creates a new `DewPoint` as the temperaure given.

``` swift
public init(temperature: Temperature) 
```

#### Parameters

  - temperature: The dew-point temperature to set on the instance.

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```

## Properties

### `temperature`

The dew-point temperature for this instance.

``` swift
public var temperature: Temperature 
```

### `magnitude`

``` swift
public var magnitude: Temperature.Magnitude 
```

## Operators

### `==`

``` swift
public static func == (lhs: DewPoint, rhs: DewPoint) -> Bool 
```

### `<`

``` swift
public static func < (lhs: DewPoint, rhs: DewPoint) -> Bool 
```

### `-`

``` swift
public static func - (lhs: DewPoint, rhs: DewPoint) -> DewPoint 
```

### `+`

``` swift
public static func + (lhs: DewPoint, rhs: DewPoint) -> DewPoint 
```

### `*`

``` swift
public static func * (lhs: DewPoint, rhs: DewPoint) -> DewPoint 
```

### `*=`

``` swift
public static func *= (lhs: inout DewPoint, rhs: DewPoint) 
```
