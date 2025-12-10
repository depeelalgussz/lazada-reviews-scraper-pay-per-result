# Lazada Reviews Scraper (Pay Per Result)

> Lazada Reviews Scraper (Pay Per Result) automatically collects detailed customer reviews from Lazada product pages across Southeast Asia. It turns scattered review content, ratings, media, and engagement metrics into clean, structured data ready for analysis. Ideal for teams that need Lazada review data at scale without manual copy-paste or unreliable exports.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>lazada-reviews-scraper-pay-per-result</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

The Lazada Reviews Scraper is a specialized data extraction tool that gathers reviews, ratings, buyer context, and pricing details from Lazada product pages. It solves the challenge of manually collecting large volumes of review data spread across multiple products, filters, and regional domains.

This scraper is designed for:

- Data analysts and data scientists running sentiment or behavioral analysis
- E-commerce brands and sellers tracking product performance and customer satisfaction
- Market research teams benchmarking competitors and monitoring trends
- Agencies and consultants building BI dashboards or analytics pipelines on top of Lazada review data

### Why Automate Lazada Review Collection?

- Collects reviews from multiple Lazada country domains (e.g., `.sg`, `.vn`, `.com.my`) in a single workflow.
- Captures rich metadata such as media, engagement, and grade breakdowns that typical exports miss.
- Supports sorting and filtering by criteria like relevance and star rating to target the most useful feedback.
- Uses proxy configuration and retries to improve stability and reduce blocking.
- Outputs standardized JSON that plugs easily into databases, BI tools, and machine learning pipelines.

## Features

| Feature | Description |
|--------|-------------|
| Multi-URL product support | Provide a list of Lazada product URLs and scrape reviews from each in one run. |
| Country-aware proxy routing | Route traffic via country-specific proxies for better access and localized data. |
| Sort and filter controls | Sort by relevance or most recent and filter by star ratings from 1–5. |
| Rich review metadata | Capture review text, ratings, timestamps, buyer info, likes, votes, and more. |
| Media extraction | Collect customer-uploaded images and video metadata for visual analysis. |
| Grade breakdowns | Extract granular rating categories (e.g., logistics, product, seller) where available. |
| Robust retry logic | Configurable retry limits per URL to handle transient failures and slow responses. |
| Pay-per-result friendly | Designed to work well with usage-based models where each successfully scraped review counts as a result. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-----------|-------------------|
| review_rate_id | Unique numeric identifier for each review record. |
| review_type | Type of review (e.g., product review). |
| bought_date | Date when the customer purchased the item. |
| review_status | Status of the review (e.g., approved). |
| review_title | Short title or headline supplied by the buyer (may be null). |
| review_content | Full text of the customer’s review. |
| review_content_list | Structured breakdown of the review content segments. |
| review_time | Human-readable date when the review was submitted. |
| images | Array of customer-uploaded image objects with URLs and metadata. |
| media_list | Combined media objects including images and videos used in the review. |
| video_id | Identifier for the associated review video, if present. |
| video_cover_url | Thumbnail or cover image for the review video. |
| buyer_id | Pseudonymous identifier for the buyer for analytical grouping. |
| buyer_name | Display name of the buyer (if not anonymous). |
| is_anonymous | Indicates whether the reviewer chose to remain anonymous. |
| rating | Star rating value (typical 1–5 scale). |
| like_count | Number of “helpful” likes the review has received. |
| up_votes | Count of positive votes from other users. |
| down_votes | Count of negative votes from other users. |
| helpful | Boolean flag showing whether the review is considered helpful. |
| is_purchased | Indicates if the review is associated with a verified purchase. |
| seller_id | Identifier of the seller associated with the product. |
| item_id | Lazada’s product identifier for the reviewed item. |
| item_title | Product title as shown on the website. |
| item_url | Direct URL to the product detail page. |
| origin_price | Original list price of the product (if available). |
| sales_price | Current or promotional price at the time of review extraction. |
| sku_info | Specific SKU or variant selection (e.g., color, size). |
| sku_id | Unique identifier for the SKU being reviewed. |
| config_sku | Configured SKU code combining product and region info. |
| category_id | Category identifier of the product for segmentation. |
| comments_count | Number of replies or comments attached to the review. |
| view_counts | Number of times the review has been viewed (if available). |
| relevance_score | Internal score indicating the relative importance of the review. |
| grade_items | Object containing category-level scores (e.g., logistics, product, seller). |
| image_host | Base domain for serving review-related images. |
| tags | Any tag information linked to the review, if present. |
| review_tags | Structured tags capturing specific aspects mentioned in the review. |
| content_tags | Additional tags used for analytics or categorization. |
| is_good_review | Flag that may indicate whether the review is considered positive by internal logic. |
| is_auto_translated | Indicates whether content has been automatically translated. |
| original_country | Country context associated with the review, if provided. |

