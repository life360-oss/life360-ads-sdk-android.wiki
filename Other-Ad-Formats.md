# Other Ad Formats

This wiki focuses on banner ads end-to-end, and interstitials for Path 3. Every ad format that upstream Prebid Mobile supports (native, rewarded, in-app native, video) is available unchanged, and participates in the same Life360 + Prebid Server bidding described in [Installation](Installation). Full API reference for each format is in the upstream [Prebid Mobile Android documentation](https://docs.prebid.org/prebid-mobile/pbm-api/android/code-integration-android.html); only the module names change, per the table below.

| Format | Rendering class | Standalone / Prebid Server init | GAM init |
|---|---|---|---|
| Banner | `BannerView` | `BannerView(context, configId, adSize)` | `BannerView(context, configId, eventHandler)` with `GamBannerEventHandler` |
| Interstitial | `InterstitialAdUnit` | `InterstitialAdUnit(context, configId)` | `InterstitialAdUnit(context, configId, eventHandler)` with `GamInterstitialEventHandler` |
| Rewarded | `RewardedAdUnit` | `RewardedAdUnit(context, configId)` | `RewardedAdUnit(context, configId, eventHandler)` with `GamRewardedEventHandler` |

> [!NOTE]
> Native ads don't have a GAM event handler class. They use Prebid's original `fetchDemand()` API against your own `AdManagerAdRequest` instead — see the upstream native ad documentation for the request/render pattern, which Life360 demand participates in the same way it does for banners and interstitials.

---
Next: [Life360-Specific Features](Life360-Specific-Features)
