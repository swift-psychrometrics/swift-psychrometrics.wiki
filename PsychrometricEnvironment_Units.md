# PsychrometricEnvironment.Units

Represents unit of measure used in calculations \[SI\] or \[IP\].

``` swift
public enum Units: String, CaseIterable 
```

## Inheritance

`CaseIterable`, `String`

## Enumeration Cases

### `metric`

``` swift
case metric, imperial
```

### `imperial`

``` swift
case metric, imperial
```

## Properties

### `isImperial`

Convenience for telling if the units are imperial units.

``` swift
public var isImperial: Bool 
```
