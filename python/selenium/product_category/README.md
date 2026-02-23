# Potterybarn Product Category Scraper - Selenium (Python)

This powerful Python scraper allows you to extract comprehensive product listing data from Potterybarn category pages using Selenium and Selenium-wire. It is designed to navigate complex e-commerce layouts, handle dynamic content, and bypass anti-bot protections using ScrapeOps residential proxies to ensure reliable data collection at scale.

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

- **appliedFilters**: Currently active filters applied to the category (list)
- **bannerImage**: URL of the category header or banner image (string)
- **breadcrumbs**: Navigation path including names and URLs (array of objects)
- **categoryId**: Internal unique identifier for the category (string/null)
- **categoryName**: The display name of the current category (string)
- **categoryUrl**: The direct canonical URL of the category (string)
- **description**: SEO or introductory text describing the category (string)
- **pagination**: Data regarding total pages and current page position (object/null)
- **products**: Detailed list of products including name, price, currency, image, and product URL (array of objects)
- **subcategories**: List of related sub-sections or child categories within the current view (array of objects)

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 undetected-chromedriver selenium-wire
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_category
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
- `https://www.potterybarn.com/shop/furniture/all-furniture/`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```python
# ScrapeOps proxy configuration
PROXY_CONFIG = {
    'proxy': {
        'http': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'https': f'http://scrapeops:{API_KEY}@residential-proxy.scrapeops.io:8181',
        'no_proxy': 'localhost:127.0.0.1'
    }
}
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
| `appliedFilters` | null | Currently applied filter values |
| `bannerImage` | string | URL of the category hero/banner image |
| `breadcrumbs` | array | List of parent categories (name and url) |
| `categoryId` | null | Unique category identifier |
| `categoryName` | string | Name of the category page |
| `categoryUrl` | string | Full URL of the category |
| `description` | string | The descriptive text found at the top or bottom of the page |
| `pagination` | null | Current page and total pages information |
| `products` | array | List of product objects containing image, price, and name |
| `subcategories` | array | List of nested sub-category links |

### Field Descriptions

- **appliedFilters** (null): Currently active filters on the page.
- **bannerImage** (string): The primary visual image associated with the category header.
- **breadcrumbs** (array): An ordered list of navigation links leading to the current page.
- **categoryId** (null): Internal ID used by the site for this specific category.
- **categoryName** (string): The title of the category (e.g., "Window Treatments").
- **categoryUrl** (string): The specific URL being scraped.
- **description** (string): Marketing or SEO text describing the products in this category.
- **pagination** (null): Object containing current page number and total pages available.
- **products** (array): A collection of objects including `name`, `price`, `currency`, `url`, and `image`.
- **subcategories** (array): Links and names of deeper sub-sections within the current category.

### Field Details
- **Products Array**: Each item in the `products` list contains:
    - `name`: Product title (string)
    - `price`: Current selling price (number/null)
    - `url`: Direct link to the product page (string)
    - `image`: Primary product thumbnail URL (string)
    - `currency`: Usually "USD" (string)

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

The scraper utilizes **Selenium** with an **undetected-chromedriver** to mimic a real user session, which is essential for e-commerce sites like Potterybarn that rely on JavaScript for rendering product grids. 

1. **Initialization**: It sets up a WebDriver instance using `selenium-wire` to allow proxy integration via ScrapeOps.
2. **Navigation**: The scraper visits the provided category URL and waits for specific elements (like product cards) to load using `WebDriverWait`.
3. **Extraction**: It uses BeautifulSoup to parse the page source once the JavaScript has finished execution. It targets specific CSS classes and data attributes to extract product details, breadcrumbs, and descriptions.
4. **Data Pipeline**: Extracted items are passed through a `DataPipeline` class which checks for duplicates and saves the data line-by-line into a JSONL file.
5. **Concurrency**: The script is designed to handle multiple URLs concurrently using a `ThreadPoolExecutor`, significantly increasing the scraping speed.

## Error Handling & Troubleshooting

- **TimeoutErrors**: If the page fails to load within the allotted time, the scraper will log a timeout and attempt to retry.
- **Selector Failures**: If Potterybarn updates their website layout, the selectors might break. The scraper uses safe extraction methods that return `None` rather than crashing the script.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and that you are using the residential proxy endpoint.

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
- [Playwright - Product Category](./python/playwright/product_category/README.md)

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