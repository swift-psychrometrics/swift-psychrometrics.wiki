# TemperatureUnit

Represents the units of measure for a `Temperature`.

``` swift
public enum TemperatureUnit: String, Equatable, CaseIterable, Codable, Hashable 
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

### `temperatureKeyPath`

``` swift
public var temperatureKeyPath: WritableKeyPath<Temperature, Double> 
```
