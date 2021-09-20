# Enthalpy

Represents / calculates the enthalpy of moist air.

``` swift
public struct Enthalpy 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Double.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Double.IntegerLiteralType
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

## Properties

### `rawValue`

The enthalpy of the air based on input state.

``` swift
public var rawValue: Double
```

## Methods

### `humidityRatio(for:with:)`

The humidity ratio of the air for the given total pressure and partial pressure.

``` swift
public static func humidityRatio(
    for totalPressure: Pressure,
    with partialPressure: Pressure
  ) -> Double 
```

#### Parameters

  - totalPressure: The total pressure of the air.
  - partialPressure: The partial pressure of the air.

### `humidityRatio(for:with:at:)`

The humidity ratio of the air for the given temperature, humidity, and altitude.

``` swift
public static func humidityRatio(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at altitude: Length
  ) -> Double 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - altitude: The altitude of the air.

### `humidityRatio(for:with:at:)`

The humidity ratio of the air for the given temperature, humidity, and pressure.

``` swift
public static func humidityRatio(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at totalPressure: Pressure
  ) -> Double 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.
