# PsychrometricEnvironment

``` swift
public struct PsychrometricEnvironment 
```

## Properties

### `maximumIterationCount`

Maximum iteration count for iterative methods.

``` swift
public var maximumIterationCount: Int = 100
```

### `minimumHumidityRatio`

Ensures humidity ratios are non-negative values.

``` swift
public var minimumHumidityRatio: Double = 1e-7
```

### `temperatureTolerance`

Temperature tolerance for iterative temperature calculations.

``` swift
public var temperatureTolerance: Temperature 
```

### `units`

The unit of measure.

``` swift
public var units: Units = .imperial
```

## Methods

### `freezingPointOfWater(for:)`

Returns the freezing point of water for the given units.

``` swift
public func freezingPointOfWater(for units: Units) -> Temperature 
```

#### Parameters

  - units: The units to return the freezing point of water for.

### `triplePointOfWater(for:)`

Returns the triple point of water for the given units.

``` swift
public func triplePointOfWater(for units: Units) -> Temperature 
```

#### Parameters

  - units: The units to return the triple point of water for.

### `pressureBounds(for:)`

Returns the temperature bounds for calculating saturation pressures for the given units.

``` swift
public func pressureBounds(for units: Units) -> (low: Temperature, high: Temperature) 
```

#### Parameters

  - units: The units to return the bounds for.

### `universalGasConstant(for:)`

Returns the universal gas constant for the given units.

``` swift
public static func universalGasConstant(for units: Units) -> Double 
```

#### Parameters

  - units: The units to return the triple point of water for.
