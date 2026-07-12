[Kabum](https://apify.com/trudax/kabum?fpr=data)

## What does Kabum Scraper do?

The Kabum Scraper enables you to extract data from any [Kabum](https://www.kabum.com.br) website.

## Why scrape Kabum?

Kabum is one of the largest e-commerce platforms in Brazil, with a vast array of products and sellers. It hosts a valuable dataset of products, prices, and seller information that can be used for various purposes.

Here are some potential use cases for scraping Kabum:

- **Market Research**: Analyze trends, pricing, and product availability to make informed business decisions.
- **Competitor Analysis**: Monitor competitor prices and product offerings.
- **Inventory Management**: Keep track of product availability and pricing changes.
- **Price Comparison**: Provide users with up-to-date price comparisons across different sellers.
- **Product Recommendations**: Use scraped data to offer personalized product recommendations.

## How much will it cost to scrape Kabum?

The Kabum Scraper is designed to be efficient and cost-effective. The cost will depend on the number of requests and data volume. On average, it costs approximately $0.15 per 100 requests on top of the monthly rental fee.

## How to scrape Kabum

You can initiate the scraper by specifying search criteria or by providing specific URLs from Kabum. Here are some common URLs to start the scraper:

- `https://www.kabum.com.br/`: The homepage for general product searches.
- `https://www.kabum.com.br/busca/XXX`: The search page result.

## Example results

The scraped data from Kabum is typically stored in structured formats. Here are sample results:

Product Listing:

```
{
 "type": "product",
 "id": "99428",
 "url": "https://www.kabum.com.br/produto/99428/memoria-ram-rise-mode-4gb-1600mhz-ddr3-cl11-rm-d3-4g1600v",
 "title": "Memória RAM Rise Mode, 4GB, 1600MHz, DDR3, CL11 - RM-D3-4G1600V",
 "price": "R$ 34,99",
 "old_price": "R$ 47,05",
 "price_text": "À vista no PIX\nou até\n1x de R$ 37,04"
}
```