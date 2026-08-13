
## Distinguishing a Life360 win

The when an ad from Life360 wins a bid, rendering rules are applied to make the ad expand to fit its container, helping the ad look more native to your app. In order to be notified of when this occurs, implement `Life360BannerViewListener` instead of prebid's `BannerViewListener`. This will give you a Life360-specific load callback, useful when your app needs to treat a Life360 win differently from a regular display win:

`PrebidMobile/PrebidMobile-core/src/main/java/org/prebid/mobile/api/rendering/listeners/Life360BannerViewListener.java`

```kotlin
class MyActivity : AppCompatActivity(), NativoBannerViewListener {
    override fun onNativoAdLoaded(bannerView: BannerView) {
        // Fires instead of onAdLoaded(bannerView) for a Life360 win.
    }
    // ...plus the standard BannerViewListener methods.
}
```

Listeners that only implement plain `BannerViewListener` need no changes — they keep receiving `onAdLoaded(bannerView)` for every win, including Life360.


---
Next: [FAQ](FAQ)
