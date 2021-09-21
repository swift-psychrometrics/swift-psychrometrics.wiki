# HumidityRatio

``` swift
public struct HumidityRatio: Equatable 
```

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

``` swift
public init(_ value: Double) 
```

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

### `init(for:with:)`

The  humidity ratio of the air for the given total pressure and partial pressure.

``` swift
public init(
    for totalPressure: Pressure,
    with partialPressure: Pressure
  ) 
```

#### Parameters

  - totalPressure: The total pressure of the air.
  - partialPressure: The partial pressure of the air.

### `init(for:with:at:)`

The humidity ratio of the air for the given temperature, humidity, and altitude.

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
  - altitude: The altitude of the air.

### `init(for:with:at:)`

The humidity ratio of the air for the given temperature, humidity, and pressure.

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

## Properties

### `rawValue`

``` swift
public var rawValue: Double
```
