---
name: pull-values-from-a-page
description: use when your user wants a list or table of things on a web page rather than the whole text — the headings and links of a docs page, the titles and dates of blog posts, the rows of a table, the names and prices in a catalog. reads just those values with the crawlbrulee scrape tool and css selectors, for no extra credits.
license: Apache-2.0
metadata:
  author: crawlbrulee
  homepage: https://crawlbrulee.com
---

# pull values from a page

`extract.elements` names the values you want, each with a css selector. the result has just those values, as json, under `elements`: far less to read than the whole page, and no extra credits.

## steps

1. **look at the page once.** to write selectors, you need its html. scrape it with the cleaned html on and the rest off:

   ```json
   {
     "url": "https://example.com/blog",
     "extract": { "markdown": false, "metadata": false, "cleaned_html": true }
   }
   ```

   skip this step when you already know the page's structure.

2. **ask for the values.** one selector per value, or a list with `fields` for things that repeat:

   ```json
   {
     "url": "https://example.com/blog",
     "extract": {
       "markdown": false,
       "metadata": false,
       "elements": {
         "heading": "h1",
         "posts": {
           "selector": "article",
           "all": true,
           "fields": {
             "title": "h2",
             "date": { "selector": "time", "output": "attribute", "attribute": "datetime" },
             "link": { "selector": "a", "output": "attribute", "attribute": "href" }
           }
         }
       }
     }
   }
   ```

   → `"elements": { "heading": "Blog", "posts": [{ "title": "…", "date": "2026-11-20", "link": "https://example.com/blog/…" }, …] }`

   the page you scraped in step 1 comes from the cache, so this call costs nothing more.

3. **show it as a table**, one row per item, and say which page it came from.

## how selectors work

- a plain string returns the text of the first match.
- an object takes `selector`, `output` (`text`, `html` or `attribute`, with `attribute` naming it; `href` and `src` come back as full urls) and `all: true` for every match as a list.
- `fields` reads each match as an object, and every field is searched inside its own match, so the values of one item stay together. `:scope` reads the match itself.
- a name with no match is `null` (`[]` with `all: true`): fix that selector and ask again.

## good to know

- `<script>` and `<style>` can't be selected.
- up to 50 selectors in one call, and up to 1,000 matches per list. `elements_truncated` in `warnings` means a value hit a limit.
- an invalid selector is a `validation_error` that names it.
- a page that isn't html (json, plain text, xml) lists `elements` in `unsupported_fields`.
- `require_js` and `cleanup` must match step 1 for step 2 to come from the cache.
