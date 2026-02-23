# Potterybarn Scrapers - Node.js

[![Node.js](https://img.shields.io/badge/Node.js-14+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
[![ScrapeOps](https://img.shields.io/badge/ScrapeOps-Integrated-orange.svg)](https://scrapeops.io)

Efficient Node.js web scrapers for Potterybarn.com using Cheerio, Playwright, and Puppeteer to extract product details, search results, and category data.

This repository provides a suite of high-performance Node.js scrapers designed to extract comprehensive data from Potterybarn.com. Utilizing industry-standard libraries like Cheerio for speed and Playwright/Puppeteer for handling dynamic content, these tools enable seamless extraction of product pricing, availability, and metadata.

## 📊 What Data You Can Scrape

These Node.js scrapers extract data from Potterybarn.com:

*   **Product Data**: Extract detailed product information including titles, SKUs, pricing, descriptions, and high-resolution image URLs.
*   **Product Search**: Scrape search result pages to gather product listings, rankings, and basic details for specific search queries.
*   **Product Category**: Navigate through category pages (e.g., Furniture, Bedding) to collect all product links and summary information within a specific department.

## 📁 Scraper Structure

Each scraper type in the Potterybarn repository follows this structure:

```
{framework}/
├── product_data/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_v1.js
│   ├── example/
│   │   └── product.json
│   └── README.md
├── product_search/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_search_v1.js
│   ├── example/
│   │   └── product_search.json
│   └── README.md
├── product_category/
│   ├── scraper/
│   │   └── potterybarn_scraper_product_category_v1.js
│   ├── example/
│   │   └── product_category.json
│   └── README.md
├── reviews/          # Coming soon
└── sellers/          # Coming soon
```

Each scraper directory contains:
- `scraper/` - Implementation files
- `example/` - Sample JSON output files
- `README.md` - Detailed documentation for that scraper

## 🚀 Features

- **Multiple Framework Support**: Cheerio, Playwright, Puppeteer
- **Production-Ready**: Battle-tested scrapers with error handling and retry logic
- **Anti-Bot Protection**: Optional ScrapeOps support that may help with proxy rotation and request optimization
- **Comprehensive Data Extraction**: Product data, search results, and category listings
- **JSONL Output Format**: Efficient, line-by-line JSON output for easy processing
- **Well-Documented**: Detailed READMEs for each scraper with examples and troubleshooting
- **Active Maintenance**: Regular updates to handle Potterybarn's changing HTML structure

## 📋 Requirements

- **Node.js**: Node.js 14 or higher
- **npm**: npm
- **ScrapeOps API Key**: Free tier available at [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)
- **Virtual Environment** (recommended): For dependency isolation

## 🎯 Quick Start

1. **Choose a framework** based on your needs (see comparison below)
2. **Navigate to the framework directory** and follow its README for setup
3. **Get your ScrapeOps API key** from [https://scrapeops.io/app/register/ai-scraper](https://scrapeops.io/app/register/ai-scraper)

For framework-specific setup and usage, see:
- [Cheerio](./cheerio-axios/README.md)
- [Playwright](./playwright/README.md)
- [Puppeteer](./puppeteer/README.md)

## 📚 Supported Frameworks

| Framework | Type | Best For | Performance | Complexity | JavaScript Support |
|-----------|------|----------|-------------|------------|-------------------|
| **Cheerio** | HTTP Library | Speed, Static content | Fastest | Easy | No |
| **Playwright** | Browser | Complex SPAs, Modern sites | Medium | Medium | Yes |
| **Puppeteer** | Browser | Chrome-specific automation | Medium | Medium | Yes |

### Framework Documentation

- **Cheerio**: [README](./cheerio-axios/README.md) | [Official Docs](https://cheerio.js.org/)
- **Playwright**: [README](./playwright/README.md) | [Official Docs](https://playwright.dev/)
- **Puppeteer**: [README](./puppeteer/README.md) | [Official Docs](https://pptr.dev/)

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

Selecting the right tool for Potterybarn depends on your specific requirements:

*   **Use Cheerio (cheerio-axios)** if you need maximum speed and the data is available in the initial HTML source. It is the most resource-efficient method as it avoids the overhead of a full browser.
*   **Use Playwright or Puppeteer** if Potterybarn's pages require JavaScript to render pricing, reviews, or image galleries. These are ideal for "Headless" scraping where you need to interact with the page (scrolling, clicking) to reveal data.
*   **Performance vs. Capability**: Browser-based scrapers (Playwright/Puppeteer) are significantly slower and more memory-intensive than HTTP-based scrapers (Cheerio) but are much harder for anti-bot systems to detect when configured correctly.

## ⚠️ Common Issues & Solutions

*   **Blocking/IP Bans**: Potterybarn employs anti-bot measures. **Solution**: Use the ScrapeOps proxy integration provided in the scrapers to rotate residential IPs.
*   **Selector Changes**: E-commerce sites frequently update their CSS classes. **Solution**: Check the `README.md` in the specific scraper folder for updated selector logic or update the selectors in the `.js` file.
*   **Timeout Errors**: Browser automation can time out on slow connections. **Solution**: Increase the `navigationTimeout` in Playwright/Puppeteer settings or use a more stable proxy.
*   **Dependency Conflicts**: Issues with `npm install`. **Solution**: Ensure you are using Node.js 14+ and try deleting `node_modules` and `package-lock.json` before re-running `npm install`.

## 🔗 Alternative Implementations

This repository also provides Python implementations:

- [Python Scrapers](../python/README.md)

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
*   **Cheerio**: [https://cheerio.js.org/](https://cheerio.js.org/)
*   **Playwright**: [https://playwright.dev/](https://playwright.dev/)
*   **Puppeteer**: [https://pptr.dev/](https://pptr.dev/)

### External Resources
- **ScrapeOps Documentation**: [https://scrapeops.io/docs/intro/](https://scrapeops.io/docs/intro/)
- **Node.js Documentation**: https://nodejs.org/docs/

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