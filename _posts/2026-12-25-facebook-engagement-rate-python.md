---
title: "Facebook engagement rate in Python: benchmark competitor pages"
description: "A tested Python script that compares the engagement rate of public Facebook pages: followers, latest posts, likes, comments and shares. No Meta app, no page token, no login."
actor: facebook-page-scraper
tags: python, facebook, marketing, api
---

You want to know whether your Facebook page does better or worse than your competitors. Your own numbers are in Meta Business Suite, but for other people's pages you are left counting likes by hand. Meta's Graph API can read public pages you do not manage, but only after your app is approved for Page Public Content Access.

This tutorial builds the benchmark from what any logged-out visitor can see. It uses the [Facebook Page Scraper on Apify](https://apify.com/lagenuina_agency/facebook-page-scraper), which returns the page's followers and its latest posts with likes, comments and shares.

## The formula

There are several definitions of engagement rate. This one needs only public numbers:

```text
engagement rate of a post = (likes + comments + shares) / followers × 100
```

The page's rate is the average over its latest posts. Rates by reach or impressions are a different metric: only the page owner sees reach, so do not compare the two.

## What you need

- Python 3.9+
- A free Apify account and your API token, from [Settings → Integrations](https://console.apify.com/settings/integrations)

```bash
export APIFY_TOKEN=your_token_here
pip install "apify-client>=1.7,<2"
```

The script targets the 1.x client, where `.call()` returns a plain dict.

## The script

```python
"""Compare the engagement rate of public Facebook pages: a table plus posts.csv.

Usage: python engagement.py barilla nutella lavazza
       python engagement.py https://www.facebook.com/nasa --posts 30
"""
import argparse
import csv
import os
import sys
from statistics import mean, median

from apify_client import ApifyClient

ACTOR = "lagenuina_agency/facebook-page-scraper"
COLUMNS = ["page", "date", "type", "likes", "comments", "shares", "views", "engagement_pct", "url", "caption"]


def main():
    p = argparse.ArgumentParser()
    p.add_argument("pages", nargs="+", help="page names or URLs")
    p.add_argument("--posts", type=int, default=12, help="latest posts per page, max 50")
    a = p.parse_args()
    token = os.environ.get("APIFY_TOKEN") or sys.exit("Set APIFY_TOKEN first")

    urls = [x if x.startswith("http") else f"https://www.facebook.com/{x}" for x in a.pages]
    client = ApifyClient(token)
    run = client.actor(ACTOR).call(run_input={"startUrls": [{"url": u} for u in urls], "maxPosts": a.posts})

    rows, table = [], []
    for page in client.dataset(run["defaultDatasetId"]).iterate_items():
        if page.get("error"):
            print(f"skipped {page['url']}: {page['error']}")
            continue
        mine = []
        for post in page["posts"]:
            counts = [post["likes"], post["comments"], post["shares"]]
            if None in counts or not page["followers"]:
                continue  # a hidden number is not a zero
            total = sum(counts)
            mine.append({**post, "page": page["title"], "total": total,
                         "engagement_pct": round(100 * total / page["followers"], 5)})
        rows += mine
        if mine:
            table.append((page["title"], page["followers"], mine))

    with open("posts.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, COLUMNS, extrasaction="ignore")
        w.writeheader()
        w.writerows(rows)

    table.sort(key=lambda t: mean(r["engagement_pct"] for r in t[2]), reverse=True)
    print(f"{'page':<16}{'followers':>12}{'posts':>7}{'median interactions':>21}{'avg engagement':>16}")
    for name, followers, mine in table:
        print(f"{name[:15]:<16}{followers:>12,}{len(mine):>7}{median(r['total'] for r in mine):>21g}"
              f"{mean(r['engagement_pct'] for r in mine):>15.4f}%")
    for name, _, mine in table:
        best = max(mine, key=lambda r: r["total"])
        print(f"best of {name}: {best['total']} interactions, {best['type']}, {best['date'][:10]}, {best['url']}")


if __name__ == "__main__":
    main()
```

The actor also returns its own `engagement_rate` for every post, as a fraction. The script recalculates it because on pages with millions of followers the values are tiny and the rounded field loses precision.

## A real run

```bash
python engagement.py barilla nutella lavazza
```

Output from 25 December 2026 (the run log is cut):

```text
page               followers  posts  median interactions  avg engagement
Lavazza            1,053,896     12                   52         0.0052%
Barilla            2,740,658     12                 12.5         0.0006%
Nutella           29,616,295     12                   72         0.0003%
best of Lavazza: 86 interactions, reel, 2026-12-21, https://www.facebook.com/reel/2378017042997734/
best of Barilla: 40 interactions, photo, 2026-12-06, https://www.facebook.com/Barilla/posts/pfbid0NBXPMBg9e5MLAosacVBA2sZ3Ed4QpbA89YE5c6dHWRSweADAKT2ikDQEppgt3FSWl
best of Nutella: 166 interactions, reel, 2026-12-04, https://www.facebook.com/reel/2381564059258563/
```

The whole script took 38 seconds. `posts.csv` has one row per post, with date, type, the three counts, video views, link and caption.

## How to read it

- **Look at both columns.** Nutella gets the most interactions per post and has the lowest rate, because it divides them by almost 30 million followers. The rate alone would rank it last.
- **Compare pages of similar size.** A page with a million followers and one with thirty million are not in the same race. For a useful benchmark, pick competitors close to you.
- **Use the median for "a normal post".** One lucky or promoted post moves the average a lot and the median very little.
- **Views are not engagement.** In the same data, one Barilla reel shows 5.9 million views and 9 interactions, while the page's other reels sit between about 400 and 2,300 views. A gap like that may come from paid promotion, but the public page does not say.
- **Twelve posts are a small sample.** Here they cover roughly one month for Lavazza and seven weeks for Barilla.

For a longer window, raise the number of posts:

```bash
python engagement.py lavazza this-page-does-not-exist-918273 --posts 50
```

```text
skipped https://www.facebook.com/this-page-does-not-exist-918273: not_found
page               followers  posts  median interactions  avg engagement
Lavazza            1,053,896     40                   51         0.0047%
best of Lavazza: 112 interactions, reel, 2026-10-24, https://www.facebook.com/reel/1136134688923221/
```

I asked for 50 posts and got 40, back to 30 September. The result barely moved from the 12-post run (0.0047% against 0.0052%). Missing pages come back as a row with an `error` and are not charged.

## Without code

These saved tasks open with the input already filled in:

- [Engagement rate benchmark of three pages](https://apify.com/lagenuina_agency/facebook-page-scraper/examples/facebook-engagement-rate-benchmark)
- [Followers and latest posts of one page](https://apify.com/lagenuina_agency/facebook-page-scraper/examples/facebook-page-followers-and-posts)
- [Page info in bulk, without posts](https://apify.com/lagenuina_agency/facebook-page-scraper/examples/facebook-page-info-bulk)
- [Up to 50 latest posts of one page](https://apify.com/lagenuina_agency/facebook-page-scraper/examples/facebook-page-latest-50-posts)

The script and a JavaScript version are in [assa83/facebook-page-api](https://github.com/assa83/facebook-page-api).

## What it costs

$0.0143 per page, latest posts included, on every Apify plan, with no start fee and platform usage included. The three-page benchmark above comes to about $0.04; run weekly, that is about $0.19 a month.

## Limits worth knowing

- **Public pages only.** Personal profiles, groups and age-gated or restricted pages come back as `not_found`.
- **At most 50 recent posts**, sometimes fewer, with no date filter and no comment texts.
- **"Likes" are all reactions together.** Love, haha and angry count the same.
- **Hidden numbers are skipped.** If a post does not show one of the three counts, the script leaves it out instead of counting a zero.

---

*Disclosure: I built this actor. It is published on Apify by Quelli di Carne Genuina, and I earn from its usage.*
