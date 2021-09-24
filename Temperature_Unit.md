# Temperature.Unit

Represents the units of measure for a `Temperature`.

``` swift
public enum Unit: String, Equatable, CaseIterable, Codable, Hashable 
```

## Inheritance

`CaseIterable`, `Codable`, `Equatable`, `Hashable`, `String`

## Enumeration Cases

### `celsius`

``` swift
case celsius = "°C"
```

### `fahrenheit`

``` swift
case fahrenheit = "°F"
```

### `kelvin`

``` swift
case kelvin = "°K"
```

### `rankine`

``` swift
case rankine = "°R"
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
