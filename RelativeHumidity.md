# RelativeHumidity

Represents relative humidity as a percentage.

``` swift
public struct RelativeHumidity: Equatable 
```

> 

``` 
let humidity = 50%
```

## Inheritance

`Equatable`

## Initializers

### `init(_:)`

Create a new `RelativeHumidity` with the given value.

``` swift
public init(_ rawValue: Percentage) 
```

#### Parameters

  - rawValue: The percentage.

### `init(temperature:dewPoint:)`

Calculates the relative humidity based on the dry-bulb temperature and dew-point temperatures.

``` swift
public init(temperature: Temperature, dewPoint: Temperature) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - dewPoint: The dew-point temperature.

## Properties

### `rawValue`

The relative humidity value.

``` swift
public var rawValue: Double 
```

### `fraction`

The relative humidity as a decimal.

``` swift
public var fraction: Double 
```
