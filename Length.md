# Length

Represents a unit of length in both SI and IP units.

``` swift
public struct Length: Equatable 
```

## Inheritance

`Equatable`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`

## Initializers

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int) 
```

## Properties

### `centimeters`

Access / convert the length in centimeters.

``` swift
public var centimeters: Double 
```

### `feet`

Access / convert the length in feet.

``` swift
public var feet: Double 
```

### `inches`

Access / convert the length in inches.

``` swift
public var inches: Double 
```

### `meters`

Access / convert the length in meters.

``` swift
public var meters: Double 
```

### `seaLevel`

``` swift
public static var seaLevel: Self 
```

## Methods

### `centimeters(_:)`

Create a new `Length` with the given centimeter value.

``` swift
public static func centimeters(_ value: Double) -> Length 
```

#### Parameters

  - value: The centimeters of the length.

### `feet(_:)`

Create a new `Length` with the given feet value.

``` swift
public static func feet(_ value: Double) -> Length 
```

#### Parameters

  - value: The feet of the length.

### `inches(_:)`

Create a new `Length` with the given inches value.

``` swift
public static func inches(_ value: Double) -> Length 
```

#### Parameters

  - value: The inches of the length.

### `meters(_:)`

Create a new `Length` with the given meters value.

``` swift
public static func meters(_ value: Double) -> Length 
```

#### Parameters

  - value: The meters of the length.
