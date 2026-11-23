---
name: find-changed-pages
description: use when your user wants to know which pages of a website are new or changed since a date — "what did they publish this week", "which docs pages changed since our last release", "what's new on this blog". finds them with the crawlbrulee map tool and the dates in the site's sitemap, then reads the ones that matter.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# find the pages that changed

sites list their pages in sitemaps, often with the date each page last changed (`lastmod`). `map` with `modified_since` returns only the pages dated on or after the day you name.

## steps

1. **pick the date.** turn "this week" or "since the 1st" into a date: `2026-11-01` counts from midnight utc; a date and time with a zone (`2026-11-01T09:30:00+02:00`) is exact.

2. **map the site with that date:**

   ```json
   {
     "url": "https://example.com",
     "modified_since": "2026-11-01",
     "entries": "pages",
     "limit": 1000
   }
   ```

   each link comes back as `{ url, type, lastmod }`. sort them by `lastmod`, newest first, before you show them.

3. **check the list is whole.** if `response_meta.truncation.discovery_cap_reason` is `"max_results"`, the site has more: ask again with a higher `max_results` (up to 100000). `null` means nothing was cut.

4. **read the ones that matter.** to say what changed, `scrape` the pages your user cares about. on a big list, ask first which ones, or show the list and let them pick.

## when the list is empty

an empty list means one of two things: nothing changed, or the site's sitemap has no dates. pages without a `lastmod` are always left out, and so are the links found on the home page. to tell which, map the site once without the date (`{ "url": "https://example.com", "limit": 20 }`) and look at `lastmod`. if every one is `null`, the site doesn't date its pages: tell your user this way can't show what changed.

## good to know

- **the dates come from the site.** some sites update `lastmod` on every page every day, or never. if every page looks changed, say so.
- **every call is billed as a fresh map**, every `page` of the answer too, because a map with `modified_since` is never cached. ask for all the links you need in one call with a big enough `limit` (up to 10000) instead of paging.
- `types: { "external": false }` leaves out links to other sites.
- a big site with many sitemap files can take a while. if it stops with `"time"`, `"file_budget"` or `"file_size"`, the site is too big for one pass: tell your user the list may be missing pages.
