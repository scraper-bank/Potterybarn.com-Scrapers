# Potterybarn Product Category Scraper - BeautifulSoup (Python)

This Potterybarn Product Category scraper is a powerful Python-based tool designed to extract comprehensive product listings and category metadata using the BeautifulSoup framework. It efficiently captures product details, category hierarchies, and navigation data while utilizing ScrapeOps to optimize request delivery and bypass basic bot detection.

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

- **appliedFilters (array)**: List of currently active filters on the category page
- **bannerImage (string)**: URL of the category's header or hero image
- **breadcrumbs (array)**: Navigation path including names and URLs (e.g., Home > Windows)
- **categoryId (string)**: Unique identifier for the category
- **categoryName (string)**: Human-readable name of the category
- **categoryUrl (string)**: The full canonical URL of the category
- **description (string)**: SEO description and category marketing text
- **pagination (object)**: Details regarding total pages and current position
- **products (array)**: List of products containing names, prices, ratings, URLs, and images
- **subcategories (array)**: List of child categories nested under the current page

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install -r requirements.txt
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/beautifulsoup/product_category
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
- `https://www.potterybarn.com/shop/[parent-category]/[child-category]/`

**Example URL:** `https://www.potterybarn.com/shop/window-treatments/`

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
| `appliedFilters` | array | List of active filter objects |
| `bannerImage` | string | URL of the category banner image |
| `breadcrumbs` | array | List of objects containing `name` and `url` |
| `categoryId` | string | Unique slug or ID for the category |
| `categoryName` | string | The title of the category page |
| `categoryUrl` | string | Direct link to the category |
| `description` | string | Text description of the category |
| `pagination` | null | Pagination details (if available) |
| `products` | array | List of product objects found on the page |
| `subcategories` | array | List of related sub-category links and names |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the results.
- **bannerImage** (string): The primary image link for the category header.
- **breadcrumbs** (array): Contains a list of object items representing the site hierarchy.
- **categoryId** (string): The unique identifier, e.g., "window-treatments".
- **categoryName** (string): The display name, e.g., "Window Treatments".
- **categoryUrl** (string): The absolute URL of the page.
- **description** (string): The marketing or SEO text content found on the page.
- **pagination** (null): Information about page counts (returns null if not applicable).
- **products** (array): A list of objects containing product `name`, `price`, `image`, `url`, and `id`.
- **subcategories** (array): A list of objects containing links to further refine the search.

### Field Details
The `products` array contains objects with the following structure: `id`, `name`, `url`, `image`, `price`, `currency`, `rating`, and `reviewCount`.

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

The scraper follows a structured workflow to extract data from Potterybarn:
1. **Request Phase**: It sends a request to the category URL via the ScrapeOps Proxy API to mask the scraper's identity.
2. **Parsing Phase**: It uses `BeautifulSoup` with the `lxml` or `html.parser` to traverse the DOM. It specifically targets product grid containers and metadata elements.
3. **Data Processing**: It cleans currency strings, converts relative URLs to absolute URLs using `urljoin`, and structures the data into a `ScrapedData` dataclass.
4. **Pipeline**: The `DataPipeline` class checks for duplicate categories based on the `categoryId` before appending the result as a new line in a `.jsonl` file.
5. **Concurrency**: It utilizes `ThreadPoolExecutor` to handle multiple category URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

- **403 Forbidden**: Usually indicates an IP block. Ensure your ScrapeOps API key is valid and you are using the proxy URL.
- **Empty Product List**: Potterybarn may change their CSS classes. Check if the selectors in the code match the current website structure.
- **Missing Fields**: Some categories may not have banner images or descriptions; the scraper uses default empty strings to prevent crashes.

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

- [Playwright - Product Category](./python/playwright/product_category/README.md)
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