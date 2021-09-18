# RelativeHumidity

Represents relative humidity as a percentage.

``` swift
public struct RelativeHumidity: Equatable 
```

> 

``` 
let humidity = 50%
```

## Inheritance

`AdditiveArithmetic`, `Comparable`, `Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Numeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

## Initializers

### `init(_:)`

Create a new `RelativeHumidity` with the given value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The percentage.

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```

### `init(temperature:dewPoint:)`

Calculates the relative humidity based on the dry-bulb temperature and dew-point temperatures.

``` swift
public init(temperature: Temperature, dewPoint: Temperature) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - dewPoint: The dew-point temperature.

## Properties

### `rawValue`

The relative humidity value.

``` swift
public var rawValue: Double
```

### `fraction`

The relative humidity as a decimal.

``` swift
public var fraction: Double 
```

### `zero`

``` swift
public static var zero: RelativeHumidity 
```

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Operators

### `-`

``` swift
public static func - (lhs: RelativeHumidity, rhs: RelativeHumidity) -> RelativeHumidity 
```

### `+`

``` swift
public static func + (lhs: RelativeHumidity, rhs: RelativeHumidity) -> RelativeHumidity 
```

### `<`

``` swift
public static func < (lhs: RelativeHumidity, rhs: RelativeHumidity) -> Bool 
```

### `*`

``` swift
public static func * (lhs: RelativeHumidity, rhs: RelativeHumidity) -> RelativeHumidity 
```

### `*=`

``` swift
public static func *= (lhs: inout RelativeHumidity, rhs: RelativeHumidity) 
```
