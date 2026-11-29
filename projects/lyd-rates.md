# LYD Rates API

**Under development** · A personal API project by Mohamed Bay.

I’m building LYD Rates for developers who need to convert between Libyan dinars and foreign currencies. An app can request the Central Bank of Libya’s official bulletin, parallel-market quotes from Mushir Tripoli, or both in one call. Each market keeps its own prices and dates.

[Visit the site](https://lyd-rates-api.mohamed-kbay.workers.dev/) · [Browse the market preview](https://lyd-rates-api.mohamed-kbay.workers.dev/markets) · [Read the API reference](https://lyd-rates-api.mohamed-kbay.workers.dev/docs)

![The terminal homepage links to the markets, API manual and account access](../assets/lyd-rates/terminal.png)

## Market preview

In the official bulletin, some rates are published per 10 or 100 units. The API preserves the published lot and also gives the price per unit and the value of one Libyan dinar. The parallel feed identifies the instrument so an app can select a cash, transfer or bank-cheque quote.

![The public markets screen with the official bulletin sample selected](../assets/lyd-rates/markets.png)

## Developer access

I built the data collection, currency conversions, account dashboard and API-key controls. A developer can sign in, request access, then create a personal key after approval. The dashboard shows the subscription expiry and successful request count. A subscription costs 50 LYD per month and includes unlimited feed requests.

Use `GET /api/rates?market_type=all` to fetch both markets in one authenticated request. The response groups them under `markets.official` and `markets.parallel`.

![The public API reference with an exchange-rate endpoint and its request example](../assets/lyd-rates/api-reference.png)

[All projects](../PROJECTS.md)
