# UnitOfMeasure

``` swift
public protocol UnitOfMeasure 
```

## Requirements

### Container

``` swift
associatedtype Container
```

### Number

``` swift
associatedtype Number: NumericType
```

### keyPath

``` swift
var keyPath: WritableKeyPath<Container, Number> 
```
