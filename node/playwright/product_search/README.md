# Potterybarn Product Search Scraper - Playwright (Node.js)

This high-performance Node.js scraper allows you to extract comprehensive product listing data from Potterybarn search result pages. Utilizing the Playwright framework with stealth capabilities, it efficiently captures product details, search metadata, and related suggestions while bypassing common bot detection.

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

- **Products (Array)**: Comprehensive list of search results including:
    - Product Name and Brand
    - Price and Currency (USD)
    - Product Images (Primary and thumbnails with alt text)
    - Product Badges (e.g., "Bestseller", "Delivery Discount")
    - Availability Status and Messages
- **Search Metadata**: Contextual information about the search query and result count.
- **Related Searches**: Suggestions for similar search terms.
- **Recommendations**: Product suggestions based on the current search context.
- **Breadcrumbs**: Navigation path data (where available).
- **Pagination**: Information regarding total pages and current position.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install playwright cheerio
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/playwright/product_search
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_search_v1.js`:

```javascript
// In potterybarn_scraper_product_search_v1.js
const url = "https://www.potterybarn.com/search/results.html?words=wall%20art";
```

3. Run the scraper:

```bash
node potterybarn_scraper_product_search_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/search/results.html?words=[KEYWORD]`
- `https://www.potterybarn.com`
- `http://residential-proxy.scrapeops.io:8181` (Proxy-mediated access)

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}`;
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
| `breadcrumbs` | null | Navigation path (null if not present on search page) |
| `pagination` | null | Pagination details (null if single page) |
| `products` | array | Array of objects containing individual product details |
| `recommendations` | object | Object containing nested product recommendations |
| `relatedSearches` | array | Array of strings/objects for related query suggestions |
| `searchMetadata` | object | Metadata regarding the search execution and results |
| `sponsoredProducts` | null | List of promoted items (null if not applicable) |

### Field Descriptions

- **breadcrumbs** (null): Usually holds an array of link objects, but null in the provided search sample.
- **pagination** (null): Contains current page and total page count when multiple pages exist.
- **products** (array): The primary list of items found for the search query.
- **recommendations** (object): Data used by the site to suggest "customers also viewed" items.
- **relatedSearches** (array): A list of alternative search terms suggested by Potterybarn.
- **searchMetadata** (object): Includes internal tracking IDs and query parameters.
- **sponsoredProducts** (null): Reserved for items marked as advertisements.

### Field Details

- **Products Array**: Each item in the `products` array includes `images` (an array of objects with `url` and `altText`), `badges` (an array of labels like "Bestseller"), and `currency` (typically "USD").
- **Currency**: Extracted using a lookup utility that maps symbols like `$` to ISO codes like `USD`.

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

This scraper uses **Playwright** combined with the **Stealth Plugin** to simulate a real user browser session. It navigates to the Potterybarn search URL and waits for the dynamic content to load. Once the page is ready, it passes the HTML to **Cheerio** for efficient parsing. The script identifies product containers using CSS selectors and extracts structured data like pricing and image URLs. Finally, a `DataPipeline` class handles the storage, ensuring that duplicates are filtered out before saving the results line-by-line into a `.jsonl` file.

## Error Handling & Troubleshooting

- **Timeout Errors**: Potterybarn pages can be heavy. Increase the `timeout` in the `CONFIG` object if pages fail to load.
- **Selector Failures**: If the site updates its layout, data might return as `null`. Check the console logs for extraction warnings.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is valid and consider reducing `maxConcurrency`.

### Debugging

Enable detailed logging:

```javascript
// Enable debug logging
console.log('Debug mode enabled');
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
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.