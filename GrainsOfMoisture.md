# GrainsOfMoisture

Represents / calculates the grains of moisture for air.

``` swift
public struct GrainsOfMoisture 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Double.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Double.FloatLiteralType
```

## Initializers

### `init(_:)`

``` swift
public init(_ value: Double) 
```

### `init(temperature:humidity:pressure:)`

Create a new `GrainsOfMoisture` with the given temperature, humidity, and altitude.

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

Create a new `GrainsOfMoisture` with the given temperature, humidity, and altitude.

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

### `moleWeightWater`

Constant for the mole weight of water.

``` swift
public static let moleWeightWater = 18.02
```

### `moleWeightAir`

Constant for the mole weight of air.

``` swift
public static let moleWeightAir = 28.85
```

### `moleWeightRatio`

Constant for the ratio of the mole weight of water over the mole weight of air.

``` swift
public static let moleWeightRatio = (Self.moleWeightWater / Self.moleWeightAir)
```

### `rawValue`

The calculated grains per pound of air.

``` swift
public var rawValue: Double
```

## Methods

### `saturationHumidity(saturationPressure:totalPressure:)`

``` swift
public static func saturationHumidity(
    saturationPressure: SaturationPressure,
    totalPressure: Pressure
  ) -> Double 
```
