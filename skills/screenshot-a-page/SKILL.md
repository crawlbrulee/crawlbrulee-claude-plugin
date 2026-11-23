---
name: screenshot-a-page
description: use when your user wants a picture of a web page — what a visitor sees first, the whole page, the phone version or the dark theme — for example to check a design, show a page in a chat, or keep a record of how it looked. takes the screenshot with the crawlbrulee scrape tool and hands back the image.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# screenshot a page

## steps

1. **take the screenshot.** call `scrape` with the screenshot on and the text off, so you don't pay for or read what you don't need:

   ```json
   {
     "url": "https://example.com",
     "extract": {
       "markdown": false,
       "metadata": false,
       "screenshot": { "type": "viewport" }
     }
   }
   ```

   `viewport` is what a visitor sees first, without scrolling. add `"device_mode": "mobile"` for the phone version, or `"color_scheme": "dark"` for the site's dark theme, if it has one.

2. **check `page_status_code`.** a `404` or `500` page is still a page, so you get a picture of the site's error page. if the status isn't `2xx`, tell your user what the site answered.

3. **hand back the image.** the result has `screenshot.url`, a signed link to the image, and `screenshot.properties` with its size and type (`image/webp`, or `image/jpeg` for a very tall page). show the image or give your user the link, and tell them it expires 24 hours after the scrape. use the link exactly as it came: a changed link stops working.

## the whole page

`"type": "full_page"` captures the whole page, top to bottom. a long page takes a while, so use `scrape_async` with the same input, then `scrape_status` and `scrape_result`. a very tall page is cut at a maximum height, and `warnings` then has `screenshot_truncated`.

## good to know

- **cost:** a screenshot costs more than a text scrape. `response_meta.usage.total_credit_cost` says what it cost. dark mode and mobile cost nothing extra.
- **cookie banners and ads** are removed before the picture by default. send `"cleanup": { "ads_and_popups": false }` for the page exactly as it loads.
- **the same page again** with the same settings comes from the cache for 0 credits. send `"cache": { "max_age": 0 }` for a fresh picture.
- **no picture:** a screenshot-only call that can't make one fails and isn't billed. `unsupported_screenshot_output` means the url isn't a web page (a json or text file, for example).
- a pdf instead? `"pdf": {}` in `extract` saves the page as a pdf with selectable text, at the same cost; it is a link with the same 24 hours.
