Define Swift compiler flag via:
```
swift test -Xswiftc -DTEST
```

and in code you can use:
```swift
#if TEST
...
#endif
```