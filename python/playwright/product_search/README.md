# Potterybarn Product Search Scraper - Playwright (Python)

This Python-based scraper allows you to efficiently extract product search results from Potterybarn using the Playwright framework. It is designed to navigate search result pages, handle dynamic content, and extract comprehensive product metadata into structured JSONL files, integrated with ScrapeOps for robust anti-bot bypass.

## Table of Contents

- [What This Scraper Extracts](#what-this-scraper-extracts)
- [Quick Start](#quick-start)
- [Supported URLs](#supported-urls)
- [Configuration](#configuration)
- [Output Schema](#output-schema)
- [Anti-Bot Protection](#anti-bot-protection)
- [How It Works](#how-it-works)
- [Error Handling & Troubleshooting](#error-handling--troubleshooting)
- [Alternative Implementations](#alternative-implementations)

## What This Scraper Extracts

- **Breadcrumbs**: Navigation path for the current search context.
- **Pagination**: Current page, total pages, and navigation URLs for next/previous pages.
- **Products**: A detailed list of items including:
    - Product names (string)
    - Pricing and currency (object/string)
    - Primary and additional images (array of objects)
    - Product URLs and SKUs
- **Recommendations**: Suggested products based on the search query.
- **Related Searches**: List of similar search terms suggested by Potterybarn.
- **Search Metadata**: Contextual information about the search execution.
- **Sponsored Products**: Data regarding promoted items within the search results.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install playwright beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/playwright/product_search
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_search_v1.py`:

```python
# In potterybarn_scraper_product_search_v1.py
url = "https://www.potterybarn.com/search/results.html?words=wall%20art"
```

3. Run the scraper:

```bash
python potterybarn_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/search/results.html?words=[QUERY]`
- `https://www.potterybarn.com` (General landing pages)
- `http://residential-proxy.scrapeops.io:8181` (Proxy-routed internal requests)

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
proxy_url = f"https://proxy.scrapeops.io/v1/?api_key={API_KEY}"
```

**ScrapeOps Features:**
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management
- Note: CAPTCHA challenges may occur depending on site behavior and cannot be guaranteed to be resolved automatically

## Output Schema

The scraper outputs data in JSONL format (one JSON object per line). Each object contains:

| Field | Type | Description |
| :--- | :--- | :--- |
| `breadcrumbs` | null | Navigation links for the search category (if available). |
| `pagination` | object | Contains current page, total pages, and next/prev URLs. |
| `products` | array | List of product objects including titles, prices, and images. |
| `recommendations` | object | Suggested items related to the search. |
| `relatedSearches` | array | List of alternative search queries. |
| `searchMetadata` | object | Metadata regarding the search result count and query info. |
| `sponsoredProducts` | null | Data for paid advertisement listings. |

### Field Descriptions

- **breadcrumbs** (null): Currently returns null for general search results but reserved for category-specific search paths.
- **pagination** (object): Tracks the progress through multiple result pages.
- **products** (array): The core list of search results found on the page.
- **recommendations** (object): Contains algorithmically generated product suggestions.
- **relatedSearches** (array): Provides strings or links for similar user queries.
- **searchMetadata** (object): Technical details about the search response.
- **sponsoredProducts** (null): Reserved for future extraction of ad-based product listings.

### Field Details

The `products` array contains objects with detailed image arrays (`additionalImages`) which include both `altText` and `url`. The `pagination` object includes boolean flags like `hasNextPage` to control crawling loops.

## Anti-Bot Protection

This scraper can integrate with ScrapeOps to help handle Potterybarn's anti-bot measures:

### Why ScrapeOps?

Potterybarn may employ various anti-scraping measures including:
- Rate limiting and IP blocking
- Browser fingerprinting
- CAPTCHA challenges (may occur depending on site behavior)
- JavaScript rendering requirements
- Request pattern analysis

### ScrapeOps Integration

The scraper can use ScrapeOps proxy service which may provide:

1. **Proxy Rotation**: May help distribute requests across multiple IP addresses
2. **Request Optimization**: May optimize headers and request patterns to reduce detection
3. **Retry Logic**: Built-in retry mechanism with exponential backoff

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

### Getting Started with ScrapeOps

1. Sign up for a free account at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
2. Get your API key from the dashboard
3. Replace `YOUR-API-KEY` in the scraper code
4. The scraper can use ScrapeOps for requests (if configured)

**Free Tier**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## How It Works

This scraper uses **Playwright** for asynchronous browser automation. It launches a headless browser instance and utilizes `playwright-stealth` to minimize detection. 
1. **Navigation**: It navigates to the Potterybarn search URL and waits for the DOM to load.
2. **Extraction**: It uses a combination of CSS selectors and internal data structures to pull product information.
3. **Data Pipeline**: Extracted data is passed through a `DataPipeline` class which checks for duplicates before appending the results to a `.jsonl` file.
4. **Resilience**: It includes a currency detection utility and URL normalization to ensure all product links are absolute and prices are correctly formatted.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, increase the `timeout` values in the Playwright `goto` or `wait_for_selector` calls.
- **Proxy Issues**: Ensure your ScrapeOps API key is active and has remaining credits.
- **Selector Changes**: Potterybarn frequently updates their frontend; if `products` returns empty, inspect the page and update the CSS selectors in the extraction logic.

### Debugging

Enable detailed logging:

```python
# Enable debug logging
import logging
logging.basicConfig(level=logging.DEBUG)
```

This will show:
- Request URLs and responses
- Extraction steps
- Parsing errors
- Retry attempts

### Retry Logic

The scraper includes retry logic with configurable retry attempts and exponential backoff.

## Alternative Implementations

This repository provides multiple implementations for scraping Potterybarn Product Search pages:

### Python Implementations

- [BeautifulSoup - Product Search](./python/BeautifulSoup/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
- [Playwright - Product Search](./node/playwright/product_search/README.md)
- [Puppeteer - Product Search](./node/puppeteer/product_search/README.md)

### Choosing the Right Implementation

**Use BeautifulSoup/Cheerio** when:
- You need fast, lightweight scraping
- JavaScript rendering is not required
- You want minimal dependencies
- You're scraping simple HTML pages

**Use Playwright** when:
- You need modern browser automation with excellent API
- You want built-in waiting and auto-waiting features
- You need cross-browser support (Chromium, Firefox, WebKit)
- You want reliable network interception

**Use Puppeteer** when:
- You only need Chromium/Chrome support
- You want a mature, stable API
- You need Chrome DevTools Protocol features
- You prefer a smaller dependency footprint

**Use Selenium** when:
- You need maximum browser compatibility
- You're working with legacy systems
- You need WebDriver standard compliance
- You want the most widely-used framework


## Performance Considerations

### Concurrency

The scraper supports concurrent requests. See the scraper code for configuration options.

**Recommendations:**
- Start with minimal concurrency for testing
- Gradually increase based on your ScrapeOps plan limits
- Monitor for rate limiting or blocking

### Output Format

Data is saved in JSONL format (one JSON object per line):
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools
- Each line is a complete, valid JSON object

### Memory Usage

The scraper processes data incrementally:
- Products are written to file immediately after extraction
- No need to load entire dataset into memory
- Suitable for scraping large pages

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Potterybarn pages before scraping
5. **Update Selectors**: Potterybarn may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Framework Documentation**: See framework-specific documentation
- **Example Output**: See `example-data/product_search.json` for sample data structure
- **Scraper Code**: See `scraper/potterybarn_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.