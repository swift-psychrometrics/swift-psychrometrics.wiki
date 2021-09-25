# DensityUnits

The units of measure for a `Density` type.

``` swift
public enum DensityUnits: String, UnitOfMeasure 
```

## Inheritance

`String`, [`UnitOfMeasure`](./UnitOfMeasure)

## Enumeration Cases

### `poundsPerCubicFoot`

``` swift
case poundsPerCubicFoot = "lb/ft^3"
```

### `kilogramPerCubicMeter`

``` swift
case kilogramPerCubicMeter = "kg/m^3"
```

## Methods

### `defaultFor(units:)`

``` swift
public static func defaultFor(units: PsychrometricEnvironment.Units) -> Self 
```
