# LengthUnit

Represents a symbol for a unit of length.

``` swift
public enum LengthUnit: String, Equatable, Codable, Hashable, CaseIterable 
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

``` swift
public var symbol: String 
```

### `lengthKeyPath`

``` swift
public var lengthKeyPath: WritableKeyPath<Length, Double> 
```
