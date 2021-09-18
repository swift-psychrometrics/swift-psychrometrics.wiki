# Pressure

Represents / calculates pressure for different units.

``` swift
public struct Pressure: Hashable 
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
public init(_ value: Double = 0, units: PressureUnit = Self.defaultUnits) 
```

### `init(altitude:)`

Create a new `Pressure` for the given altitude.

``` swift
public init(altitude: Length) 
```

#### Parameters

  - altitude: The altitude to calculate the pressure.

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T: BinaryInteger 
```

## Properties

### `defaultUnits`

``` swift
public static var defaultUnits: PressureUnit = .psi
```

### `rawValue`

``` swift
public private(set) var rawValue: Double
```

### `units`

``` swift
public private(set) var units: PressureUnit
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

### `inchesWaterColumn`

Access / calculate the pressure as inches of water column.

``` swift
public var inchesWaterColumn: Double 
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

### `magnitude`

``` swift
public var magnitude: Double.Magnitude 
```

## Methods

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

### `inchesWaterColumn(_:)`

Create a new `Pressure` with the given value.

``` swift
public static func inchesWaterColumn(_ value: Double) -> Pressure 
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

### `vaporPressure(at:)`

Calculate the vapor pressure of air at a given temperature.

``` swift
public static func vaporPressure(at temperature: Temperature) -> Pressure 
```

#### Parameters

  - temperature: The temperature to calculate the vapor pressure of.

## Operators

### `==`

``` swift
public static func == (lhs: Pressure, rhs: Pressure) -> Bool 
```

### `<`

``` swift
public static func < (lhs: Pressure, rhs: Pressure) -> Bool 
```

### `-`

``` swift
public static func - (lhs: Pressure, rhs: Pressure) -> Pressure 
```

### `+`

``` swift
public static func + (lhs: Pressure, rhs: Pressure) -> Pressure 
```

### `*`

``` swift
public static func * (lhs: Pressure, rhs: Pressure) -> Pressure 
```

### `*=`

``` swift
public static func *= (lhs: inout Pressure, rhs: Pressure) 
```
