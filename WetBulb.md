# WetBulb

Represents / calculates the wet-bulb temperature for the given temperature and relative humidity.

``` swift
public struct WetBulb 
```

## Inheritance

`AdditiveArithmetic`, `Comparable`, `Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Numeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

## Initializers

### `init(_:)`

Create a new `WetBulb` for the given temperature.

``` swift
public init(_ value: Temperature) 
```

#### Parameters

  - value: The temperature for the wet bulb.

### `init(temperature:humidity:)`

Create a new `WetBulb` for the given temperature and relative humidity.

``` swift
public init(temperature: Temperature, humidity: RelativeHumidity) 
```

#### Parameters

  - temperature: The temperature to calculate wet-bulb for.
  - humidity: The relative humidity.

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

## Properties

### `temperature`

Access the calculated wet-bulb temperature.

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
public static func == (lhs: WetBulb, rhs: WetBulb) -> Bool 
```

### `<`

``` swift
public static func < (lhs: WetBulb, rhs: WetBulb) -> Bool 
```

### `-`

``` swift
public static func - (lhs: WetBulb, rhs: WetBulb) -> WetBulb 
```

### `+`

``` swift
public static func + (lhs: WetBulb, rhs: WetBulb) -> WetBulb 
```

### `*`

``` swift
public static func * (lhs: WetBulb, rhs: WetBulb) -> WetBulb 
```

### `*=`

``` swift
public static func *= (lhs: inout WetBulb, rhs: WetBulb) 
```
