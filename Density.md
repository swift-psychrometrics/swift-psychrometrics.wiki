# Density

Represents the mass per unit of volume.

``` swift
public struct Density<T> 
```

Often represented by `ρ` in ASHRAE Fundamentals (2017)

## Inheritance

[`RawNumericType`](./RawNumericType)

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

Create a new `Density` with the given raw value.

``` swift
public init(_ value: Double) 
```

#### Parameters

  - value: The raw value of the density.

## Properties

### `rawValue`

The raw value of the density.

``` swift
public var rawValue: Double
```
