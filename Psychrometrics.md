# Psychrometrics

Calculate the psychrometric properties of an air sample.

``` swift
public struct Psychrometrics 
```

## Initializers

### `init(dryBulb:wetBulb:pressure:units:)`

``` swift
public init(
    dryBulb temperature: Temperature,
    wetBulb: WetBulb,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init?(dryBulb:humidity:pressure:units:)`

``` swift
public init?(
    dryBulb temperature: Temperature,
    humidity relativeHumidity: RelativeHumidity,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

### `init?(dryBulb:dewPoint:pressure:units:)`

``` swift
public init?(
    dryBulb temperature: Temperature,
    dewPoint: DewPoint,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

## Properties

### `degreeOfSaturation`

``` swift
public let degreeOfSaturation: Double
```

### `dewPoint`

``` swift
public let dewPoint: DewPoint
```

### `enthalpy`

``` swift
public let enthalpy: EnthalpyOf<MoistAir>
```

### `humidityRatio`

``` swift
public let humidityRatio: HumidityRatio
```

### `relativeHumidity`

``` swift
public let relativeHumidity: RelativeHumidity
```

### `vaporPressure`

``` swift
public let vaporPressure: VaporPressure
```

### `volume`

``` swift
public let volume: SpecificVolumeOf<MoistAir>
```

### `wetBulb`

``` swift
public let wetBulb: WetBulb
```

## Methods

### `degreeOfSaturation(dryBulb:ratio:pressure:units:)`

``` swift
public static func degreeOfSaturation(
    dryBulb temperature: Temperature,
    ratio humidityRatio: HumidityRatio,
    pressure totalPressure: Pressure,
    units: PsychrometricEnvironment.Units? = nil
  ) -> Double 
```
