### Define Swift Compiler Flag

When need to conditionally import `XCTest`, like:
```swift
#if TEST
import XCTest

...
#endif
```

Can use Swift compiler flags like:
```
swift test -Xswiftc -DTEST
```

