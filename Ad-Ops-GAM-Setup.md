# Ad Ops: GAM Line Item Setup

This page is for ad ops teams configuring Google Ad Manager to work with [Path 3 — Prebid Server + Google Ad Manager](Path-3-Prebid-Server-and-GAM). It covers the GAM-side setup: orders/line items and the passback creative that makes the [GAM passback flow](Path-3-Prebid-Server-and-GAM#how-the-gam-passback-works) work. It's based on Prebid's own [Mobile GAM Setup for Header Bidding](https://docs.prebid.org/adops/mobile-rendering-gam-line-item-setup.html) guide — this page covers the banner (3rd-party HTML) case only.

## 1. Set up the order and line items

The advertiser → order → line item hierarchy and targeting setup are the same as any other Prebid + GAM header-bidding integration — nothing here is Android-specific:

- Line item **type**: Price Priority, one line item (or price bucket) per price point you want to target.
- **Targeting key-values**: the price-bucket keys the SDK sets on the winning bid (e.g. `hb_pb`, `hb_bidder`, `hb_format`) — line items target on these key-values to match the winning price.
- Creative setup is where mobile rendering differs from web — see step 2 below.

For the full walkthrough of creating the advertiser, order, and line items, see Prebid's [GAM with Prebid guide](https://docs.prebid.org/adops/step-by-step.html) and come back here for the creative.

## 2. Create the banner passback creative

| Scenario | Creative type |
|---|---|
| Display Banner | Third party HTML |

Instead of rendering the actual ad creative in GAM, this HTML creative just signals the SDK that a winning bid is ready to render. The SDK's `GamBannerEventHandler` does the actual rendering — see [how the GAM passback works](Path-3-Prebid-Server-and-GAM#how-the-gam-passback-works).

**Creative body:**

```html
<script type="text/javascript" src="https://media.admob.com/api/v1/google_mobile_app_ads.js">
</script>
<script type="text/javascript">admob.events.dispatchAppEvent("PrebidAppEvent","%%PATTERN:bidid%%");</script>
```

`%%PATTERN:bidid%%` is a GAM creative macro — GAM substitutes it in at serve time.

Attach this creative to every line item used for Path 3 banner slots. When GAM serves it, the script loads `google_mobile_app_ads.js` and dispatches a `PrebidAppEvent` app event; `GamBannerEventHandler` is listening for that event and takes over rendering with the SDK's winning bid. If the event handler never receives the event (e.g. a non-Prebid line item won instead), GAM's own `AdManagerAdView` renders whatever creative it received normally.

## Further reading

- [GAM with Prebid guide](https://docs.prebid.org/adops/step-by-step.html) — advertiser/order/line item setup
- [Mobile GAM Setup for Header Bidding](https://docs.prebid.org/adops/mobile-rendering-gam-line-item-setup.html) — the source for this page, including the Rewarded Video creative setup (not covered here)
- [Path 3 — Prebid Server + Google Ad Manager](Path-3-Prebid-Server-and-GAM) — the SDK-side half of this integration
