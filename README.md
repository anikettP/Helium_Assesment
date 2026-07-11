# Shopify CRO Opportunity Engine

An end-to-end tool that takes a Shopify brand URL and generates a **prioritized CRO audit** using real site and catalog evidence — not generic advice.

## What It Does

- **Catalog Analysis** — Descriptions, images, stock levels, tags, pricing, product types
- **Collections** — Structure, SEO descriptions, empty collections, filters & sort
- **Product Detail Pages** — Reviews, image galleries, sticky ATC, cross-sell, urgency signals
- **Cart Experience** — Free shipping bar, upsells, express checkout, trust signals
- **Merchandising** — Homepage hero, featured products, announcement bar, navigation, social proof
- **Competitor Comparison** — Side-by-side gap analysis against a competitor store
- **Experiment Briefs** — Ready-to-run A/B test briefs for top 5 recommendations

## Scoring

Every opportunity is ranked by:

```
Priority = (Impact × Confidence) / Effort
```

Each finding includes **real evidence** pulled from the store's actual catalog and pages.

## Quick Start

```bash
# Install dependencies
npm install

# Run development (API + UI)
npm run dev
```

- **UI**: http://localhost:5173
- **API**: http://localhost:3001

## Usage

1. Open http://localhost:5173
2. Enter a Shopify store URL (e.g. `allbirds.com`)
3. Optionally add a competitor URL for gap analysis
4. Click **Run CRO Audit**
5. Review prioritized opportunities, experiment briefs, and competitor gaps

## Production

```bash
npm run build
npm start
```

Serves the built UI and API on port 3001.

## API

### POST `/api/audit`

```json
{
  "storeUrl": "allbirds.com",
  "competitorUrl": "on-running.com"
}
```

Returns `{ "jobId": "..." }`. Poll for results.

### GET `/api/audit/:jobId`

Returns audit status, progress, and results when complete.

## Architecture

```
server/
  crawler.js          — Fetches products.json, collections, PDPs, cart, homepage
  analyzers.js        — 30+ CRO heuristics across 5 categories
  scorer.js           — Impact × Confidence / Effort ranking
  experiment-briefs.js  — A/B test brief generation
  competitor.js       — Competitive gap analysis
  index.js            — Express API

src/
  components/         — React UI (dashboard, opportunities, briefs, competitor)
```

## How Evidence Is Gathered

| Source | Data |
|--------|------|
| `/products.json` | Catalog depth, descriptions, images, stock, pricing |
| `/collections.json` | Collection structure, descriptions, product counts |
| `/products/{handle}` | PDP gallery, reviews, ATC, cross-sell, trust |
| `/cart` | Shipping bar, upsells, express checkout |
| Homepage HTML | Hero, nav, trust signals, announcement bar |
| `/search` | Filters, sort options |

## License

MIT
