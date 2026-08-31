# Switching Paths at Runtime

The SDK supports toggling Prebid Server demand off within a single BannerView instance by setting `BannerView.prebidServerEnabled` to false.

```kotlin
// Initialize Prebid as normal
PrebidMobile.initializeSdk(applicationContext, serverURL)

// Create your banner view and update the config
val life360OnlyBanner = BannerView(this, configId, adSize)
life360OnlyBanner.prebidServerEnabled = false
```

### Disable Prebid Globally
If you wish to simply use the Life360 Ads SDK without Prebid entirely, you can use the Life360 init method `Life360Ads.initializeWithoutPrebid()`. Each new BannerView created after this point will set `prebidServerEnabled` to false for its lifetime.

```kotlin
// Start Life360-only...
Life360Ads.initializeWithoutPrebid(applicationContext)

// This ad unit is Life360-only for its entire lifetime.
val firstBanner = BannerView(this, configId, adSize)
```

---
Next: [Other Ad Formats](Other-Ad-Formats)
