# XCTApproximatelyEqual(\_:\_:message:file:line:)

<dl>
<dt><code>DEBUG</code></dt>
<dd>

``` swift
public func XCTApproximatelyEqual<T>(
    _ lhs: T,
    _ rhs: T,
    message: String = "",
    file: StaticString = #file,
    line: UInt = #line
  ) where T: Numeric, T: Comparable, T: ExpressibleByFloatLiteral, T.FloatLiteralType == Double 
```

</dd>
</dl>
