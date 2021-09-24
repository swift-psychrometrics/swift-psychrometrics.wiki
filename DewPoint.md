# Extensions on DewPoint

## Initializers

### `init(dryBulb:ratio:pressure:units:)`

Create a new `DewPoint` for the given dry bulb temperature, humidity ratio, and atmospheric pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

#### Parameters

  - temperature: The dry bulb temperature.
  - humidityRatio: The humidity ratio.
  - totalPressure: The atmospheric pressure.
  - units: The units to solve for, if not supplied then `Core.environment` units will be used.

### `init(dryBulb:wetBulb:pressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    wetBulb: WetBulb,
    pressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init(dryBulb:vaporPressure:units:)`

Create a new `DewPoint` from the given dry bulb temperature and vapor pressure.

``` swift
public init(
    dryBulb temperature: Temperature,
    vaporPressure pressure: VaporPressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

**Reference**: ASHRAE Handbook - Fundamentals (2017) ch. 1 eqn. 5 and 6

> 

#### Parameters

  - temperature: The dry bulb temperature.
  - pressure: The partial pressure of water vapor in moist air.

### `init(for:at:)`

Creates a new `DewPoint` for the given dry bulb temperature and humidity.

``` swift
public init(
    for dryBulb: Temperature,
    at humidity: RelativeHumidity
  ) 
```

#### Parameters

  - dryBulb: The temperature.
  - humidity: The relative humidity.
