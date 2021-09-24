# Length.Unit

Represents unit of measure used in a `Length`.

``` swift
public enum Unit: String, Equatable, Codable, Hashable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Codable`, `Equatable`, `Hashable`, `String`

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

### `symbol`

The symbol string for the unit of length.

``` swift
public var symbol: String 
```

## Methods

### `defaultFor(units:)`

``` swift
public static func defaultFor(units: PsychrometricEnvironment.Units) -> Length.Unit 
```
