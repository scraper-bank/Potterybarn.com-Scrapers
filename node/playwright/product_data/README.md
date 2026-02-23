# Potterybarn Product Data Scraper - Playwright (Node.js)

This industrial-grade scraper extracts comprehensive product information from Potterybarn using Node.js and Playwright. It is designed to navigate complex product pages, handle dynamic content, and bypass anti-bot protections using ScrapeOps residential proxies to ensure reliable data collection for e-commerce analysis.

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

- **Product Identity**: Name (string), Product ID (string), and Brand (string)
- **Pricing & Availability**: Currency (string) and Availability status (string)
- **Media Assets**: Images (array of objects with URLs and alt text) and Videos (array)
- **Product Details**: Description (string), Features (null/string), and Specifications (null/string)
- **Social Proof**: Aggregate Rating (number/null) and Reviews (array)
- **Seller Info**: Seller details (object) and Serial Numbers (array)
- **Metadata**: Source URL (string)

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
cd node/playwright/product_data
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_data_v1.js`:

```javascript
// In potterybarn_scraper_product_data_v1.js
const url = "https://example.com/product";
```

3. Run the scraper:

```bash
node potterybarn_scraper_product_data_v1.js
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/products/[product-slug]/`
- `https://www.potterybarn.com`
- `http://residential-proxy.scrapeops.io:8181` (Proxy tunnel endpoint)

Example: `https://www.potterybarn.com/products/etched-garden-triptych-framed-print/`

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
| `aggregateRating` | null | null value |
| `availability` | string | String value |
| `brand` | string | String value |
| `category` | null | null value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | null | null value |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | null | null value |
| `price` | null | null value |
| `productId` | string | String value |
| `reviews` | array | Array |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array |
| `specifications` | null | null value |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (null): The overall rating score (often null if not loaded via initial HTML)
- **availability** (string): Current stock status (e.g., "in_stock")
- **brand** (string): The manufacturer or brand name (e.g., "Pottery Barn")
- **category** (null): Product category breadcrumbs
- **currency** (string): The currency code (e.g., "USD")
- **description** (string): Full text description of the product
- **features** (null): Key product highlights or bullet points
- **images** (array): Contains a list of objects with `url` and `alt_text` keys
- **name** (string): The full title of the product page
- **preDiscountPrice** (null): The original price before any sales
- **price** (null): The current selling price
- **productId** (string): The unique identifier or slug from the URL
- **reviews** (array): List of individual customer reviews
- **seller** (object): Information regarding the merchant
- **serialNumbers** (array): Associated SKUs or part numbers
- **specifications** (null): Technical details and dimensions
- **url** (string): The direct link to the product page
- **videos** (array): Links to product video demonstrations

### Field Details
- **Images**: Each item in the array is an object: `{"url": "https://...", "alt_text": "..."}`.
- **Seller**: Nested object containing merchant name and marketplace details.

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

This scraper uses **Playwright** with the **Stealth Plugin** to launch a headless Chromium browser. 
1. **Navigation**: It connects via the ScrapeOps Residential Proxy tunnel to mask the scraper's origin.
2. **Extraction**: Once the page is loaded, the HTML content is passed to **Cheerio**. This hybrid approach allows for the heavy lifting of browser execution (handling JS) while using the speed of Cheerio for DOM parsing.
3. **Data Processing**: The `extractData` function uses CSS selectors to find product details. It includes a utility to convert relative URLs to absolute URLs.
4. **Pipeline**: The `DataPipeline` class manages the results, performing de-duplication and writing data line-by-line into a `.jsonl` file to ensure memory efficiency.

## Error Handling & Troubleshooting

- **Timeout Errors**: Potterybarn pages can be heavy. Increase the `timeout` in the `CONFIG` object if pages fail to load.
- **Selector Failures**: If the site updates its layout, the `extractData` function may return nulls. Inspect the page and update the Cheerio selectors.
- **Proxy Issues**: If you receive 403 or 401 errors, verify your `API_KEY` and ensure your ScrapeOps account has active credits.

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

This repository provides multiple implementations for scraping Potterybarn Product Data pages:

### Python Implementations

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
- [Puppeteer - Product Data](./node/puppeteer/product_data/README.md)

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
- **Example Output**: See `example-data/product_data.json` for sample data structure
- **Scraper Code**: See `scraper/potterybarn_scraper_product_data_v1.js` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.