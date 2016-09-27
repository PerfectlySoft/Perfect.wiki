###Compatibility with Swift

This project works only with the Swift 3.0 toolchain available with Xcode 8.0+ or on Linux via [Swift.org](http://swift.org/).

If you are still having build problems with any of the code in our repositories, try doing a clean build with Swift Package Manager by typing:

```swift build --clean=dist ; swift build```

Ensure you have properly installed a Swift 3.0 toolchain through Xcode 8.0 or from [Swift.org](https://swift.org/getting-started/). In the terminal, typing:

```
swift --version
```

should produce something like the following:

```
Apple Swift version 3.0-dev (LLVM dffa09ffd8, Clang 9f0d189820, Swift 1c720b8f84)
Target: x86_64-apple-macosx10.9
```

### Linux
Perfect relies on OpenSSL and uuid:

```
sudo apt-get install openssl uuid-dev
```