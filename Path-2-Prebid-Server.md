# Path 2 — Prebid Server

> **Prebid Server's header-bidding auction, rendered by the SDK.** Life360 and your configured demand partners compete; the SDK renders the winner itself with no ad server involved.

## Initialize the SDK

Set your Prebid Server account ID and call `PrebidMobile.initializeSdk(...)`. This also re-arms Prebid Server demand if `Life360Ads.initializeWithoutPrebid()` ran earlier in the session (see [Switching Paths at Runtime](Switching-Paths-at-Runtime)).

`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/PrebidMobile.java`

```kotlin
import com.life360.ads.PrebidMobile

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        PrebidMobile.setPrebidServerAccountId("YOUR_ACCOUNT_ID")
        PrebidMobile.initializeSdk(
            applicationContext,
            "https://your-prebid-server.example.com/openrtb2/auction"
        ) { status ->
            // status: InitializationStatus
        }
    }
}
```

Optionally share device location with Prebid Server and its demand partners (distinct from `isShareGeoLocationWithNativo`):

```kotlin
PrebidMobile.setShareGeoLocation(true)
```

## Request a banner ad

The call is identical to Path 1 — construct a `BannerView` the same way. Now that Prebid Server demand is enabled, the SDK also requests a bid from Prebid Server and picks whichever of Life360 / Prebid Server wins before rendering:

```kotlin
val adView = BannerView(this, "YOUR_CONFIG_ID", AdSize(320, 50))
adView.setBannerListener(this)
adContainer.addView(adView)
adView.loadAd()
```

> [!NOTE]
> **Same config ID for both demand sources.** You do not need a separate Life360 placement identifier — the `configId` you pass to `BannerView` is used to resolve both the Prebid Server stored request and the Life360 bid request.

---
Next: [Path 3 — Prebid Server + Google Ad Manager](Path-3-Prebid-Server-and-GAM)
