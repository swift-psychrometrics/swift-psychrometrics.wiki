# Length

Represents a unit of length in both SI and IP units.

``` swift
public struct Length: Hashable 
```

## Inheritance

`Hashable`, [`NumberWithUnitOfMeasure`](./NumberWithUnitOfMeasure)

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

### `Units`

``` swift
public typealias Units = Unit
```

## Initializers

### `init(_:units:)`

Create a new `Length` with the given value and units.

``` swift
public init(
    _ value: Double = 0,
    units: Unit = .default
  ) 
```

#### Parameters

  - value: The value of the length.
  - units: The unit of measure for the length.

## Properties

### `rawValue`

The raw value of the length for the units set on the instance.

``` swift
public private(set) var rawValue: Double
```

### `units`

The unit of measure for the lenght set on the instance.

``` swift
public private(set) var units: Unit
```

### `centimeters`

Access / convert the length in centimeters.

``` swift
public var centimeters: Double 
```

### `feet`

Access / convert the length in feet.

``` swift
public var feet: Double 
```

### `inches`

Access / convert the length in inches.

``` swift
public var inches: Double 
```

### `meters`

Access / convert the length in meters.

``` swift
public var meters: Double 
```

### `seaLevel`

``` swift
public static var seaLevel: Self 
```

## Methods

### `centimeters(_:)`

Create a new `Length` with the given centimeter value.

``` swift
public static func centimeters(_ value: Double) -> Length 
```

#### Parameters

  - value: The centimeters of the length.

### `feet(_:)`

Create a new `Length` with the given feet value.

``` swift
public static func feet(_ value: Double) -> Length 
```

#### Parameters

  - value: The feet of the length.

### `inches(_:)`

Create a new `Length` with the given inches value.

``` swift
public static func inches(_ value: Double) -> Length 
```

#### Parameters

  - value: The inches of the length.

### `meters(_:)`

Create a new `Length` with the given meters value.

``` swift
public static func meters(_ value: Double) -> Length 
```

#### Parameters

  - value: The meters of the length.

### `keyPath(for:)`

The key-path on a `Length` for the units.

``` swift
public static func keyPath(for units: Unit) -> WritableKeyPath<Length, Double> 
```
