# Potterybarn Scrapers - Selenium (Python)

Effortlessly extract high-quality product data, categories, and search results from Potterybarn using these Python-based Selenium scrapers. Designed for reliability and ease of use, these scripts leverage browser automation to navigate Potterybarn's dynamic content and retrieve structured data efficiently.

## Overview

This directory contains Python scrapers built with **Selenium**.

## Available Scrapers

- [Product Category](./product_category/README.md)
- [Product Data](./product_data/README.md)
- [Product Search](./product_search/README.md)

## Why Selenium?

Selenium is a powerful browser automation framework that is particularly well-suited for scraping modern e-commerce sites like Potterybarn. 

**Key Features and Capabilities:**
- **Dynamic Content Rendering:** Unlike simple HTTP clients, Selenium executes JavaScript, allowing it to interact with Potterybarn's high-end UI components, infinite scrolls, and lazy-loaded images.
- **Human-Like Interaction:** It can simulate real user behavior such as clicking buttons, filling out forms, and hovering over elements to trigger data reveals.
- **Performance Characteristics:** While slower than headless request-based libraries like BeautifulSoup, Selenium offers the highest success rate against sites that rely heavily on client-side rendering.
- **When to Use:** Use this stack when the data you need is hidden behind JavaScript execution or when you need to navigate complex multi-step user flows that simple HTML parsing cannot handle.
- **Framework Advantages:** Python's Selenium bindings are mature and well-documented, making it easy to integrate with other data science tools like Pandas or NumPy for post-scraping analysis.

## Prerequisites

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: For anti-bot protection (free tier available)

## Installation

1. Navigate to the specific scraper directory:
```bash
cd product_category  # or product_data, product_search
```

2. Install dependencies:
```bash
pip install selenium beautifulsoup4
```

3. Get your ScrapeOps API key from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

4. Update the API key in the scraper file:
```python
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

### Python Alternatives
- [BeautifulSoup (Python)](../BeautifulSoup/README.md)
- [Playwright (Python)](../playwright/README.md)

### Node.js Alternatives
- [Cheerio (Node.js)](../../node/cheerio-axios/README.md)
- [Puppeteer (Node.js)](../../node/puppeteer/README.md)
- [Playwright (Node.js)](../../node/playwright/README.md)

## Project Structure

```
selenium/
- product_category/
  - example-data/
    - product_category.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_category_v1.py
- product_data/
  - example-data/
    - product_data.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_data_v1.py
- product_search/
  - example-data/
    - product_search.json
  - README.md
  - scraper/
    - potterybarn_scraper_product_search_v1.py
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
- **Selenium Documentation**: https://www.selenium.dev/documentation/
- **Example Outputs**: See `example/` folders in each scraper directory

## License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using these scrapers.