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

## How the GAM passback works

`loadAd()` sets off a chain that spans the SDK, the GMA SDK, and GAM itself:

1. The SDK requests bids from Life360 and Prebid Server, and compares them to pick a winner.
2. The `GamBannerEventHandler` adds the winning bid's targeting keywords to the GMA SDK's ad request.
3. The GMA SDK calls GAM, which makes the ad decision.
4. If GAM selects its own line item, GAM renders it directly and the flow ends there.
5. If GAM instead selects the 3rd-party HTML passback creative carrying the SDK's targeting keywords:
    1. The GMA SDK writes that creative's HTML into a `WebView`, which loads `google_mobile_app_ads.js`.
    2. That script fires a GAM app event named `PrebidAppEvent`.
    3. `GamBannerEventHandler` receives the app event and hands rendering back to the SDK:
        1. The SDK fires the win event for whichever demand source won — for a Prebid Server win, this includes the OpenRTB `burl`/`nurl` billing and notice URLs.
        2. The SDK writes the creative into an iframe inside its own internal `WebView`, replacing the GMA SDK's `WebView` in place.
        3. Inside that `WebView`, the SDK injects `mraid.js` so the creative can listen for MRAID events (resize, expand, etc.), and sends the creative a `"viewable"` state change, which may trigger the creative's own impression tracking.

> [!NOTE]
> This applies whether the SDK's winning bid came from Life360 or from a Prebid Server demand partner — GAM only ever sees one passback creative representing whichever bid won the internal auction.

For the full technical breakdown (including non-banner formats), see the upstream [Prebid Mobile Android GAM rendering guide](https://docs.prebid.org/prebid-mobile/modules/rendering/android-sdk-integration-gam.html).

On the ad ops side, GAM needs a line item with a passback creative that triggers this flow — see [Ad Ops: GAM Line Item Setup](Ad-Ops-GAM-Setup) for how to configure it.

---
Next: [Switching Paths at Runtime](Switching-Paths-at-Runtime)
