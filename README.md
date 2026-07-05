[Aliexpress Store Etails Scraper](https://apify.com/nifty.codes/aliexpress-store-etails-scraper?fpr=data)

This actor extracts Store Details from AliExpress. It collects profile information, seller metrics, and business status from store homepages. It works on aliexpress.com and aliexpress.us domains.

### Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Store Name | The official name of the store | Global Tech Store |
| Store Logo | URL to the store profile image | [https://ae01.alicdn.com/img.jpg](https://ae01.alicdn.com/img.jpg) |
| Positive Rate | Percentage of positive feedback | 98.5% |
| Seller ID | Unique identifier for the seller | 234567890 |
| Opened Time | Date the store was established | Oct 12, 2018 |
| Followers Count | Number of users following the store | 15420 |
| Store URL | Direct link to the store page | [https://www.aliexpress.com/store/12345](https://www.aliexpress.com/store/12345) |
| Seller Business Type | Legal classification of the seller | Individual Seller |
| Vacation Mode | Boolean status of store activity | false |
| Top Brand Seller | Indicates if the store has top brand status | true |

### Input

- `urls`: Array of AliExpress store URLs. Use the main store home page.
- `maxItems`: Maximum number of store profiles to process. Default is 100.

### Example Input

```
{
  "urls": ["https://www.aliexpress.com/store/1101234567"],
  "maxItems": 10
}
```

### Example Output

```
[
  {
    "storeName": "Official Electronics Hub",
    "storeLogo": "https://ae01.alicdn.com/kf/S8234.jpg",
    "positiveRate": "97.2%",
    "sellerId": "2671002",
    "openedTime": "May 20, 2020",
    "followersCount": 8540,
    "storeUrl": "https://www.aliexpress.com/store/1101234567",
    "sellerBusinessType": "Company",
    "vacationMode": false,
    "topBrandSeller": true
  },
  {
    "storeName": "Global Fashion Outlet",
    "storeLogo": "https://ae01.alicdn.com/kf/S9112.jpg",
    "positiveRate": "94.8%",
    "sellerId": "2685005",
    "openedTime": "Jan 15, 2021",
    "followersCount": 3210,
    "storeUrl": "https://www.aliexpress.com/store/1109876543",
    "sellerBusinessType": "Individual Seller",
    "vacationMode": true,
    "topBrandSeller": false
  }
]
```

### Want more from AliExpress?

This actor only covers **Store Details**. The full **AliExpress Scraper** browser extension also includes **Products in a List, Product Details, Variants of a Product, Reviews in a List** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the AliExpress Scraper extension](https://nifty.codes/e/aliexpress-scraper)**

### Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.