# WetBulb

Represents / calculates the wet-bulb temperature for the given temperature and relative humidity.

``` swift
public struct WetBulb: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(temperature:humidity:)`

Create a new `WetBulb` for the given temperature and relative humidity.

``` swift
public init(temperature: Temperature, humidity: RelativeHumidity) 
```

#### Parameters

  - temperature: The temperature to calculate wet-bulb for.
  - humidity: The relative humidity.

## Properties

### `temperature`

Access the calculated wet-bulb temperature.

``` swift
public var temperature: Temperature 
```
