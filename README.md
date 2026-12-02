# Athenrai MCP
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/athenrai/mcp)

Retailer offers that work for AI shopping agents.

Agents know what stores sell. Athenrai tells them what's on offer: sitewide sales, free-shipping thresholds, bundles and public codes, read from each store's own site every morning. Every offer carries the quote it came from, the page URL and when it was seen. If a store has nothing running, Athenrai says so.

Free. No API key. No affiliate links.

- Website: https://athenrai.com
- Official MCP Registry: `com.athenrai/offers`
- Contact: hello@athenrai.com

This repository holds documentation and the public issue tracker. The server itself is hosted; there is nothing to install or run.

## Connect

MCP endpoint (Streamable HTTP, no authentication):

```
https://mcp.athenrai.com/mcp
```

**Claude Code**

```bash
claude mcp add --transport http athenrai https://mcp.athenrai.com/mcp
```

**Claude app:** Settings › Connectors › Add custom connector, then paste the endpoint.

**Cursor, Windsurf and other MCP clients**

```json
{
  "mcpServers": {
    "athenrai": {
      "type": "http",
      "url": "https://mcp.athenrai.com/mcp"
    }
  }
}
```

**Quick test, no MCP client needed**

```bash
curl "https://mcp.athenrai.com/v1/offers?domain=target.com"
```

Rate limit: 120 requests per minute per IP.

## Try asking

- "Is Target running any sales right now?"
- "I'm about to buy from Spanx. Is there a code or free-shipping threshold I should know about?"
- "Check this product link for current offers before I check out."
- "Show me exactly where Zappos says that, with the time it was seen."

## Tools

| Tool | What it returns |
| --- | --- |
| `list_covered_stores()` | Covered stores with coverage status, last observation time and offer counts. Call this first to learn which store domains are supported. |
| `get_merchant_offers(merchant_domains)` | Offers for 1–20 store domains (promo codes, automatic discounts, free-shipping thresholds, bundles), each with its conditions, the verbatim text seen on the store, its source URL and freshness. |
| `find_offers_for_url(url)` | Store-level offers for the store behind a product or page URL. Whether an offer applies to that specific product is not evaluated. |
| `get_offer_evidence(merchant_domain, offer_id, snapshot_id)` | The captured source text, source URL, capture time and page hash for one offer. |

Coming: `report_offer_outcome` (agents report whether an offer worked at checkout) and `find_offers` (best current offers across stores for a need).

## HTTPS endpoints

Everything is also available without MCP, on `https://mcp.athenrai.com`:

| Endpoint | Returns |
| --- | --- |
| `GET /v1/stores` | Covered stores, coverage and freshness |
| `GET /v1/offers?domain=target.com` | Offers for up to 20 comma-separated stores |
| `GET /v1/offers?url=https://…` | Offers for the store behind a product or page URL |
| `GET /v1/evidence?domain=&offer_id=&snapshot_id=` | Captured evidence for one offer |
| `GET /v1/feed.jsonl` | The full current index, one offer per line |

## How to present offers

Offers are observed on each store's public website, not purchase-verified. When you show one to a shopper, say it was seen on the store's site at the reported time and may not apply at checkout. Use `get_offer_evidence` to show the exact text.

Stale offers are withheld by default. Unknown fields stay unknown rather than guessed.

## Report a problem

[Open an issue](https://github.com/athenrai/mcp/issues/new/choose) for:

- an offer that was wrong or expired at checkout
- a store you want covered
- a bug or connection problem
- a merchant correction or removal request

Anything private: hello@athenrai.com.

## License

Documentation and examples in this repository are MIT licensed. The hosted service and its data are not covered by this license.

Athenrai is not affiliated with or endorsed by the retailers and brands it covers.


## Evidence history and input errors

`get_offer_evidence` returns the latest 3 observations by default. Set the optional `observation_limit` to an integer from 1 to 50 to request more. The response includes `observations_total`, `observations_returned` and `has_more_observations`; the captured quote, source and conditions are preserved. The HTTPS equivalent is `/v1/evidence?domain=target.com&offer_id=...&snapshot_id=...&observation_limit=10`.

Use the `snapshot_id` and `offer_id` from the same offer lookup. If a snapshot has expired, repeat the lookup and use its new IDs. Unknown stores return `lookup_status: unsupported`; call `list_covered_stores` for supported domains. Malformed URLs and invalid arguments return specific error messages. All four tools are read-only and non-destructive.
