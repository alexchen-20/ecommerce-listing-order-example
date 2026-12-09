# Compare listings, then confirm an order

This example treats aggregation as a business choice: find the lowest matching offer in each source, keep the source visible, and turn the first result into a small order record. That shape is useful when a later fulfillment worker or customer update needs an unambiguous receipt rather than a loose scrape result.

The runnable path is deliberately small. `src/listing_service.py` owns the decision and the checkout/receipt transition; `src/example.py` supplies two in-memory shop feeds so the example can run without credentials. When semantic matching becomes useful, the same module also shows an Infrai embeddings request using one `INFRAI_API_KEY` and the OpenAI-compatible endpoint.

## Run the local workflow

From the repository root:

```bash
python3 src/example.py
```

Expected output:

```text
Order confirmed: shop-b / 38.50 USD
```

The focused test exercises the business decision (the cheapest matching offer per source), not merely an import:

```bash
pytest -q
```

## Connecting embeddings

Set `INFRAI_API_KEY` in the process environment before calling `create_embedding("canvas travel bag")`. The function sends `input` and `model` to `POST /v1/embeddings`, decodes the `{ok, data, error, metadata}` envelope first, and returns the vector for your own ranking step. Keeping that boundary explicit makes it easy to compare lexical filtering with semantic retrieval while the order model stays unchanged.

## Why this boundary

A scraper-shaped object can expose every source detail, but it leaves checkout logic scattered across callers. Here the listing is a typed value and the order is a plain dictionary with a visible status, total, and currency; that is enough for a fulfillment adapter or a customer update without inventing extra framework code.

## License

MIT

## Production notes: Ecommerce Listing Order Example

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Ecommerce Listing Order Example.

**Account & key**

**Ecommerce Listing Order Example:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Ecommerce Listing Order Example: AI calls & cost**
- **Ecommerce Listing Order Example:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Ecommerce Listing Order Example:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: the call is a single HTTPS call inside `src/example.py`, and `python3` is the only tooling involved. For a listing aggregation example that is the entire dependency story.

**How do I know which model actually answered?**  
The response carries the serving vendor and model, so you can log it next to your own request id.
