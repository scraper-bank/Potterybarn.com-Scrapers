# Potterybarn Product Search Scraper - BeautifulSoup (Python)

This powerful Potterybarn Product Search scraper allows you to efficiently extract product listings, pricing, and metadata from Potterybarn search result pages. Built with Python and BeautifulSoup, it features robust data extraction capabilities, including support for ScrapeOps proxy integration to navigate anti-bot protections and ensure reliable data collection at scale.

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

- **Product Information**: Name (string), Product ID (string), Brand (string), and Category (string)
- **Pricing Data**: Current Price (number), Pre-discount Price (number), and Currency (string)
- **Availability**: Stock status (string) and delivery messages (string)
- **Media**: Product images (array of URLs and alt text) and videos (array)
- **Ratings & Reviews**: Aggregate rating (object) and review lists (array)
- **Search Metadata**: Related searches (array) and general search metadata (object)
- **Seller Details**: Seller name and URL (object)
- **Technical Specs**: Features (array), Specifications (array), and Serial Numbers (array)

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
cd python/beautifulsoup/product_search
```

2. Edit the URLs in `scraper/potterybarn_scraper_product_search_v1.py`:

```python
# In potterybarn_scraper_product_search_v1.py
url = "https://www.potterybarn.com/search/results.html?words=wall%20art"
```

3. Run the scraper:

```bash
python potterybarn_scraper_product_search_v1.py
```

The scraper will generate a timestamped JSONL file (e.g., `Potterybarn_com_product_search_page_scraper_data_20260114_120000.jsonl`) containing all extracted data.

### Example Output

See `example-data/product_search.json` for a sample of the extracted data structure.

## Supported URLs

The scraper supports the following URL patterns:

- `https://www.potterybarn.com/`
- `https://www.potterybarn.com`
- `https://proxy.scrapeops.io/v1/?`
- `https://www.potterybarn.com/search/results.html?words=wall%20art`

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
| `category` | string | String value |
| `currency` | string | String value |
| `description` | string | String value |
| `features` | array | Array |
| `images` | array | Array |
| `name` | string | String value |
| `preDiscountPrice` | null | null value |
| `price` | integer | Numeric value |
| `productId` | string | String value |
| `products` | array | Array of objects |
| `relatedSearches` | array | Array of objects |
| `reviews` | array | Array |
| `searchMetadata` | object | Object containing nested fields |
| `seller` | object | Object containing nested fields |
| `serialNumbers` | array | Array |
| `specifications` | array | Array |
| `url` | string | String value |
| `videos` | array | Array |

### Field Descriptions

- **aggregateRating** (null): Overall rating score and count (if available).
- **availability** (string): Current stock status (e.g., "in_stock").
- **brand** (string): The brand name, default is Pottery Barn.
- **category** (string): The breadcrumb or category path for the search.
- **currency** (string): The currency code (e.g., USD).
- **description** (string): General description of the search result set.
- **features** (array): List of key product highlights.
- **images** (array): Primary and secondary image URLs with alt text.
- **name** (string): The name of the main product or search group.
- **preDiscountPrice** (null): Original price before any sales or markdowns.
- **price** (integer): The current active price of the item.
- **productId** (string): Unique identifier for the product.
- **products** (array): A list of nested product objects found on the search page.
- **relatedSearches** (array): Suggestions for similar search terms.
- **reviews** (array): Individual review data objects.
- **searchMetadata** (object): Data about the search query and result count.
- **seller** (object): Details about the merchant (name, rating, URL).
- **serialNumbers** (array): List of SKUs or serial identifiers.
- **specifications** (array): Technical specs or dimensions.
- **url** (string): The direct link to the product or search page.
- **videos** (array): List of video URLs associated with the products.

### Field Details
The `products` array contains detailed objects for every item in the search results, including `additionalImages` and `badges` (e.g., "Bestseller", "Clearance"). The `seller` object provides context on the source of the listing.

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

This scraper uses **Python** and **BeautifulSoup** to parse the HTML structure of Potterybarn search pages. 
1. **Navigation**: It sends HTTP requests to the target search URL via the ScrapeOps Proxy API.
2. **Extraction**: It utilizes CSS selectors and regular expressions to locate product grids and metadata.
3. **Data Processing**: It maps raw HTML elements into a structured `ScrapedData` dataclass, ensuring data consistency.
4. **Concurrency**: It uses a `ThreadPoolExecutor` to handle multiple requests simultaneously, significantly improving throughput.
5. **Storage**: Data is streamed to a `.jsonl` file to maintain a low memory footprint.

## Error Handling & Troubleshooting

- **Connection Errors**: The scraper uses a retry mechanism. If requests fail, check your ScrapeOps API key and balance.
- **Selector Changes**: If Potterybarn updates its website layout, the selectors in the code may need adjustment.
- **Rate Limiting**: If you receive 429 errors, increase the retry delay or reduce the number of concurrent threads.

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

This repository provides multiple implementations for scraping Potterybarn Product Search pages:

### Python Implementations

- [Playwright - Product Search](./python/playwright/product_search/README.md)
- [Selenium - Product Search](./python/selenium/product_search/README.md)

### Node.js Implementations

- [Cheerio - Product Search](./node/cheerio-axios/product_search/README.md)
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
- **Scraper Code**: See `scraper/potterybarn_scraper_product_search_v1.py` for implementation details

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using this scraper.