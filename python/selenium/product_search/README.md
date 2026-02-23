# Potterybarn Product Search Scraper - Selenium (Python)

This powerful Selenium-based Python scraper is designed to extract comprehensive search results from Potterybarn. It utilizes advanced browser automation to navigate search pages, handle dynamic content, and capture detailed product information including pricing, images, and metadata. By integrating with ScrapeOps residential proxies, it effectively manages anti-bot protections to ensure reliable data extraction for market research and price monitoring.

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

- **breadcrumbs**: Navigation path for the current search context.
- **pagination**: Details about total pages and current page state.
- **products (array)**: Detailed list of items including:
    - Product Name (string)
    - Additional Images (array of URLs and alt text)
    - Badges (e.g., "Bestseller", "Delivery Discount")
    - Ratings and Availability status
- **recommendations**: Suggested items or categories based on the search.
- **relatedSearches**: List of similar search queries suggested by Potterybarn.
- **searchMetadata**: Internal search identifiers and result counts.
- **sponsoredProducts**: Information on promoted items appearing in search.

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_search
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

- `https://www.potterybarn.com/search/results.html?words=[KEYWORD]`
- `https://www.potterybarn.com/search/results.html?words=wall%20art`
- Potterybarn internal search result pages routed via proxies.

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
| `breadcrumbs` | null | Navigation trail (currently null in search results) |
| `pagination` | null | Pagination details (currently null in search results) |
| `products` | array | Array of objects containing product details like images, badges, and names |
| `recommendations` | object | Object containing nested fields for suggested products |
| `relatedSearches` | array | Array of objects containing suggested search terms |
| `searchMetadata` | object | Object containing search result counts and metadata |
| `sponsoredProducts` | null | List of promoted items (if available) |

### Field Descriptions

- **breadcrumbs** (null): Usually contains a list of objects representing the category path.
- **pagination** (null): Contains information about next/previous pages and total results.
- **products** (array): The main list of product objects found on the search page.
- **recommendations** (object): Data regarding "People also viewed" or similar recommendation engines.
- **relatedSearches** (array): A list of strings or objects representing terms users often search for alongside the current query.
- **searchMetadata** (object): Technical details about the search query execution.
- **sponsoredProducts** (null): Contains items that are paid advertisements within the search results.

### Field Details
- **products array**: Each item contains `additionalImages` (a list of image objects with `url` and `altText`) and `badges` (labels like "Bestseller").
- **searchMetadata**: Includes specific internal tracking IDs used by Potterybarn.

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

This scraper uses **Selenium** with `undetected_chromedriver` to simulate a real user session on Potterybarn. 
1. **Navigation**: It opens the search results URL and waits for the DOM to load using `WebDriverWait`.
2. **Dynamic Handling**: Because Potterybarn loads content dynamically, the scraper uses Selenium to ensure JavaScript has finished rendering product grids.
3. **Extraction**: It parses the page source using BeautifulSoup for high-speed data extraction once the page is fully rendered.
4. **Data Pipeline**: Extracted items are passed through a `DataPipeline` class which checks for duplicates and saves the data into a JSONL file immediately to prevent data loss.
5. **Concurrency**: It uses `ThreadPoolExecutor` to manage multiple browser instances for faster scraping of multiple search terms.

## Error Handling & Troubleshooting

- **TimeoutException**: Occurs if the page takes too long to load. Try increasing the `WebDriverWait` time or check your proxy connection.
- **NoSuchElementException**: Potterybarn may change its HTML structure. Check if the CSS selectors in the code still match the live site.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and that you are using residential proxies.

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
- [Playwright - Product Search](./python/playwright/product_search/README.md)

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