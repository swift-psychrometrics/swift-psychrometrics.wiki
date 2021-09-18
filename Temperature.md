# Temperature

Represents / calculates temperature in SI and IP units as well as scientific / absolute units.

``` swift
public struct Temperature: Equatable, Hashable 
```

## Inheritance

`AdditiveArithmetic`, `Comparable`, `Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Hashable`, `Numeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double.Magnitude
```

## Initializers

### `init(_:units:)`

``` swift
public init(_ value: Double, units: TemperatureUnit = Self.defaultUnits) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```

## Properties

### `defaultUnits`

``` swift
public static var defaultUnits: TemperatureUnit = .fahrenheit
```

### `rawValue`

``` swift
public private(set) var rawValue: Double
```

### `units`

``` swift
public private(set) var units: TemperatureUnit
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

### `zero`

``` swift
public static var zero: Temperature 
```

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Methods

### `dewPoint(humidity:)`

Calculate the `DewPoint` of our current value given the humidity.

``` swift
public func dewPoint(humidity: RelativeHumidity) -> DewPoint 
```

#### Parameters

  - humidity: The relative humidity to use to calculate the dew-point.

### `enthalpy(humidity:altitude:)`

Calculates the enthalpy for the temperature at a given relative humidity and altitude.

``` swift
public func enthalpy(humidity: RelativeHumidity, altitude: Length) -> Enthalpy 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

### `enthalpy(humidity:pressure:)`

Calculates the enthalpy for the temperature at a given relative humidity and pressure.

``` swift
public func enthalpy(humidity: RelativeHumidity, pressure: Pressure) -> Enthalpy 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - pressure: The pressure of the air.

### `grains(humidity:altitude:)`

Calculates the `GrainsOfMoisture` for the temperature at the given humidity and altitude.

``` swift
public func grains(humidity: RelativeHumidity, altitude: Length = .seaLevel) -> GrainsOfMoisture 
```

#### Parameters

  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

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

### `wetBulb(humidity:)`

Calculate the wet-bulb temperature for the given relative humidity.

``` swift
public func wetBulb(humidity: RelativeHumidity) -> WetBulb 
```

#### Parameters

  - humidity: The relative humidity.

## Operators

### `-`

``` swift
public static func - (lhs: Temperature, rhs: Temperature) -> Temperature 
```

### `+`

``` swift
public static func + (lhs: Temperature, rhs: Temperature) -> Temperature 
```

### `<`

``` swift
public static func < (lhs: Temperature, rhs: Temperature) -> Bool 
```

### `*`

``` swift
public static func * (lhs: Temperature, rhs: Temperature) -> Temperature 
```

### `*=`

``` swift
public static func *= (lhs: inout Temperature, rhs: Temperature) 
```
