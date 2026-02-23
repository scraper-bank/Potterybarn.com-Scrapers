# Potterybarn Product Data Scraper - Selenium (Python)

This powerful Python-based scraper is designed to extract comprehensive product information from Potterybarn. Utilizing Selenium with undetected-chromedriver and ScrapeOps residential proxies, it reliably captures product details, pricing, availability, and high-resolution images while navigating complex anti-bot measures.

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

- **Product Name (string)**: The full title of the product
- **Product ID (string)**: Unique identifier for the item
- **Brand (string)**: The manufacturer or brand name
- **Price (number/null)**: Current listing price
- **Currency (string)**: The currency code (e.g., USD)
- **Availability (string)**: Stock status (e.g., "in_stock")
- **Description (string)**: Full product description text
- **Images (array)**: List of image objects containing URLs and alt text
- **Category (null)**: Product category hierarchy
- **Features (array)**: List of key product highlights
- **Specifications (array)**: Technical details and dimensions
- **Reviews (array)**: Customer feedback and ratings
- **Seller (object)**: Information about the merchant
- **Product URL (string)**: The direct link to the product page

## Quick Start

### Prerequisites

- Python 3.7 or higher
- pip package manager (for Python) or npm (for Node.js)

### Installation

1. Install required dependencies:

```bash
pip install selenium beautifulsoup4 selenium-wire undetected-chromedriver
```

2. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

3. Update the API key in the scraper:

```python
API_KEY = "YOUR-API-KEY"
```

### Running the Scraper

1. Navigate to the scraper directory:

```bash
cd python/selenium/product_data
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

- `https://www.potterybarn.com/products/*` (Individual product pages)
- `https://www.potterybarn.com` (Base domain for relative link discovery)

**Examples of valid URLs:**
- `https://www.potterybarn.com/products/etched-garden-triptych-framed-print/`
- `https://www.potterybarn.com/products/garcelle-hand-knotted-wool-rug/`

## Configuration

### Scraper Parameters

The scraper uses a `ScrapedData` dataclass to ensure consistent data structures and a `DataPipeline` to manage file I/O and deduplication.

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
| `aggregateRating` | null | Overall rating data |
| `availability` | string | Stock status |
| `brand` | string | Product manufacturer |
| `category` | null | Product category path |
| `currency` | string | Currency code |
| `description` | string | Product details |
| `features` | array | List of product features |
| `images` | array | Array of objects with `url` and `alt_text` |
| `name` | string | Product title |
| `preDiscountPrice` | null | Original price before sale |
| `price` | null | Current sale price |
| `productId` | string | Unique SKU or ID |
| `reviews` | array | List of customer reviews |
| `seller` | object | Object containing merchant info |
| `serialNumbers` | array | Relevant serial numbers |
| `specifications` | array | Technical specs list |
| `url` | string | Source URL |
| `videos` | array | List of video links |

### Field Descriptions

- **aggregateRating** (null): Currently placeholder for future rating extraction.
- **availability** (string): Indicates if the item is "in_stock" or "out_of_stock".
- **brand** (string): The brand associated with the furniture or decor item.
- **category** (null): Reserved for breadcrumb/category data.
- **currency** (string): Typically "USD".
- **description** (string): The long-form text describing the product's design and materials.
- **features** (array): Contains a list of bullet points found on the page.
- **images** (array): Contains a list of image objects, including high-resolution URLs.
- **name** (string): The display name of the product.
- **preDiscountPrice** (null): The MSRP or original price if available.
- **price** (null): The current checkout price.
- **productId** (string): The internal Potterybarn identification string.
- **reviews** (array): Contains a list of customer feedback items.
- **seller** (object): Contains nested data regarding the vendor.
- **serialNumbers** (array): List of applicable model numbers.
- **specifications** (array): List of dimensions and material specs.
- **url** (string): The canonical link to the product.
- **videos** (array): List of product showcase videos.

### Field Details
- **images**: Each item is an object: `{"url": "https://...", "alt_text": "..."}`.
- **seller**: A dictionary containing merchant details such as name and rating.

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

The scraper utilizes **Selenium** with the **undetected-chromedriver** extension to mimic human browsing behavior and bypass basic automated bot detection. 
1. **Initialization**: It sets up a WebDriver instance with ScrapeOps residential proxies configured via `selenium-wire`.
2. **Navigation**: The scraper visits the provided Potterybarn product URL.
3. **Extraction**: It uses `WebDriverWait` to ensure elements are loaded, then employs a combination of Selenium selectors and BeautifulSoup to parse the page source.
4. **Data Processing**: Extracted data is mapped to the `ScrapedData` dataclass, ensuring type safety and consistency.
5. **Storage**: The `DataPipeline` checks for duplicates based on the URL and appends the result to a `.jsonl` file.

## Error Handling & Troubleshooting

- **TimeoutException**: Occurs if the page or specific elements (like price or images) fail to load. Check if the site is down or if selectors need updating.
- **Proxy Authentication Errors**: Ensure your ScrapeOps API key is correct and active.
- **No Data Extracted**: Potterybarn occasionally updates its DOM structure. If extraction fails, inspect the page to see if CSS classes or IDs have changed.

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

- [BeautifulSoup - Product Data](./python/BeautifulSoup/product_data/README.md)
- [Playwright - Product Data](./python/playwright/product_data/README.md)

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

The scraper supports concurrent requests using `ThreadPoolExecutor`. See the scraper code for configuration options.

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