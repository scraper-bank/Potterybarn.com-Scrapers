# Potterybarn Product Category Scraper - Playwright (Python)

This Python-based scraper enables efficient extraction of product listing data from Potterybarn category pages. Utilizing the Playwright framework for robust browser automation and integrated with ScrapeOps for proxy management, it can reliably capture product details, category metadata, and navigation structures while navigating anti-bot challenges.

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

- **appliedFilters (array)**: List of currently active filters on the category page.
- **bannerImage**: URL of the hero or category header image.
- **breadcrumbs (array)**: Navigation path leading to the current category.
- **categoryId**: Unique identifier for the category (e.g., "window-treatments").
- **categoryName**: The human-readable name of the category.
- **categoryUrl**: The full URL of the category being scraped.
- **description**: SEO text and category descriptions found on the page.
- **pagination**: Information regarding current page and total pages (if applicable).
- **products (array)**: List of product items including names, prices, and thumbnails.
- **subcategories (array)**: Links and names of related sub-categories.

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
cd python/playwright/product_category
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_category_v1.py`:

```python
# In potterybarn_scraper_product_category_v1.py
url = "https://www.potterybarn.com/shop/window-treatments/"
```

3. Run the scraper:

```bash
python potterybarn_scraper_product_category_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_category_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_category.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/shop/[category-name]/`
- `https://www.potterybarn.com/shop/window-treatments/`
- `http://residential-proxy.scrapeops.io:8181` (Proxy entry point)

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
| `appliedFilters` | array | Array of active filter strings |
| `bannerImage` | string | URL of the category banner image |
| `breadcrumbs` | array | Array of objects containing 'name' and 'url' |
| `categoryId` | string | Internal slug or ID for the category |
| `categoryName` | string | Display name of the category |
| `categoryUrl` | string | Canonical URL of the category |
| `description` | string | Textual description of the category |
| `pagination` | null | Pagination details (object if available) |
| `products` | array | List of product objects extracted from the grid |
| `subcategories` | array | Array of objects containing subcategory names and links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items
- **bannerImage** (string): https://assets.pbimgs.com/pbimgs/ab/images/dp/ecm/202440/3443/091/372.jpg
- **breadcrumbs** (array): Contains a list of object items
- **categoryId** (string): window-treatments
- **categoryName** (string): Windows
- **categoryUrl** (string): https://www.potterybarn.com/shop/window-treatments/
- **description** (string): Text content (truncated)
- **pagination** (null): Information about current and total pages.
- **products** (array): Contains a list of items
- **subcategories** (array): Contains a list of object items

### Field Details
Nested objects in `breadcrumbs` and `subcategories` typically contain `name` (String) and `url` (String) keys. The `products` array contains nested objects representing individual items in the category grid.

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

The scraper uses **Playwright** to launch a headless browser instance. It navigates to the specified Potterybarn category URL and utilizes `playwright-stealth` to minimize detection. Once the page is loaded, it executes extraction logic that identifies the product grid, breadcrumbs, and category metadata. It handles relative URL conversion to absolute URLs automatically. The data is structured into a `ScrapedData` dataclass, checked for duplicates via a `DataPipeline`, and then appended to a JSONL file.

## Error Handling & Troubleshooting

- **Timeout Errors**: If the page fails to load, check your internet connection or increase the timeout settings in the `extract_data` function.
- **Selector Failures**: If Potterybarn updates their website layout, selectors may break. Check the logs to see which fields are returning empty values.
- **Proxy Issues**: Ensure your ScrapeOps API key is valid if you are receiving 403 or 401 errors.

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

This repository provides multiple implementations for scraping Potterybarn Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
- [Playwright - Product Category](./node/playwright/product_category/README.md)
- [Puppeteer - Product Category](./node/puppeteer/product_category/README.md)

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
- **Example Output**: See `example-data/product_category.json` for sample data structure
- **Scraper Code**: See `scraper/potterybarn_scraper_product_category_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.