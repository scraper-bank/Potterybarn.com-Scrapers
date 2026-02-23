# Potterybarn Product Data Scraper - BeautifulSoup (Python)

This powerful Python scraper is designed to extract comprehensive product information from Potterybarn using the BeautifulSoup library. It efficiently captures detailed product specifications, pricing, and high-resolution imagery while utilizing ScrapeOps to navigate around anti-bot protections. Whether you need data for market analysis or inventory tracking, this tool provides a robust solution for automated Potterybarn data collection.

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
- **Pricing**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Availability**: Stock status (string)
- **Media**: High-resolution Images (array of objects with URLs and alt text) and Videos (array)
- **Content**: Full Product Description (string), Category (string), and Features (array)
- **Social Proof**: Aggregate Rating (object) and Customer Reviews (array)
- **Technical Specs**: Product Specifications (array) and Serial Numbers (array)
- **Source Info**: Product URL (string) and Seller Information (object)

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
cd python/beautifulsoup/product_data
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_data_v1.py`:

```python
# In potterybarn_scraper_product_data_v1.py
url = "https://www.potterybarn.com/products/etched-garden-triptych-framed-print/"
```

3. Run the scraper:

```bash
python potterybarn_scraper_product_data_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_data_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_data.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/products/[product-slug]/`
- `https://www.potterybarn.com`
- `https://assets.pbimgs.com/...` (Image assets)
- `https://proxy.scrapeops.io/v1/?` (Proxy-wrapped URLs)

Example URL: `https://www.potterybarn.com/products/etched-garden-triptych-framed-print/`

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
| `price` | integer | Numeric value |
| `productId` | string | String value |
| `reviews` | array | Array |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array |
| `specifications` | array | Array |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (null): The average rating score (if available).
- **availability** (string): Current stock status, e.g., "in_stock".
- **brand** (string): The manufacturer or brand name, typically "Pottery Barn".
- **category** (null): The breadcrumb or product category.
- **currency** (string): The currency code, usually "USD".
- **description** (string): Full text content of the product description, including care instructions.
- **features** (array): Contains a list of key product highlights or features.
- **images** (array): Contains a list of objects with `url` and `alt_text`.
- **name** (string): The full title of the product.
- **preDiscountPrice** (null): The original price before any sales or discounts.
- **price** (integer): The current selling price in integer format.
- **productId** (string): Unique identifier for the product (slug or SKU).
- **reviews** (array): Contains a list of individual customer review objects.
- **seller** (object): Details about the merchant selling the item.
- **serialNumbers** (array): List of identifiers like GTIN or MPN.
- **specifications** (array): Technical details and dimensions.
- **url** (string): The direct link to the product page.
- **videos** (array): List of product video URLs (if available).

### Field Details
The `images` array contains nested objects with the structure: `{"alt_text": "string", "url": "string"}`. The `seller` object includes keys for `name`, `rating`, and `url`.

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

This scraper uses **Python** and **BeautifulSoup** to extract data. It follows a structured approach:
1. **Request Dispatching**: It sends HTTP requests via the `requests` library, routed through ScrapeOps proxies to mask the scraper's identity and handle geo-location.
2. **Parsing**: Once the HTML is retrieved, BeautifulSoup is used to locate specific CSS selectors and regex patterns to extract product data points.
3. **Data Structuring**: Extracted data is mapped to a `ScrapedData` dataclass, ensuring consistent types and default values.
4. **Pipeline Handling**: The `DataPipeline` class manages deduplication (using `productId`) and saves records incrementally to a JSONL file to prevent data loss during long runs.
5. **Concurrency**: It utilizes `ThreadPoolExecutor` to process multiple product URLs simultaneously, significantly increasing throughput.

## Error Handling & Troubleshooting

### Troubleshooting
- **Empty Results**: Check if Potterybarn has changed its HTML structure. Update the CSS selectors in the extraction logic.
- **403 Forbidden**: This usually means the proxy is being blocked. Ensure your ScrapeOps API key is active and try enabling "Residential Proxies" in the ScrapeOps dashboard.
- **Connection Timeouts**: Reduce the number of concurrent threads or increase the timeout value in the request configuration.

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

This repository provides multiple implementations for scraping Potterybarn Product Data pages:

### Python Implementations

- [Playwright - Product Data](./python/playwright/product_data/README.md)
- [Selenium - Product Data](./python/selenium/product_data/README.md)

### Node.js Implementations

- [Cheerio - Product Data](./node/cheerio-axios/product_data/README.md)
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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_data_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.