# WetBulb

Represents / calculates the wet-bulb temperature for the given temperature and relative humidity.

``` swift
@dynamicMemberLookup
public struct WetBulb 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Temperature.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Temperature.IntegerLiteralType
```

## Initializers

### `init(dryBulb:ratio:pressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) throws 
```

### `init?(dryBulb:humidity:pressure:units:)`

Create a new `WetBulb` for the given temperature and relative humidity.

``` swift
public init?(
    dryBulb temperature: Temperature,
    humidity relativeHumidity: RelativeHumidity,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

  - 
#### Parameters

  - temperature: The temperature to calculate wet-bulb for.
  - relativeHumidity: The relative humidity.
  - totalPressure: The atmospheric pressure.

### `init(_:)`

Create a new `WetBulb` for the given temperature.

``` swift
public init(_ value: Temperature) 
```

#### Parameters

  - value: The temperature for the wet bulb.

## Properties

### `rawValue`

``` swift
public var rawValue: Temperature
```

### `temperature`

``` swift
public var temperature: Temperature 
```
