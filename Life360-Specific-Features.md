# Life360-Specific Features

## Distinguishing a Life360 win

`NativoBannerViewListener` extends `BannerViewListener` with a Life360-specific load callback, useful when your app needs to treat a Life360 win differently from a regular display win:

`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/api/rendering/listeners/NativoBannerViewListener.java`

```kotlin
class MyActivity : AppCompatActivity(), NativoBannerViewListener {
    override fun onNativoAdLoaded(bannerView: BannerView) {
        // Fires instead of onAdLoaded(bannerView) for a Life360 win.
    }
    // ...plus the standard BannerViewListener methods.
}
```

Listeners that only implement plain `BannerViewListener` need no changes — they keep receiving `onAdLoaded(bannerView)` for every win, Life360 or not. Life360 `standardDisplay` bids also go through the regular display path regardless of which listener you use.

## Owned & Operated ads

Direct Life360 ad campaigns are supported via an `isOwnedOperated` signal on the bid response. When present, the SDK bypasses the auction entirely and renders the Life360 creative immediately — no Prebid Server call and no GAM round trip, even on [Path 2](Path-2-Prebid-Server) or [Path 3](Path-3-Prebid-Server-and-GAM).

## Sharing location with Life360

`Life360Ads.isShareGeoLocationWithNativo` is independent of Prebid's own `PrebidMobile.setShareGeoLocation` flag — set it explicitly if you want Life360 to receive ORTB `geo` parameters for improved targeting:

```kotlin
Life360Ads.isShareGeoLocationWithNativo = true
```

---
Next: [FAQ](FAQ)
