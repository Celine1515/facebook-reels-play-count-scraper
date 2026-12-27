<p align="center"><a href="https://apify.com/social_developer/facebook-playcount-scraper"><img src="assets/logos/facebook.webp" alt="Facebook Reels Play Count Scraper logo" width="120"></a></p>

<p align="center"><a href="https://celine1515.github.io/facebook-reels-play-count-scraper/"><img src="assets/banner.jpg" alt="Facebook Play Count Scraper for Reels and Video Views" width="100%"></a></p>

# Facebook Play Count Scraper for Reels and Video Views

Paste a list of Facebook reel links and get the exact play count for every one of them.

[![Apify](https://img.shields.io/badge/Apify-Run%20scraper-246DFF?style=for-the-badge)](https://apify.com/social_developer/facebook-playcount-scraper) [![Website](https://img.shields.io/badge/Website-Live%20guide-111827?style=for-the-badge)](https://celine1515.github.io/facebook-reels-play-count-scraper/) [![Price](https://img.shields.io/badge/Price-%244.00%20per%201K-0F9D58?style=for-the-badge)](https://apify.com/social_developer/facebook-playcount-scraper/pricing) [![Login](https://img.shields.io/badge/Login-Not%20required-6B7280?style=for-the-badge)](https://celine1515.github.io/facebook-reels-play-count-scraper/#faq) [![MCP](https://img.shields.io/badge/MCP-Ready-7C3AED?style=for-the-badge)](https://celine1515.github.io/facebook-reels-play-count-scraper/#api)

**[Try the Facebook Reels Play Count Scraper free on Apify](https://apify.com/social_developer/facebook-playcount-scraper)** or **[open the interactive website](https://celine1515.github.io/facebook-reels-play-count-scraper/)**.


## Contents

* [What is the Facebook Reels Play Count Scraper?](#what-is-the-facebook-reels-play-count-scraper)
* [Why use this Facebook play count scraper](#why-use-this-facebook-play-count-scraper)
* [What data the Facebook play count scraper extracts](#what-data-the-facebook-play-count-scraper-extracts)
* [How to check Facebook reel views in bulk](#how-to-check-facebook-reel-views-in-bulk)
* [Input options](#input-options)
* [Ready to use examples](#ready-to-use-examples)
* [Facebook Reels Play Count Scraper use cases](#facebook-reels-play-count-scraper-use-cases)
* [Facebook play count scraper API for Python, JavaScript and cURL](#facebook-play-count-scraper-api-for-python-javascript-and-curl)
* [Use the Facebook play count scraper with ChatGPT, Claude, Cursor and Codex](#use-the-facebook-play-count-scraper-with-chatgpt-claude-cursor-and-codex)
* [Automation with n8n, Make, Zapier and Google Sheets](#automation-with-n8n-make-zapier-and-google-sheets)
* [Facebook play count scraper pricing](#facebook-play-count-scraper-pricing)
* [Why use a dedicated Facebook video views scraper](#why-use-a-dedicated-facebook-video-views-scraper)
* [Online Facebook views checker or browser extension](#online-facebook-views-checker-or-browser-extension)
* [Getting reliable results from a long list](#getting-reliable-results-from-a-long-list)
* [Limitations](#limitations)
* [Facebook play count scraper FAQ](#facebook-play-count-scraper-faq)
* [More scrapers by Celine](#more-scrapers-by-celine)
* [Related searches](#related-searches)
* [Contact](#contact)


## What is the Facebook Reels Play Count Scraper?

> The Facebook Reels Play Count Scraper is a hosted Facebook play count scraper on Apify. You give it public Facebook reel, video or Watch links and it returns one row per link with the video ID and the exact play count. It needs no Facebook login and costs 4 dollars per 1,000 results.

Most people who search for a Facebook views checker have the same problem. They have a spreadsheet full of reel links and they need the number of plays for each one. Opening every link by hand works for five videos. At five hundred it eats an afternoon, and the rounded figures Facebook shows on screen are hard to put into a report anyway.

This Facebook play count scraper does that one job. You paste your links, start the run and download a table with the link, the video ID, the play count and a status. There are no extra columns to clean up and no browser extension to install. It runs in the cloud on Apify, so a long batch keeps going after you close the tab.

More than 500 people have used it so far, which makes it the most used tool in the Celine collection. Teams use it as an FB reel view counter for weekly reports, as a Facebook video views API inside their own dashboards and as a quick way to check how a campaign video is doing.

| Quick facts | |
| --- | --- |
| Platform | Facebook |
| Runs on | Apify cloud |
| Actor name | `social_developer/facebook-playcount-scraper` |
| Actor ID | `DIlviftTHpEZ58BUf` |
| Price | $4.00 per 1,000 results |
| Free trial | Yes, with the free Apify plan |
| Facebook login | Not required |
| Export formats | JSON, CSV, Excel, XML, HTML |
| Integrations | API, Python, JavaScript, MCP, n8n, Make, Zapier, Google Sheets |
| Publisher | [Celine on Apify](https://apify.com/social_developer) |

## Why use this Facebook play count scraper

| Feature | What it means for you |
| --- | --- |
| **Exact play counts** | Each row carries the full play_count number, so you can add it up and compare it without guessing from a rounded label. |
| **Reels, videos and Watch** | Reel links are converted to the Watch format automatically before they are read. |
| **Bulk paste** | Drop a whole column of links into one text box, one link per line. |
| **No Facebook login** | Public videos are read without an account, cookies or a Meta developer app. |
| **Retries on a fresh IP** | A failed link is retried through another Apify proxy address before it is marked as failed. |
| **Clear status per link** | Every row says ok or explains why the count could not be found. |

## What data the Facebook play count scraper extracts

Every result is one row in an Apify dataset. These are the main fields you will work with.

| Field | Description |
| --- | --- |
| `url` | The Facebook link that was checked |
| `video_id` | The numeric ID of the video |
| `play_count` | The exact number of plays |
| `status` | ok, invalid_video_id, play_count_not_found or request_failed |

### Sample output

This sample shows the shape of a result. The values are illustrative.

```json
{
  "url": "https://www.facebook.com/watch/?v=1234567890",
  "video_id": "1234567890",
  "play_count": 482311,
  "status": "ok"
}
```

## How to check Facebook reel views in bulk

1. **Collect your links.** Copy the public Facebook reel, video or Watch links into a list.
2. **Open the scraper.** Go to the Facebook Reels Play Count Scraper page on Apify and sign in. A free account works.
3. **Paste and start.** Paste the links into the text box and press Start.
4. **Download the counts.** Export the results as CSV, Excel or JSON and join them back to your sheet using the link.

Open the scraper here: [https://apify.com/social_developer/facebook-playcount-scraper](https://apify.com/social_developer/facebook-playcount-scraper)

## Input options

| Option | Type | Description |
| --- | --- | --- |
| `urlsText` | Text | Facebook video links, one per line. The easiest option for large batches. |
| `startUrls` | List | The same links as a list of URL objects, handy for API calls. |
| `maxConcurrency` | Number | How many links are fetched at the same time. The example uses 12. |
| `maxRetriesPerUrl` | Number | How many times a link is retried with a new IP. The example uses 3. |
| `requestTimeoutSecs` | Number | Seconds to wait for each link. The example uses 20. |
| `useProxy` | On or off | Routes requests through Apify proxy. Leave it on for bulk work. |
| `proxyConfiguration` | Object | Proxy settings. Datacenter proxies are the default and residential proxies are supported. |

### Example input

```json
{
  "urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210",
  "maxConcurrency": 12,
  "useProxy": true
}
```

## Ready to use examples

### Check one Facebook reel

A single link is enough to see whether the output fits your report.

```json
{
  "startUrls": [
    {
      "url": "https://www.facebook.com/reel/1234567890"
    }
  ]
}
```

### Large batch with extra retries

Raise the retry count when a long list runs into temporary failures.

```json
{
  "urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210",
  "maxConcurrency": 12,
  "maxRetriesPerUrl": 5,
  "requestTimeoutSecs": 30
}
```


## Facebook Reels Play Count Scraper use cases

### Agency campaign reports

Pull the FB reel view count for every creator video in a campaign and send the client one clean total.

### Creator performance tracking

Run the same list each morning and watch how Facebook video views grow over the first week.

### Media monitoring

Rank the videos your team collected by plays so the analysts look at the biggest ones first.

### Dashboards and pipelines

Call the scraper from Python or n8n and write the counts straight into your database.


## Facebook play count scraper API for Python, JavaScript and cURL

You can run the Facebook Reels Play Count Scraper from your own code with the Apify API. Create a token in your Apify account settings and keep it in an environment variable called `APIFY_TOKEN`.

### Python

Install the client with `pip install apify-client`.

```python
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("social_developer/facebook-playcount-scraper").call(run_input={
    "urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210",
    "maxConcurrency": 12,
    "useProxy": True
})

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item)
```

### JavaScript and Node.js

Install the client with `npm install apify-client`.

```javascript
import { ApifyClient } from "apify-client";

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor("social_developer/facebook-playcount-scraper").call({
  "urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210",
  "maxConcurrency": 12,
  "useProxy": true
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

### cURL

This request runs the scraper and returns the results in one response. It suits smaller jobs.

```bash
curl -X POST "https://api.apify.com/v2/actors/social_developer~facebook-playcount-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210", "maxConcurrency": 12, "useProxy": true}'
```

## Use the Facebook play count scraper with ChatGPT, Claude, Cursor and Codex

The Facebook Reels Play Count Scraper is available as a tool through the Apify MCP server. Add the address below to any client that supports remote MCP servers and sign in with your Apify account when asked.

```json
{
  "mcpServers": {
    "facebook-reels-play-count-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=social_developer/facebook-playcount-scraper"
    }
  }
}
```

Then ask your assistant in plain language. For example:

```text
Use the Apify Actor social_developer/facebook-playcount-scraper with this input and summarise the results in a table: {"urlsText": "https://www.facebook.com/reel/1234567890\nhttps://www.facebook.com/watch/?v=9876543210", "maxConcurrency": 12, "useProxy": true}
```

Coding agents such as Codex, Claude Code and Cursor can also call it from a script with the Python or JavaScript examples above. The exact Actor name to give an agent is `social_developer/facebook-playcount-scraper`.

## Automation with n8n, Make, Zapier and Google Sheets

Apify has ready integrations for n8n, Make and Zapier, so you can add this Facebook play count scraper to a workflow without writing code. A common setup is a scheduled run that appends new rows to Google Sheets and posts a short summary to Slack or email. Inside Apify you can also save tasks, set schedules and attach webhooks that fire when a run finishes.

## Facebook play count scraper pricing

It costs $4.00 per 1,000 results, with no separate platform usage charge. A very small start fee also applies to each run. You can start for free with the monthly credit included in the free Apify plan, and there is no subscription for this scraper.

| Results | Cost |
| --- | --- |
| 100 | $0.40 |
| 1,000 | $4.00 |
| 10,000 | $40.00 |
| 100,000 | $400.00 |

Prices were checked on December 27, 2026. The [pricing tab on Apify](https://apify.com/social_developer/facebook-playcount-scraper/pricing) always shows the current rate.

## Why use a dedicated Facebook video views scraper

General Facebook scrapers return dozens of fields for every post. That is useful when you want the whole picture, but it is slower and messier when the only thing you care about is views. A focused Facebook reels views scraper keeps the output small and predictable. Your formulas and your database columns stay the same from one run to the next, and you spend your time on the analysis instead of on cleaning.

## Online Facebook views checker or browser extension

A Chrome extension reads the page you have open, which is fine for a quick look at one video. It depends on your own browser and often on your own Facebook session. This tool runs on Apify servers, handles many links at once and can be scheduled. If you searched for a Facebook views checker online that can cope with a full campaign list, this is the approach that scales.

## Getting reliable results from a long list

Start with a small test of ten links and check that the status column says ok. Then run the rest. Remove duplicate links before you start so you do not pay for the same video twice. If a few rows come back as play_count_not_found, open one of them in a private window. Deleted videos and videos that are not public have no count to return.

## Limitations

* It reads public Facebook videos only. Private or deleted videos return a status instead of a count.
* It returns play counts only. For captions, reactions, comments and shares use the Facebook Posts and Reels Scraper.
* It does not discover videos on a page. You need to supply the links.

## Facebook play count scraper FAQ

### How do I check the view count of a Facebook reel?

Paste the reel link into the Facebook Reels Play Count Scraper on Apify and start the run. The play_count field in the result holds the exact number of plays.

### Is there a free Facebook play count scraper?

You can try this one free with the monthly credit that comes with a free Apify account. After that you pay 4 dollars per 1,000 results.

### Do I need to log in to Facebook?

No. Public reels, videos and Watch links are read without a Facebook account or cookies.

### Can I scrape Facebook video views with Python?

Yes. Use the Apify Python client with the Actor name social_developer/facebook-playcount-scraper and pass your links in urlsText.

### Does it work with FB Watch links?

Yes. Watch links, reel links and regular Facebook video links are all accepted.

### Can I track Facebook reel views over time?

Yes. Save your links as an Apify task and schedule it daily. Each run gives you a new snapshot that you can chart.

### Does this increase or boost Facebook views?

No. It only reads the existing play count. It does not add views or interact with the video.

### What happens if a link is broken?

The row is still returned with a status such as invalid_video_id or request_failed, and the rest of the batch continues.

### Can I schedule the Facebook play count scraper to run automatically?

Yes. Save your input as a task in Apify and add a schedule, for example every morning or once a week. Each run creates a new dataset that you can download or send on to another app.

### Which file formats can I export?

Apify datasets can be downloaded as JSON, CSV, Excel, XML, HTML or RSS. You can also send them to Google Sheets, a database or a webhook.

### Does this GitHub repository contain the scraper code?

No. This repository is the documentation and guide for the Facebook Reels Play Count Scraper. The scraper itself is hosted and maintained on Apify, where you can run it in your browser or through the API.

### Is it legal to scrape Facebook data?

The scraper only collects publicly available data. Public data can still include personal information, which is protected by laws such as the GDPR. Make sure you have a legitimate reason to collect it, respect the terms of Facebook and ask a lawyer if you are unsure.


## More scrapers by Celine

| Scraper | Guide | Run |
| --- | --- | --- |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Posts and Reels Scraper | [Website](https://celine1515.github.io/facebook-post-scraper/) and [GitHub](https://github.com/Celine1515/facebook-post-scraper) | [Apify](https://apify.com/social_developer/facebook-posts-links-scraper) |
| <img src="assets/logos/facebook.webp" alt="" width="28" align="absmiddle"> Facebook Profile and Page Scraper | [Website](https://celine1515.github.io/facebook-page-scraper/) and [GitHub](https://github.com/Celine1515/facebook-page-scraper) | [Apify](https://apify.com/social_developer/facebook-profile-page-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Reels Scraper | [Website](https://celine1515.github.io/instagram-reels-scraper/) and [GitHub](https://github.com/Celine1515/instagram-reels-scraper) | [Apify](https://apify.com/social_developer/instagram-reels-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Post Scraper | [Website](https://celine1515.github.io/instagram-post-scraper/) and [GitHub](https://github.com/Celine1515/instagram-post-scraper) | [Apify](https://apify.com/social_developer/instagram-post-link-scraper) |
| <img src="assets/logos/instagram.webp" alt="" width="28" align="absmiddle"> Instagram Follower Count Scraper | [Website](https://celine1515.github.io/instagram-follower-count-scraper/) and [GitHub](https://github.com/Celine1515/instagram-follower-count-scraper) | [Apify](https://apify.com/social_developer/instagram-follower-count-scraper) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Scraper Studio | [Website](https://celine1515.github.io/twitter-x-scraper/) and [GitHub](https://github.com/Celine1515/twitter-x-scraper) | [Apify](https://apify.com/social_developer/x-scraper-studio) |
| <img src="assets/logos/x.webp" alt="" width="28" align="absmiddle"> X Twitter Profile Timeline Scraper | [Website](https://celine1515.github.io/twitter-profile-scraper/) and [GitHub](https://github.com/Celine1515/twitter-profile-scraper) | [Apify](https://apify.com/social_developer/x-twitter-profile-timeline-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Scraper | [Website](https://celine1515.github.io/reddit-scraper/) and [GitHub](https://github.com/Celine1515/reddit-scraper) | [Apify](https://apify.com/social_developer/reddit-scraper) |
| <img src="assets/logos/reddit.webp" alt="" width="28" align="absmiddle"> Reddit Post and Comment Scraper | [Website](https://celine1515.github.io/reddit-comment-scraper/) and [GitHub](https://github.com/Celine1515/reddit-comment-scraper) | [Apify](https://apify.com/social_developer/reddit-post-scraper) |
| <img src="assets/logos/threads.webp" alt="" width="28" align="absmiddle"> Threads Profile and Posts Scraper | [Website](https://celine1515.github.io/threads-scraper/) and [GitHub](https://github.com/Celine1515/threads-scraper) | [Apify](https://apify.com/social_developer/threads-profile-scraper) |
| <img src="assets/logos/youtube.webp" alt="" width="28" align="absmiddle"> YouTube Video and Shorts Scraper | [Website](https://celine1515.github.io/youtube-video-scraper/) and [GitHub](https://github.com/Celine1515/youtube-video-scraper) | [Apify](https://apify.com/social_developer/youtube-video-link-scraper) |
| India Instagram Influencer Scraper | Search Indian Instagram creators | [Apify](https://apify.com/social_developer/india-instagram-influencer-scraper-modashs) |

## Related searches

People find this page when they look for facebook play count scraper, facebook reel play count, facebook reel views checker, facebook video views checker, facebook views checker online, fb reel view counter, fb reel view count, facebook video views counter, facebook watch views, facebook reels views api, facebook video views scraper, scrape facebook play count, how to check fb reel views, facebook views scraper apify or facebook play count api python.

## Contact

Questions, custom scrapers and partnerships are welcome at [socialdeveloperx@gmail.com](mailto:socialdeveloperx@gmail.com). For a problem with a specific run, open an issue on the [Apify page](https://apify.com/social_developer/facebook-playcount-scraper/issues) and include the run link.

<sub>This is an independent tool built by Celine. It is not affiliated with or endorsed by Facebook. Last updated December 27, 2026.</sub>
