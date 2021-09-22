# Enthalpy

``` swift
public struct Enthalpy<T> 
```

## Inheritance

[`NumberWithUnitOfMeasure`](./NumberWithUnitOfMeasure)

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
public typealias Units = EnthalpyUnits
```

## Initializers

### `init(_:units:)`

Create a new `Enthalpy` for the given raw value.

``` swift
public init(_ value: Double, units: EnthalpyUnits = .default) 
```

#### Parameters

  - value: The raw value for the enthalpy.
  - units: The unit of measure for the raw value.

## Properties

### `rawValue`

The enthalpy of the air based on input state.

``` swift
public private(set) var rawValue: Double
```

### `units`

The units of measure for the raw value.

``` swift
public private(set) var units: EnthalpyUnits
```

## Methods

### `keyPath(for:)`

``` swift
public static func keyPath(for units: EnthalpyUnits) -> WritableKeyPath<Enthalpy<T>, Double> 
```
