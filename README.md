<p align="center">
  <a href="https://scrapfly.io/scrapers/redfin"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Redfin Scraper for Python. Homes for sale and for rent." width="100%">
  </picture></a>
</p>

# Redfin Scraper for Python

Use `scrape_property_for_sale` for sale listings and `scrape_property_for_rent` for rentals. Both take lists of property URLs.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-redfin) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/redfin-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [redfin.py](redfin.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_property_for_rent` | `urls` | None |
| `scrape_property_for_sale` | `urls` | None |
| `scrape_search` | `url` | None |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_property_for_sale '{"urls": ["URLS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_property_for_sale`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "address": {"type": "string"},
      "description": {"type": ["string", "null"]},
      "price": {"type": ["string", "null"]},
      "estimatedMonthlyPrice": {"type": "string"},
      "propertyUrl": {"type": "string"},
      "attachments": {"type": "array", "items": {"type": "string"}},
      "details": {"type": "array", "items": {"type": "string"}},
      "features": {
        "type": "object",
        "properties": {
          "Parking Information": {"type": "array", "items": {"type": "string"}}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_property_for_rent</code> · rentalId, unitTypesByBedroom</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "rentalId": {"type": "string"},
      "unitTypesByBedroom": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "bedroomTitle": {"type": "string"},
            "availableUnitTypes": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "unitTypeId": {"type": "string"},
                  "units": {"type": "array"},
                  "availableUnits": {"type": "integer"},
                  "bedrooms": {"type": "integer"},
                  "fullBaths": {"type": "integer"},
                  "halfBaths": {"type": "integer"},
                  "name": {"type": "string"},
                  "rentPriceMax": {"type": "integer"},
                  "rentPriceMin": {"type": "integer"},
                  "sqftMax": {"type": "integer"},
                  "sqftMin": {"type": "integer"},
                  "status": {"type": "string"},
                  "style": {"type": "string"},
                  "totalUnits": {"type": "integer"}
                }
              }
            }
          }
        }
      }
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · mlsId, price, beds, baths</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "mlsId": {
        "type": "object",
        "properties": {"label": {"type": "string"}, "value": {"type": "string"}}
      },
      "price": {
        "type": "object",
        "properties": {"value": {"type": "integer"}, "level": {"type": "integer"}}
      },
      "beds": {"type": "integer"},
      "baths": {"type": "number"},
      "fullBaths": {"type": ["integer", "null"]},
      "location": {
        "type": "object",
        "properties": {"value": {"type": "string"}, "level": {"type": "integer"}}
      },
      "streetLine": {
        "type": "object",
        "properties": {"value": {"type": "string"}, "level": {"type": "integer"}}
      },
      "countryCode": {"type": "string"},
      "showAddressOnMap": {"type": "boolean"},
      "soldDate": {"type": ["integer", "null"]},
      "searchStatus": {"type": "integer"},
      "propertyType": {"type": "integer"},
      "uiPropertyType": {"type": "integer"},
      "listingType": {"type": "integer"},
      "propertyId": {"type": "integer"},
      "listingId": {"type": "integer"},
      "dataSourceId": {"type": "integer"},
      "marketId": {"type": "integer"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/redfin-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
