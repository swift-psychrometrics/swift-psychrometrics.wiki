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

### `init(temperature:humidity:pressure:)`

Creates a new `Enthalpy` with the given temperature, humidity, and pressure.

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

Creates a new `Enthalpy` with the given temperature, humidity, and altitude.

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

The calculated enthalpy of the air.

``` swift
public var rawValue: Double 
```

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Methods

### `partialPressure(for:at:)`

``` swift
public static func partialPressure(for temperature: Temperature, at humidity: RelativeHumidity)
    -> Double
```

### `humidityRatio(for:with:)`

The humidity ratio of the air.

``` swift
public static func humidityRatio(for pressure: Pressure, with partialPressure: Double) -> Double 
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
