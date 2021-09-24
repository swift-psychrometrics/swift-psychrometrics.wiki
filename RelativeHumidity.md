# RelativeHumidity

Represents relative humidity as a percentage.  These are stored and initialized in their whole number state and you can access
the decimal equivalent through the the `RelativeHumidity.fraction ` property.

``` swift
public struct RelativeHumidity: Equatable 
```

> 

``` 
let humidity = 50%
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

### `init(_:)`

Create a new `RelativeHumidity` with the given value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The percentage.

### `init(temperature:dewPoint:)`

Calculates the relative humidity based on the dry-bulb temperature and dew-point temperatures.

``` swift
public init(temperature: Temperature, dewPoint: Temperature) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - dewPoint: The dew-point temperature.

### `init(dryBulb:vaporPressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    vaporPressure: VaporPressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init(dryBulb:ratio:pressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init(dryBulb:pressure:units:)`

Calculates the relative humidity based on the dry-bulb temperature and dew-point temperatures.

``` swift
public init(
    dryBulb temperature: Temperature,
    pressure vaporPressure: VaporPressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - partialPressure: The partial pressure (vapor pressure).
  - units: The units of measure, if not supplied then this defaults to `Core.environment` units.

## Properties

### `rawValue`

The relative humidity value.

``` swift
public var rawValue: Double
```

### `fraction`

The relative humidity as a decimal.

``` swift
public var fraction: Double 
```
