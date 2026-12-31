# pokemon-market-scan

Personal project: daily search for Pokémon TCG cards on Facebook Marketplace near Joinville/SC (80 km) and Florianópolis/SC (15 km), in Brazil, comparing listings with reference prices from the MYP Cards API and negotiating up to 50% of the reference price.

This repository documents the project submitted for access to the MYP Cards API. It contains no API keys, tokens, credentials, or personal data.

## What it does

- Searches Facebook Marketplace once a day for Pokémon cards, single cards or lots.
- Maximum budget: R$ 500 per card or lot.
- Accepted conditions: NM, LP, MP and HP. DM is excluded.
- For each identified card, it looks up the reference price on MYP Cards for the same card, edition and condition (`price_min` / `price_med`).
- Negotiation ceiling: 50% of the MYP Cards reference price. The initial offer is usually 35–40% of the reference price.
- No message, offer, meeting or payment is sent to a seller without the owner's explicit approval.

## Data source and attribution

Price data used by this project comes from **MYP Cards** — https://mypcards.com

API documentation: https://mypcards.github.io/mypcards-api/

Base URL: `https://mypcards.com/api/v1`

Relevant endpoints:

- `GET /pokemon/carta/{nome}` — search a card by exact name
- `GET /pokemon/precos/{codigo}` — get a card by code (Base64)
- `GET /pokemon/precos` — list cards with prices
- `GET /produto/{id}/historico` — 90-day price history (requires an API token)

Authentication: `X-Api-Token` header. There is no trending endpoint in the API, so "in demand" is approximated from weekly edition variation and price history when available.

## Expected volume

Low volume, personal use only: about 1 check per day, a few dozen API requests per day at most, only to look up prices for specific cards found on Marketplace.

## Status

Work in progress. The daily search is already scheduled; the MYP Cards reference price lookup is pending API access approval.
