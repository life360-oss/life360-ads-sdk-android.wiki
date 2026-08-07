# Path 3 — Prebid Server + Google Ad Manager

Use this path when Google Ad Manager is your ad server. GAM makes the final decision between its own line items and the Life360/Prebid demand, using a key-value-targeted line item that passes control back to the SDK when Life360 or Prebid wins.

## 1. Initialize the SDK

Identical to [Path 2](Path-2-Prebid-Server) — `PrebidMobile.initializeSdk(...)` with your Prebid Server account ID and URL.

## 2. Create a GAM EventHandler

Construct a `GamBannerEventHandler` with your GAM ad unit ID and the ad size(s) you support:

```kotlin
import com.life360.ads.eventhandlers.GamBannerEventHandler
import com.life360.ads.AdSize

val eventHandler = GamBannerEventHandler(
    this,
    "/1234567/gam-ad-unit-id",
    AdSize(320, 50)
)
```
*`PrebidMobile/PrebidMobile-gamEventHandlers/src/main/java/org/prebid/mobile/eventhandlers/GamBannerEventHandler.java`*

## 3. Create the ad view with the EventHandler and request an ad

```kotlin
import com.life360.ads.api.rendering.BannerView

val adView = BannerView(this, "your-config-id", eventHandler)
adView.setBannerListener(myBannerViewListener)
adContainer.addView(adView)
adView.loadAd()
```

On `loadAd()`: the SDK requests bids from Life360 and Prebid Server as in Path 2, then attaches the winning price as a targeting keyword on a GAM `AdManagerAdRequest` built internally by the EventHandler. If GAM's own line item wins the impression, GAM renders it directly. If your Life360/Prebid line item wins instead, GAM serves a passback creative that signals the EventHandler, and the SDK's own renderer takes over inside the same `BannerView`.

> GAM click and impression events are tracked back into the GAM platform for both Life360- and Prebid-rendered creatives, so attribution and reporting stay accurate even when GAM itself never rendered the winning ad.

## 4. Other ad formats

Interstitial and rewarded ads follow the same EventHandler pattern as banners:

| Format | Ad unit class | GAM EventHandler |
|---|---|---|
| Banner | `BannerView(context, configId, eventHandler)` | `GamBannerEventHandler(context, gamAdUnitId, adSizes)` |
| Interstitial | `InterstitialAdUnit(context, configId, eventHandler)` | `GamInterstitialEventHandler(activity, gamAdUnitId)` |
| Rewarded | `RewardedAdUnit(context, configId, eventHandler)` | `GamRewardedEventHandler(activity, gamAdUnitId)` |

> Native ads don't have a GAM EventHandler class. They use Prebid's original `fetchDemand()` API against your own `AdManagerAdRequest` instead — see the upstream Prebid Mobile native ad documentation for the request/render pattern, which Life360 demand participates in the same way it does for banners and interstitials.

---
See also: [Installation](Installation) · [Path 1 — Life360 Only](Path-1-Life360-Only) · [Path 2 — Prebid Server](Path-2-Prebid-Server)
