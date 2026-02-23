# Potterybarn Product Search Scraper - Cheerio (Node.js)

This high-performance Node.js scraper allows you to extract comprehensive search result data from Potterybarn using the Cheerio and Axios libraries. It is designed to efficiently gather product listings, pricing, and metadata while utilizing ScrapeOps to navigate anti-bot protections seamlessly.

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

- **Products (Array)**: Detailed list of products including:
    - Product Name (string)
    - Product ID (string)
    - Price and Pre-Discount Price (number)
    - Currency (string)
    - Availability Status and Messages (string)
    - Badges (e.g., "Bestseller", "Clearance")
    - Images (array of URLs and Alt Text)
    - Promotions and Discounts (array)
- **Search Metadata**: Contextual information about the search query and results.
- **Related Searches**: Suggestions for similar search terms.
- **Schema Data**: Structured JSON-LD or microdata found on the page.
- **Recommendations**: Product suggestions related to the search.
- **Breadcrumbs**: Navigation path (if available).
- **Pagination**: Information regarding total pages and current position.

## Quick Start

### Prerequisites

- Node.js 14 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
npm install cheerio axios
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```javascript
const API_KEY = "YOUR-API-KEY";
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd node/cheerio-axios/product_search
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
- `https://www.potterybarn.com` (General search landing pages)
- `https://proxy.scrapeops.io/v1/?` (Proxied search requests)

Example: `https://www.potterybarn.com/search/results.html?words=wall%20art`

## Configuration

### Scraper Parameters

The scraper supports several configuration options. See the scraper code for available parameters.

### ScrapeOps Configuration

The scraper can use ScrapeOps for anti-bot protection and request optimization:

```javascript
// ScrapeOps proxy configuration
const proxyUrl = `https://proxy.scrapeops.io/v1/?api_key=${API_KEY}&url=${encodeURIComponent(targetUrl)}`;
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
| `breadcrumbs` | null | Navigation breadcrumb trail (null if not found) |
| `pagination` | null | Pagination details (null if not found) |
| `products` | array | Array of objects containing individual product details |
| `recommendations` | object | Object containing nested product recommendations |
| `relatedSearches` | array | Array of suggested search terms |
| `schemaData` | array | Array of structured schema objects (JSON-LD) |
| `searchMetadata` | object | Metadata regarding the search execution and results |
| `sponsoredProducts` | null | List of sponsored items (null if not found) |

### Field Descriptions

- **breadcrumbs** (null): Currently returns null in the provided search results context.
- **pagination** (null): Currently returns null; pagination logic may require specific search parameters.
- **products** (array): A collection of objects including `name`, `price`, `productId`, `images`, and `availability`.
- **recommendations** (object): Contains algorithmically generated product suggestions.
- **relatedSearches** (array): List of strings or objects representing terms users often search for next.
- **schemaData** (array): Raw structured data extracted from the page source for SEO/Rich Snippets.
- **searchMetadata** (object): Includes technical details about the search query.
- **sponsoredProducts** (null): Placeholder for products marked as advertisements.

### Field Details
- **Products Array**: Each item includes `preDiscountPrice` and `price` to calculate savings. `badges` contain labels like "Bestseller" or "Fast 5 Day".
- **Images**: Provided as an array of objects containing `url` and `altText`.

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

- **Navigation**: The scraper uses `axios` to send HTTP GET requests to Potterybarn search URLs. It specifically targets the search results page structure.
- **Extraction**: It uses `cheerio` to load the HTML and parse specific selectors. It looks for product grid containers and iterates through items to extract properties like `productId`, `price`, and `images`.
- **Data Processing**: A `DataPipeline` class handles the incoming items, checks for duplicates using `productId`, and writes the data to a local `.jsonl` file.
- **Framework Role**: Cheerio acts as a fast, "jQuery-like" parser for server-side HTML. Unlike browser-based tools, it doesn't execute JavaScript, making it extremely fast but reliant on the initial HTML response.

## Error Handling & Troubleshooting

- **Connection Timeouts**: If requests fail, check the `CONFIG.timeout` setting.
- **Selector Breaking**: Potterybarn frequently updates their DOM. If `products` returns an empty array, inspect the page for new class names.
- **Rate Limiting**: If you receive 403 or 429 errors, ensure your ScrapeOps API key is active and consider reducing concurrency.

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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_search_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.