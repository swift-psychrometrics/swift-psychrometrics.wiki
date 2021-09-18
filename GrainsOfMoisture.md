# GrainsOfMoisture

Represents / calculates the grains of moisture for air.

``` swift
public struct GrainsOfMoisture: Equatable 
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

``` swift
public init(_ value: Double) 
```

### `init(temperature:humidity:pressure:)`

Create a new `GrainsOfMoisture` with the given temperature, humidity, and altitude.

``` swift
public init(
    temperature: Temperature,
    humidity: RelativeHumidity,
    pressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - pressure: The pressure of the air.

### `init(temperature:humidity:altitude:)`

Create a new `GrainsOfMoisture` with the given temperature, humidity, and altitude.

``` swift
public init(
    temperature: Temperature,
    humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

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

### `moleWeightWater`

Constant for the mole weight of water.

``` swift
public static let moleWeightWater = 18.02
```

### `moleWeightAir`

Constant for the mole weight of air.

``` swift
public static let moleWeightAir = 28.85
```

### `rawValue`

The calculated grains per pound of air.

``` swift
public var rawValue: Double
```

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Methods

### `saturationHumidity(vaporPressure:ambientPressure:)`

``` swift
public static func saturationHumidity(vaporPressure: Pressure, ambientPressure: Pressure)
    -> Double
```

## Operators

### `<`

``` swift
public static func < (lhs: GrainsOfMoisture, rhs: GrainsOfMoisture) -> Bool 
```

### `-`

``` swift
public static func - (lhs: GrainsOfMoisture, rhs: GrainsOfMoisture) -> GrainsOfMoisture 
```

### `+`

``` swift
public static func + (lhs: GrainsOfMoisture, rhs: GrainsOfMoisture) -> GrainsOfMoisture 
```

### `*`

``` swift
public static func * (lhs: GrainsOfMoisture, rhs: GrainsOfMoisture) -> GrainsOfMoisture 
```

### `*=`

``` swift
public static func *= (lhs: inout GrainsOfMoisture, rhs: GrainsOfMoisture) 
```
