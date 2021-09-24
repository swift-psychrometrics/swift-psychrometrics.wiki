# SpecificHumidity

Represents the specific humidity of moist air, which is defined as the ratio of the mass of water vapor to the total
mass of the moist air sample.

``` swift
public struct SpecificHumidity 
```

Often represented by the symbol `γ` in ASHRAE Fundamentals (2017).

## Inheritance

[`NumberWithUnitOfMeasure`](./NumberWithUnitOfMeasure)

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

### `init(_:units:)`

Create a new `SpecificHumidity` with the given raw value.

``` swift
public init(_ value: Double, units: Units) 
```

#### Parameters

  - value: The specific humidity value.

### `init(water:dryAir:units:)`

Calculate the specific humidity for the given mass of water and mass of dry air.

``` swift
public init(
    water waterMass: Double,
    dryAir dryAirMass: Double,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - waterMass: The mass of the water content.
  - dryAirMass: The mass of the dry air content.

### `init(ratio:units:)`

Calculate the specific humidity for the given humidity ratio.

``` swift
public init(
    ratio: HumidityRatio,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - ratio: The humidity ratio.

### `init(for:with:at:units:)`

Calculate the specific humidity for the given temperature, humidity, and pressure.

``` swift
public init(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `init(for:with:at:units:)`

Calculate the specific humidity for the given temperature, humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at altitude: Length,
    units: PsychrometricEnvironment.Units? = nil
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
public private(set) var rawValue: Double
```

### `units`

``` swift
public private(set) var units: Units
```

## Methods

### `keyPath(for:)`

``` swift
public static func keyPath(for units: Units) -> WritableKeyPath<SpecificHumidity, Double> 
```
