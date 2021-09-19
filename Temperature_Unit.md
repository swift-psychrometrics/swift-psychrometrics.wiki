# Temperature.Unit

Represents the units of measure for a `Temperature`.

``` swift
public enum Unit: String, Equatable, CaseIterable, Codable, Hashable 
```

## Inheritance

`CaseIterable`, `Codable`, `Equatable`, `Hashable`, `String`, [`UnitOfMeasure`](./UnitOfMeasure), [`DefaultUnitRepresentable`](./DefaultUnitRepresentable)

## Nested Type Aliases

### `Container`

``` swift
public typealias Container = Temperature
```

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

### `` `default` ``

``` swift
public static var `default`: Self = .fahrenheit
```

### `symbol`

``` swift
public var symbol: String 
```

### `keyPath`

``` swift
public var keyPath: WritableKeyPath<Temperature, Double> 
```
