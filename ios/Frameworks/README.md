# iOS frameworks

Same runtimes as `Face-Recognition-LivenessDetection-iOS`:

```text
facerecognitionsdk.framework
FaceSDKCoreXX.xcframework
FaceSDKKit.xcframework
FaceDetect.xcframework
```

Copy them from the iOS app repo. Device `ios-arm64` only.

Then: `dart run tool/bootstrap.dart` and `cd example/ios && pod install`.
