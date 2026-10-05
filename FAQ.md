# FAQ

### Does the Life360 Ads SDK use OMID / OM SDK?

Yes, and the SDK is [IAB certified](https://iabtechlab.com/compliance-programs/compliant-companies/#omsdk-compliance) with partner name Life360. You can expect support for third party tracking tags for web display, web video, and native display ad types.

### Does the Life360 Ads SDK support multi-format bidding?

Not currently. The SDK uses Prebid Rendering (rather than bidding-only with GAM rendering), which does not support multi-format bidding at this time.

### Can I use Paths 2 and 3 at the same time for different ad slots?

Yes — a `BannerView`/`InterstitialAdUnit` constructed without an event handler follows [Path 2](Path-2-Prebid-Server)'s standalone rendering; one constructed with a `Gam*EventHandler` follows [Path 3](Path-3-Prebid-Server-and-GAM). Both can coexist in the same app, since the choice is made per ad unit, not globally.

### Where do I go for base Prebid Mobile API documentation?

This fork keeps the entire upstream Prebid Mobile public API surface intact. For anything not specific to Life360 demand (targeting, native ad assets, video parameters, rewarded ads, GDPR/CCPA consent, etc.), see the official [Prebid Mobile Android documentation](https://docs.prebid.org/prebid-mobile/pbm-api/android/code-integration-android.html).
