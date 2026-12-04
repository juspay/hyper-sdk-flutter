# Hyper SDK Flutter

Flutter plugin for HyperSDK which enables payment orchestration via different dynamic modules.

## Flutter Setup

Add flutter plugin dependency in `pubspec.yaml`.
Get dependency from [pub.dev](https://pub.dev/packages/hypersdkflutter/install)

## Android Setup

Add the clientId ext property in root(top) `build.gradle`. 

- Override HyperSDK Version by adding hyperSDKVersion - `Optional`
- Exclude microSDKs provided with HyperSDK for given clientId by adding excludedMicroSDKs - `Optional`

Depending on the flutter version or the build.gradle format, kindly use either the below groovy code snippet or the Kotlin one:

Groovy Format
```groovy
buildscript {
    ....
    ext {
        ....
        clientId = "<clientId shared by Juspay team>"
        hyperSDKVersion = "<Version shared by Juspay team>"
        excludedMicroSDKs = []
        ....
    }
    ....
}
```

Kotlin DSL Format
```Kotlin DSL
buildscript {
    ....
    extra["clientId"] = "<clientId shared by Juspay team>"
    extra["hyperSDKVersion"] = "<Version shared by Juspay team>"
    ....
}
```

Optionally, you can also provide an override for base SDK version present in plugin (the newer version among both would be considered).

### Note

**Your application's `MainActivity` should extend `FlutterFragmentActivity` instead of `FlutterActivity`.**

_`HyperSDK` only supports `FragmentActivity`._

```kotlin
import io.flutter.embedding.android.FlutterFragmentActivity


class MainActivity: FlutterFragmentActivity() {

}
```

## iOS Setup

Place a `MerchantConfig.json` file inside the `ios/` folder of your project. This file doesn't need to be added to the Xcode project. The content of the file should be as below

```json
{
  "clientConfigs": {
    "<clientId shared by Juspay Team>": {}
  }
}
```

(Optional) Add the following variable in [pubspec.yaml](https://github.com/juspay/hyper-sdk-flutter/blob/main/example/pubspec.yaml) of your project if you want to override the base SDK version present in the plugin (the newer version among both would be considered):

```yaml
# pubspec.yaml
name: your_flutter_app
description: A new Flutter project.

# Other configurations...

hyper_sdk_ios_version: "<New version>"
```


### CocoaPods

The plugin supports both CocoaPods and Swift Package Manager. When Flutter's Swift Package Manager support is enabled (the default in recent Flutter versions), Flutter integrates this plugin with Swift Package Manager. To keep using CocoaPods, disable Swift Package Manager for your project in `pubspec.yaml`:

```yaml
flutter:
  config:
    enable-swift-package-manager: false
```

Add the following post_install script in the Podfile (`ios/Podfile`)

```sh
post_install do |installer|
  fuse_path = "./Pods/HyperSDK/Fuse.rb"
  if File.exist?(fuse_path)
    if system("ruby", fuse_path.to_s)
    end
  end
end
```

Run `pod install` inside the `ios/` folder after adding or changing `hyper_sdk_ios_version`.

See [example](https://github.com/juspay/hyper-sdk-flutter/blob/main/example) for a complete project.

### Swift Package Manager

In Xcode, open `ios/Runner.xcworkspace`, go to **Product → Scheme → Edit Scheme**, expand **Build**, select **Pre-actions**, click **+** and choose **New Run Script Action**. Set **Provide build settings from** to the App target, place it after Flutter's "Run Prepare Flutter Framework Script" and add:

```sh
PACKAGE_DIR="${BUILD_DIR%Build/*}SourcePackages/artifacts/hypersdk-ios/HyperSDK"
[ -d "$PACKAGE_DIR" ] || PACKAGE_DIR="${BUILD_DIR}/SourcePackages/artifacts/hypersdk-ios/HyperSDK"
XCFRAMEWORK_DIR="${PACKAGE_DIR}/HyperSDK.xcframework"
FUSE_SCRIPT="${PACKAGE_DIR}/Fuse.rb"
FUSE_MARKER="${XCFRAMEWORK_DIR}/.fuse_completed"
VALIDATION_SCRIPT="${PACKAGE_DIR}/ValidateHyperSDK.rb"

[ ! -f "$FUSE_MARKER" ] || [ "${ACTION}" == "clean" ] && { cd "${PROJECT_DIR}"; echo "Running Fuse.rb script..."; ruby "$FUSE_SCRIPT"; }

ruby "$VALIDATION_SCRIPT" && touch "$FUSE_MARKER" || exit 1
```

The script downloads the HyperSDK assets on the first build and after a clean.

After adding or changing `hyper_sdk_ios_version`, run from your project's root folder:

```sh
dart run hypersdkflutter:sync_hypersdk_version
```

## Usage

### Import HyperSDK

```dart
import 'package:hypersdk/hypersdkflutter.dart';
```

### Step-1: Create Juspay Object

This method creates an instance of Juspay class on which all the HyperSDK APIs / methods are triggered.

Note: This method is mandatory and is required to call any other subsequent methods from HyperSDK.

```dart
final hyperSDK = HyperSDK();
```


### Step-1.1: Create Instance of HyperService (Optional)

This step is required if your app has multiple tenants or different clientIds.

Note: This method is not mandatory and is required only if the same app has multiple clientIds.
Please reach out to Juspay Merchant Spoc to get information of your tenant & clientIds.

```dart
hyperSDK.createHyperServicesWithTenantId("<tenantName>", "clientId");
```

### Step-2: Initiate

This method should be called on the render of the host screen. This will boot up the SDK and start the Hyper engine. It takes a stringified JSON as its argument which will contain the base parameters for the entire session and remains static throughout one SDK instance lifetime. It also takes a function to handle initiate callbacks.

Note: It is highly recommended to initiate SDK from the order summary page (at least 5 seconds before opening your payment page) for seamless user experience.

```dart
await hyperSDK.initiate(initiatePayload, initiateCallbackHandler);
```

### Step-3: Process

This API should be triggered for all operations required from HyperSDK. The operation may be related to:

Displaying payment options on your payment page
Performing a transaction
User's payment profile management

```dart
await hyperSDK.process(processPayload, hyperSDKCallbackHandler)
```

This API should be used when you want to open the payment page in a new activity created by hyper-sdk-flutter.

```dart
await hyperSDK.processWithActivity(processPayload, hyperSDKCallbackHandler)
```

### Step-3.1: Process via Container

This API should be used when Payment Page needs to be rendered within a particular container within the merchant app instead of whole screen.
This is custom view component that returns a StatefulWidget, AndroidView and UiKitView, for android and iOS respectively.

```dart
    hyperSDK.hyperSdkView(processPayload, hyperSDKCallbackHandler)
```

You can attach this within a container of your screen like below:

```dart
  Container(
    color: Colors.white,
    child: hyperSDK.hyperSdkView(processPayload, hyperSDKCallbackHandler)
  )
```

### Step 3.2: Process via PaymentWidget

This API should be used when you want to use blended payment widget where users can interact with both product and payment UI at the same time as per convenience.
This is custom view component that returns a Widget, AndroidView and UiKitView, for android and iOS wrapped inside a container respectively.

```dart
    hyperSDK.hyperFragmentView(height, width, "paymentWidget", processPayload, hyperSDKCallbackHandler)
```

You can attach this within a container of your screen like below:

```dart
  Container(
    color: Colors.white,
    child: hyperSDK.hyperFragmentView(height, width, "paymentWidget", processPayload, hyperSDKCallbackHandler)
  )
```

### Step-4: Android Hardware Back-Press Handling

Hyper SDK internally uses an android fragment for opening the bank page and will need the control to hardware back press when the bank page is active.

For Android, this can be done by wrapping your scaffold widget(or any other parent widget) with `PopScope` [Flutter Documentation](https://api.flutter.dev/flutter/widgets/PopScope-class.html)

Call `await hyperSDK.onBackPress();` inside `onPopInvokedWithResult` within `PopScope`. It returns `"true"` if the SDK has handled the back press.

> **Note:** `onPopInvokedWithResult` requires Flutter 3.24 or later. On older versions, use [`WillPopScope`](#flutter-versions-older-than-324).

Handling Android Hardware Back-Press can be done using `PopScope` as shown below. `SystemNavigator` comes from `package:flutter/services.dart`.

```dart
PopScope(
  canPop: !Platform.isAndroid,
  onPopInvokedWithResult: (bool didPop, dynamic result) async {
    if (didPop) return;
    var backpressResult = await hyperSDK.onBackPress();
    if (backpressResult.toLowerCase() == "true" || !context.mounted) return;
    final navigator = Navigator.of(context);
    if (navigator.canPop()) {
      navigator.pop(result);
    } else {
      SystemNavigator.pop();
    }
  },
  child: ...,
)
```

#### Flutter versions older than 3.24

```dart
WillPopScope(
  onWillPop: () async {
    if (Platform.isAndroid) {
      var backpressResult = await hyperSDK.onBackPress();
      return backpressResult.toLowerCase() != "true";
    }
    return true;
  },
  child: ...,
)
```

### Step-5: Terminate

This method shall be triggered when HyperSDK is no longer required.

```dart
await hyperSDK.terminate();
```

### Optional: Is Initialised

This is a helper / optional method to check whether SDK has been initialised after step-2. It returns a boolean.

```dart
await hyperSDK.isInitialised();
```

## Callbacks

### Initiate callback handler

Use this function to get result from initiate.

```dart
void initiateCallbackHandler(MethodCall methodCall) {
    if (methodCall.method == "initiate_result") {
      // check initiate result
    }
  }
```

### Process callback handler

Use this function to get results from process.

```dart
void hyperSDKCallbackHandler(MethodCall methodCall) {
    switch (methodCall.method) {
      case "hide_loader":
        break;
      case "process_result":
        var args = {};

        try {
          args = json.decode(methodCall.arguments);
        } catch (e) {
          print(e);
        }

        var error = args["error"] ?? false;

        var innerPayload = args["payload"] ?? {};

        var status = innerPayload["status"] ?? " ";
        var pi = innerPayload["paymentInstrument"] ?? " ";
        var pig = innerPayload["paymentInstrumentGroup"] ?? " ";

        if (!error) {
          switch (status) {
            case "charged":
              {
                // Successful Transaction
                // check order status via S2S API
              }
              break;
            case "cod_initiated":
              {
                // User opted for cash on delivery option displayed on payment page
              }
              break;
          }
        } else {
          var errorCode = args["errorCode"] ?? " ";
          var errorMessage = args["errorMessage"] ?? " ";
          switch (status) {
            case "backpressed":
              {
                // user back-pressed from PP without initiating any txn
              }
              break;
            case "user_aborted":
              {
                // user initiated a txn and pressed back
                // check order status via S2S API
              }
              break;
            case "pending_vbv":
              {}
              break;
            case "authorizing":
              {
                // txn in pending state
                // check order status via S2S API
              }
              break;
            case "authorization_failed":
              {}
              break;
            case "authentication_failed":
              {}
              break;
            case "api_failure":
              {
                // txn failed
                // check order status via S2S API
              }
              break;
            case "new":
              {
                // order created but txn failed
                // check order status via S2S API
              }
              break;
          }
        }
    }
  }
```

### WebView Configuration Callback (Optional)

The Minkasu SDK requires access to the bank WebView SDK. This can be enabled after whitelisting on Juspay end. Below is a reference to changes required post getting SDK whitelisted. This should be called before calling process.

#### Android

**Kotlin:**

```kotlin
import `in`.juspay.hyper_sdk_flutter.HyperSdkFlutterPlugin
import `in`.juspay.hypersdk.core.JuspayWebViewConfigurationCallback


HyperSdkFlutterPlugin.webViewConfigurationCallback =
    JuspayWebViewConfigurationCallback { webview ->

    }
```

**Java:**

```java
import in.juspay.hyper_sdk_flutter.HyperSdkFlutterPlugin;


HyperSdkFlutterPlugin.setWebViewConfigurationCallback(webView -> {

});
```

#### iOS

**Swift:**

```swift
import hypersdkflutter


SwiftHyperSdkFlutterPlugin.setJuspayWebViewConfigurationCallback { webView in

}
```

**Objective-C:**

```objective-c
#if __has_include(<hypersdkflutter/hypersdkflutter-Swift.h>)
#import <hypersdkflutter/hypersdkflutter-Swift.h>
#else
@import hypersdkflutter;
#endif

[SwiftHyperSdkFlutterPlugin setJuspayWebViewConfigurationCallback:^(WKWebView * _Nonnull webview) {

}];
```

## Payload Structure

Payload type is `Map<String,Dynamic>`

For Payment Page Product, [click here](https://developer.juspay.in/docs/introduction-6) for payload.

For EC-Headless Product, [click here](https://developer.juspay.in/v2.0/docs/payload) for payload.

## License

hypersdkflutter is distributed under [AGPL-3.0-only](https://pub.dev/packages/hypersdkflutter/license) license.

### Attribution

This project is based on the OSS project juspay_flutter by [Deep Rooted.co](https://deep-rooted.co) published under MIT License

The original repository is accessible [here](https://github.com/deep-rooted-co/juspay_flutter).
