# Pressure.Unit

Represents the units of measure for `Pressure`.

``` swift
public enum Unit: String, Equatable, Hashable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Equatable`, `Hashable`, `String`

## Enumeration Cases

### `atmosphere`

``` swift
case atmosphere = "atm"
```

### `bar`

``` swift
case bar = "bar"
```

### `inchesWater`

``` swift
case inchesWater = "inH2O"
```

### `millibar`

``` swift
case millibar = "mb"
```

### `pascals`

``` swift
case pascals = "Pa"
```

### `psi`

``` swift
case psi = "psi"
```

### `torr`

``` swift
case torr = "torr"
```

## Properties

### `symbol`

``` swift
public var symbol: String 
```

## Methods

### `defaultFor(units:)`

``` swift
public static func defaultFor(units: PsychrometricEnvironment.Units) -> Self 
```
