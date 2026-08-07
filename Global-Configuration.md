# Global Configuration Reference

These settings apply no matter which of the three [integration paths](Home#integration-paths) you use.

| Setting | API | Notes |
|---|---|---|
| GDPR applicability | `TargetingParams.setSubjectToGDPR(Boolean)` | Set alongside initialization. |
| GDPR consent string | `TargetingParams.setGDPRConsentString(String)` | IAB TCF consent string. |
| COPPA | `TargetingParams.setSubjectToCOPPA(Boolean)` | Defaults to unset. |
| Share geolocation with Life360 | `Life360Ads.isShareGeoLocationWithNativo = true` | Off by default. Only takes effect if your app already holds location permission. |
| Banner refresh interval | `bannerView.setAutoRefreshDelay(seconds)` | Per-view; also settable via the `refreshIntervalInSec` XML attribute. |

`Life360Ads.version` and `Life360Ads.prebidVersion` report the SDK's own version and the upstream Prebid Mobile version it's built on — useful to include when reporting an issue.

---
See also: [Class Reference](Class-Reference)
