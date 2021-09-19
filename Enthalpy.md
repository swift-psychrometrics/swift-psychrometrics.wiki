# Enthalpy

Represents / calculates the enthalpy of moist air.

``` swift
public struct Enthalpy 
```

## Inheritance

`AdditiveArithmetic`, `Comparable`, `Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Numeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

## Initializers

### `init(for:at:pressure:)`

Creates a new `Enthalpy` with the given temperature, humidity, and pressure.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    pressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - pressure: The pressure of the air.

### `init(for:at:altitude:)`

Creates a new `Enthalpy` with the given temperature, humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

### `init(_:)`

``` swift
public init(_ value: Double) 
```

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

### `rawValue`

The enthalpy of the air based on input state.

``` swift
public var rawValue: Double
```

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Methods

### `humidityRatio(for:with:)`

The humidity ratio of the air.

``` swift
public static func humidityRatio(
    for totalPressure: Pressure,
    with partialPressure: Pressure
  ) -> Double 
```

### `humidityRatio(for:with:at:)`

``` swift
public static func humidityRatio(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at altitude: Length
  ) -> Double 
```

### `humidityRatio(for:with:at:)`

``` swift
public static func humidityRatio(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at totalPressure: Pressure
  ) -> Double 
```

## Operators

### `==`

``` swift
public static func == (lhs: Enthalpy, rhs: Enthalpy) -> Bool 
```

### `<`

``` swift
public static func < (lhs: Enthalpy, rhs: Enthalpy) -> Bool 
```

### `-`

``` swift
public static func - (lhs: Enthalpy, rhs: Enthalpy) -> Enthalpy 
```

### `+`

``` swift
public static func + (lhs: Enthalpy, rhs: Enthalpy) -> Enthalpy 
```

### `*`

``` swift
public static func * (lhs: Enthalpy, rhs: Enthalpy) -> Enthalpy 
```

### `*=`

``` swift
public static func *= (lhs: inout Enthalpy, rhs: Enthalpy) 
```
