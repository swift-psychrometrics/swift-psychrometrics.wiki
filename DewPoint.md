# DewPoint

Represents / calculates the dew-point.

``` swift
public struct DewPoint 
```

## Inheritance

[`NumericType`](./NumericType), [`RawValueInitializable`](./RawValueInitializable)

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

### `init(temperature:humidity:)`

Creates a new `DewPoint` for the given temperature and humidity.

``` swift
public init(temperature: Temperature, humidity: RelativeHumidity) 
```

#### Parameters

  - temperature: The temperature.
  - humidity: The relative humidity.

### `init(_:)`

Creates a new `DewPoint` as the temperaure given.

``` swift
public init(_ value: Temperature) 
```

#### Parameters

  - temperature: The dew-point temperature to set on the instance.

## Properties

### `rawValue`

``` swift
public var rawValue: Temperature
```

## Methods

### `calculate(for:at:)`

``` swift
public static func calculate(for temperature: Temperature, at humidity: RelativeHumidity)
    -> Temperature
```
