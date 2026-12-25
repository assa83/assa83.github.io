---
title: "Threads keyword search in Python: track brand mentions without a Meta app"
description: "A tested Python script that searches public Threads posts by keyword, saves them to CSV and, on later runs, returns only the new ones. No login and no Meta app review."
actor: threads-scraper
tags: python, threads, socialmedia, api
---

You want to know who is talking about your product on Threads. The official Threads API has keyword search, but you need a Meta developer app, an access token and approval before it searches other people's posts. The search page on threads.com is public, yet logged out it shows only about one page of results.

This tutorial uses the [Threads Scraper & Keyword Monitor on Apify](https://apify.com/lagenuina_agency/threads-scraper). It reads the public pages without login, searches both *top* and *recent*, splits the date range to get past the first page, and can remember what it already gave you.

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
"""Track Threads posts that mention a keyword and save them to CSV.

Usage: python mentions.py "specialty coffee"
       python mentions.py openai --max 100 --only-new
"""
import argparse
import csv
import os
import sys
from collections import Counter

from apify_client import ApifyClient

ACTOR = "lagenuina_agency/threads-scraper"
COLUMNS = ["createdAt", "username", "likeCount", "replyCount", "repostCount", "url", "text"]


def main():
    p = argparse.ArgumentParser()
    p.add_argument("keyword")
    p.add_argument("--max", type=int, default=100)
    p.add_argument("--since", default="7 days")
    p.add_argument("--only-new", action="store_true", help="only posts not returned by earlier runs")
    a = p.parse_args()
    token = os.environ.get("APIFY_TOKEN") or sys.exit("Set APIFY_TOKEN first")

    client = ApifyClient(token)
    run = client.actor(ACTOR).call(run_input={
        "mode": "search",
        "keywords": [a.keyword],
        "maxPosts": a.max,
        "postedAfter": a.since,
        "searchSort": "both",
        "strictKeywordMatch": True,
        "onlyNew": a.only_new,
        "monitorStoreName": "mentions-" + "".join(c if c.isalnum() else "-" for c in a.keyword.lower()),
    })
    posts = [i for i in client.dataset(run["defaultDatasetId"]).iterate_items() if i["type"] != "error"]

    with open("mentions.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, COLUMNS, extrasaction="ignore")
        w.writeheader()
        w.writerows(posts)

    print(f"{len(posts)} posts, {len({i['username'] for i in posts})} authors -> mentions.csv")
    for day, n in sorted(Counter(i["createdAt"][:10] for i in posts).items()):
        print(day, n)
    for i in sorted(posts, key=lambda i: i["likeCount"] or 0, reverse=True)[:5]:
        print(f"{i['likeCount'] or 0:>6}  @{i['username']}: {' '.join(i['text'].split())[:70]}")


if __name__ == "__main__":
    main()
```

`postedAfter` takes a date or a relative value like `7 days`. `strictKeywordMatch` keeps only posts that contain every word of the keyword in the text, topic or username, which matters for two-word phrases.

## A real run

```bash
python mentions.py "specialty coffee" --max 100
```

Output from 4 December 2026 (the run log is cut, and usernames and post texts are left out here):

```text
81 posts, 77 authors -> mentions.csv
2026-11-27 5
2026-11-28 16
2026-11-29 13
2026-11-30 9
2026-12-01 10
2026-12-02 12
2026-12-03 6
2026-12-04 10
```

The script then lists the five most liked posts; in this run they had between 88 and 227 likes. The search took about 35 seconds. I asked for up to 100 posts and got 81: that is what Threads showed for that phrase in those seven days.

## Only the new mentions

Add `--only-new` and schedule the script (cron, GitHub Actions, or an Apify Schedule on the actor itself). The actor keeps the IDs it delivered in a named store, one per keyword, and you pay only for posts you have not received from that monitor.

In a test on 25 December 2026 with the same keyword, a plain run returned **75 posts**, the first `--only-new` run right after it **78**, and a second `--only-new` run **5**. Of the 75 plain results, 74 were also in the first monitor run. Those last 5 are mostly posts that Threads had not shown a minute earlier: it does not return the same results on every request, so treat a single run as a sample, not a census, and run the monitor regularly.

## Without code

These saved tasks open with the input already filled in:

- [Threads keyword search](https://apify.com/lagenuina_agency/threads-scraper/examples/threads-keyword-search)
- [Brand mention monitor](https://apify.com/lagenuina_agency/threads-scraper/examples/threads-brand-mention-monitor)
- [Posts of one account](https://apify.com/lagenuina_agency/threads-scraper/examples/zuckerberg-threads-posts) (since December 2026 Threads often shows logged-out visitors only the newest 4-5)
- [Profiles and follower counts](https://apify.com/lagenuina_agency/threads-scraper/examples/threads-profiles-followers)

More Python, JavaScript and an n8n workflow: [assa83/threads-scraper-api](https://github.com/assa83/threads-scraper-api).

## What it costs

Pay per result: $1.60 per 1,000 posts on the Apify Free plan, $1.00 on Gold and above, with no start fee and platform usage included. The 81 posts above come to about $0.13 on the Free plan.

## Limits worth knowing

- **Public posts only.** No private accounts, no direct messages, no list of followers.
- **Search is not exhaustive.** As the test shows, the number of results varies between runs.
- **Check relevance.** A phrase match says nothing about tone or intent; read before you react.
- **Posts are personal data.** Have a legitimate purpose and follow GDPR and similar laws.

---

*Disclosure: I built this actor. It is published on Apify by Quelli di Carne Genuina, and I earn from its usage.*
