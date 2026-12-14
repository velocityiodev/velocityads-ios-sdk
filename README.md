# Velocity Ads SDK for iOS

Velocity Ads is an iOS SDK that provides AI-powered contextual advertising.

**Requirements:** iOS 15.0+, Xcode 26.0+, Swift 5.5+

## Apple Ad Attribution

To support Apple app-install attribution, add Velocity's ad network IDs to your
app target's `Info.plist`, under **both** `AdNetworkIdentifiers`
(AdAttributionKit) and `SKAdNetworkItems` (SKAdNetwork). Without them, installs
from Velocity ads can't be attributed.

Copy the full, up-to-date list from the [SKAdNetwork](https://docs.velocity.io/ios/skadnetwork) page of the
Velocity Knowledge Center and paste it exactly as it is.

---

## Installation (Swift Package Manager)

The SDK is distributed through Swift Package Manager only.

**Xcode**

1. In Xcode, go to **File → Add Package Dependencies...**
2. Enter the package URL:
   ```
   https://github.com/velocityiodev/velocityads-ios-sdk
   ```
3. Choose **Up to Next Minor Version** from `0.14.0` and add the package. While the SDK is at 0.x, a new minor version can include breaking changes, so don't use "Up to Next Major".
4. Add the **VelocityAdsSDK** library to your app target.

**Package.swift**

```swift
dependencies: [
    .package(url: "https://github.com/velocityiodev/velocityads-ios-sdk", .upToNextMinor(from: "0.14.0"))
],
targets: [
    .target(name: "YourApp", dependencies: [
        .product(name: "VelocityAdsSDK", package: "velocityads-ios-sdk")
    ])
]
```

### CocoaPods is no longer supported

CocoaPods trunk became read-only on December 2, 2026, so new versions can't be published there.
`0.13.0` is the last version available through CocoaPods. It stays installable, but new releases,
features and fixes ship only through Swift Package Manager.

To migrate from CocoaPods:

1. Remove `pod 'VelocityAdsSDK'` from your `Podfile`.
2. Run `pod install` (or `pod deintegrate` if no pods are left), then open your `.xcodeproj` if you no longer need the `.xcworkspace`.
3. Add the package as shown above. To keep the migration separate from an upgrade, start with the version you already use (e.g. **Exact** `0.13.0`), then upgrade.

---

## Quick Start

### 1. Initialize

```swift
import VelocityAdsSDK

let initRequest = VelocityAdsInitRequest.Builder("your-app-key").build()
VelocityAds.initSDK(initRequest, delegate: self)
```

```swift
func onInitSuccess() { /* SDK ready — safe to load ads */ }
func onInitFailure(error: VelocityAdsError) { /* handle error */ }
```

---

### 2. Native Ads

```swift
// Manual rendering
let adRequest = VelocityNativeAdRequest.Builder(adUnitId: "your-ad-unit-id")
    .withPrompt("user query")           // optional
    .withAIResponse("AI response text") // optional
    .build()

let nativeAd = VelocityNativeAd(adRequest)
nativeAd.load(delegate: self)
```

```swift
func onAdLoaded(nativeAd: VelocityNativeAd) {
    // Read nativeAd.data to populate your own UI, then:
    nativeAd.registerViewForInteraction(adView: container, clickableViews: [ctaButton])
}
func onAdFailedToLoad(nativeAd: VelocityNativeAd, error: VelocityAdsError) {}
// onAdImpression / onAdClicked — optional, default no-op
```

For the SDK-rendered path (`VelocityNativeAdViewRequest` + `createAdView()` / `createAdSwiftUIView()`), see the [Integration Guide](Docs/INTEGRATION_GUIDE.md).

---

### 3. Interstitial Ads

```swift
let adRequest = VelocityInterstitialAdRequest.Builder(adUnitId: "your-ad-unit-id").build()
let interstitialAd = VelocityInterstitialAd(adRequest)
interstitialAd.load(delegate: self)
```

The fullscreen delegate methods deliver the ad as `any VelocityFullscreenAd`:

```swift
func onAdLoaded(ad: any VelocityFullscreenAd) {
    ad.show() // or show at a later break point
}
func onAdFailedToLoad(ad: any VelocityFullscreenAd, error: VelocityAdsError) {}
func onAdDismissed(ad: any VelocityFullscreenAd) {
    ad.destroy() // instance is spent — create a new one for the next ad
}
// onAdShown / onAdImpression / onAdFailedToShow / onAdClicked — optional, default no-op
```

---

### 4. Rewarded Ads

```swift
let adRequest = VelocityRewardedAdRequest.Builder(adUnitId: "your-ad-unit-id").build()
let rewardedAd = VelocityRewardedAd(adRequest)
rewardedAd.load(delegate: self)
```

```swift
func onAdLoaded(ad: any VelocityFullscreenAd) {
    ad.show() // or show at a later break point
}
func onAdFailedToLoad(ad: any VelocityFullscreenAd, error: VelocityAdsError) {}
func onUserRewarded(ad: any VelocityFullscreenAd) {
    // User completed the ad — grant the reward
}
func onAdDismissed(ad: any VelocityFullscreenAd) {
    ad.destroy() // instance is spent — create a new one for the next ad
}
// onAdShown / onAdImpression / onAdFailedToShow / onAdClicked — optional, default no-op
```

---

### 5. Banner Ads

```swift
let adRequest = VelocityBannerAdRequest.Builder(
    adUnitId: "your-ad-unit-id",
    adSize: .banner // or .mrec, .leaderboard, .adaptiveBanner(width:)
)
.withAdditionalContext("travel, summer") // optional
.build()

let bannerAd = VelocityBannerAd(adRequest)
bannerAd.load(bannerView: bannerView, delegate: self)
```

```swift
func onAdLoaded(ad: VelocityBannerAd) {
    // bannerView is ready — add it to your view hierarchy
    bannerContainerView.addSubview(bannerView)
}
func onAdFailedToLoad(ad: VelocityBannerAd, error: VelocityAdsError) {}
// onAdImpression / onAdFailedToShow / onAdClicked — optional, default no-op

// When done:
bannerAd.destroy()
```

---

### 6. Privacy

Set privacy flags before `VelocityAds.initSDK(...)` so they are sent with the first request. Later calls apply to subsequent requests.

```swift
VelocityAds.setDoNotSell(true)        // CCPA "Do Not Sell"
VelocityAds.setConsent(true)          // GDPR consent
VelocityAds.setIsChildDirected(true)  // COPPA child-directed treatment
```

If a flag is never set, no value is sent for it.

---

## Full Documentation

For installation details, initialization options, privacy (CCPA, GDPR, COPPA), loading ads, and the full API reference, see the **[Integration Guide](Docs/INTEGRATION_GUIDE.md)**.

---

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).
