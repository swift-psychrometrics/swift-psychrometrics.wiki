# SpecificVolume

Represents the specific volume of air for the conditions.  Currently only implemented as ft^3 / lb of dry air.

``` swift
public struct SpecificVolume 
```

Often represented by the symbol `v` in ASHRAE Fundamentals (2017)

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Double.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Double.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

## Initializers

### `init(_:)`

Create a new `SpecificVolume` for the given raw value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The raw value for the specific volume.

### `init(for:ratio:pressure:)`

Calculate the `SpecificVolume` for the given temperature, humidity ratio, and total pressure.

``` swift
public init(
    for temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature to calculate the specific volume for.
  - humidityRatio: The humidity ratio to calculate the specific volume for.
  - totalPressure: The total pressure to calculate the specific volume for.

### `init(for:at:pressure:)`

Calculate the `SpecificVolume` for the given temperature, relative humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    pressure totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature to calculate the specific volume for.
  - humidity: The relative humidity to calculate the specific volume for.
  - totalPressure: The total pressure to calculate the specific volume for.

### `init(for:at:altitude:)`

Calculate the `SpecificVolume` for the given temperature, relative humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) 
```

#### Parameters

  - temperature: The temperature to calculate the specific volume for.
  - humidity: The relative humidity to calculate the specific volume for.
  - altitude: The altitude to calculate the specific volume for.

## Properties

### `rawValue`

The specific volume's raw value.

``` swift
public var rawValue: Double
```
