# Temperature

Represents a temperature in SI and IP units as well as scientific / absolute units.

``` swift
public struct Temperature: Hashable 
```

## Inheritance

`Hashable`, [`NumberWithUnitOfMeasure`](./NumberWithUnitOfMeasure)

## Nested Type Aliases

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Double.FloatLiteralType
```

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Double.IntegerLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

### `Units`

``` swift
public typealias Units = Unit
```

## Initializers

### `init(_:units:)`

Create a new `Temperature` with the given raw value and units.

``` swift
public init(_ value: Double, units: Unit = .default) 
```

#### Parameters

  - value: The raw value of the temperature.
  - units: The units for the raw value.

### `init(enthalpy:ratio:units:)`

Calculate the dry bulb`Temperature` for the given enthalpy and humidity ratio.

``` swift
public init(
    enthalpy: EnthalpyOf<MoistAir>,
    ratio humidityRatio: HumidityRatio,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - enthalpy: The enthalpy to solve the temperature for.
  - humidityRatio: The humidity ration to solve the temperature for.
  - units: The units to solve for, if not supplied then this will default to `Core.environment` units.

### `init(volume:ratio:pressure:units:)`

Create a new dry bulb `Temperature` for the given specific volume, humidity ratio, and total pressure.

``` swift
public init(
    volume specificVolume: SpecificVolumeOf<MoistAir>,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

**Reference**:
ASHRAE - Fundamentals (2017) ch. 1 eq 26 rearranged to solve for dry bulb temperature.

#### Parameters

  - specificVolume: The specific volume of the moist air sample, this should be in the same unit of measure as the result we are calculating for.
  - humidityRatio: The humidity ratio.
  - totalPressure: The total pressure of the air sample.
  - units: The unit of measure to solve the dry-bulb temperature for, if not supplied then we will use `Core.environment` value.

### `init(volume:ratio:altitude:units:)`

Create a new dry bulb `Temperature` for the given specific volume, humidity ratio, and altitude.

``` swift
public init(
    volume specificVolume: SpecificVolumeOf<MoistAir>,
    ratio humidityRatio: HumidityRatio,
    altitude: Length,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

**Reference**:
ASHRAE - Fundamentals (2017) ch. 1 eq 26 rearranged to solve for dry bulb temperature.

#### Parameters

  - specificVolume: The specific volume of the moist air sample, this should be in the same unit of measure as the result we are calculating for.
  - humidityRatio: The humidity ratio.
  - altitude: The altitude of the air sample.
  - units: The unit of measure to solve the dry-bulb temperature for, if not supplied then we will use `Core.environment` value.

## Properties

### `rawValue`

The raw value set on the instance, this should typically not be used. You should access
the value through the units that you need.

``` swift
public private(set) var rawValue: Double
```

### `units`

The units for the raw value of the instance.

``` swift
public private(set) var units: Unit
```

### `celsius`

Access / calculate the temperatre in celsius.

``` swift
public var celsius: Double 
```

### `fahrenheit`

Access / calculate the temperatre in fahrenheit.

``` swift
public var fahrenheit: Double 
```

### `kelvin`

Access / calculate the temperatre in kelvin.

``` swift
public var kelvin: Double 
```

### `rankine`

Access / calculate the temperatre in rankine.

``` swift
public var rankine: Double 
```

## Methods

### `celsius(_:)`

Create a new `Temperature` with the given value.

``` swift
public static func celsius(_ value: Double) -> Temperature 
```

#### Parameters

  - value: The celsius value of the temperature.

### `fahrenheit(_:)`

Create a new `Temperature` with the given value.

``` swift
public static func fahrenheit(_ value: Double) -> Temperature 
```

#### Parameters

  - value: The fahrenheit value of the temperature.

### `kelvin(_:)`

Create a new `Temperature` with the given value.

``` swift
public static func kelvin(_ value: Double) -> Temperature 
```

#### Parameters

  - value: The kelvin value of the temperature.

### `rankine(_:)`

Create a new `Temperature` with the given value.

``` swift
public static func rankine(_ value: Double) -> Temperature 
```

#### Parameters

  - value: The rankine value of the temperature.

### `keyPath(for:)`

``` swift
public static func keyPath(for units: Unit) -> WritableKeyPath<Temperature, Double> 
```

### `atAltitude(_:)`

Create a `Temperature` as a function of the given altitude.

``` swift
public static func atAltitude(_ altitude: Length) -> Temperature 
```

#### Parameters

  - altitude: The altitude to calculate the temperature.

### `dewPoint(humidity:)`

Calculate the `DewPoint` of our current value given the humidity.

``` swift
public func dewPoint(humidity: RelativeHumidity) -> DewPoint 
```

#### Parameters

  - humidity: The relative humidity to use to calculate the dew-point.

### `enthalpy(at:altitude:units:)`

Calculates the `Enthalpy` of `MoistAir` for the temperature at a given relative humidity and altitude.

``` swift
public func enthalpy(
    at humidity: RelativeHumidity,
    altitude: Length = .seaLevel,
    units: PsychrometricEnvironment.Units? = nil
  ) -> EnthalpyOf<MoistAir> 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.
  - units: The units to solve for, if not supplied then this will default to `Core.environment` units.

### `enthalpy(at:pressure:units:)`

Calculates the `Enthalpy` of `MoistAir`  for the temperature at a given relative humidity and pressure.

``` swift
public func enthalpy(
    at humidity: RelativeHumidity,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) -> EnthalpyOf<MoistAir> 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - totalPressure: The pressure of the air.
  - units: The units to solve for, if not supplied then this will default to `Core.environment` units.

### `enthalpy(units:)`

Calculates the `Enthalpy` of `DryAir`  for the temperature.

``` swift
public func enthalpy(
    units: PsychrometricEnvironment.Units? = nil
  ) -> EnthalpyOf<DryAir> 
```

#### Parameters

  - units: The units to solve for, if not supplied then this will default to `Core.environment` units.

### `grains(humidity:altitude:)`

Calculates the `GrainsOfMoisture` for the temperature at the given humidity and altitude.

``` swift
public func grains(humidity: RelativeHumidity, altitude: Length = .seaLevel) -> GrainsOfMoisture 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

### `wetBulb(at:)`

Calculate the wet-bulb temperature for the given relative humidity.

``` swift
public func wetBulb(at humidity: RelativeHumidity) -> WetBulb 
```

#### Parameters

  - humidity: The relative humidity.