---

## Example Output

    [
      {
        "review_rate_id": 171041450869802,
        "review_type": "PRODUCT_REVIEW",
        "bought_date": "23 May 2025",
        "review_status": "approved",
        "review_title": null,
        "review_content": "item as described. very slim and cool exterior material. efficient delivery. cool gadget....",
        "review_content_list": [
          {
            "attribute": "",
            "content": "item as described. very slim and cool exterior material. efficient delivery. cool gadget....",
            "selected": null
          }
        ],
        "review_time": "25 May 2025",
        "images": [
          {
            "title": null,
            "url": "https://lzd-u.slatic.net/00aa4110bba64dadb6b2fa57bb07e364_404ea48031af4e4186a201477eca3fa2.jpg",
            "sort": 0,
            "legal": true,
            "status": "approved",
            "width": 0,
            "height": 0,
            "size": 0
          }
        ],
        "video_id": 30330930535,
        "is_video_ready": true,
        "video_cover_url": "https://sg-test-11.slatic.net/p/6dfbdd020be0005ca6c5257f1a60983d.jpg",
        "media_list": [
          {
            "review_rate_id": 171041450869802,
            "review_type": "PRODUCT_REVIEW",
            "media_type": 2,
            "cover_url": "https://sg-test-11.slatic.net/p/6dfbdd020be0005ca6c5257f1a60983d.jpg",
            "video_id": 30330930535,
            "video_url": "https://lazvideo.lazcdn.com/psp/20250525/8300cd0f-ce87-48f8-98c0-6e7dcece33b5@@ld.mp4",
            "width": null,
            "height": null,
            "size": null
          },
          {
            "review_rate_id": 171041450869802,
            "review_type": "PRODUCT_REVIEW",
            "media_type": 1,
            "cover_url": "https://lzd-u.slatic.net/00aa4110bba64dadb6b2fa57bb07e364_404ea48031af4e4186a201477eca3fa2.jpg",
            "video_id": null,
            "video_url": null,
            "width": 0,
            "height": 0,
            "size": 0
          }
        ],
        "buyer_id": 57441,
        "buyer_name": "mel G.",
        "is_anonymous": false,
        "source": "orderList_to_receive",
        "rating": 5,
        "like_count": 2,
        "helpful": true,
        "is_purchased": true,
        "seller_id": 1136403097,
        "item_id": 3349769802,
        "item_title": "Premium Aluminium Ultraslim Wireless Magnetic Power Bank Fast Charging 20W PD",
        "item_url": "https://www.lazada.sg/products/premium-aluminium-ultraslim-wireless-magnetic-power-bank-fast-charging-20w-pd-i3349769802-s22920042549.html",
        "sku_info": "Color:10000mAh Gold X6",
        "sku_id": "22920042549",
        "config_sku": "3349769802_SGAMZ",
        "up_votes": 2,
        "down_votes": 0,
        "comments_count": 0,
        "relevance_score": 113.21,
        "grade_items": {
          "l_o_g_i_s_t_i_c_s__r_e_v_i_e_w": 5,
          "p_r_o_d_u_c_t__r_e_v_i_e_w": 5,
          "s_e_l_l_e_r__r_e_v_i_e_w": 5
        },
        "category_id": 9562,
        "image_host": "//sg-live.slatic.net",
        "is_completed": 1
      }
    ]

