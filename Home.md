Welcome to the life360-ads-sdk-android wiki!

The Life360 Ads SDK is a mobile ads framework used to inject demand from Life360, Prebid and GAM. It can be used as a stand-alone integration, or it can be paired with Prebid Server and/or GAM, as needed. 

## Documentation

- [Installation](Installation)
- [Path 1 — Life360 Only](Path-1-Life360-Only) (no Prebid Server)
- [Path 2 — Prebid Server](Path-2-Prebid-Server) (no ad server)
- [Path 3 — Prebid Server + GAM](Path-3-Prebid-Server-and-GAM) (EventHandlers)
- [Global Configuration Reference](Global-Configuration)
- [Class Reference](Class-Reference)

## Integration Paths

This SDK supports three ways to request and render ads. Pick the one that matches how your app serves ads today:

| Path | Prebid Server | Ad server | Use when&hellip; |
|---|---|---|---|
| [1. Life360 Only](Path-1-Life360-Only) | Off | None | You have no Prebid Server and want Life360 demand requested and rendered directly by the SDK. |
| [2. Prebid Server](Path-2-Prebid-Server) | On | None | You want Prebid Server's header-bidding auction (plus Life360 as an extra demand source), and the SDK's own rendering engine — without routing through an ad server like GAM. |
| [3. Prebid Server + GAM](Path-3-Prebid-Server-and-GAM) | On | Google Ad Manager | You use GAM as your ad server and want Life360/Prebid demand competing for the same ad slots. |

Because Life360 demand is built into the SDK's core ad-request pipeline, every integration path above requests a bid from the Life360 ad server automatically — the only choice you make is whether a Prebid Server auction and/or an ad server also participate. See [Installation](Installation) to add the SDK, then follow the path that matches your setup.

## Features
**Life360 Ad Request Pipeline**
An additional bid request is sent to Life360 ad server as a demand source competing alongside Prebid Server. The SDK compares all bids and sends the winning bid to GAM.

**Owned & Operated Ads**
Direct ad campaigns are supported via an isOwnedOperated flag. When set, the ad bypasses the auction and is rendered immediately without going through Prebid Server or GAM.

**Life360 Ad Types**
Rendering support for all unique Life360 ad formats.

**Full-width Ad Rendering**
The rendering plugin handles dynamic expansion of ad creatives to full width/height using constraint-based layout, ensuring correct display across varying screen sizes.

**Geo/Location Data with Life360**
When a developer sets shareGeoLocationWithNativo to true and the user grants location permission, the SDK conditionally appends ORTB geo parameters to the Life360 bid request.

**GAM Click Attribution for 3rd party ads (Life360 & Prebid)**
When using GAM as the ad server, clicks within a Life360 or Prebid ad are tracked back into the GAM platform, ensuring accurate click attribution and reporting.

## Improvements & Bug Fixes
Relative to upstream Prebid Mobile, this SDK includes the following fixes and improvements:

* **Viewability Tracking** — Scroll-based viewability tracking replacing the upstream poll-based approach, for more accurate measurement
* **MRAID Expand** — Improved MRAID expand support with better animations and no glitching
* **iframe Handling** — Within expanded ad content, fix to allow iframes to load
* **Ad Refresh Handling** — Fix for ad refresh lifecycle management
* **bURL Tracker** — Fix for auction macro replacement in billing URL tracking
* **Rendering** — Background color to match system dark/light default
* **GAM Event Handlers** — Click and impression callbacks for GAM-rendered ads

## Ad Request Flow
The SDK orchestrates the following 9-step flow for each ad request:

1. SDK sends a bid request to the Life360 ad server
2. SDK checks for an Owned & Operated signal — if present, skip to step 9
3. SDK sends a bid request to Prebid Server
4. Prebid Server runs the header bidding auction across configured demand partners
5. SDK compares all bids (Life360 + Prebid) and selects the highest price, setting targeting keywords accordingly
6. GMA SDK sends a request to GAM for final decisioning
7. GMA SDK renders the winning bid (if GAM's own ad wins, the flow ends here)
8. If a Prebid or Life360 bid wins, GAM serves a passback creative signaling the SDK to take over rendering
9. The SDK rendering module renders the winning bid
