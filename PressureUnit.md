# PressureUnit

Represents the different symbols / units of measure for `Pressure`.

``` swift
public enum PressureUnit: String, Equatable, Hashable, CaseIterable 
```

## Inheritance

`CaseIterable`, `Equatable`, `Hashable`, `String`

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

### `symbol`

``` swift
public var symbol: String 
```

### `title`

``` swift
public var title: String 
```

### `pressureKeyPath`

``` swift
public var pressureKeyPath: WritableKeyPath<Pressure, Double> 
```
