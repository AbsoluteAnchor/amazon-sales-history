[Amazon Sales History](https://apify.com/easyparser/amazon-sales-history?fpr=data)

Retrieve Amazon product sales history, traffic data, BSR trends, price history, and offer count changes for up to 12 months. Powered by [Easyparser's](https://easyparser.com) real-time Amazon Sales Analysis API.

> **No API key required to get started.** This actor includes a shared demo key so you can try it immediately. For higher limits and bulk processing, [sign up free at Easyparser](https://app.easyparser.com/signup).

---

## What This Actor Returns

A single dataset item per run containing the full product snapshot and weekly historical data:

**Product Snapshot:**

- ASIN, name, brand, category, marketplace, currency
- Launch date and product age
- Physical dimensions and weight
- Traffic: total views, views last 30/90/360 days, month-over-month change
- Sales: purchases last 30/90/360 days
- Pricing: 90-day and 360-day average prices, FBA fees, referral fees, offer min/max prices
- Reviews: total count and average rating
- Ranking: current BSR, average BSR, category

**Weekly History Array** (per week, up to 52 entries for 12 months):

- `date` - week start date
- `views` - weekly traffic
- `purchases` - weekly units sold
- `average_price` - average Buy Box price that week
- `total_offers` - number of active sellers
- `best_seller_rank` - BSR that week
- `review_count` - new reviews that week
- `review_rating` - average rating of new reviews

---

## How to Use

### Option A - Try It Now (No Sign-Up)

Fill in the `asin`, `domain`, and `history_range` fields and run. A shared Easyparser key is built in.

### Option B - Use Your Own API Key (Recommended for Scale)

1. Sign up free at [app.easyparser.com/signup](https://app.easyparser.com/signup) - **100 free credits/month**, no credit card required
2. Copy your API key from the [Plan Page](https://app.easyparser.com/account/plan)
3. Paste it into the `api_key` field

---

## Input Fields

| Field | Required | Default | Description |
| --- | --- | --- | --- |
| `asin` | Yes |  | Amazon ASIN (e.g., `B00KTLXB4C`) |
| `domain` | Yes |  | Amazon marketplace (e.g., `.com`, `.co.uk`, `.de`) |
| `history_range` | Yes | `3` | Months of history: `0`, `3`, `6`, `9`, or `12` |
| `api_key` | No | shared demo key | Your personal Easyparser API key |

### Credit Consumption

| history_range | Data Retrieved | Credits Used |
| --- | --- | --- |
| `0` | Current snapshot only | 5 credits |
| `3` | Last 3 months (13 weeks) | 8 credits |
| `6` | Last 6 months (26 weeks) | 11 credits |
| `9` | Last 9 months (39 weeks) | 14 credits |
| `12` | Last 12 months (52 weeks) | 17 credits |

---

## Example

**Input:**

```
{
  "asin": "B00KTLXB4C",
  "domain": ".com",
  "history_range": "3"
}
```

**Output (truncated):**

```
{
  "asin": "B00KTLXB4C",
  "name": "NIVEA Cocoa Butter Body Lotion...",
  "brand": "NIVEA",
  "category": "Skin Care/Body/Moisturizers",
  "launch_date": "2014-06-20T00:00:00.000Z",
  "traffic": {
    "views_last_30_days": 27344,
    "views_last_90_days": 53219,
    "month_over_month_change": 1.56
  },
  "sales": {
    "purchases_last_30_days": 7944,
    "purchases_last_90_days": 15461
  },
  "average_price_last_90_days": 15.82,
  "reviews": { "total_count": 4360, "average_rating": 4.8 },
  "ranking": { "current_rank": 32, "category": "Lotions" },
  "history": [
    {
      "date": "2025-12-28T00:00:00.000Z",
      "views": 10674,
      "purchases": 3100,
      "average_price": 7.04,
      "total_offers": 14,
      "best_seller_rank": 62,
      "review_count": 0,
      "review_rating": 0
    }
  ],
  "history_weeks": 13,
  "history_range_months": 3
}
```

---

## Use Cases

- **Demand Validation**: Compare views vs purchases to assess conversion quality before sourcing
- **Price & BSR Trend Analysis**: Track whether current pricing reflects stable demand or short-term spikes
- **Competitor Monitoring**: Audit competitor growth velocity, launch strategy, and pricing evolution
- **Seasonality Detection**: Identify recurring demand cycles from weekly historical data
- **BI Dashboards & Forecasting**: Feed structured JSON into analytics pipelines and visualization tools
- **Product Lifecycle Visualization**: Plot launch momentum, saturation, decline, and revival phases
- **Inventory & Turnover Optimization**: Calculate precise restock dates from sales velocity trends
- **Wholesale & Arbitrage Scouting**: Monitor offer count history to detect saturation and hijacker spikes
- **Launch Strategy Engineering**: Decode competitor launch trajectories from BSR history
- **Promotional Impact Analysis**: Track view and purchase spikes during Lightning Deals and coupons

---

## Need More?

For **better pricing**, **higher limits**, and **dedicated throughput**:

- 🚀 [Sign Up Free](https://app.easyparser.com/signup) - 100 credits/month, no credit card
- 💰 [View Pricing Plans](https://easyparser.com/pricing)
- 🎮 [Try the API Playground](https://app.easyparser.com/playground)
- 📄 [Full Documentation](https://easyparser.gitbook.io/easyparser-documentation/real-time-integration/sales-analysis-and-history)

---

## Related Actors

- [Free Amazon Product Detail Scraper](https://apify.com/easyparser/amazon-product-detail): Full product data including title, price, ratings, images, specifications, and variants
- [Free Amazon Product Offers Scraper](https://apify.com/easyparser/amazon-product-offers): All seller offers with pricing, Buy Box winner, and fulfillment details
- [Free Amazon Search Results Scraper](https://apify.com/easyparser/amazon-search-results): Ranked Amazon listings with prices, ratings, sponsored flags, and refinements
- [Free Amazon Package Dimensions and Shipping Weight](https://apify.com/easyparser/amazon-package-dimensions): Package dimensions, shipping weight, FBA fee category

---

## About Easyparser

[Easyparser](https://easyparser.com) is a real-time Amazon scraping API built for developers and data teams. No IP blocks, no CAPTCHAs, fast response times.