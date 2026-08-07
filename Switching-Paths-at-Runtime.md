# Switching Paths at Runtime

The SDK supports toggling Prebid Server demand on and off within a single app session by calling `Life360Ads.initializeWithoutPrebid()` and `PrebidMobile.initializeSdk(...)` at different points in time.

> [!WARNING]
> **The flag is captured per ad unit, not read live.** Each `BannerView` / `InterstitialAdUnit` captures `Life360Ads.isPrebidServerEnabled` at the moment it is *constructed* (via its `AdUnitConfiguration`), and keeps that behavior for its entire lifetime — including auto-refresh. Re-initializing later only changes the behavior of ad units you create *after* that call; existing ad units keep running with whichever mode they were created under.

```kotlin
// Start Life360-only...
Life360Ads.initializeWithoutPrebid(applicationContext)

// This ad unit is Life360-only for its entire lifetime.
val firstBanner = BannerView(this, configId, adSize)

// ...then add Prebid Server demand for anything created from here on:
PrebidMobile.initializeSdk(applicationContext, serverURL)

// This ad unit requests Life360 + Prebid Server demand.
val secondBanner = BannerView(this, configId, adSize)
```

---
Next: [Other Ad Formats](Other-Ad-Formats)
