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

### `init(_:)`

Create a new `Enthalpy` for the given raw value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The raw value for the enthalpy.

### `init(for:ratio:)`

Create a new `Enthalpy` for the given temperature and humidity ratio.

``` swift
public init(
    for temperature: Temperature,
    ratio humidityRatio: HumidityRatio
  ) 
```

#### Parameters

  - temperature: The temperature to calculate the enthalpy for.
  - humidityRatio: The humidity ratio to calculate the enthalpy for.

### `init(for:at:pressure:)`

Creates a new `Enthalpy` with the given temperature, humidity, and pressure.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    pressure totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - totalPressure: The pressure of the air.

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

## Properties

### `rawValue`

The enthalpy of the air based on input state.

``` swift
public var rawValue: Double
```

## Methods

### `humidityRatio(at:)`

Calculate the `HumidityRatio` for the given temperature.

``` swift
public func humidityRatio(at temperature: Temperature) -> HumidityRatio 
```

#### Parameters

  - temperature: The dry bulb temperature of the air.
