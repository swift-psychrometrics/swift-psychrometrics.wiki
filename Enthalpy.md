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

### `specificHumidity(water:dryAir:)`

Calculate the specific humidity for the given mass of water and mass of dry air.

``` swift
public static func specificHumidity(
    water waterMass: Double,
    dryAir dryAirMass: Double
  ) -> Double 
```

#### Parameters

  - waterMass: The mass of the water content.
  - dryAirMass: The mass of the dry air content.

### `specificHumidity(ratio:)`

Calculate the specific humidity for the given humidity ratio.

``` swift
public static func specificHumidity(
    ratio: Double
  ) -> Double 
```

#### Parameters

  - ratio: The humidity ratio.

### `specificHumidity(for:with:at:)`

Calculate the specific humidity for the given temperature, humidity, and pressure.

``` swift
public static func specificHumidity(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at totalPressure: Pressure
  ) -> Double 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `specificHumidity(for:with:at:)`

Calculate the specific humidity for the given temperature, humidity, and altitude.

``` swift
public static func specificHumidity(
    for temperature: Temperature,
    with humidity: RelativeHumidity,
    at altitude: Length
  ) -> Double 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The humidity of the air.
  - totalPressure: The pressure of the air.

### `humidityRatio(water:dryAir:)`

The humidity ratio of air for the given mass of water and mass of dry air.

``` swift
public static func humidityRatio(
    water waterMass: Double,
    dryAir dryAirMass: Double
  ) -> Double 
```

#### Parameters

  - waterMass: The mass of the water in the air.
  - dryAirMass: The mass of the dry air.

### `humidityRatio(for:with:)`

The  humidity ratio of the air for the given total pressure and partial pressure.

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

### `specificVolume(for:humidityRatio:totalPressure:)`

Calculate the specific volume for the given temperature, humidity ratio, and total pressure.

``` swift
public static func specificVolume(
    for temperature: Temperature,
    humidityRatio: Double,
    totalPressure: Pressure
  ) -> Double 
```

#### Parameters

  - temperature: The temperature.
  - humidityRatio: The humidity ratio.
  - totalPressure: The total pressure.

### `specificVolume(for:at:altitude:)`

Calculate the specific volume for the given temperature, humidity ratio, and total pressure.

``` swift
public static func specificVolume(
    for temperature: Temperature,
    at humidity: RelativeHumidity,
    altitude: Length
  ) -> Double 
```

#### Parameters

  - temperature: The temperature.
  - humidityRatio: The humidity ratio.
  - totalPressure: The total pressure.
