# SpecificVolume2

``` swift
public struct SpecificVolume2<T> 
```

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

``` swift
public private(set) var rawValue: Double
```

### `units`

``` swift
public private(set) var units: SpecificVolumeUnits
```

## Methods

### `keyPath(for:)`

``` swift
public static func keyPath(for units: SpecificVolumeUnits) -> WritableKeyPath<
    SpecificVolume2<T>, Double
  > 
```
