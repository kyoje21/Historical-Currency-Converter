# Historical Converter

Deployable to Vercel. Uses FXRatesAPI to fetch modern exchange rates and a local historical dataset to convert between modern currencies and historical units.

## Setup

1. Create a Vercel project (or use `vercel` CLI).
2. Set environment variable `FXRATES_API_KEY` in your Vercel project settings.
3. Deploy. The frontend is served from `/public/index.html`. The serverless API is at `/api/convert`.

### API usage

`GET /api/convert?currency=USD&amount=100&mode=modern-to-historical`

or

`GET /api/convert?currency=EUR&amount=2&mode=historical-to-modern`