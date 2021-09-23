# SpecificVolume

Represents the specific volume of air for the conditions.

``` swift
public struct SpecificVolume<T> 
```

Often represented by the symbol `v` in ASHRAE - Fundamentals (2017)

## Inheritance

[`NumberWithUnitOfMeasure`](./NumberWithUnitOfMeasure)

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

### `Units`

``` swift
public typealias Units = SpecificVolumeUnits
```

## Initializers

### `init(_:units:)`

``` swift
public init(_ value: Double, units: SpecificVolumeUnits = .default) 
```

## Properties

### `rawValue`

The raw value for the volume.

``` swift
public private(set) var rawValue: Double
```

### `units`

The unit of measure for the raw value.

``` swift
public private(set) var units: SpecificVolumeUnits
```

## Methods

### `keyPath(for:)`

``` swift
public static func keyPath(for units: SpecificVolumeUnits) -> WritableKeyPath<
    SpecificVolume<T>, Double
  > 
```
