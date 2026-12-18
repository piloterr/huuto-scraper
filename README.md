<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Huuto Scraper API by Piloterr – scrape Huuto data as JSON" width="100%"></a>
</p>

# Huuto Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Huuto Scraper API** lets you extract public data from Huuto as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Huuto Ad API** — One Huuto ad.
- **Huuto Search API** — Auctions and buy-now ads on huuto.net.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Huuto Ad API](#huuto-ad-api) | `/v2/huuto/ad` | 100 | One Huuto ad. query is the full /kohteet/ URL from search. |
| [Huuto Search API](#huuto-search-api) | `/v2/huuto/search` | 100 | Auctions and buy-now ads on huuto.net. query is a keyword such as kirja, or a full search URL. page starts at 1. |

## Table of contents

- [How it works](#how-it-works)
- [Huuto Ad API](#huuto-ad-api)
- [Huuto Search API](#huuto-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Huuto Ad API

One Huuto ad. query is the full /kohteet/ URL from search.

`GET | POST https://api.piloterr.com/v2/huuto/ad` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Full huuto.net ad URL. Example: https://www.huuto.net/kohteet/kiss-kirja/655226938 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed object |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/huuto/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.huuto.net/kohteet/kiss-kirja/655226938",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HuutoAd = {
  url?: string;
  image?: string;
  price?: number;
  title?: string;
  buy_now?: number;
  currency?: string;
  location?: string;
  description?: string;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.huuto.net/kohteet/kiss-kirja/655226938",
});

const response = await fetch(`https://api.piloterr.com/v2/huuto/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HuutoAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/huuto/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.huuto.net/kohteet/kiss-kirja/655226938"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://www.huuto.net/kohteet/mx-vs-atv-reflex-essentials-psp-peli-ale/654425298",
  "image": "https://images.huuto.net/v1/00fe/8607a9d6808dcf84e4dbe8f332d/578585385-detail1x.jpg",
  "price": 14.06,
  "title": "MX vs ATV - Reflex - Essentials (PSP -peli) ALE!",
  "buy_now": 14.06,
  "currency": "EUR",
  "location": "Kangasala",
  "description": "Kaahaile motocross-pyorilla ja monkijoilla!\n• Tee mahtavia temppuja motocross-pyorilla ja monkijoilla ja venyta freestyle-kilpa-ajon rajo…",
  "price_display": "14,06 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `image` | string |  |
| `price` | number |  |
| `title` | string |  |
| `buy_now` | number |  |
| `currency` | string |  |
| `location` | string |  |
| `description` | string |  |
| `price_display` | string |  |

## Huuto Search API

Auctions and buy-now ads on huuto.net. query is a keyword such as kirja, or a full search URL. page starts at 1.

`GET | POST https://api.piloterr.com/v2/huuto/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword or a huuto.net search URL. Example: kirja |
| `page` | number | — | Page number, starting at 1. Example: 2 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed object |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/huuto/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "kirja",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type HuutoSearch = {
  results?: {
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    currency?: string;
    location?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "kirja",
});

const response = await fetch(`https://api.piloterr.com/v2/huuto/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as HuutoSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/huuto/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "kirja"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.huuto.net/kohteet/terry-pratchett-pokkari-kokoelma-kiekkomaailma-discworld-fan/655268727",
      "image": "https://images.huuto.net/v1/0f45/1383bd72266e92305f29ece0c06/579233305-card1x.avif",
      "price": 280,
      "title": "TERRY PRATCHETT pokkari kokoelma Kiekkomaailma Discworld fan",
      "currency": "EUR",
      "location": "Turku",
      "price_display": "280,00 €"
    }
  ],
  "pagination": {
    "next": "https://www.huuto.net/haku?q=kirja&page=2",
    "page": 1,
    "per_page": 24,
    "total_pages": 8415,
    "total_results": 201949
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].title` | string |  |
| `results[].currency` | string |  |
| `results[].location` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Huuto plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Huuto?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/huuto/ad` **100**, `/v2/huuto/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Huuto API return?

Each endpoint returns structured JSON: **Huuto Ad** — `url`, `image`, `price`, `title`, `buy_now`, `currency`; **Huuto Search** — `results[]`, `results[].url`, `results[].image`, `results[].price`, `results[].title`, `results[].currency`.

### How do I paginate Huuto results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Automobile.tn Scraper API](https://github.com/piloterr/automobiletn-scraper)
- [Autoplius Scraper API](https://github.com/piloterr/autoplius-scraper)
- [AutoScout24 Scraper API](https://github.com/piloterr/autoscout24-scraper)
- [Autotalli Scraper API](https://github.com/piloterr/autotalli-scraper)
- [Autotrader Scraper API](https://github.com/piloterr/autotrader-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Huuto is a trademark of its respective owner. This repository is not affiliated with or endorsed by Huuto. Examples are released under the MIT license.</sub>
