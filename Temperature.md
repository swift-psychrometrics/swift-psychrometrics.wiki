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

### `init(enthalpy:ratio:)`

Calculate the `Temperature` for the given enthalpy and humidity ratio.

``` swift
public init(
    enthalpy: Enthalpy,
    ratio humidityRatio: HumidityRatio
  ) 
```

#### Parameters

  - enthalpy: The enthalpy to solve the temperature for.
  - humidityRatio: The humidity ration to solve the temperature for.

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

### `enthalpy(at:altitude:)`

Calculates the `Enthalpy` for the temperature at a given relative humidity and altitude.

``` swift
public func enthalpy(
    at humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) -> Enthalpy 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

### `enthalpy(at:pressure:)`

Calculates the `Enthalpy` for the temperature at a given relative humidity and pressure.

``` swift
public func enthalpy(
    at humidity: RelativeHumidity,
    pressure totalPressure: Pressure
  ) -> Enthalpy 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - totalPressure: The pressure of the air.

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
