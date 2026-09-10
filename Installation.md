# Installation

## Choosing an integration path

This wiki documents three supported integration paths. Pick the one that matches how your app serves ads today — then install only the modules that path needs (below).

| Path | Use when… | What you get |
|---|---|---|
| **1** | You want Life360 demand only, with no header-bidding auction and no third-party ad server. | The SDK requests a bid from the Life360 ad server and renders it directly. No Prebid Server call is made. |
| **2** | You want Prebid Server's header-bidding auction (plus Life360 as an extra demand source), and the SDK's own rendering engine — without routing through an ad server like GAM. | The SDK requests bids from both Life360 and Prebid Server, picks the winner, and renders it itself. |
| **3** | You already serve ads through Google Ad Manager and want Prebid Server + Life360 demand competing for those same ad slots. | The SDK requests bids from Life360 and Prebid Server, sets GAM targeting for the winner, lets GAM make the final call, and renders the SDK's creative if a Prebid/Life360 bid wins the GAM auction. |

See [Path 1](Path-1-Life360-Only), [Path 2](Path-2-Prebid-Server), and [Path 3](Path-3-Prebid-Server-and-GAM) for full setup instructions.

## Gradle

Add the Maven Central repository, then add the module(s) your integration path needs:

```groovy
repositories {
    mavenCentral()
}
```

| Module | Required for |
|---|---|
| `com.life360:life360-ads-sdk` | All three paths (core SDK, Life360 demand, Prebid Server client). |
| `com.life360:life360-ads-gam-event-handlers` | Path 3 only — GAM event handlers. |
| `com.life360:life360-ads-admob-adapters` | Optional — AdMob mediation adapter, not covered by this guide. |
| `com.life360:life360-ads-max-adapters` | Optional — AppLovin MAX mediation adapter, not covered by this guide. |

**Path 1 & 2 — core SDK only:**

```groovy
dependencies {
    // Use the latest version from Maven Central: https://central.sonatype.com/artifact/com.life360/life360-ads-sdk
    implementation("com.life360:life360-ads-sdk:<latest_version>")
}
```

**Path 3 — core SDK plus GAM event handlers and the Google Mobile Ads SDK:**

```groovy
dependencies {
    implementation("com.life360:life360-ads-sdk:<latest_version>")
    implementation("com.life360:life360-ads-gam-event-handlers:<latest_version>")
    implementation("com.google.android.gms:play-services-ads:<latest_version>")
}
```

> [!NOTE]
> **Import names.** Every source file that touches the SDK imports from the `com.life360.ads` namespace (e.g. `com.life360.ads.PrebidMobile`, `com.life360.ads.api.rendering.BannerView`) — not the upstream `org.prebid.mobile` namespace. The SDK is repackaged at build time so it can still track upstream Prebid Mobile releases internally; the underlying class names are otherwise unchanged from upstream Prebid Mobile, e.g. `BannerView`, `TargetingParams`, `InterstitialAdUnit`, `GamBannerEventHandler`.

No manual `AndroidManifest` changes are required. The required `INTERNET` / `ACCESS_NETWORK_STATE` permissions and the internal browser activity used for click-throughs are merged in automatically from the AAR.

---
Next: [Path 1 — Life360 Only](Path-1-Life360-Only)
