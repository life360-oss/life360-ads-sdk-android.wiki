# Path 1 — Life360 Only

> **No Prebid Server.** The SDK requests a bid from Life360 only and renders it directly — no header-bidding auction, no ad server round trip.

## Initialize the SDK

Call `Life360Ads.initializeWithoutPrebid()` once at app launch, typically from your `Application.onCreate()`. This skips the Prebid Server status check and tells every ad view created afterward to skip the Prebid Server bid request entirely — only the Life360 request runs.

`PrebidMobile/PrebidMobile-core/src/main/java/com/life360/ads/Life360Ads.kt`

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

Optionally opt in to sharing device geolocation with Life360 (independent of Prebid Server's own location sharing, which has no effect on this path):

```kotlin
Life360Ads.isShareGeoLocationWithNativo = true
```

## Request a banner ad

Construct a `BannerView` with a `configId` and an ad size, and call `loadAd()`. With no event handler supplied, the view falls back to a standalone handler that simply renders whichever creative the SDK receives — there is no ad-server round trip to wait on.

```kotlin
import com.life360.ads.api.rendering.BannerView
import com.life360.ads.AdSize

val adView = BannerView(this, "YOUR_CONFIG_ID", AdSize(320, 50))
adView.setBannerListener(this)
adContainer.addView(adView)
adView.loadAd()
```

Implement `BannerViewListener` to receive load callbacks:

```kotlin
import com.life360.ads.api.exceptions.AdException
import com.life360.ads.api.rendering.listeners.BannerViewListener

class MyActivity : AppCompatActivity(), BannerViewListener {
    override fun onAdLoaded(bannerView: BannerView) {
        // Position/size the view for the received ad.
    }
    override fun onAdFailed(bannerView: BannerView, exception: AdException) {
        // No Life360 demand for this request.
    }
    override fun onAdDisplayed(bannerView: BannerView) {}
    override fun onAdClicked(bannerView: BannerView) {}
    override fun onAdClosed(bannerView: BannerView) {}
}
```

> [!NOTE]
> **Distinguishing a Life360 win.** Implement `NativoBannerViewListener` (which extends `BannerViewListener`) instead, if you want a separate callback fired specifically for Life360-rendered creatives — see [Life360-Specific Features](Life360-Specific-Features).

---
Next: [Path 2 — Prebid Server](Path-2-Prebid-Server)
