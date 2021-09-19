# Length.Unit

Represents unit of measure used in a `Length`.

``` swift
public enum Unit: String, Equatable, Codable, Hashable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Codable`, [`DefaultUnitRepresentable`](./DefaultUnitRepresentable), `Equatable`, `Hashable`, `String`, [`UnitOfMeasure`](./UnitOfMeasure)

## Nested Type Aliases

### `Container`

``` swift
public typealias Container = Length
```

## Enumeration Cases

### `centimeters`

``` swift
case centimeters = "cm"
```

### `meters`

``` swift
case meters = "m"
```

### `feet`

``` swift
case feet = "ft"
```

### `inches`

``` swift
case inches = "in"
```

## Properties

### `` `default` ``

``` swift
public static var `default`: Self = .feet
```

### `symbol`

The symbol string for the unit of length.

``` swift
public var symbol: String 
```

### `keyPath`

The key-path on a `Length` for the units.

``` swift
public var keyPath: WritableKeyPath<Length, Double> 
```
