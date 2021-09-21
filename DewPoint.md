# DewPoint

Represents / calculates the dew-point.

``` swift
@dynamicMemberLookup
public struct DewPoint 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Temperature.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Temperature.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

## Initializers

### `init(_:)`

Creates a new `DewPoint` as the temperaure given.

``` swift
public init(_ value: Temperature) 
```

#### Parameters

  - temperature: The dew-point temperature to set on the instance.

### `init(for:at:)`

Creates a new `DewPoint` for the given temperature and humidity.

``` swift
public init(
    for temperature: Temperature,
    at humidity: RelativeHumidity
  ) 
```

#### Parameters

  - temperature: The temperature.
  - humidity: The relative humidity.

## Properties

### `rawValue`

The raw dew point temperature.

``` swift
public var rawValue: Temperature
```
