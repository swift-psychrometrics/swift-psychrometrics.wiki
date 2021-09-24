# TemperatureEnvelope

``` swift
@dynamicMemberLookup
public struct TemperatureEnvelope<T> 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Temperature.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Temperature.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Temperature.Magnitude
```

## Initializers

### `init(temperature:)`

``` swift
public init(temperature: Temperature) 
```

### `init(_:)`

``` swift
public init(_ value: Double) 
```

### `init(_:units:)`

``` swift
public init(_ value: Double, units: Temperature.Units) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: Double 
```

### `temperature`

``` swift
public var temperature: Temperature 
```
