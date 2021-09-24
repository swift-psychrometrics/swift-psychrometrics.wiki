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

### `init(dewPoint:pressure:units:)`

Create a new `HumidityRatio` for the given dew point temperature and atmospheric pressure.

``` swift
public init(
    dewPoint: DewPoint,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - dewPoint: The dew point temperature.
  - totalPressure: The total atmospheric pressure
  - units: The units to solve for, if not supplied then `Core.environment` units will be used.

### `init(enthalpy:dryBulb:units:)`

Calculate the `HumidityRatio` for the given enthalpy and temperature.

``` swift
public init(
    enthalpy: EnthalpyOf<MoistAir>,
    dryBulb temperature: Temperature,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - enthalpy: The enthalpy of the air.
  - temperature: The dry bulb temperature of the air.

### `init(dryBulb:wetBulb:pressure:units:)`

Create a new `HumidityRatio` for the given dry bulb temperature, wet bulb temperature and pressure.

``` swift
public init(
    dryBulb: Temperature,
    wetBulb: WetBulb,
    pressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - dryBulb: The dry bulb temperature.
  - wetBulb: The wet bulb temperature.
  - pressure: The total pressure.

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

### `init(totalPressure:vaporPressure:units:)`

The  humidity ratio of the air for the given total pressure and vapor pressure.

``` swift
public init(
    totalPressure: Pressure,
    vaporPressure: VaporPressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - totalPressure: The total pressure of the air.
  - vaporPressure: The partial pressure of the air.

### `init(totalPressure:saturationPressure:units:)`

The  humidity ratio of the air for the given total pressure and saturation pressure.

``` swift
public init(
    totalPressure: Pressure,
    saturationPressure: SaturationPressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - totalPressure: The total pressure of the air.
  - saturationPressure: The saturation of the air.

### `init(dryBulb:pressure:units:)`

The  humidity ratio of the air for the given dry bulb temperature and total pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The dry bulb temperature of the air.
  - totalPressure: The total pressure of the air.

### `init(dryBulb:humidity:pressure:units:)`

The humidity ratio of the air for the given temperature, humidity, and pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    humidity: RelativeHumidity,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `init(dryBulb:humidity:altitude:units:)`

The humidity ratio of the air for the given temperature, humidity, and altitude.

``` swift
public init(
    dryBulb temperature: Temperature,
    humidity: RelativeHumidity,
    altitude: Length,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - altitude: The altitude of the air.

### `init(specificHumidity:)`

Create a new `HumidityRatio` from the given specific humidity.

``` swift
public init(specificHumidity: SpecificHumidity) 
```

**Reference**:  ASHRAE Handbook - Fundamentals (2017) ch. 1 eqn 9b (solved for humidity ratio)

#### Parameters

  - specificHumidity: The specific humidity.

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
