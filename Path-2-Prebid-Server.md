# Path 2 — Prebid Server (No Ad Server)

Use this path if you run a Prebid Server and want the SDK to run the full auction between Life360 and Prebid Server demand and render the winning creative itself — no ad server SDK is involved at all.

## 1. Initialize the SDK

```kotlin
import com.life360.ads.PrebidMobile

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        PrebidMobile.setPrebidServerAccountId("your-account-id")
        PrebidMobile.initializeSdk(
            applicationContext,
            "https://your-prebid-server.example.com/openrtb2/auction"
        ) { status ->
            // status: InitializationStatus
        }
    }
}
```
*`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/PrebidMobile.java`*

This leaves `Life360Ads.isPrebidServerEnabled` at its default of `true`, so both demand sources compete on every request.

## 2. Set privacy parameters (optional)

```kotlin
import com.life360.ads.TargetingParams

TargetingParams.setSubjectToGDPR(true)
TargetingParams.setGDPRConsentString(consentString)
TargetingParams.setSubjectToCOPPA(false)
```
*`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/TargetingParams.java`*

## 3. Create the ad view and request an ad

The constructor is identical to Path 1 — still no EventHandler — but this time the config ID is also used to run the Prebid Server auction.

```kotlin
import com.life360.ads.api.rendering.BannerView
import com.life360.ads.AdSize

val adView = BannerView(this, "your-config-id", AdSize(320, 50))
adView.setBannerListener(myBannerViewListener)
adContainer.addView(adView)
adView.loadAd()
```

On `loadAd()`: the SDK requests a bid from the Life360 ad server; if it isn't an Owned & Operated bid, the SDK also runs the Prebid Server auction, compares the top Prebid bid price against Life360's, and renders whichever is higher directly inside the `BannerView`.

---
See also: [Installation](Installation) · [Path 1 — Life360 Only](Path-1-Life360-Only) · [Path 3 — Prebid Server + GAM](Path-3-Prebid-Server-and-GAM)
