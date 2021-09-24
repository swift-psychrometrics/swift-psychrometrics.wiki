# Extensions on VaporPressure

## Initializers

### `init(ratio:pressure:units:)`

Create a new vapor `Pressure` for the given humidity ratio and total pressure.

``` swift
public init(
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - humidityRatio: The humidity ratio
  - totalPressure: The total pressure.
  - units: The units of measure, if not supplied this will default to `Core.environment` units.

### `init(dryBulb:humidity:units:)`

Calculates the partial pressure of air for the given temperature and humidity.

``` swift
public init(
    dryBulb temperature: Temperature,
    humidity relativeHumidity: RelativeHumidity,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - relativeHumidity: The relative humidity of the air.
  - units: The unit of measure to solve the pressure for, if not supplied then will default to `Core.environment` units.
