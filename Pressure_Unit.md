# Pressure.Unit

Represents the different symbols / units of measure for `Pressure`.

``` swift
public enum Unit: String, Equatable, Hashable, CaseIterable 
```

## Inheritance

`CaseIterable`, [`DefaultUnitRepresentable`](./DefaultUnitRepresentable), `Equatable`, `Hashable`, `String`, [`UnitOfMeasure`](./UnitOfMeasure)

## Nested Type Aliases

### `Container`

``` swift
public typealias Container = Pressure
```

## Enumeration Cases

### `atmosphere`

``` swift
case atmosphere
```

### `bar`

``` swift
case bar
```

### `inchesWater`

``` swift
case inchesWater
```

### `millibar`

``` swift
case millibar
```

### `pascals`

``` swift
case pascals
```

### `psi`

``` swift
case psi
```

### `torr`

``` swift
case torr
```

## Properties

### `` `default` ``

``` swift
public static var `default`: Self = .psi
```

### `symbol`

``` swift
public var symbol: String 
```

### `keyPath`

``` swift
public var keyPath: WritableKeyPath<Pressure, Double> 
```
