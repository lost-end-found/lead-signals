---
name: shopify-leads
description: Qualify and rank Shopify stores as sales leads from a list of domains. Use when the user sells to ecommerce or Shopify merchants and wants to check which sites run Shopify, find store contacts, see installed apps or theme, size a store by catalogue, or build a merchant prospect list.
---

# Shopify leads: qualify merchants from their own storefront

Shopify stores publish a lot about themselves: their theme, the apps on the page, currency, country, product count and price range. This skill checks a list of domains, keeps the real Shopify stores, and ranks them against what the user sells.

## 1. Pin down the brief

Ask only for what is missing:

- **What they sell to merchants**, and the kind of store that needs it most (for example "a reviews app for stores with 50+ products and no reviews app yet").
- **The domains to check.** The user brings these: an export, a CRM list, a competitor's customer page, a directory. This skill doesn't discover stores by itself. If the user has none, suggest sources they can legitimately use, and don't scrape marketplaces or social networks.
- **Filters**: countries (two-letter codes), whether a public email is required.

## 2. Check the stores

Use the `lost_end_found--shopify-store-leads` tool from the `lead-signals-data` server:

```json
{
  "domains": ["allbirds.com", "example-store.co.uk"],
  "includeProducts": true,
  "onlyWithEmail": false,
  "countries": ["GB", "IE"]
}
```

If the results come back as a dataset id, read them with `get-dataset-items`. Sites that aren't Shopify, or can't be reached, are left out of the results and not charged. The run's SUMMARY record lists them.

If the MCP server isn't available, call the Apify API with the user's token in `APIFY_TOKEN`:

```bash
curl -s -X POST "https://api.apify.com/v2/acts/lost_end_found~shopify-store-leads/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d @input.json > stores.json
```

Never print, log or write the token to a file.

Cost: $3 per 1,000 Shopify stores returned, on the user's own Apify account.

## 3. Score against the offer

For each store, work out a fit score from 0 to 100 that you explain in one line. Build the rules from the user's offer, for example:

- **Size fit**: product count and median price in the target range.
- **Gap fit**: the app category they sell is missing (no reviews app, no subscriptions app, no loyalty app), or a competitor's app is installed (a switch pitch).
- **Market fit**: country and currency match where they can sell and support.
- **Reachability**: a public business email or contact page exists.
- **Activity**: products added or updated recently means the store is alive.

Show the scoring rules to the user before ranking, and adjust them if they disagree.

## 4. Deliver

A ranked table: store, domain, country, products, price range, relevant apps, fit score, reason, contact. Offer to save it as CSV (`shopify-leads-YYYY-MM-DD.csv`) and to draft emails with the `outreach-drafts` skill.

## Ground rules

- Only public storefront data. Don't log in, check out, or submit forms on the stores.
- Emails found are public business addresses. Treat them as company contacts, and respect opt-outs.
- Don't claim things about a store that the data doesn't show (revenue, traffic, owners).
