# Installation

All artifacts publish to Maven Central under the `com.life360` group ID. Add the repository and the module(s) your integration path needs.

```groovy
repositories {
    mavenCentral()
}
```

## Modules

| Maven coordinate | Packaging | Required for |
|---|---|---|
| `com.life360:life360-ads-sdk` | jar (umbrella) | All paths — pulls in the core module below. |
| `com.life360:prebid-sdk-core` | aar | Included transitively by `life360-ads-sdk`. Depend on it directly only if you don't want the umbrella artifact. |
| `com.life360:life360-ads-gam-event-handlers` | jar | Path 3 only — GAM EventHandler classes. |

**Path 1 & 2 — core SDK only:**

```groovy
dependencies {
    implementation("com.life360:life360-ads-sdk:1.3.0")
}
```

**Path 3 — core SDK plus GAM event handlers and the Google Mobile Ads SDK:**

```groovy
dependencies {
    implementation("com.life360:life360-ads-sdk:1.3.0")
    implementation("com.life360:life360-ads-gam-event-handlers:1.3.0")
    implementation("com.google.android.gms:play-services-ads:<latest>")
}
```

> Check [Google's Mobile Ads SDK documentation](https://developers.google.com/admob/android/quick-start) for the current `play-services-ads` version.

## Requirements and namespace

- `minSdkVersion` 19, compiled/target against API 34.
- All public classes are published under the `com.life360.ads` namespace, not the upstream `org.prebid.mobile` namespace — the SDK is repackaged at build time so it can still track upstream Prebid Mobile releases internally. Import everything from `com.life360.ads.*`.
- No manual `AndroidManifest` changes are required. The required `INTERNET` / `ACCESS_NETWORK_STATE` permissions and the internal browser activity used for click-throughs are merged in automatically from the AAR.

---
Next: [Path 1 — Life360 Only](Path-1-Life360-Only) · [Path 2 — Prebid Server](Path-2-Prebid-Server) · [Path 3 — Prebid Server + GAM](Path-3-Prebid-Server-and-GAM)
