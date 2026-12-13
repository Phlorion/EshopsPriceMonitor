# Eshops Price Monitor

A Python CLI tool that searches for products across e-shops using the Brave Search API, scrapes the resulting product pages, extracts structured product data (`application/ld+json`), and exports the results to Excel or JSON.

## How It Works

1. **Search (`brave_crawler.py`)**: Queries the Brave Search API for a given product search string.
2. **Filter (`skiplist.txt`)**: Excludes URLs whose domain appears in `skiplist.txt`.
3. **Fetch (`html_fetcher.py`)**: Concurrently downloads page HTML via `requests` or `curl_cffi`, with a `playwright` Chromium fallback for bot-protected or client-rendered pages.
4. **Extract (`product_finder.py`, `product_extractor.py`)**: Parses `application/ld+json` scripts on each page to extract product details (name, barcode/GTIN, price, availability, etc.).
5. **Export (`main.py`)**: Saves extracted results to `out/main_out.xlsx` (default) or `out/main_out.json` (`--json`).

## Setup

Install dependencies:

```bash
pip install requests beautifulsoup4 curl_cffi playwright pandas openpyxl python-dotenv
playwright install chromium
```

Set your Brave Search API key in a `.env` file (or pass it with `--api-key`):

```env
BRAVE_API_KEY=your_api_key_here
```

## Usage

```bash
python main.py "product query"
```

### Common Options

- `--count <n>`: Number of search results to fetch.
- `--offset <n>`: Search result page offset.
- `--country <code>`: 2-letter country code (e.g., `GR`, `US`).
- `--search_lang <code>`: Language code (e.g., `el`, `en`).
- `--cffi`: Use `curl_cffi` instead of `requests`.
- `--json`: Output `out/main_out.json` instead of `out/main_out.xlsx`.
- `--verbose`: Print detailed extraction logs.
- `--api-key <key>`: Override `BRAVE_API_KEY`.

Default crawler and scraper settings (including request headers) can be adjusted in `config.json`.
