# DewPoint

Represents / calculates the dew-point.

``` swift
public struct DewPoint: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(temperature:humidity:)`

Creates a new `DewPoint` for the given temperature and humidity.

``` swift
public init(temperature: Temperature, humidity: RelativeHumidity) 
```

#### Parameters

  - temperature: The temperature.
  - humidity: The relative humidity.

### `init(temperature:)`

Creates a new `DewPoint` as the temperaure given.

``` swift
public init(temperature: Temperature) 
```

#### Parameters

  - temperature: The dew-point temperature to set on the instance.

## Properties

### `temperature`

The dew-point temperature for this instance.

``` swift
public var temperature: Temperature 
```
