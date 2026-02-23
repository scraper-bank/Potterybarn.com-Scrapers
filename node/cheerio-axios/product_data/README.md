# Potterybarn Product Data Scraper - Cheerio (Node.js)

This industrial-grade Node.js scraper allows you to extract comprehensive product information from Potterybarn using the Cheerio and Axios libraries. By leveraging the ScrapeOps Proxy API, it effectively bypasses common anti-bot hurdles to collect structured data including pricing, availability, and detailed product specifications.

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

- **Product Identity**: Name, Product ID, and Brand
- **Pricing**: Current Price and Pre-Discount Price (number)
- **Inventory**: Availability status and Currency (string)
- **Media**: Images (array of objects with URLs and alt text) and Videos (array)
- **Categorization**: Category and Serial Numbers
- **Content**: Product Description and Features (array)
- **Technical Details**: Specifications (array) and Seller information (object)
- **Social Proof**: Aggregate Rating and Reviews (array)
- **Metadata**: Source URL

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
cd node/cheerio-axios/product_data
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_data_v1.js`:

```javascript
// In potterybarn_scraper_product_data_v1.js
const url = "https://www.potterybarn.com/products/etched-garden-triptych-framed-print/";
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
- `https://www.potterybarn.com/shop/[category]/[product-slug]/`

**Example valid URL:**
`https://www.potterybarn.com/products/etched-garden-triptych-framed-print/`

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
| `features` | array | Array |
| `images` | array | Array of objects |
| `name` | string | String value |
| `preDiscountPrice` | null | null value |
| `price` | null | null value |
| `productId` | null | null value |
| `reviews` | array | Array |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array |
| `specifications` | array | Array |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (null): The overall rating score for the product.
- **availability** (string): Indicates if the product is in stock or out of stock.
- **brand** (string): The manufacturer or brand name (e.g., Pottery Barn).
- **category** (null): The product category hierarchy.
- **currency** (string): The currency code (default: USD).
- **description** (string): Detailed text description of the product.
- **features** (array): Contains a list of key product features or highlights.
- **images** (array): Contains a list of object items including image URLs and alt text.
- **name** (string): The full title of the product.
- **preDiscountPrice** (null): The original price before any sales or discounts.
- **price** (null): The current active price of the product.
- **productId** (null): The unique identifier for the product.
- **reviews** (array): Contains a list of individual customer reviews.
- **seller** (object): Contains nested data about the merchant.
- **serialNumbers** (array): Includes SKU or model numbers.
- **specifications** (array): List of technical specifications (dimensions, materials).
- **url** (string): The source URL of the product page.
- **videos** (array): List of video URLs related to the product.

### Field Details
- **images**: Array of objects containing `{ url: string, alt_text: string }`.
- **seller**: Nested object containing name and ID of the seller.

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

This scraper uses a high-performance **Axios** and **Cheerio** stack. It sends a GET request to the Potterybarn product page via the ScrapeOps Proxy API. Once the HTML content is retrieved, it uses Cheerio (a fast jQuery-like library for Node.js) to parse the DOM. 

The script specifically targets structured data hidden in the HTML, such as JSON-LD blocks or specific CSS selectors, to extract product attributes. It includes a `DataPipeline` class to handle deduplication and incremental saving to a `.jsonl` file, ensuring that no data is lost even if the process is interrupted.

## Error Handling & Troubleshooting

- **403 Forbidden / 429 Too Many Requests**: This usually indicates that Potterybarn has detected the scraper. Ensure your ScrapeOps API key is valid and consider enabling advanced proxy features like residential IPs.
- **Missing Selectors**: Retail sites frequently update their DOM structure. If fields return `null`, check the `extractData` function and update the CSS selectors.
- **Timeout Errors**: For large pages, increase the `CONFIG.timeout` value in the script.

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

- [Playwright - Product Data](./node/playwright/product_data/README.md)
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