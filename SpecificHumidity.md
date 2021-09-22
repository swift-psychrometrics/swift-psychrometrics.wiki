# SpecificHumidity

Represents the specific humidity of moist air, which is defined as the ratio of the mass of water vapor to the total
mass of the moist air sample.

``` swift
public struct SpecificHumidity 
```

Often represented by the symbol `γ` in ASHRAE Fundamentals (2017).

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

Create a new `SpecificHumidity` with the given raw value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The specific humidity value.

### `init(water:dryAir:)`

Calculate the specific humidity for the given mass of water and mass of dry air.

``` swift
public init(
    water waterMass: Double,
    dryAir dryAirMass: Double
  ) 
```

#### Parameters

  - waterMass: The mass of the water content.
  - dryAirMass: The mass of the dry air content.

### `init(ratio:)`

Calculate the specific humidity for the given humidity ratio.

``` swift
public init(
    ratio: HumidityRatio
  ) 
```

#### Parameters

  - ratio: The humidity ratio.

### `init(for:with:at:)`

Calculate the specific humidity for the given temperature, humidity, and pressure.

``` swift
public init(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `init(for:with:at:)`

Calculate the specific humidity for the given temperature, humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at altitude: Length
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

## Properties

### `rawValue`

The raw value for the given conditions.

``` swift
public var rawValue: Double
```
