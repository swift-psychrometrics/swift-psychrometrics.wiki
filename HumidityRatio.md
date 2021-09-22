# HumidityRatio

Represents the humidity ratio (or mixing ratio) of a given moist air sample.

``` swift
public struct HumidityRatio: Equatable 
```

Defined as the ratio of the mass of water vapor to the mass of dry air in the sample and is often represented
by the symbol `W` in the ASHRAE Fundamentals (2017).

This value can not be negative, so it will be set to `PsychrometricEnvironment.minimumHumidityRatio` if
initialized with a value that's out of range.  For methods that use a humidity ratio they should check that the humidity ratio
is valid by calling `HumidityRatio.ensureHumidityRatio(_:)`.

## Inheritance

`Equatable`, [`RawNumericType`](./RawNumericType)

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

### `init(enthalpy:temperature:)`

Calculate the `HumidityRatio` for the given enthalpy and temperature.

``` swift
public init(enthalpy: Enthalpy, temperature: Temperature) 
```

#### Parameters

  - enthalpy: The enthalpy of the air.
  - temperature: The dry bulb temperature of the air.

### `init(_:)`

Create a new `HumidityRatio` with the given raw value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The raw humidity ratio value.

### `init(water:dryAir:)`

The humidity ratio of air for the given mass of water and mass of dry air.

``` swift
public init(
    water waterMass: Double,
    dryAir dryAirMass: Double
  ) 
```

#### Parameters

  - waterMass: The mass of the water in the air.
  - dryAirMass: The mass of the dry air.

### `init(totalPressure:partialPressure:)`

The  humidity ratio of the air for the given total pressure and partial pressure.

``` swift
public init(
    totalPressure: Pressure,
    partialPressure: Pressure
  ) 
```

#### Parameters

  - totalPressure: The total pressure of the air.
  - partialPressure: The partial pressure of the air.

### `init(for:totalPressure:)`

The  humidity ratio of the air for the given total pressure and partial pressure.

``` swift
public init(
    for temperature: Temperature,
    totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - totalPressure: The total pressure of the air.

### `init(for:at:pressure:)`

The humidity ratio of the air for the given temperature, humidity, and pressure.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    pressure totalPressure: Pressure
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `init(for:at:altitude:)`

The humidity ratio of the air for the given temperature, humidity, and altitude.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    altitude: Length
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - altitude: The altitude of the air.

### `init(dryBulb:wetBulb:pressure:)`

Create a new `HumidityRatio` for the given dry bulb temperature, wet bulb temperature and pressure.

``` swift
public init(
    dryBulb: Temperature,
    wetBulb: WetBulb,
    pressure: Pressure
  ) 
```

#### Parameters

  - dryBulb: The dry bulb temperature.
  - wetBulb: The wet bulb temperature.
  - pressure: The total pressure.

## Properties

### `moleWeightWater`

Constant for the mole weight of water.

``` swift
public static let moleWeightWater = 18.015268
```

### `moleWeightAir`

Constant for the mole weight of air.

``` swift
public static let moleWeightAir = 28.966
```

### `moleWeightRatio`

Constant for the ratio of the mole weight of water over the mole weight of air.

``` swift
public static let moleWeightRatio = (Self.moleWeightWater / Self.moleWeightAir)
```

### `rawValue`

The raw humidity ratio.

``` swift
public var rawValue: Double
```

## Methods

### `ensureHumidityRatio(_:)`

``` swift
public static func ensureHumidityRatio(_ ratio: HumidityRatio) -> HumidityRatio 
```
