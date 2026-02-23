# Potterybarn Product Category Scraper - Cheerio (Node.js)

This high-performance Node.js scraper allows you to extract comprehensive product listings and category metadata from Potterybarn. Utilizing Axios and Cheerio, it efficiently parses category pages to capture product details, breadcrumbs, and subcategory information. The script is optimized with ScrapeOps integration to manage proxy rotation and bypass basic anti-bot detections.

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
- **bannerImage (string)**: URL of the primary category header image.
- **breadcrumbs (array)**: Navigation path leading to the current category.
- **categoryId (string)**: The unique identifier for the category.
- **categoryName (string)**: Human-readable name of the category.
- **categoryUrl (string)**: The direct link to the category page.
- **description (string)**: SEO description and category marketing text.
- **pagination (object)**: Details regarding page counts and current position.
- **productData (object)**: High-level metadata including brand and seller info.
- **products (array)**: Individual product items containing names, prices, images, and URLs.
- **subcategories (array)**: List of related sub-sections within the category.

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
cd node/cheerio-axios/product_category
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
- General Potterybarn category and sub-category landing pages.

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
| `appliedFilters` | array | Array of active filters |
| `bannerImage` | string | URL of the category banner |
| `breadcrumbs` | array | List of parent categories with names and URLs |
| `categoryId` | string | Slug or ID of the category |
| `categoryName` | string | Title of the category |
| `categoryUrl` | string | Absolute URL of the page |
| `description` | string | Meta or page description text |
| `pagination` | null | Pagination details (if available) |
| `productData` | object | Global category-level metadata |
| `products` | array | List of products found on the page |
| `subcategories` | array | List of nested sub-category links |

### Field Descriptions

- **appliedFilters** (array): Contains a list of items filtering the current view.
- **bannerImage** (string): The main promotional image URL for the category.
- **breadcrumbs** (array): An array of objects, each containing `name` and `url`.
- **categoryId** (string): Internal identifier, e.g., "window-treatments".
- **categoryName** (string): The display name, e.g., "Window Treatments".
- **categoryUrl** (string): The canonical URL of the category.
- **description** (string): The marketing text describing the category contents.
- **pagination** (null): Placeholder for page navigation data.
- **productData** (object): Includes aggregate ratings, brand ("Pottery Barn"), and seller info.
- **products** (array): Detailed list of products including `name`, `price`, `image`, and `url`.
- **subcategories** (array): Links and names of related sub-sections.

### Field Details
- **products**: Each item in the array includes `isPrime` (boolean), `isSponsored` (boolean), and `preDiscountPrice` where applicable.
- **seller**: Nested within `productData`, containing the merchant name and rating.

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

This scraper uses a static extraction approach. It sends HTTP GET requests via **Axios** to the Potterybarn category URLs. The HTML response is then loaded into **Cheerio**, which provides a jQuery-like syntax to traverse the DOM.

1. **Navigation**: The script targets specific category URLs.
2. **Extraction**: It uses CSS selectors to find product grids, breadcrumb trails, and category metadata.
3. **Data Processing**: A `DataPipeline` class handles the incoming results, ensuring duplicates are filtered out by tracking seen items.
4. **Storage**: Data is streamed directly into a `.jsonl` file using Node's filesystem (`fs`) module to maintain a low memory footprint.

## Error Handling & Troubleshooting

- **403 Forbidden Errors**: This usually indicates the site has detected the scraper. Ensure your ScrapeOps API key is active and consider increasing the retry count.
- **Empty Results**: Potterybarn occasionally updates its class names. Check if the selectors in the code match the current HTML structure of the site.
- **Timeout Errors**: Large category pages may take longer to load. Increase the `timeout` value in the `CONFIG` object.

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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_category_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.