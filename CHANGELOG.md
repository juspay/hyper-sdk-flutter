# 4.0.64
* fix: support AGP 9 built-in Kotlin while keeping older AGP versions working

# 4.0.63
* ci: harden GitHub Actions workflows against zizmor findings

# 4.0.62
* fix: create release tags with the hyper-sdk-app token

# 4.0.61
* fix: HYPSDK-86895 stop reading pubspec.yaml in Package.swift to avoid stale cached HyperSDK version

# 4.0.60
* feat: HYPSDK-86895 Adding Swift package manager support

# 4.0.59
* fix: HYPSDK-86724: bump hypersdk.plugin to 2.2.14 for regional tenant assetsPlugin 2.2.8 resolves clientConfigs tenantName only for juspayglobal, sojp_as1 and jp_global fell back to the India asset group. 2.2.14 knowsboth tenants and fetches their asset AARs from the regional hosts.

# 4.0.58
* fix: updating android + ios sdk versions

# 4.0.57
* fix: replace print with debugPrint

# 4.0.56
* fix: remove unnecessary Container wrapper

# 4.0.55
* remove unnecessary logline

# 4.0.54
* Replace deprecated jcenter() with mavenCentral()

# 4.0.53
* Fixed infinite loop (#87)

# 4.0.52
* chore: bump version to 4.0.51

# 4.0.51
* chore: bump version to 4.0.50

# 4.0.50
* QR-7094: Fix typecasting of topviewcontroller (#88)

# 4.0.49
* chore: bump version to 4.0.48

# 4.0.48
* chore: bump version to 4.0.47

# 4.0.47
* chore: bump version to 4.0.46

# 4.0.46
* chore: bump version to 4.0.45

# 4.0.45
* chore: bump version to 4.0.44

# 4.0.44
* chore: bump version to 4.0.43

# 4.0.43
* chore: bump version to 4.0.42

# 4.0.42
* chore: bump version to 4.0.41

# 4.0.41
* chore: bump version to 4.0.40

# 4.0.40
* chore: bump version to 4.0.39

# 4.0.39
* chore: bump version to 4.0.38

# 4.0.38
* push using SSH instead of GITHUB_TOKEN

# 4.0.37
* dummy

# 4.0.36
* publishing only with tags

# 4.0.35
* migration to android studio narwhal

# 4.0.34
* fix: QR-6714: added activity context in Process

# 4.0.33
* Removed EXCLUDED_ARCHS config from podspec (#73)

# 4.0.32
* fixed view controller + updated swift and hypersdk version (#71)

# 4.0.31
* added processWithActivity

# 4.0.30
* fixed ios compile issue (#66)Co-authored-by: Sahaya Gebin <sahaya.gebin@Sahaya-Gebin-JGC9HGHHCW.local>

# 4.0.29
* added support for multiple tenants in plugin

# 4.0.28
* fix: invoking isInitialised method (#63)

# 4.0.27
* Updated android and iOS sdk version to 2.2.1  2.2.2 respectively (#56)

# 4.0.26
* fix : Updated android and iOS sdk version to 2.2.1 & 2.2.2 respectively.

# 4.0.25
* feat: added webview configuration callback for minkasu support

# 4.0.24
* fix: Fixed issue github workflow (#53)

# 4.0.23
* Fixed issue in github workflow

# 4.0.22
* Added github actions workflow

# 4.0.21
* Bug fix in process with Container API.
* Updated IOS SDK Version to 2.2.1.7
* Fixed typo for flutter method hyperSdkView.

# 4.0.20
* Crash fix in IOS process call for forcefully unwrapping nil
* Removed forceful unwrapping in Android

# 4.0.19
* Added support to statically pin hyperAssetVersion.

# 4.0.18
* Updated HyperSDK version for iOS to 2.1.43 and for Android, 2.1.32.
* Added HyperSDK Override support for IOS.

# 4.0.17
* Removing activity from process call.
* Added support to exclude microSdks.
* Updated HyperSdk plugin version to 2.0.7.

# 4.0.16
* Updated HyperSDK version for iOS to 2.1.40.
* Added support to render Payment Page UI within merchant container. Refer [this](README.md#step-31-process-via-container) for more information.

# 4.0.15

* Updated HyperSDK version for IOS to 2.1.39.
* Updated HyperSDK version for Android to 2.1.25.
* Blocked click events to merchant screen in IOS.

# 4.0.14

* Updated HyperSDK version for IOS to 2.1.35.
* Making IOS HyperSDK instance creation on demand instead of creating it on plugin initiate.

# 4.0.13

* Updated HyperSDK version for Android.

# 4.0.12

* Removed legacy integration documentation.

# 4.0.11

* Updated Updated HyperSDK version for Android & IOS.

# 4.0.10

* Updated README file.
* Updated HyperSdk plugin version to 2.0.6

# 4.0.9

* Updated IOS SDK version to 2.1.30
* Added openPaymentPage that calls initiate and process together using HyperCheckoutLite openPaymentPage Function for IOS.

# 4.0.8

* Moved SDK instance creation to initiate.

# 4.0.7

* Updated IOS SDK Version to 2.1.28.

# 4.0.6

* Updated Android SDK Version to 2.1.20

# 4.0.5

* Bug fix in HyperCheckoutLite's openPaymentPage Function

# 4.0.4

* added openPaymentPage that calls initiate and process together using HyperCheckoutLite openPaymentPage Function

# 4.0.3

* Updated android plugin version to 2.0.4

# 4.0.2

* Updated IOS SDK Version to 2.1.26.

# 4.0.1

* Updated Android SDK Version to 2.1.13.

# 4.0.0

* Upgraded to HyperSDK Plugin 2.0. Refer [README.md](README.md#migration-guide-android-30x-to-4yx) for the migration steps.
* Updated Android SDK Version to 2.1.12.

# 3.1.1

* Updated HyperSDK Android Plugin to 2.0.2

# 3.1.0

* Upgraded to HyperSDK Plugin 2.0. Refer [README.md](README.md#migration-guide-android-30x-to-31x) for the migration steps.
* Updated Android SDK Version to 2.1.12.

# 3.0.11

* Updated IOS SDK Version to 2.1.22 & Android SDK Version to 2.1.11.

# 3.0.10

* Updated Android SDK Version to 2.1.10

# 3.0.9

* Updated Android SDK Version to 2.1.9 and IOS SDK version to 2.1.15

# 3.0.8

* Updated Android SDK Version to 2.1.8 and IOS SDK version to 2.1.17

# 3.0.7

* Added flag to identify if the integration is flutter in android

# 3.0.6

* Updated LICENSE to AGPL-3.0

# 3.0.5

* Adding initial developer attribution to this plugin

# 3.0.4

* Updated Android SDK Version to 2.1.2

# 3.0.3

* Updated code formatting in README.md

# 3.0.2

* Updated documentation/Readme.md for flutter plugin

# 3.0.1

* Updating plugin name to hypersdkflutter to avoid conflict with HyperSDK
* Updating minSDKVersion for android to 19 as it's minimum suported version for our SDK.
* Changing HyperSDK version for IOS to 2.0.15

# 3.0.0

* Updating the Major Version
* Adding Example project in the plugin
* Adding descriptive error message for FlutterFragmentActivity Exception
* Added Plugin Integration example app with Initiate being called in HomeScreen

# 2.0.4

* Flutter 3 support
* Fixed error method signature of invokeMethodResult Object
* Updated kotlin version to minimum version supported by Flutter 3

# 2.0.2

* Updating release for public

# 2.0.0

* First version release for publishing.
