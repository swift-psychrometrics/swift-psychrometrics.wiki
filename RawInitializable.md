# RawInitializable

A raw representable type that has a non-fallable initializer.

``` swift
public protocol RawInitializable: RawRepresentable 
```

## Inheritance

`RawRepresentable`

## Default Implementations

### `init?(rawValue:)`

``` swift
public init?(rawValue: RawValue) 
```

  - SeeAlso: `RawRepresentable`

## Requirements

### init(\_:​)

Create a concrete instance with the given raw value.

``` swift
init(_ value: RawValue)
```

#### Parameters

  - value: The raw value for the instance.
