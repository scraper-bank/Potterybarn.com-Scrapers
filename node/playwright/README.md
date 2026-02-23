# Potterybarn Scrapers - Playwright (Node.js)

Efficiently extract high-quality product data from Potterybarn using Node.js and Playwright. This suite of scrapers provides a robust solution for navigating Potterybarn's dynamic web interface to collect search results, category listings, and detailed product specifications.

## Overview

This directory contains **Node.js** scrapers built with **Playwright**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Playwright?

Playwright is a modern, high-performance automation library that is particularly well-suited for scraping Potterybarn's feature-rich storefront. 

**Key Features and Capabilities:**
- **Full Browser Rendering:** Unlike simple HTTP clients, Playwright renders JavaScript, allowing it to interact with Potterybarn's dynamic components, image carousels, and lazy-loaded content.
- **Auto-Wait Functionality:** Playwright automatically waits for elements to be actionable, significantly reducing "flaky" scripts caused by network latency or slow-loading UI elements.
- **Context Isolation:** It supports browser contexts, which allow for efficient management of cookies and sessions without the overhead of opening multiple browser instances.
- **Speed and Reliability:** Playwright is designed for modern web apps; it is generally faster and more reliable than older tools like Selenium when handling complex DOM structures.
- **Headless Mode:** Run scrapers efficiently in the background on servers or CI/CD pipelines without a graphical user interface.

**When to use this stack:** Use Playwright when you need to scrape data that is injected via JavaScript or when you need to simulate real user interactions (like clicking "Load More" buttons) that basic HTML parsers cannot handle.

## Prerequisites

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
npm install playwright cheerio
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```node
API_KEY = 'YOUR-API-KEY'
```

## Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Potterybarn's anti-bot measures:
- Proxy rotation (may help reduce IP blocking)
- Request header optimization (can help reduce detection)
- Rate limiting management

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

## Output Format

All scrapers output data in **JSONL format** (one JSON object per line):
- Each line represents one product/result
- Efficient for large datasets
- Easy to process line-by-line
- Can be imported into databases or data processing tools

Example output files:
- `potterybarn_com_product_category_page_scraper_data_20260114_120000.jsonl`
- `potterybarn_com_product_page_scraper_data_20260114_120000.jsonl`
- `potterybarn_com_product_search_page_scraper_data_20260114_120000.jsonl`

## Alternative Implementations

This repository provides multiple implementations for different use cases:

### Node.js Alternatives
- [Cheerio (Node.js)](../cheerio-axios/README.md)
- [Puppeteer (Node.js)](../puppeteer/README.md)

### Python Alternatives
- [Selenium (Python)](../../python/selenium/README.md)
- [BeautifulSoup (Python)](../../python/BeautifulSoup/README.md)
- [Playwright (Python)](../../python/playwright/README.md)

## Project Structure

```
playwright/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_category_v1.js
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_data_v1.js
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_search_v1.js
```

## Best Practices

1. **Respect Rate Limits**: Use appropriate delays and concurrency settings
2. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
3. **Handle Errors Gracefully**: Implement proper error handling and logging
4. **Validate URLs**: Ensure URLs are valid Potterybarn pages before scraping
5. **Update Selectors**: Potterybarn may change HTML structure; update selectors as needed
6. **Test Regularly**: Test scrapers regularly to catch breaking changes early
7. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately

## Support & Resources

- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Playwright Documentation**: https://playwright.dev/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using these scrapers.