# Path 1 — Life360 Only (No Prebid Server)

Use this path if you don't run a Prebid Server and want to request and render Life360 demand directly. Initializing with `Life360Ads.initializeWithoutPrebid()` turns off the Prebid Server step entirely (including its startup `/status` check) so the SDK goes straight from the Life360 bid request to rendering.

## 1. Initialize the SDK

Call `Life360Ads.initializeWithoutPrebid()` once at app launch, typically from your `Application.onCreate()`. This skips the Prebid Server status check and tells every ad view created afterward to skip the Prebid Server bid request entirely — only the request to the Life360 ad server runs.

```kotlin
import com.life360.ads.Life360Ads

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        Life360Ads.initializeWithoutPrebid(applicationContext) { status ->
            // status: InitializationStatus
        }
    }
}
```
*`PrebidMobile/PrebidMobile-core/src/main/java/com/life360/ads/Life360Ads.kt`*

Optionally opt in to sharing device geolocation with Life360 (independent of Prebid's own geolocation sharing, which has no effect on this path):

```kotlin
Life360Ads.isShareGeoLocationWithNativo = true
```

## 2. Create the ad view and request an ad

Construct a `BannerView` with your config ID and an ad size, and call `loadAd()`. With no EventHandler supplied, the view falls back to rendering the winning bid itself — and with Prebid Server switched off, the only bid it can ever have is Life360's.

```kotlin
import com.life360.ads.api.rendering.BannerView
import com.life360.ads.AdSize
import com.life360.ads.api.exceptions.AdException
import com.life360.ads.api.rendering.listeners.NativoBannerViewListener

val adView = BannerView(this, "your-config-id", AdSize(320, 50))
adView.setBannerListener(object : NativoBannerViewListener {
    override fun onNativoAdLoaded(bannerView: BannerView) {
        // Life360 rendered the ad and is expanding to fill its container
    }
    override fun onAdLoaded(bannerView: BannerView) {}
    override fun onAdDisplayed(bannerView: BannerView) {}
    override fun onAdFailed(bannerView: BannerView, exception: AdException) {}
    override fun onAdClicked(bannerView: BannerView) {}
    override fun onAdClosed(bannerView: BannerView) {}
})

adContainer.addView(adView)
adView.loadAd()
```
*`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/api/rendering/BannerView.java`*

> Implementing `NativoBannerViewListener` instead of the plain `BannerViewListener` opts you into `onNativoAdLoaded()`, which fires when Life360's own renderer breaks out of the fixed ad size to fill its container. If you don't need that callback, implementing `BannerViewListener` directly works the same way.

The same pattern applies to interstitials via `InterstitialAdUnit(context, configId)` constructed without an EventHandler.

---
See also: [Installation](Installation) · [Path 2 — Prebid Server](Path-2-Prebid-Server) · [Path 3 — Prebid Server + GAM](Path-3-Prebid-Server-and-GAM)
