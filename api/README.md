# API Directory

This plugin now uses the unified **TRMNL Proxy Gateway** (`trmnl-proxy-gateway`) to serve quotes.

## Active Endpoints (Gateway)

- **Daily / Random Quote:**
  ```text
  https://api.trmnl.us/max-payne/v1/quote?tz={{ trmnl.user.utc_offset }}&mode=random
  ```
  - Default mode is deterministic `daily` (zero repeats per full cycle, cached 24h, timezone-aware via `tz`).
  - Optional query parameters:
    - `game`: `1`, `2`, `3`, or `all` (default)
    - `character`: e.g. `Max Payne`, `Mona Sax`
    - `mode`: `daily` (default) or `random`
- **Catalog:**
  ```text
  https://api.trmnl.us/max-payne/v1/catalog
  ```

**Response format:**
```json
{
  "text": "Quote text here",
  "character": "Max Payne",
  "game": "Max Payne",
  "updated_on": "2026-12-19T00:00:00.000Z"
}
```

## Source Data

All quotes come from [`quotes.json`](../quotes.json) in the repository root:
- **59 total quotes** verified from Wikiquote
- **54 Max Payne quotes** across the trilogy (MP1: 20, MP2: 26, MP3: 13)
- **5 Mona Sax quotes** from Max Payne 2

`trmnl-proxy-gateway` syncs `quotes.json` from this repository (`npm run sync-data`).

## Legacy Static Endpoint (`random-quote.json`)

[`random-quote.json`](./random-quote.json) is kept updated daily by [`update-random-quote.yml`](../.github/workflows/update-random-quote.yml) for backwards compatibility with legacy forks and older plugin configurations. Newer installations use the gateway API above.

If you still need to generate a local snapshot manually, [`generate_random_quote.py`](../generate_random_quote.py) remains available:

```bash
python3 generate_random_quote.py
python3 generate_random_quote.py --list
```

---

**Related Documentation:**
- [Main README](../README.md)
- [Setup Guide](../docs/SETUP.md)
- [Contributing Guide](../docs/CONTRIBUTING.md)
