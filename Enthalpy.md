# Enthalpy

Represents / calculates the enthalpy of moist air.

``` swift
public struct Enthalpy: Equatable 
```

## Inheritance

`Equatable`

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

## Properties

### `humidity`

The relative humidity of the air.

``` swift
public var humidity: RelativeHumidity
```

### `pressure`

The pressure of the air.

``` swift
public var pressure: Pressure
```

### `temperature`

The temperature of the air.

``` swift
public var temperature: Temperature
```

### `partialPressure`

The partial vapor pressure of the air, based on the temperature and humidity.

``` swift
public var partialPressure: Double 
```

### `humidityRatio`

The humidity ratio of the air.

``` swift
public var humidityRatio: Double 
```

### `rawValue`

The calculated enthalpy of the air.

``` swift
public var rawValue: Double 
```
