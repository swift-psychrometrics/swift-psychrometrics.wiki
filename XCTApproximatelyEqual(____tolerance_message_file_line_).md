# XCTApproximatelyEqual(\_:\_:tolerance:message:file:line:)

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public func XCTApproximatelyEqual(
    _ lhs: Double,
    _ rhs: Double,
    tolerance: Double = 1e-6,
    message: String = "",
    file: StaticString = #file,
    line: UInt = #line
  ) 
```

</dd>
</dl>

# XCTApproximatelyEqual(\_:\_:tolerance:message:file:line:)

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public func XCTApproximatelyEqual<T>(
    _ lhs: T,
    _ rhs: T,
    tolerance: T,
    message: String = "",
    file: StaticString = #file,
    line: UInt = #line
  ) where T: Numeric, T: Comparable 
```

</dd>
</dl>
