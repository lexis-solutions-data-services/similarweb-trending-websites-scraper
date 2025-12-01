![Banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/similarweb-trending.png)

## What is Similarweb?

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.3` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `similarweb-trending-websites-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---



Similarweb is a platform known for its extensive website traffic data that offers more than 550 million websites and web traffic conditions. It provides insights such as category ranking, overall ranking, traffic estimates, and referral sources for each website.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/VTsdT2161lupZx4i4/NegzldbzjgZEWZ9M3-similarweb.png" alt="Similarweb Trending Websites Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/similarweb-trending-websites-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


## What is Similarweb Trending Websites?

Similarweb Trending Websites is a dedicated web scraping tool that enables you to **extract a broad array of data from the [Trending Websites section of Similarweb](https://www.similarweb.com/top-websites/)** quickly and efficiently.

The Similarweb Trending Websites section is divided into 4 sections:

| Section                          | Description                                                              |
| -------------------------------- | ------------------------------------------------------------------------ |
| 📈 Trending up in the top 100    | Sites that trended up in rank within the top 100 in the current month    |
| 📉 Trending down in the top 1000 | Sites that trended down in rank within the top 1000 in the current month |
| 🔼 Joined the top 100            | Sites that entered the top 100 in the current month                      |
| 🔽 Left the top 100              | Sites that left the top 100 in the current month                         |

## What data can I extract from Similarweb?

Using this web scraper, you will be able to extract the following data from [Trending Websites](https://www.similarweb.com/top-websites/trending/)section of Similarweb:

| Field        | Type    | Description                                       |
| ------------ | ------- | ------------------------------------------------- |
| type         | string  | Type of the site: increasing, decreasing, in, out |
| site         | string  | Site domain                                       |
| favicon      | string  | Site favicon                                      |
| rankChange   | number  | Rank change                                       |
| rank         | number  | Rank                                              |
| isTotallyNew | boolean | Is totally new                                    |
| listUrl      | string  | List URL                                          |
| categoryId   | string  | Category ID                                       |

## Why scrape data from Similarweb?

You might ask: why scrape data from [Trending Websites](https://www.similarweb.com/top-websites/trending/) section of Similarweb at all? There are many ways how this web data could be put to use, including but not limited to:

- **Competitor analysis**: Identify direct competitors and emerging disruptors in your industry based on traffic and shares across online channels.
- **Marketing trends and benchmarking**: Establish reliable benchmarks for your performance against trending websites in your category.
- **Location prioritization**: Make informed decisions about which locations to prioritize in your marketing efforts based on traffic and engagement metrics.

If you want more inspiration on how scraping Similarweb can help your business or organization, check out our [industry pages](https://apify.com/industries).

## How to scrape data from Similarweb

It's quite simple to scrape [Trending Websites](https://www.similarweb.com/top-websites/trending/) section of Similarweb with Similarweb Trending Websites. Just follow the steps below and you'll get your data in a few minutes.

1. Click on the Try for free button.
2. Go to Similarweb and find the Trending Websites section.
3. Set up your filters.
4. Copy the URL of the Trending Websites section.
5. Paste the URL of the Trending Websites section into the input field.
6. Click on Run.
7. When SimilarWeb Trending Websites has finished, preview or download your data from the Dataset tab.

## How much will it cost to scrape Similarweb?

When it comes to scraping, it can be challenging to estimate the resources needed to extract data as use cases may vary significantly. That's why the best course of action is to run a test scrape with a small sample of input data and limited output. You’ll get your price per scrape, which you’ll then multiply by the number of scrapes you intend to do.

[Watch this video](https://www.youtube.com/watch?v=-wyz2iscZ30) for a few helpful tips. And don't forget that choosing a higher plan will save you money in the long run.

[![Watch the video](https://img.youtube.com/vi/-wyz2iscZ30/0.jpg)](https://www.youtube.com/watch?v=-wyz2iscZ30)

## Results preview

Here is an example of the output from scraping [Trending Websites](https://www.similarweb.com/top-websites/trending/) section of Similarweb:

```json
{
  "type": "increasing",
  "site": "visagrader.com",
  "favicon": "https://site-images.similarcdn.com/image?url=visagrader.com&t=2&s=1&h=b16be2d61ac9e2b264e4b9e8af89bf4f13802030387e94c01add7e37934dc596&format=.png",
  "rankChange": 29,
  "rank": 67,
  "isTotallyNew": false,
  "listUrl": "https://www.similarweb.com/top-websites/law-and-government/immigration-and-visas/trending",
  "categoryId": "law_and_government/immigration_and_visas"
}
```

## How many websites can the Similarweb Trending Websites Scraper extract?

The Similarweb Trending Websites Scraper will extract up to 5 sites per each section mentioned above.

---

## Need to scrape Top Websites from Similarweb instead of Trending Websites?

Check out our [Similarweb Top Websites Scraper](https://apify.com/lexis-solutions/similarweb-top-websites-scraper) to scrape data from the [Top Websites](https://www.similarweb.com/top-websites/) section of Similarweb.

👀 p.s.

[Similarweb Top Websites Scraper](https://apify.com/lexis-solutions/similarweb-top-websites)

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credit: Similarweb
