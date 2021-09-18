# SpecificHeat

Represents / calculates the specific heat of water.

``` swift
public struct SpecificHeat: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `rawValue`

The calculated specific heat.

``` swift
public var rawValue: Temperature 
```

## Methods

### `water(at:)`

Create a new `SpecificHeat` for water at the given temperature.

``` swift
public static func water(at temperature: Temperature) -> SpecificHeat 
```

#### Parameters

  - temperature: The temperature of the water.
