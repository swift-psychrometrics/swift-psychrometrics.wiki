# Types

  - [DensityUnit](./DensityUnit)
  - [Length.Unit](./Length_Unit):
    Represents unit of measure used in a `Length`.
  - [Pressure.Unit](./Pressure_Unit):
    Represents the different symbols / units of measure for `Pressure`.
  - [Temperature.Unit](./Temperature_Unit):
    Represents the units of measure for a `Temperature`.
  - [Density](./Density):
    Represents / calculates the density of dry-air or water.
  - [DewPoint](./DewPoint):
    Represents / calculates the dew-point.
  - [Enthalpy](./Enthalpy):
    Represents / calculates the enthalpy of moist air.
  - [Condition](./Condition)
  - [ConditionEnvelope](./ConditionEnvelope)
  - [GrainsOfMoisture](./GrainsOfMoisture):
    Represents / calculates the grains of moisture for air.
  - [HumidityRatio](./HumidityRatio)
  - [Length](./Length):
    Represents a unit of length in both SI and IP units.
  - [Pressure](./Pressure):
    Represents / calculates pressure for different units.
  - [RelativeHumidity](./RelativeHumidity):
    Represents relative humidity as a percentage.  These are stored and initialized in their whole number state and you can access
    the decimal equivalent through the the `RelativeHumidity.fraction ` property.
  - [SpecificHeat](./SpecificHeat):
    Represents / calculates the specific heat of water.
  - [SpecificHumidity](./SpecificHumidity):
    Represents the specific humidity of moist air.
  - [Temperature](./Temperature):
    Represents / calculates temperature in SI and IP units as well as scientific / absolute units.
  - [WetBulb](./WetBulb):
    Represents / calculates the wet-bulb temperature for the given temperature and relative humidity.

# Protocols

  - [DefaultRepresentable](./DefaultRepresentable):
    Represents a type that can give a default value for itself.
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
    A raw representable type that has a non-fallable initializer.
  - [UnitOfMeasureRepresentable](./UnitOfMeasureRepresentable):
    Represents a unit of measure for a container type.
  - [UnitOfMeasure](./UnitOfMeasure):
    Represents the default contract for the unit of measures for this library.

# Global Functions

  - [totalDeliveredHeat(\_:​\_:​airflow:​)](./totalDeliveredHeat\(____airflow_\))
  - [totalDeliveredHeat(\_:​airflow:​)](./totalDeliveredHeat\(__airflow_\))
  - [totalDeliveredHeat(supply:​return:​airflow:​)](./totalDeliveredHeat\(supply_return_airflow_\))

# Operators

  - [%](./%25)
