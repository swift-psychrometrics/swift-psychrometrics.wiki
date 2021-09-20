# Pressure

Represents / calculates pressure for different units.

``` swift
public struct Pressure: Hashable 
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

``` swift
public init(_ value: Double = 0, units: Unit = .default) 
```

### `init(altitude:)`

Create a new `Pressure` for the given altitude.

``` swift
public init(altitude: Length) 
```

#### Parameters

  - altitude: The altitude to calculate the pressure.

## Properties

### `rawValue`

``` swift
public private(set) var rawValue: Double
```

### `units`

``` swift
public private(set) var units: Unit
```

### `atmosphere`

Access / calculate the pressure as atmosphere.

``` swift
public var atmosphere: Double 
```

### `bar`

Access / calculate the pressure as bar.

``` swift
public var bar: Double 
```

### `inchesWater`

Access / calculate the pressure as inches of water column.

``` swift
public var inchesWater: Double 
```

### `millibar`

Access / calculate the pressure as millibar.

``` swift
public var millibar: Double 
```

### `pascals`

Access / calculate the pressure as pascals.

``` swift
public var pascals: Double 
```

### `psi`

Access / calculate the pressure as psi guage.

``` swift
public var psi: Double 
```

### `torr`

Access / calculate the pressure as torr.

``` swift
public var torr: Double 
```

## Methods

### `partialPressure(for:at:)`

Calculates the partial pressure of air for the given temperature and humidity.

``` swift
public static func partialPressure(
    for temperature: Temperature,
    at humidity: RelativeHumidity
  ) -> Pressure 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.

### `saturationPressure(at:)`

``` swift
public static func saturationPressure(at temperature: Temperature) -> Pressure 
```

### `vaporPressure(at:)`

Calculate the vapor pressure of air at a given temperature.

``` swift
public static func vaporPressure(at temperature: Temperature) -> Pressure 
```

#### Parameters

  - temperature: The temperature to calculate the vapor pressure of.

### `atmosphere(_:)`

Create a new `Pressure` with the given atmosphere value.

``` swift
public static func atmosphere(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The atmosphere value.

### `bar(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func bar(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The bar value.

### `inchesWater(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func inchesWater(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The inches of water column value.

### `millibar(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func millibar(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The millibar value.

### `pascals(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func pascals(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The pascals value.

### `psi(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func psi(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The psi guage value.

### `torr(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func torr(_ value: Double) -> Pressure 
```

#### Parameters

  - value: The torr value.

### `keyPath(for:)`

``` swift
public static func keyPath(for units: Unit) -> WritableKeyPath<Pressure, Double> 
```
