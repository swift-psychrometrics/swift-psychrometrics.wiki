# SpecificVolumeUnits

``` swift
public enum SpecificVolumeUnits: String, UnitOfMeasure 
```

## Inheritance

`String`, [`UnitOfMeasure`](./UnitOfMeasure)

## Enumeration Cases

### `cubicFeetPerPound`

``` swift
case cubicFeetPerPound = "ft^3/lb"
```

### `cubicMeterPerKilogram`

``` swift
case cubicMeterPerKilogram = "m^3/kg"
```

## Methods

### `defaultFor(units:)`

``` swift
public static func defaultFor(units: PsychrometricEnvironment.Units) -> Self 
```
