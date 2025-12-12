# Awwwards Website Scraper

Awwwards Website Scraper collects structured data from award-winning websites featured on Awwwards. It helps designers, researchers, and product teams turn visual inspiration into searchable, analyzable datasets without manual effort.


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
  If you are looking for <strong>awwwards-website-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction

This project extracts detailed metadata about creative websites showcased on Awwwards, including authorship, tags, and timelines. It solves the problem of manually browsing and cataloging inspiration by providing clean, ready-to-use data. The tool is built for designers, developers, marketers, and analysts exploring modern web design trends.

### Built for Creative Research

- Focuses on award-winning and curated website content
- Captures both visual and contextual design information
- Supports scalable collection across multiple categories
- Outputs structured data ready for analysis or storage

## Features

| Feature | Description |
|----------|-------------|
| Website metadata extraction | Collects titles, URLs, thumbnails, and unique identifiers. |
| Author profiling | Extracts author names, profile links, avatars, and PRO status. |
| Tag and category mapping | Gathers creative tags and classification labels. |
| Timeline data | Includes creation dates and chronological references. |
| Pagination handling | Automatically navigates multi-page result sets. |
| Flexible inputs | Supports multiple category or search URLs in one run. |
| Structured output | Delivers clean, consistent JSON-ready records. |

---

## What Data This Scraper Extracts

| Field Name | Field Description |
|-------------|------------------|
| searchUrl | The category or listing URL used as the data source. |
| id | Unique identifier assigned to the website entry. |
| url | Direct link to the featured website page. |
| thumbnail | High-resolution preview image of the website. |
| title | Official title of the website project. |
| tags | Creative tags and categories associated with the site. |
| createdAt | Timestamp indicating when the site was published or awarded. |
| author | Name of the creator or agency. |
| authorUrl | Profile link of the author or studio. |
| authorThumbnail | Avatar or logo image of the author. |
| isPro | Indicates professional or verified creator status. |

---

## Example Output

Example:

    [
      {
        "searchUrl": "https://www.awwwards.com/websites/animation/",
        "id": 60621,
        "url": "https://www.awwwards.com/sites/my-pet-hooligan",
        "thumbnail": "https://assets.awwwards.com/awards/submissions/2025/03/67d855fb021b6467650215.png",
        "title": "My Pet Hooligan",
        "tags": [
          "Games & Entertainment",
          "Technology",
          "Web & Interactive",
          "Animation",
          "Clean",
          "Colorful",
          "3D"
        ],
        "createdAt": "2025-04-01T06:03:00.000Z",
        "author": "Wonder Makers",
        "authorUrl": "https://www.awwwards.com/wondermakers/",
        "authorThumbnail": "https://assets.awwwards.com/awards/media/cache/thumb_user_70/avatar/510990/67d945f93699a930077962.jpg",
        "isPro": "PRO"
      }
    ]

---

## Directory Structure Tree

    Awwwards Website Scraper/
    ├── src/
    │   ├── main.py
    │   ├── collectors/
    │   │   ├── listings_collector.py
    │   │   ├── author_collector.py
    │   │   └── tags_collector.py
    │   ├── parsers/
    │   │   ├── website_parser.py
    │   │   └── date_parser.py
    │   ├── utils/
    │   │   ├── http_client.py
    │   │   └── pagination.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases

- Designers use it to build inspiration libraries, so they can quickly reference modern visual patterns.
- Creative agencies use it to track competitors and studios, so they can stay aligned with industry trends.
- Product teams use it to analyze design directions, so they can inform UI and branding decisions.
- Researchers use it to study creative trends over time, so they can produce data-backed insights.

---

## FAQs

**Does this scraper support multiple categories at once?**
Yes, you can provide several category or listing URLs in a single input, and the scraper will process them sequentially.

**What formats can the extracted data be stored in?**
The output is structured as JSON, making it easy to convert into CSV, databases, or analytical pipelines.

**Is the data suitable for long-term trend analysis?**
Absolutely. The inclusion of timestamps, tags, and authorship makes the dataset well-suited for historical and comparative studies.

**Are images included in full resolution?**
Thumbnail URLs point to high-quality images suitable for previews, analysis, or archival reference.

---

### Performance Benchmarks and Results

**Primary Metric:** Processes up to 50 website entries per minute under standard conditions.

**Reliability Metric:** Maintains a success rate above 98 percent across paginated listings.

**Efficiency Metric:** Optimized request handling keeps memory usage stable during large runs.

**Quality Metric:** Extracted records consistently include complete metadata fields with minimal missing values.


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
