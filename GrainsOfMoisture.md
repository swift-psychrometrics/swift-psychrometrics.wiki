# GrainsOfMoisture

Represents / calculates the grains of moisture for air.

``` swift
public struct GrainsOfMoisture: Equatable 
```

## Inheritance

`Equatable`

## Initializers

### `init(temperature:humidity:altitude:)`

Create a new `GrainsOfMoisture` with the given temperature, humidity, and altitude.

``` swift
public init(
    temperature: Temperature,
    humidity: RelativeHumidity,
    altitude: Length = .seaLevel
  ) 
```

#### Parameters

  - temperature: The temperature of the air.
  - humidity: The relative humidity of the air.
  - altitude: The altitude of the air.

## Properties

### `altitude`

The altitude of the air.

``` swift
public var altitude: Length
```

### `temperature`

The temperature of the air.

``` swift
public var temperature: Temperature
```

### `humidity`

The relative humidity of the air.

``` swift
public var humidity: RelativeHumidity
```

### `moleWeightWater`

Constant for the mole weight of water.

``` swift
public let moleWeightWater = 18.02
```

### `moleWeightAir`

Constant for the mole weight of air.

``` swift
public let moleWeightAir = 28.85
```

### `vaporPressure`

The vapor pressure of the air.

``` swift
public var vaporPressure: Pressure 
```

### `ambientPressure`

The ambient pressure of the air.

``` swift
public var ambientPressure: Pressure 
```

### `saturationHumidity`

The saturation humidity of the air.

``` swift
public var saturationHumidity: Double 
```

### `rawValue`

The calculated grains per pound of air.

``` swift
public var rawValue: Double 
```
