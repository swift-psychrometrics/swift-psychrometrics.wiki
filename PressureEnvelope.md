# PressureEnvelope

``` swift
@dynamicMemberLookup
public struct PressureEnvelope<T> 
```

## Inheritance

[`RawNumericType`](./RawNumericType)

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = Pressure.IntegerLiteralType
```

### `FloatLiteralType`

``` swift
public typealias FloatLiteralType = Pressure.FloatLiteralType
```

### `Magnitude`

``` swift
public typealias Magnitude = Pressure.Magnitude
```

## Initializers

### `init(_:)`

``` swift
public init(_ value: Pressure) 
```

### `init(_:)`

``` swift
public init(_ value: Double) 
```

### `init(_:units:)`

``` swift
public init(_ value: Double, units: Pressure.Units) 
```

## Properties

### `rawValue`

``` swift
public var rawValue: Double 
```

### `pressure`

``` swift
public var pressure: Pressure 
```
