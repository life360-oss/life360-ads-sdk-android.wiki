# Class Reference

All classes below are published under the `com.life360.ads` namespace.

| Class | Purpose |
|---|---|
| `Life360Ads` | SDK entry point. `initializeWithoutPrebid()`, `isShareGeoLocationWithNativo`, `version`, `prebidVersion`. |
| `PrebidMobile` | Standard Prebid Mobile init/config, shared by Paths 2 & 3: `initializeSdk()`, `setPrebidServerAccountId()`. |
| `TargetingParams` | Privacy/consent parameters: GDPR, COPPA, consent strings. |
| `BannerView` | Rendering-API banner ad view. Three constructors: XML attrs, standalone (configId + AdSize), and GAM (configId + EventHandler). |
| `InterstitialAdUnit` / `RewardedAdUnit` | Rendering-API full-screen ad units; same standalone-vs-EventHandler constructor pattern as `BannerView`. |
| `NativoBannerViewListener` | Opt-in `BannerViewListener` extension adding `onNativoAdLoaded()` for Life360's full-container render callback. |
| `GamBannerEventHandler` / `GamInterstitialEventHandler` / `GamRewardedEventHandler` | Bridges the SDK's rendering pipeline to a GAM `AdManagerAdView` / `AdManagerAdRequest` for final decisioning (Path 3 only). |

For concepts shared with upstream Prebid Mobile — native ad assets, video ad units, AdMob/AppLovin MAX adapters, and stored Prebid Server request configuration — see the official [Prebid Mobile Android documentation](https://docs.prebid.org/prebid-mobile/pbm-api/android/code-integration-android.html).

---
See also: [Global Configuration Reference](Global-Configuration)
