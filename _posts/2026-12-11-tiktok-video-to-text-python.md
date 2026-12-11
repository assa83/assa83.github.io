---
title: "TikTok video to text in Python: transcripts of a creator's latest videos"
description: "A tested Python script that turns the latest TikTok videos of any public creator into text, ready for ChatGPT, Claude or a RAG index. No login, no Whisper, no video download."
actor: tiktok-transcript-scraper
tags: python, tiktok, ai, api
---

You want the words of a TikTok video as text: to summarise what a creator said this week, to feed a RAG index, or to search a competitor's videos for a product name. The usual route is to download the MP4 and run it through Whisper, which means a video downloader that keeps breaking, GPU time or a paid speech-to-text key, and minutes of waiting for each batch.

There is a shortcut. TikTok already makes automatic captions for most spoken videos and serves them with the public page. This tutorial uses the [TikTok Transcript Scraper & Monitor on Apify](https://apify.com/lagenuina_agency/tiktok-transcript-scraper), which reads those captions without login and returns clean text, timed segments and the video's numbers.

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
"""Turn a TikTok creator's latest videos into text: one Markdown file plus a CSV.

Usage: python creator_transcripts.py garyvee
       python creator_transcripts.py garyvee bbcnews --max 20 --after 2026-12-01
"""
import argparse
import csv
import os
import sys

from apify_client import ApifyClient

ACTOR = "lagenuina_agency/tiktok-transcript-scraper"
COLUMNS = ["createTimeISO", "authorName", "playCount", "language", "wordCount", "url", "error"]


def main():
    p = argparse.ArgumentParser()
    p.add_argument("creators", nargs="+", help="usernames, with or without @")
    p.add_argument("--max", type=int, default=10, help="newest videos per creator")
    p.add_argument("--after", help="only videos posted after this date, e.g. 2026-12-01")
    a = p.parse_args()
    token = os.environ.get("APIFY_TOKEN") or sys.exit("Set APIFY_TOKEN first")

    run_input = {"profiles": a.creators, "maxVideosPerProfile": a.max}
    if a.after:
        run_input["postedAfter"] = a.after
    client = ApifyClient(token)
    run = client.actor(ACTOR).call(run_input=run_input)
    items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
    spoken = [i for i in items if i.get("transcriptAvailable")]

    with open("videos.csv", "w", newline="", encoding="utf-8") as f:
        w = csv.DictWriter(f, COLUMNS, extrasaction="ignore")
        w.writeheader()
        w.writerows(items)

    # One file you can paste into ChatGPT or Claude, or split into chunks for RAG.
    with open("transcripts.md", "w", encoding="utf-8") as f:
        for i in spoken:
            f.write(f"## @{i['authorName']} · {i['createTimeISO'][:10]} · {i['playCount']} views\n")
            f.write(f"{i['url']}\n\n{i['transcript']}\n\n")

    words = sum(i["wordCount"] for i in spoken)
    print(f"{len(spoken)} of {len(items)} videos have a transcript, {words} words -> transcripts.md, videos.csv")
    for i in items:
        print(f"{(i.get('createTimeISO') or '')[:10]:10}  @{i.get('authorName') or '?':11} {i.get('playCount') or 0:>9} views  "
              f"{i.get('language') or '-':6} {i.get('wordCount') or 0:>5} words  {i.get('error') or ''}")


if __name__ == "__main__":
    main()
```

`profiles` takes usernames or profile URLs. To transcribe single videos, pass `postURLs` with video links (the short `vm.tiktok.com` ones work too). `postedAfter` keeps only videos from that date on.

## A real run

```bash
python creator_transcripts.py garyvee
```

Output from 11 December 2026 (the run log is cut):

```text
10 of 10 videos have a transcript, 2710 words -> transcripts.md, videos.csv
2026-12-10  @garyvee          8620 views  eng-US    88 words
2026-12-10  @garyvee          9190 views  eng-US   149 words
2026-12-11  @garyvee         10800 views  eng-US   183 words
2026-12-10  @garyvee         52300 views  eng-US   144 words
2026-12-09  @garyvee          5295 views  eng-US  1454 words
2026-12-08  @garyvee         65700 views  eng-US   128 words
2026-12-09  @garyvee         11800 views  eng-US    92 words
2026-12-09  @garyvee          4794 views  eng-US   215 words
2026-12-09  @garyvee          9786 views  eng-US    53 words
2026-12-10  @garyvee          6547 views  eng-US   204 words
```

The run took 13 seconds on Apify. Rows come in the order the videos finish, not by date; sort the CSV if you need to. `transcripts.md` has one section per video, with a header line, the link and the spoken text:

```text
## @garyvee · 2026-12-10 · 6547 views
https://www.tiktok.com/@garyvee/video/7717404681126890765

Hi Gary, I started 3 months ago and my content is doing very well. [...]
```

That file holds about 2,700 words for these ten videos: small enough to paste into ChatGPT or Claude with a question like "what topics did this creator cover this week?".

## Videos without speech

Not every video has captions. Here is a second run, with a creator who rarely speaks and a news account:

```bash
python creator_transcripts.py khaby.lame bbcnews --max 5 --after 2026-11-01
```

```text
6 of 9 videos have a transcript, 910 words -> transcripts.md, videos.csv
2026-12-04  @khaby.lame    1100000 views  -          0 words  no_captions
2026-11-05  @khaby.lame    3700000 views  -          0 words  no_captions
2026-12-01  @khaby.lame   93200000 views  -          0 words  no_captions
2026-12-11  @bbcnews         66000 views  eng-US   158 words
2026-12-11  @bbcnews          9653 views  eng-US   119 words
2026-11-17  @khaby.lame    4300000 views  eng-US    78 words
2026-12-11  @bbcnews         62900 views  eng-US   195 words
2026-12-11  @bbcnews          1587 views  eng-US   119 words
2026-12-11  @bbcnews         11000 views  eng-US   241 words
```

Three of the four Khaby Lame videos since 1 November have no speech, so TikTok made no captions for them. They come back as rows with `error: no_captions` and the video's numbers, and they are not charged. When I built the actor I checked 120 recent videos of eight creators who talk on camera: 95 had captions (79%).

## Subtitles and new videos only

- Add `"includeSrt": True` (or `"includeVtt": True`) to the input and each row carries a ready subtitle file in `srt` / `vtt`. The `segments` field has the same lines as a list with `start`, `end` and `text`.
- Add `"onlyNew": True` and schedule the script. The actor remembers the videos it already delivered, so each run returns and charges only what the creators posted since the last one.

## Without code

These saved tasks open with the input already filled in:

- [One TikTok video to text](https://apify.com/lagenuina_agency/tiktok-transcript-scraper/examples/tiktok-video-to-text)
- [Monitor a creator's new videos](https://apify.com/lagenuina_agency/tiktok-transcript-scraper/examples/tiktok-creator-transcript-monitor)
- [Transcripts of news accounts](https://apify.com/lagenuina_agency/tiktok-transcript-scraper/examples/tiktok-news-transcripts)
- [A profile's subtitles as SRT](https://apify.com/lagenuina_agency/tiktok-transcript-scraper/examples/tiktok-profile-subtitles-srt)

More Python, JavaScript and an n8n daily monitor: [assa83/tiktok-transcript-api](https://github.com/assa83/tiktok-transcript-api).

## What it costs

Pay per transcript: $0.80 per 1,000 on the Apify Free plan, $0.50 on Gold and above, with no start fee and platform usage included. Videos without captions, private or deleted are free. The ten transcripts above come to $0.008 on the Free plan.

## Limits worth knowing

- **Only videos that TikTok captioned.** Music-only clips, photo slideshows and silent videos have no transcript.
- **It is TikTok's own speech recognition.** Names and jargon come out wrong at times; check a quote before you publish it.
- **Public profiles only.** No private accounts and no login.
- **Other people's words.** A transcript is still the creator's content: quote and credit, do not republish whole videos as your own.

---

*Disclosure: I built this actor. It is published on Apify by Quelli di Carne Genuina, and I earn from its usage.*
