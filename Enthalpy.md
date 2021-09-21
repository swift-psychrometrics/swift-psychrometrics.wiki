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

``` swift
public init(_ value: Double) 
```

### `init(for:humidityRatio:)`

``` swift
public init(for temperature: Temperature, humidityRatio: HumidityRatio) 
```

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

### `specificVolume(for:humidityRatio:totalPressure:)`

Calculate the specific volume for the given temperature, humidity ratio, and total pressure.

``` swift
public static func specificVolume(
    for temperature: Temperature,
    humidityRatio: HumidityRatio,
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
