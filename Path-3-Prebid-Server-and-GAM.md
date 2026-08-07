# Path 3 — Prebid Server + Google Ad Manager

> **Life360 + Prebid Server compete for your existing GAM ad slots.** The SDK sets GAM targeting for the winning bid; GAM makes the final call and the SDK takes over rendering if a Prebid/Life360 bid wins.

## Install the GAM event handlers

In addition to `com.life360:life360-ads-sdk`, add the `com.life360:life360-ads-gam-event-handlers` module and the [Google Mobile Ads SDK](https://developers.google.com/admob/android/quick-start) (see [Installation](Installation)).

## Initialize the SDK

Initialize the SDK exactly as in [Path 2](Path-2-Prebid-Server), then initialize the Google Mobile Ads SDK:

```kotlin
import com.google.android.gms.ads.MobileAds
import com.life360.ads.PrebidMobile

PrebidMobile.setPrebidServerAccountId("YOUR_ACCOUNT_ID")
PrebidMobile.initializeSdk(
    applicationContext,
    "https://your-prebid-server.example.com/openrtb2/auction"
) { status -> /* ... */ }

MobileAds.initialize(applicationContext)
```

## Request a banner ad

Build a `GamBannerEventHandler` for your GAM ad unit ID and pass it to `BannerView`. The event handler is what lets the SDK send targeting to GAM and take over rendering on a passback:

`PrebidMobile/PrebidMobile-gamEventHandlers/src/main/java/org/prebid/mobile/eventhandlers/GamBannerEventHandler.java`

```kotlin
import com.life360.ads.eventhandlers.GamBannerEventHandler
import com.life360.ads.api.rendering.BannerView
import com.life360.ads.AdSize

val eventHandler = GamBannerEventHandler(
    this,
    "/YOUR/GAM_AD_UNIT_ID",
    AdSize(320, 50)
)

val adView = BannerView(this, "YOUR_CONFIG_ID", eventHandler)
adView.setBannerListener(this)
adContainer.addView(adView)
adView.loadAd()
```

## Request an interstitial ad

Interstitials follow the same pattern with `GamInterstitialEventHandler` and `InterstitialAdUnit`:

```kotlin
import com.life360.ads.eventhandlers.GamInterstitialEventHandler
import com.life360.ads.api.rendering.InterstitialAdUnit

val eventHandler = GamInterstitialEventHandler(this, "/YOUR/GAM_AD_UNIT_ID")

val interstitial = InterstitialAdUnit(this, "YOUR_CONFIG_ID", eventHandler)
interstitial.setInterstitialAdUnitListener(object : InterstitialAdUnitListener {
    override fun onAdLoaded(interstitialAdUnit: InterstitialAdUnit) {
        interstitialAdUnit.show()
    }
    override fun onAdDisplayed(interstitialAdUnit: InterstitialAdUnit) {}
    override fun onAdFailed(interstitialAdUnit: InterstitialAdUnit, exception: AdException) {}
    override fun onAdClicked(interstitialAdUnit: InterstitialAdUnit) {}
    override fun onAdClosed(interstitialAdUnit: InterstitialAdUnit) {}
})
interstitial.loadAd()
```

---
Next: [Switching Paths at Runtime](Switching-Paths-at-Runtime)
