# Density

Represents the mass per unit of volume.

``` swift
public struct Density<T> 
```

Often represented by `ρ` in ASHRAE Fundamentals (2017)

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
public typealias Units = DensityUnits
```

## Initializers

### `init(_:units:)`

Create a new `Density` with the given raw value.

``` swift
public init(_ value: Double, units: DensityUnits = .default) 
```

#### Parameters

  - value: The raw value of the density.
  - units: The unit of measure for the raw value.

## Properties

### `rawValue`

The raw value of the density.

``` swift
public private(set) var rawValue: Double
```

### `units`

The units of the raw value.

``` swift
public private(set) var units: DensityUnits
```

## Methods

### `keyPath(for:)`

``` swift
public static func keyPath(for units: DensityUnits) -> WritableKeyPath<Density<T>, Double> 
```
