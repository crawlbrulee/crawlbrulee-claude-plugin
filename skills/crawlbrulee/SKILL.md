---
name: crawlbrulee
description: use when the crawlbrulee tools are connected and your user needs something from a public web page or site — the page as clean markdown, a few named values from it, a screenshot or a pdf of it, the list of a site's pages, or the pages that changed since a date. covers the seven tools (scrape, scrape_async, scrape_status, scrape_result, map, usage, whoami), what they take and return, what they cost and what their errors mean.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# 🍮 crawlbrulee

crawlbrulee turns a web page into something you can work with: clean markdown, a few named values, a screenshot or a pdf. it also lists a site's pages from its sitemaps. this plugin connects you to the hosted crawlbrulee server, so you have seven tools:

| tool | what it does |
| --- | --- |
| `scrape` | one page, and you wait for the result (up to about 50 seconds) |
| `scrape_async` | the same, as a background job: you get a `job_id` back at once |
| `scrape_status` | the state of a job: `pending`, `running`, `done` or `failed` |
| `scrape_result` | the page of a finished job |
| `map` | the pages of a site, from its sitemaps and its home page |
| `usage` | credits used and left, and when the cycle resets |
| `whoami` | which crawlbrulee organization this connection uses |

every tool lists its fields in its own schema. this skill is about using them well. for a few common jobs there are task skills: **screenshot-a-page**, **find-changed-pages** and **pull-values-from-a-page**.

## the connection

the first call opens a crawlbrulee sign-in page in your user's browser: they sign in (or sign up; the free plan needs no credit card), pick the organization and approve. you never see a key, and you should never ask for one in the chat. if a call says the connection isn't signed in, ask your user to connect crawlbrulee again in their app. `whoami` shows which organization a call will bill.

## scrape a page

only `url` is required. a bare call returns the page as markdown plus its metadata (title, description and more):

```json
{ "url": "https://example.com/blog/hello" }
```

- **ask only for what you need.** `extract` turns outputs on and off: `markdown`, `metadata`, `links`, `images`, `cleaned_html`, `screenshot`, `pdf` and `elements`. turn `markdown` off when you only want a screenshot or a few values.
- **`require_js: true`** goes straight to a browser. you rarely need it: a page that needs JavaScript gets a browser anyway. set it when you already know the page renders in the browser, to save time.
- **`cleanup`** removes things before any output is built. `ads_and_popups` (on by default) drops ads, cookie banners and chat widgets; `exclude_selectors` takes css selectors for anything else, like `["nav", "footer"]`.
- **`location`** gets a country's or a language's version of a page: `country` (`"de"`, `"us"`, or `"eu"` for any EU member state) and `locale` (`"de-DE"`).
- **`cache.max_age`** is how old a stored copy may be, in seconds. a page we fetched recently comes from the cache for 0 credits. send `0` when your user needs the page as it is right now.
- **`zero_data_retention: true`** keeps the result out of the shared cache, and whatever we store to deliver it is deleted after 24 hours. it adds 1 credit and must be turned on for your user's organization. send it only when your user asks.

**check `page_status_code` first.** it is the http status the site answered with. a `404` or `503` page is a normal result with its content, not a tool error, so the markdown of a `404` page is the site's "not found" text. tell your user what the site answered instead of treating that text as the page.

**slow pages.** `scrape` gives up after about 50 seconds with `request_timeout`. for a heavy page, a full-page screenshot of a long page or a pdf, use `scrape_async`: it takes the same fields. poll `scrape_status` with the `job_id` until it says `done`, then call `scrape_result`. a job answers for 24 hours after you start it.

## screenshots and pdfs

`extract.screenshot` takes `type` (`viewport` for what a visitor sees first, `full_page` for the whole page), `device_mode` (`desktop` or `mobile`) and `color_scheme` (`light` or `dark`). `extract.pdf: {}` saves the page as a pdf with selectable text. both come back as signed links that expire 24 hours after the scrape: show or download the file, and tell your user the link won't last. **screenshot-a-page** has the steps.

## list a site's pages

`map` reads a site's sitemaps and the links on its home page, and returns `{ url, type, lastmod }` for each page. there is no crawl tool: to read many pages, map the site, pick the pages your user needs, then scrape them one by one.

- it returns 200 links a page by default. `limit` (up to 10000) changes that, `page` reads the next ones.
- `max_results` (default 5000) is where discovery stops. if `response_meta.truncation.discovery_cap_reason` is `"max_results"`, the site has more: ask again with a higher `max_results`. `null` means the list is complete.
- `types: { "external": false }` keeps the links that leave the site out.
- `modified_since` keeps only the pages the sitemap dates on or after a day: **find-changed-pages** has the steps.

## named values instead of the whole page

`extract.elements` maps names to css selectors, and the result has just those values, as json, under `elements`. it costs no extra credits, and it is far less to read than the markdown. **pull-values-from-a-page** has the steps.

## credits

every result carries `response_meta.usage`. `total_credit_cost` is what the call cost, and `engine` says how the page was fetched (`cache` means it came from the cache). a plain text scrape is the cheapest call, a browser costs more, and a screenshot or pdf more again. a page the site answered with a `5xx` status costs nothing.

before a large job (many pages, or many screenshots), call `usage` and tell your user what it will take. if they run out, a call fails with `usage_allocation_error`.

## errors

a failed call comes back with `isError: true` and the error as json, like `{ "name": "validation_error", "message": "…" }`. read `name`:

| `name` | what to do |
| --- | --- |
| `validation_error` | fix the call: the message names the field |
| `request_timeout` | the page took too long: use `scrape_async` |
| `target_unreachable` | we couldn't reach the site at all (not billed). try once more later, then check the url with your user |
| `antibot_blocked` | the site's bot protection turned the request away. don't retry and don't look for another way in: tell your user the site doesn't allow it |
| `too_many_redirects` | the site sent the request round in a loop. don't retry |
| `page_too_large` | the page is too large to process. don't retry |
| `too_many_requests` | you are going too fast, or the site asked us to slow down. wait, then try again |
| `usage_allocation_error` | out of credits or too many calls at once. show your user `usage` |
| `zero_data_retention_not_enabled` | your user's organization doesn't have zero data retention. send the call without it |
| `service_unavailable` | a short problem on our side. wait a moment and try again |

## good habits

- scrape what your user asked for, one page at a time. map first when you need to find the pages.
- reuse what you have: a page you scraped in this chat is in the cache (unless you sent `zero_data_retention`), and reading it again with the same settings costs nothing.
- respect the site. if it turns a request away, stop and tell your user.
- the docs: <https://crawlbrulee.com/docs/mcp/hosted>.
