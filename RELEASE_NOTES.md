## [1.24.1](https://github.com/tenjin/unity-sdk/compare/1.24.0...1.24.1) (2026-12-16)


### Bug Fixes

* update Android SDK to 2.1.1 ([#225](https://github.com/tenjin/unity-sdk/issues/225)) ([2ea4d81](https://github.com/tenjin/unity-sdk/commit/2ea4d8177a26ee9867f265203b936e2c2a320032))

## [1.24.0](https://github.com/tenjin/unity-sdk/compare/1.23.3...1.24.0) (2026-11-26)


### Features

* update Android SDK to 2.1.0 and iOS SDK to 1.21.0 ([#222](https://github.com/tenjin/unity-sdk/issues/222)) ([74f7f84](https://github.com/tenjin/unity-sdk/commit/74f7f84d248bbfb67e89188e6886d1359fbe6856))

## [1.23.3](https://github.com/tenjin/unity-sdk/compare/1.23.2...1.23.3) (2026-11-24)


### Bug Fixes

* guard iOS bridge against NULL C strings ([#220](https://github.com/tenjin/unity-sdk/issues/220)) ([9034407](https://github.com/tenjin/unity-sdk/commit/90344077795264db69d808921512ceb4899bf54c))

## [1.23.2](https://github.com/tenjin/unity-sdk/compare/1.23.1...1.23.2) (2026-10-27)


### Bug Fixes

* update Android SDK to 2.0.2 ([#218](https://github.com/tenjin/unity-sdk/issues/218)) ([d93e850](https://github.com/tenjin/unity-sdk/commit/d93e850ec792a08a61a7cae9054de0dd3ebd156c))

## [1.23.1](https://github.com/tenjin/unity-sdk/compare/1.23.0...1.23.1) (2026-10-14)


### Bug Fixes

* make TradPlus ILRD detection and SubscribeTradPlusImpressions work ([#212](https://github.com/tenjin/unity-sdk/issues/212)) ([00ad684](https://github.com/tenjin/unity-sdk/commit/00ad684f6c99dd77f7fe8f6fde9adb83486161d8))
* send TopOn placement and format under the top_on_* keys ([#214](https://github.com/tenjin/unity-sdk/issues/214)) ([df5019a](https://github.com/tenjin/unity-sdk/commit/df5019a385fcb64954dfdb0c229bc5670ebd50f8))
* stop detecting LevelPlay 8.x as 9.x, which broke compilation ([#211](https://github.com/tenjin/unity-sdk/issues/211)) ([e870064](https://github.com/tenjin/unity-sdk/commit/e8700644294ce3a70e85ec5e0ac82feac9c1c6df))

## [1.23.0](https://github.com/tenjin/unity-sdk/compare/1.22.1...1.23.0) (2026-10-07)


### Features

* update Android SDK to 2.0.0 and iOS SDK to 1.20.0 ([#209](https://github.com/tenjin/unity-sdk/issues/209)) ([f64c511](https://github.com/tenjin/unity-sdk/commit/f64c51176077982cb29d473c724e93ec8a1b9e5a))

## 1.22.1 (2026-09-24)


### Bug Fixes

* stop shipping packaging tooling and migrate Unity 6 deprecated editor APIs

## 1.22.0 (2026-09-22)


### Features

* update Android SDK to 1.24.0 and iOS SDK to 1.19.1

## 1.21.0 (2026-08-25)


### Features

* Add HandleOpenUrl for re-engagement deeplinks

## 1.20.2 (2026-08-10)


### Bug Fixes

* give AppLovin adapter its own assembly so it compiles under UPM

## 1.20.1 (2026-08-06)


### Bug Fixes

* Fix file GUID issue when using UPM

## 1.20.0 (2026-08-03)


### Features

* update Android SDK to 1.22.0 and iOS SDK to 1.18.0

## 1.19.1 (2026-07-08)


### Bug Fixes

* Add asmdef to improve UPM integration

v1.19.0
----
* Add prefab object
* Update release-please manifest to current version 1.18.0

- Android v1.20.0
- iOS v1.17.1

v1.18.0
----
* Add subscriptions tracking support (Android)

- Android v1.20.0
- iOS v1.17.1

v1.17.0
----
* Add `eventAdImpressionCustom:` method to send ILRD impressions for custom mediation providers without a dedicated Tenjin integration

- Android v1.19.0
- iOS v1.17.1

v1.16.6
----
* Add CloudX ILRD integration

- Android v1.18.0
- iOS v1.17.0

v1.16.5
----
* Add subscriptions tracking support (iOS)

- Android v1.17.4
- iOS v1.16.1

v1.16.4
----
* Fix Unity Package Manager (UPM) installation issue by including .meta files for directories

- Android v1.17.3
- iOS v1.15.1

v1.16.3
----
* Add support for Unity Package Manager (UPM)

- Android v1.17.3
- iOS v1.15.1

v1.16.2
----
* Update Android configuration to improve Unity build process

- Android v1.17.2
- iOS v1.15.1

v1.16.1
----
* Improve support for LevelPlay (IronSource) v9.0.0+

- Android v1.17.0
- iOS v1.15.0

v1.16.0
----
* Add support for LevelPlay (IronSource) v9.0.0+
* Add User Profile - LiveOps Analytics metrics

- Android v1.17.0
- iOS v1.15.0

v1.15.14
----
* Improve device parameters management

- Android v1.16.7
- iOS v1.14.10

v1.15.13
----
* Add missing fields to attribution data

- Android v1.16.7
- iOS v1.14.9

v1.15.11
----
* Add extra layer of security to HTTP requests

- Android v1.16.7
- iOS v1.14.8

v1.15.10
----
* Remove Bitcode from the SDK
* Add debug symbols (dSYM)

- Android v1.16.6
- iOS v1.14.7

v1.15.9
----
* Fix post processor loading loop
* Enable multiple ad types subscriptions for AdMob
* iOS: Remove deprecated Apple `iAd` framework from the SDK
* Android: Improve dependency management (add Gradle dependencies automatically)
* Android: Improve Install Referrer implementation

- Android v1.16.6
- iOS v1.14.6

v1.15.8
----
* Fix post processor loading loop
* Enable multiple ad types subscriptions for AdMob
* Android: Improve dependency management (add Gradle dependencies automatically)

- Android v1.16.5
- iOS v1.14.4

v1.15.7
----
* iOS: Remove deprecated Apple `iAd` framework from the SDK

- Android v1.16.5
- iOS v1.14.4

v1.15.6
----
* Fix BuildPostProcessor error when building for iOS
* Android: Improved the process for retrieving Google Advertising ID (GAID)

- Android v1.16.5
- iOS v1.14.2

v1.15.5
----
* iOS: Fix other frameworks deletion issue when importing XCFramework

- Android v1.16.3
- iOS v1.14.2

v1.15.4
----
* Update IronSource ILRD methods with their latest version
* Android: Update Meta Install Referrer implementation

- Android v1.16.3
- iOS v1.14.2

v1.15.2
----
* iOS: Add Privacy manifest (`PrivacyInfo.xcprivacy`) to the SDK
* Android: Add support for Meta install referrer

- Android v1.16.1
- iOS v1.14.1

v1.15.1
----
* Add opt out (`OptOutGoogleDMA`) and opt in (`OptInGoogleDMA`) methods for Google DMA

- Android v1.15.1
- iOS v1.14.1

v1.15.0
----
* Capture and send Google DMA parameters `ad_personalization` and `ad_user_data`
* Add `deferred_deeplink_url` and `click_id` to `getAttributionInfo` method

- Android v1.15.0
- iOS v1.14.0

v1.14.0
----
* Add `optInOutUsingCMP` method to manage GDPR opt-in/opt-out through CMP consents
* Add `analytics_installation_id` parameter and getter method `getAnalyticsInstallationId`

- Android v1.14.0
- iOS v1.13.0

v1.13.4
----
* Fix SetCacheEventSetting method

- Android v1.13.0
- iOS v1.12.29

v1.13.3
----
* Fix GetCustomerUserId method

- Android v1.13.0
- iOS v1.12.29

v1.13.2
----
* Fix asset error in Unity 2020 and bellow

- Android v1.13.0
- iOS v1.12.29

v1.13.1
----
* iOS - Fix duplicated binaries error

- Android v1.13.0
- iOS v1.12.28

v1.13.0
----
* Added TradPlus ILRD
* Android - Added Amazon IAP transactions

- Android v1.13.0
- iOS v1.12.28

v1.12.35
----
* Android - Add support for JAVA 8 
* Android - Fix ASM7 issues in older Gradle versions

- Android v1.12.24
- iOS v1.12.26

v1.12.34
----
* iOS - Automate TenjinSDK.xcframework Embed & Sign

- Android v1.12.22
- iOS v1.12.26

v1.12.33
----
* CAS - Split subscribe method for interstitial/rewarded and banner ads 

- Android v1.12.22
- iOS v1.12.26

v1.12.32
----
* Added CAS Impression Level Ad Revenue

- Android v1.12.22
- iOS v1.12.26

v1.12.31
----
* Fixed concurrency issue on `connect` method call (iOS)

- Android v1.12.21
- iOS v1.12.26

v1.12.30
----
* Added support for Cocoapods and Maven instead of binaries
* Added setSessionTime method (Android)
* Added retry-cache feature for events and IAP

- Android v1.12.21
- iOS v1.12.25

v1.12.29
----
* Added support for Google Mobile Ads (AdMob) versions 8.0.0+

- Android v1.12.20
- iOS v1.12.24

v1.12.28
----
* Fixed Google Ads iOS errors on certain Unity versions

- Android v1.12.20
- iOS v1.12.24

v1.12.27
----
* Added support for armv7 and armv7s architectures on iOS

- Android v1.12.20
- iOS v1.12.24

v1.12.26
----
* Fixed method overloading errors

- Android v1.12.20
- iOS v1.12.23

v1.12.25
----
* Fixed `updatePostbackConversionValue(conversionValue)` crash on iOS

- Android v1.12.20
- iOS v1.12.23

v1.12.24
----
* Added `setCustomerUserId` and `getCustomerUserId` methods
* Added `coarseValue` and `lockWindow` for SKAN 4.0 update postbacks

- Android v1.12.20
- iOS v1.12.22

v1.12.23
----
* Added `creative_name` and `site_id` parameters to `getAttributionInfo()` response
* Improve `getAttributionInfo` retry logic on Android

- Android v1.12.19
- iOS v1.12.19

v1.12.22
----
* Set `AdServices` framework as optional to avoid crashes on iOS 14 and below
* Improve `getAttributionInfo` retry logic
* Improved Google Ads dependency management on Android

- Android v1.12.17
- iOS v1.12.18

v1.12.21
----
* Add public method `UpdatePostbackConversionValue`
* Deprecated `registerAppForAdNetworkAttribution` and `updateConversionValue` for iOS 15.4 and later. Added new `updatePostbackConversionValue` method

- Android v1.12.16
- iOS v1.12.17

v1.12.20
----
* Add public method `GetAttributionInfo`
* Added retry logic in case `getAttributionInfo` data can't be fetched
* Enhanced error handling for `getAttributionInfo` method. Completion handler now returns dictionary together with error
* Added retry counter for `getAttributionInfo` method

- Android v1.12.16
- iOS v1.12.16

v1.12.19
----
* Bug fix for not getting `advertising_id` on Huawei devices

- Android v1.12.15
- iOS v1.12.15

v1.12.18
----
* Remove Debug logs from Tenjin scripting symbols

- Android v1.12.14
- iOS v1.12.15

v1.12.17
----
* TopOn Impression Level Ad Revenue

- Android v1.12.14
- iOS v1.12.15

v1.12.16
----
* Bug fix for double data type in revenue parameter in JSON Serialization in Admob ILRD.
* Bug fix for safely accessing stringValue property in ILRD integrations
    * Fix resolves issues in ILRD networks AppLovin, AdMob, IronSource

- Android v1.12.14
- iOS v1.12.15

v1.12.15
----
* Bug fix for detecting third party libraries for ILRD

- Android v1.12.14
- iOS v1.12.14

v1.12.14
----
* Fix AdMob iOS Revenue conversion from micro units to decimal units
* Added public method `getAttributionInfo`
* Bug fix for non-numeric values in `publisher_revenue_decimal` and `publisher_revenue_micro ILRD` parameters
* Deprecate support for mopub ILRD

- Android v1.12.14
- iOS v1.12.14

v1.12.13
----
* AdMob Impression Level Ad Revenue

- Android v1.12.13
- iOS v1.12.12

v1.12.12
----
* HyperBid Impression Level Ad Revenue

- Android v1.12.13
- iOS v1.12.12

v1.12.11
----
* IronSource Impression Level Ad Revenue

- Android v1.12.13
- iOS v1.12.11

v1.12.10
----
* Downgrade minimum supported Unity Editor version from 2019.4.21f1 to 2019.2.21f1
* Refactor AdvertiserInfo class with new set methods for advertisingId and limitAdTracking
* Bugfix for referral parameter not being sent on first start of the SDK
* AppLovin Impression Level Ad Revenue

- Android v1.12.11
- iOS v1.12.9

v1.12.9
----
* Downgrade minimum supported Unity Editor version from 2020.1.16f1 to 2019.4.21f1
* Fix Android UTF-8 Java bug

- Android v1.12.8
- iOS v1.12.7

v1.12.8
----
- Update Unity Editor from 2019.4.21f1 to 2020.1.16f1
- Update Android dependencies
  - installreferrer from 1.1.2 to 2.2
  - play-services-ads-identifier from 17.0.0 to 17.1.0
  - play-services-basement from 17.4.0 to 17.6.0
- Update com.google.external-dependency-manager from 1.2.164 to 1.2.167

- Android v1.12.7
- iOS v1.12.7

v1.12.7
----
* Fix MSA OAID issue in unity and android
* Fix mopub issue in ios

- Android v1.12.6
- iOS v1.12.7

v1.12.6
----
* Apple Attribution Token - Add iOS SDK 1.12.6

- Android v1.12.5
- iOS v1.12.6

v1.12.5
----
Android v1.12.4 (OAID support)
iOS v1.12.4

v1.12.4
----
Cleanup AndroidManifest.xml
iOS v1.12.4

v1.12.3
----
Remove JAR files from build/ci for Android
Android v1.12.3
iOS v1.12.3

v1.12.2
----
* Fix Android bug on connect

- Android v1.12.2
- iOS v1.12.2

v1.12.0
----
* iOS 14 support build

- Android v1.12.0
- iOS v1.12.2

v1.11.3
----
* Bumping version to test build pipeline

- Android v1.11.0
- iOS v1.11.0

v1.11.2
----
* Update Android installreferrer version

- Android v1.11.0
- iOS v1.11.0

v1.11.1
----
* Updating Unity SDK CI build pipeline

- Android v1.11.0
- iOS v1.11.0

v1.11.0
----
* Passing Unity sdk version into native lib

- Android v1.11.0
- iOS v1.11.0

v1.10.5
----
* Update android sdk
* Prevent duplicate subscriptions to ILRD

- Android v1.10.2
- iOS v1.10.3

v1.10.4
----
* Debug logs with unity api for iOS
* Update iOS sdk with duplicate event call bugfix

- Android v1.10.2
- iOS v1.10.3

v1.10.3
----
* Remove universal lib from device ios build, and device lib from simulator ios build in generated ios project

- Android v1.10.2
- iOS v1.10.2

v1.10.2
----
- Android v1.10.2
- iOS v1.10.2

v1.10.1
----
* MoPub Impression Level Ad Revenue
* CI Unification

- Android v1.10.2
- iOS v1.10.2

v1.0.5
----
- Android v1.8.4

v1.0.4
----
- iOS v1.7.4
- Android v1.8.2

v1.0.3
----
- iOS v1.7.3
- Android v1.7.6

v1.0.2
----
- iOS v1.5.2
- Android v1.4.2

v1.0.1
----
- iOS v1.5.1

v1.0.0
----
- iOS v1.5.0
- Android v1.4.1
