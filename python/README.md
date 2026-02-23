# Potterybarn Scrapers - Python

[![Python](https://img.shields.io/badge/Python-3.7+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficiently extract product data, search results, and category listings from Potterybarn using Python. This repository features multiple scraping implementations including BeautifulSoup, Playwright, and Selenium to suit different performance and complexity needs.

This comprehensive suite of Potterybarn scrapers is built with Python to provide robust data extraction capabilities. Whether you need high-speed parsing with BeautifulSoup or full browser rendering via Playwright and Selenium to handle dynamic content, these tools allow you to collect high-quality furniture and home decor data at scale.

## 📊 What Data You Can Scrape

These Python scrapers extract data from Potterybarn.com:

*   **Product Data**: Extract detailed information including product names, SKUs, pricing, descriptions, dimensions, materials, and high-resolution image URLs.
*   **Product Search**: Scrape search result pages to gather lists of products, rankings, and basic details based on specific keywords.
*   **Product Category**: Navigate through category hierarchies (e.g., Furniture, Bedding, Lighting) to extract all products listed within specific departments.

## 📁 Scraper Structure

Each scraper type in the Potterybarn repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_data_v1.py
│   ├── example-data/
│   │   └── product_data.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_search_v1.py
│   ├── example-data/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_category_v1.py
│   ├── example-data/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example-data/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: BeautifulSoup, Playwright, Selenium
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Potterybarn's changing HTML structure

## 📋 Requirements

- **Python**: Python 3.7 or higher
- **pip**: pip
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [BeautifulSoup](./BeautifulSoup/README.md)
- [Playwright](./playwright/README.md)
- [Selenium](./selenium/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| BeautifulSoup | HTTP Library | Static HTML, Speed | Very Fast | Easy | No |
| Playwright | Browser | Modern SPAs, Stability | Medium/Fast | Medium | Yes |
| Selenium | Browser | Legacy support, UI testing | Slow | Medium | Yes |

### Framework Documentation

- **BeautifulSoup**: [README](./BeautifulSoup/README.md) | [Official Docs](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Selenium**: [README](./selenium/README.md) | [Official Docs](https://www.selenium.dev/documentation/)

## 🛡️ Anti-Bot Protection

All scrapers can integrate with **ScrapeOps** to help handle Potterybarn's anti-bot measures:

- **Proxy Rotation**: May help distribute requests across multiple IP addresses
- **Request Header Optimization**: May optimize headers to reduce detection
- **Rate Limiting Management**: Built-in rate limiting and retry logic

**Note**: Anti-bot measures vary by site and may change over time. CAPTCHA challenges may occur and cannot be guaranteed to be resolved automatically. Using proxies and browser automation can help reduce blocking, but effectiveness depends on the target site's specific anti-bot measures.

**Free Tier Available**: ScrapeOps offers a generous free tier perfect for testing and small-scale scraping.

Get your API key at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

## 📦 Output Format

All scrapers output data in **JSONL format** (one JSON object per line):

- **Efficient**: Each line is a complete JSON object
- **Streamable**: Process line-by-line without loading entire file
- **Database-Friendly**: Easy to import into databases
- **Large Dataset Support**: Handles millions of records efficiently

Example output file: `potterybarn_com_product_page_scraper_data_20260114_120000.jsonl`

## 🤔 Choosing the Right Framework

Selecting the right tool depends on your specific use case for Potterybarn:

*   **Use BeautifulSoup** if you need maximum speed and the data is available in the initial page source. It is the most resource-efficient method but cannot execute JavaScript to load dynamic pricing or "frequently bought together" sections.
*   **Use Playwright** for the best balance of speed and capability. It is faster than Selenium and handles modern web features excellently. It is the recommended choice for scraping Potterybarn's interactive elements or single-page application features.
*   **Use Selenium** if you have existing infrastructure built around it or need to perform complex browser interactions that require a very mature ecosystem.
*   **Performance vs. Capability**: HTTP-based scraping (BeautifulSoup) is often 10x faster than browser-based scraping but may be more easily blocked if not used with a proxy service like ScrapeOps.

## ⚠️ Common Issues & Solutions

*   **Installation Problems**: Ensure you are using a virtual environment (`python -m venv venv`). For Playwright, remember to run `playwright install` after installing the pip package.
*   **Anti-Bot Blocking**: If you receive 403 Forbidden or 429 Too Many Requests errors, integrate the ScrapeOps Proxy SDK to rotate your user agents and IP addresses.
*   **Selector Changes**: E-commerce sites like Potterybarn frequently update their CSS classes. If data returns as `null`, verify the selectors in the `scraper/` file against the live site.
*   **Dependency Conflicts**: Use `pip install -r requirements.txt` within a clean environment to avoid version mismatches between libraries like `urllib3` or `selenium`.
*   **Browser Crashes**: When using Playwright or Selenium, ensure your system has enough RAM. Use "headless" mode to reduce resource consumption.

## 🔗 Alternative Implementations

This repository also provides Node.js implementations:

- [Node.js Scrapers](../node/README.md)

## 📖 Best Practices

1. **Use Virtual Environments**: Isolate dependencies per project
2. **Respect Rate Limits**: Use appropriate delays and concurrency settings
3. **Monitor ScrapeOps Usage**: Track your API usage in the ScrapeOps dashboard
4. **Handle Errors Gracefully**: Implement proper error handling and logging
5. **Validate URLs**: Ensure URLs are valid Potterybarn pages before scraping
6. **Update Selectors Regularly**: Potterybarn may change HTML structure
7. **Test Regularly**: Test scrapers regularly to catch breaking changes early
8. **Handle Missing Data**: Some products may not have all fields; handle null values appropriately
9. **Browser Management**: For browser automation, ensure proper cleanup and resource management
10. **Use JSONL Format**: Efficient for large datasets and streaming processing

## 📚 Resources & Documentation

### Framework Documentation
- **BeautifulSoup**: [https://www.crummy.com/software/BeautifulSoup/bs4/doc/](https://www.crummy.com/software/BeautifulSoup/bs4/doc/)
- **Playwright**: [https://playwright.dev/](https://playwright.dev/)
- **Selenium**: [https://www.selenium.dev/documentation/](https://www.selenium.dev/documentation/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Python Documentation**: https://docs.python.org/3/

### Project Resources
- **Root README**: [../README.md](../README.md) - Overview of all implementations
- **Framework READMEs**: See individual framework directories for specific guides
- **Scraper READMEs**: See individual scraper directories for detailed documentation

## ⚖️ License

This scraper is provided as-is for educational and commercial use. Please ensure compliance with Potterybarn's Terms of Service and robots.txt when using these scrapers.

See [LICENSE](../LICENSE) for full license details.

## ⚠️ Disclaimer

This software is provided for educational and commercial purposes. Users are responsible for ensuring their use complies with:

- Potterybarn's Terms of Service
- Potterybarn's robots.txt
- Applicable laws and regulations
- Rate limiting and respectful scraping practices

The authors and contributors are not responsible for any misuse of this software.