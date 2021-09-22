# Condition

``` swift
public struct Condition 
```

## Initializers

### `init(temperature:humidity:altitude:)`

``` swift
public init(
    temperature: Temperature,
    humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) 
```

## Properties

### `temperature`

``` swift
public var temperature: Temperature
```

### `humidity`

``` swift
public var humidity: RelativeHumidity
```

### `altitude`

``` swift
public var altitude: Length
```

### `enthalpy`

``` swift
public var enthalpy: EnthalpyOf<MoistAir> 
```