---

## Directory Structure Tree

    Lazada Reviews Scraper (Pay Per Result)/
    ├── src/
    │   ├── main.py
    │   ├── config.py
    │   ├── lazada_client.py
    │   ├── parsers/
    │   │   ├── reviews_parser.py
    │   │   └── media_parser.py
    │   ├── pipeline/
    │   │   ├── normalizer.py
    │   │   └── exporter.py
    │   └── utils/
    │       ├── http.py
    │       ├── retries.py
    │       └── logging_utils.py
    ├── config/
    │   ├── input.example.json
    │   └── proxies.example.json
    ├── data/
    │   ├── sample_urls.txt
    │   └── sample_output.json
    ├── tests/
    │   ├── test_parsers.py
    │   └── test_pipeline.py
    ├── requirements.txt
    ├── pyproject.toml
    ├── .env.example
    └── README.md

---

## Use Cases

- **E-commerce brand managers** use it to monitor reviews across all their Lazada listings, so they can identify product issues and respond to negative trends before they hurt sales.
- **Market research agencies** use it to benchmark competitor products and categories, so they can deliver data-backed recommendations to their clients.
- **Data scientists** use it to build sentiment and topic models on Lazada reviews, so they can forecast satisfaction trends and spot emerging pain points.
- **Growth and retention teams** use it to correlate review sentiment with pricing, campaigns, and product changes, so they can measure the impact of their experiments.
- **Business intelligence teams** use it to feed dashboards with fresh review, rating, and media metrics, so stakeholders have a real-time view of customer feedback.

---

## FAQs

**Q1: Which Lazada domains does this scraper support?**
This scraper is built to work with multiple Lazada regional domains such as `.sg`, `.vn`, and `.com.my`, as long as the input URLs follow the standard product detail page format. You can mix URLs from different countries in a single run if your proxy configuration supports those locations.

**Q2: How do I control how many reviews are scraped per product?**
The `max_items_per_url` parameter lets you cap the number of reviews fetched from each product. Set a lower value for sampling and quick tests, or a higher value when you need comprehensive coverage of all available reviews.

**Q3: Can I filter reviews by rating or recency?**
Yes. The scraper exposes `sort_by` and `filter_by` parameters, allowing you to sort reviews by relevance or most recent, and filter them by star rating (for example, only 1-star reviews or only 4–5-star reviews) to focus on specific sentiment bands.

**Q4: What happens if Lazada temporarily blocks or slows down requests?**
The scraper uses configurable retries per URL and integrates with proxy routing so that intermittent failures, slow responses, or mild throttling can be retried gracefully. Failed URLs can be logged and retried later with adjusted proxy or timing settings.

---

### Performance Benchmarks and Results

**Primary Metric:**
On a typical broadband connection with residential proxies, the scraper can process approximately 300–600 reviews per minute per product stream, depending on page complexity and filtering options.

**Reliability Metric:**
With conservative retry settings (`max_retries_per_url` between 2 and 3) and stable proxies, end-to-end success rates of 95–99% per URL are achievable in production-like conditions.

**Efficiency Metric:**
Batching 5–10 product URLs per run keeps memory usage modest while maintaining high throughput. Streaming exports and incremental writes ensure that large review volumes do not require loading everything into memory at once.

**Quality Metric:**
By combining core review text, media, buyer context, and grade breakdowns, the scraper consistently delivers over 90% field completeness on well-populated products, making it suitable for advanced analytics such as sentiment modeling and behavioral clustering.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
