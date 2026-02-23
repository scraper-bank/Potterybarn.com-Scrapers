# Potterybarn Product Category Scraper - Playwright (Node.js)

This Potterybarn scraper is a robust Node.js tool designed to extract comprehensive product category data using the Playwright framework. It efficiently captures subcategories, breadcrumbs, and category metadata while utilizing ScrapeOps residential proxies to navigate anti-bot protections seamlessly.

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
- **bannerImage**: URL of the main category header or hero image.
- **breadcrumbs (array)**: Navigation path showing the category hierarchy with names and URLs.
- **categoryId**: Unique identifier for the specific category.
- **categoryName**: The display name of the category (e.g., "Windows").
- **categoryUrl**: The full URL of the category being scraped.
- **description**: Text description providing details about the category's products.
- **pagination**: Information regarding page counts and current position (if available).
- **products (array)**: List of product items found within the category.
- **subcategories (array)**: List of related sub-sections with their respective names and links.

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
cd node/playwright/product_category
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_category_v1.js`:

```javascript
// In potterybarn_scraper_product_category_v1.js
const url = "https://www.potterybarn.com/shop/window-treatments/";
```

3. Run the scraper:

```bash
node potterybarn_scraper_product_category_v1.js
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
| `appliedFilters` | array | List of active filter objects |
| `bannerImage` | string | URL of the category banner image |
| `breadcrumbs` | array | List of objects containing `name` and `url` |
| `categoryId` | string | The slug or ID of the category |
| `categoryName` | string | Human-readable name of the category |
| `categoryUrl` | string | Absolute URL of the category page |
| `description` | string | The SEO or marketing description of the category |
| `pagination` | null | Pagination details (null if single page) |
| `products` | array | List of product objects extracted from the grid |
| `subcategories` | array | Objects containing `name` and `url` for sub-navigation |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items currently filtering the view.
- **bannerImage** (string): The primary visual asset URL for the category.
- **breadcrumbs** (array): Contains a list of object items representing the site path.
- **categoryId** (string): Example: `window-treatments`.
- **categoryName** (string): Example: `Windows`.
- **categoryUrl** (string): The source URL on Potterybarn.com.
- **description** (string): Text content describing the category.
- **pagination** (null): Information about page navigation (see field details).
- **products** (array): Contains a list of product items found on the page.
- **subcategories** (array): Contains a list of object items for deeper navigation.

### Field Details
Nested objects in `breadcrumbs` and `subcategories` typically follow a `{ name: string, url: string }` structure. The `products` array contains structured data for each item in the category grid, including titles and pricing where available.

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

The scraper uses **Playwright** to launch a headless browser instance enhanced with the **Stealth Plugin** to mimic real user behavior. It navigates to the specified Potterybarn category URL through a **ScrapeOps Residential Proxy** to avoid IP-based blocking. Once the page is loaded, it utilizes **Cheerio** to parse the HTML DOM. The script extracts metadata like breadcrumbs and subcategories, then iterates through the product grid. The extracted data is passed through a `DataPipeline` class which handles de-duplication and saves the results incrementally to a JSONL file.

## Error Handling & Troubleshooting

- **Timeout Errors**: Potterybarn pages can be heavy. If the scraper times out, increase the `CONFIG.timeout` value in the script.
- **Empty Results**: This often happens if the site detects the scraper. Ensure your ScrapeOps API key is valid and you are using the residential proxy endpoint.
- **Selector Mismatch**: If Potterybarn updates their site layout, the Cheerio selectors in the `extractData` function may need updating.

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

This repository provides multiple implementations for scraping Potterybarn Product Category pages:

### Python Implementations

- [BeautifulSoup - Product Category](./python/BeautifulSoup/product_category/README.md)
- [Playwright - Product Category](./python/playwright/product_category/README.md)
- [Selenium - Product Category](./python/selenium/product_category/README.md)

### Node.js Implementations

- [Cheerio - Product Category](./node/cheerio-axios/product_category/README.md)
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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.