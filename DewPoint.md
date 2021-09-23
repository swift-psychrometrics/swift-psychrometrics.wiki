# DewPoint

Represents / calculates the dew-point.

``` swift
@dynamicMemberLookup
public struct DewPoint 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Temperature.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Temperature.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

## Initializers

### `init(_:)`

Creates a new `DewPoint` as the temperaure given.

``` swift
public init(_ value: Temperature) 
```

#### Parameters

  - temperature: The dew-point temperature to set on the instance.

### `init(dryBulb:ratio:pressure:units:)`

Create a new `DewPoint` for the given dry bulb temperature, humidity ratio, and atmospheric pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - humidityRatio: The humidity ratio.
  - totalPressure: The atmospheric pressure.
  - units: The units to solve for, if not supplied then `Core.environment` units will be used.

### `init(dryBulb:vaporPressure:units:)`

Create a new `DewPoint` from the given dry bulb temperature and vapor pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    vaporPressure pressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

**Reference**: ASHRAE Handbook - Fundamentals (2017) ch. 1 eqn. 5 and 6

> 

#### Parameters

  - temperature: The dry bulb temperature.
  - pressure: The partial pressure of water vapor in moist air.

### `init(for:at:)`

Creates a new `DewPoint` for the given dry bulb temperature and humidity.

``` swift
public init(
    for dryBulb: Temperature,
    at humidity: RelativeHumidity
  ) 
```

#### Parameters

  - dryBulb: The temperature.
  - humidity: The relative humidity.

### `init(dryBulb:wetBulb:pressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    wetBulb: WetBulb,
    pressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

## Properties

### `rawValue`

The raw dew point temperature.

``` swift
public var rawValue: Temperature
```

### `temperature`

``` swift
public var temperature: Temperature 
```
