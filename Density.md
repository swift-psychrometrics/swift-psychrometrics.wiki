# Density

Represents / calculates the density of dry-air or water.

``` swift
public struct Density: Equatable 
```

## Inheritance

`Equatable`

## Properties

### `rawValue`

The calcuated value based on the input.

``` swift
public var rawValue: Double 
```

## Methods

### `dryAir(at:pressure:)`

Create a new `Density` for dry-air given a temperature and pressure.

``` swift
public static func dryAir(
    at temperature: Temperature, pressure: Pressure = .init(altitude: .seaLevel)
  ) -> Density 
```

#### Parameters

  - temperature: The temperature of the air.
  - pressure: The pressure of the air.

### `dryAir(at:altitude:)`

Create a new `Density` for dry-air given a temperature and altitude.

``` swift
public static func dryAir(at temperature: Temperature, altitude: Length) -> Density 
```

#### Parameters

  - temperature: The temperature of the air.
  - altitude: The altitude of the air.

### `water(at:)`

Create a new `Density` for water given a temperature.

``` swift
public static func water(at temperature: Temperature) -> Density 
```

#### Parameters

  - temperature: The temperature of the water.
