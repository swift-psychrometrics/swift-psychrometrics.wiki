# Extensions on WetBulb

## Initializers

### `init?(dryBulb:ratio:pressure:units:)`

``` swift
public init?(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init?(dryBulb:humidity:pressure:units:)`

Create a new `WetBulb` for the given temperature and relative humidity.

``` swift
public init?(
    dryBulb temperature: Temperature,
    humidity relativeHumidity: RelativeHumidity,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

  - 
#### Parameters

  - temperature: The temperature to calculate wet-bulb for.
  - relativeHumidity: The relative humidity.
  - totalPressure: The atmospheric pressure.
