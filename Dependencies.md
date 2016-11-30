###Compatibility with Swift

This project works only with the Swift 3.0.1 toolchain available with Xcode 8.1+ or on Linux via [Swift.org](http://swift.org/).

If you are still having build problems with any of the code in our repositories, try doing a clean build with Swift Package Manager by typing:

```swift build --clean=dist ; swift build```

Ensure you have properly installed a Swift 3.0.1 toolchain through Xcode 8.1 or from [Swift.org](https://swift.org/getting-started/). In the terminal, typing:

```
swift --version
```

should produce something like the following:

```
Apple Swift version 3.0.1 (swiftlang-800.0.58.6 clang-800.0.42.1)
Target: x86_64-apple-macosx10.9
```

### Linux
Perfect relies on OpenSSL and uuid:

```
sudo apt-get install openssl uuid-dev
```