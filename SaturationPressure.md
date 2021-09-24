# Extensions on SaturationPressure

## Initializers

### `init(at:units:)`

Calculate the saturation pressure of air at a given temperature.

``` swift
public init(
    at temperature: Temperature,
    units: PsychrometricEnvironment.Units? = nil
  ) 
```

Often defined / denoted as `pws`, in the ASHRAE Fundamentels (2017).  These calculations often
do not line up exactly to the tables published in ASHRAE Fundamentals, they are mostly within the
300 ppm tolerance set forth in the book, however they drift further at very high and very low temperature.

> 

#### Parameters

  - temperature: The temperature to calculate the saturation pressure of.
  - units: The unit of measure to solve the pressure for, if not supplied then will default to `Core.environment` units.

## Methods

### `saturationPressureDerivative(at:units:)`

Helper to calculate the saturation pressure derivative of air at a given temperature.  This is the reverse of
saturation pressure.

``` swift
public static func saturationPressureDerivative(
    at temperature: Temperature,
    units: PsychrometricEnvironment.Units? = nil
  ) -> Pressure 
```

#### Parameters

  - temperature: The temperature to calculate the saturation pressure of.
  - units: The unit of measure to solve the pressure for, if not supplied then will default to `Core.environment` units.
