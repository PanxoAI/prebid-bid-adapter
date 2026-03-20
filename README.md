# Panxo Bid Adapter for Prebid.js

Panxo monetizes AI-referred traffic and AI audiences — users arriving from conversational AI platforms (ChatGPT, Perplexity, Claude, Gemini) and their subsequent browsing sessions — serving display ads through programmatic demand.

This repository contains the Panxo bid adapter for [Prebid.js](https://github.com/prebid/Prebid.js).

## Build

```bash
gulp build --modules=rtdModule,panxoRtdProvider,panxoBidAdapter,...
```

> **Important**: The [Panxo RTD Module](https://github.com/PanxoAI/prebid-rtd-module) must be included in your build. Without it, the adapter will not participate in the auction.

## Configuration

```javascript
var adUnits = [{
    code: 'banner-ad',
    mediaTypes: {
        banner: {
            sizes: [[300, 250], [728, 90]]
        }
    },
    bids: [{
        bidder: 'panxo',
        params: {
            propertyKey: 'your-property-key'
        }
    }]
}];
```

## Bid Parameters

| Name | Scope | Description | Example | Type |
|------|-------|-------------|---------|------|
| `propertyKey` | required | Property identifier from Panxo dashboard | `'abc123def456'` | `string` |
| `floor` | optional | Minimum CPM floor price in USD | `0.50` | `number` |

## User Sync

```javascript
pbjs.setConfig({
    userSync: {
        filterSettings: {
            pixel: {
                bidders: ['panxo'],
                filter: 'include'
            }
        }
    }
});
```

## Privacy & Consent

**GVL ID: 1527**

- GDPR / TCF 2.2
- USP / CCPA
- GPP
- COPPA

## Getting Started

1. Register at [app.panxo.ai](https://app.panxo.ai) to obtain your `siteId` and `propertyKey`
2. Include `panxoRtdProvider` and `panxoBidAdapter` in your Prebid.js build
3. Configure the RTD module with your `siteId`
4. Add `panxo` bids to your ad units with your `propertyKey`

## Contact

- Email: prebid@panxo.ai
- Website: [panxo.ai](https://panxo.ai)

## License

Apache License 2.0 — same as Prebid.js.
