# Types

  - [Length.Unit](./Length_Unit):
    Represents unit of measure used in a `Length`.
  - [Pressure.Unit](./Pressure_Unit):
    Represents the units of measure for `Pressure`.
  - [PsychrometricEnvironment.Units](./PsychrometricEnvironment_Units):
    Represents unit of measure used in calculations \[SI\] or \[IP\].
  - [Temperature.Unit](./Temperature_Unit):
    Represents the units of measure for a `Temperature`.
  - [DensityUnits](./DensityUnits):
    The units of measure for a `Density` type.
  - [EnthalpyUnits](./EnthalpyUnits)
  - [SpecificVolumeUnits](./SpecificVolumeUnits)
  - [Length](./Length):
    Represents a unit of length in both SI and IP units.
  - [Air](./Air):
    Namespace for calculations that can work on dry air.
  - [DryAir](./DryAir):
    Namespace for calculations that can work on dry air.
  - [MoistAir](./MoistAir):
    Namespace for calculations that can work on moist air.
  - [Water](./Water):
    Namespace for calculations that can work on water.
  - [Pressure](./Pressure):
    Represents / calculates pressure for different units.
  - [PsychrometricEnvironment](./PsychrometricEnvironment)
  - [RelativeHumidity](./RelativeHumidity):
    Represents relative humidity as a percentage.  These are stored and initialized in their whole number state and you can access
    the decimal equivalent through the the `RelativeHumidity.fraction ` property.
  - [Temperature](./Temperature):
    Represents a temperature in SI and IP units as well as scientific / absolute units.
  - [Density](./Density):
    Represents the mass per unit of volume.
  - [DewPointType](./DewPointType):
    Represents / calculates the dew-point.
  - [Enthalpy](./Enthalpy)
  - [Condition](./Condition)
  - [ConditionEnvelope](./ConditionEnvelope)
  - [PressureEnvelope](./PressureEnvelope)
  - [TemperatureEnvelope](./TemperatureEnvelope)
  - [GrainsOfMoisture](./GrainsOfMoisture):
    Represents / calculates the grains of moisture for air.
  - [HumidityRatio](./HumidityRatio):
    Represents the humidity ratio (or mixing ratio) of a given moist air sample.
  - [SaturationPressureType](./SaturationPressureType)
  - [SpecificHeat](./SpecificHeat):
    Represents / calculates the specific heat of water.
  - [SpecificHumidity](./SpecificHumidity):
    Represents the specific humidity of moist air, which is defined as the ratio of the mass of water vapor to the total
    mass of the moist air sample.
  - [SpecificVolume](./SpecificVolume):
    Represents the specific volume of air for the conditions.
  - [VaporPressureType](./VaporPressureType)
  - [WetBulbType](./WetBulbType):
    // Represents / calculates the wet-bulb temperature for the given temperature and relative humidity.

# Protocols

  - [Divisible](./Divisible):
    A type that supports division.
  - [NumericType](./NumericType):
    Represents the numeric operations by most of the types the library exposes.  Because a lot of the types also have unit of measure
    conversions some of the operations are safe given the units are the same.  If the units are not the same, we try to do the right thing
    and convert them to a unified type based on the units for the left side of the operation.  If you are programatically creating values then
    it is recommended to work on the underlying raw value of the type.
  - [RawNumericType](./RawNumericType):
    Represents a type that is both a `NumericType` and `RawInitializable`.
  - [NumericWithUnitOfMeasureRepresentable](./NumericWithUnitOfMeasureRepresentable):
    Represents a number that also has a unit of measure associated with it.  It should have the ability
    to convert the raw value to a different unit of measure for the type.
  - [NumberWithUnitOfMeasure](./NumberWithUnitOfMeasure):
    Represents a type that is `NumericWithUnitOfMeasureRepresentable` and `RawInitializable`.
  - [RawInitializable](./RawInitializable):
    A raw representable type that has a non-failable initializer.
  - [UnitOfMeasure](./UnitOfMeasure):
    Represents the default contract for the unit of measures for this library.

# Global Typealiases

  - [DensityOf](./DensityOf)
  - [DewPoint](./DewPoint)
  - [EnthalpyOf](./EnthalpyOf)
  - [SaturationPressure](./SaturationPressure)
  - [SpecificVolumeOf](./SpecificVolumeOf)
  - [VaporPressure](./VaporPressure)
  - [WetBulb](./WetBulb)

# Global Functions

  - [totalDeliveredHeat(\_:​\_:​airflow:​)](./totalDeliveredHeat\(____airflow_\))
  - [totalDeliveredHeat(\_:​airflow:​)](./totalDeliveredHeat\(__airflow_\))
  - [totalDeliveredHeat(supply:​return:​airflow:​)](./totalDeliveredHeat\(supply_return_airflow_\))
  - [XCTApproximatelyEqual(\_:​\_:​tolerance:​message:​file:​line:​)](./XCTApproximatelyEqual\(____tolerance_message_file_line_\))
  - [XCTApproximatelyEqual(\_:​\_:​tolerance:​message:​file:​line:​)](./XCTApproximatelyEqual\(____tolerance_message_file_line_\))

# Global Variables

  - [environment](./environment):
    The default  global environment settings.

# Operators

  - [%](./%25)

# Extensions

  - [DewPoint](./DewPoint)
  - [SaturationPressure](./SaturationPressure)
  - [VaporPressure](./VaporPressure)
  - [WetBulb](./WetBulb)
