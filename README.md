# 🍮 crawlbrulee plugin for Claude

[![license](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](./LICENSE)

**web scraping for AI agents & developers, built by an EU company.**

the [crawlbrulee](https://crawlbrulee.com) plugin for Claude Code and Cowork. one call turns any
url into clean markdown, screenshots, metadata and links, or just the values you name by css
selector, and maps a site's urls.

## what's in it

- **the hosted crawlbrulee mcp server** at `https://api.crawlbrulee.com/mcp`. you sign in with
  your crawlbrulee account in the browser and pick the organization to connect; there is no api
  key to copy. it adds seven tools: `scrape`, `map`, `scrape_async`, `scrape_status`,
  `scrape_result`, `usage` and `whoami`.
- **four skills**: **crawlbrulee**, on using the seven tools well (what they take, what they
  cost, what their errors mean), and three for common jobs: **screenshot-a-page**,
  **find-changed-pages** (the pages of a site that changed since a date) and
  **pull-values-from-a-page** (a list or table of things on a page, by css selector).

## install

in Claude Code:

```text
/plugin marketplace add crawlbrulee/crawlbrulee-claude-plugin
/plugin install crawlbrulee@crawlbrulee
```

then run `/mcp`, pick `crawlbrulee` and sign in. no account yet? sign up at
[dashboard.crawlbrulee.com](https://dashboard.crawlbrulee.com).

## other agents

writing code against the crawlbrulee api, or using Cursor, Codex, Gemini and other
skills-aware agents? the developer skills (the api, the cli, the sdks) live in
[crawlbrulee-skills](https://github.com/crawlbrulee/crawlbrulee-skills).

## what gets sent, and where

- the mcp server connection sends your requests (the url and the options you pick) to the crawlbrulee api, `https://api.crawlbrulee.com`, with your sign-in.
- the sign-in for the mcp server runs on `https://dashboard.crawlbrulee.com`.
- screenshots and pdfs come back as signed links on `cdn.crawlbrulee.com` that expire 24 hours after the scrape.
- we keep scrape, map and screenshot results only so caching works, and delete them no later than 90 days after they're created.

[privacy policy](https://crawlbrulee.com/legal/privacy-policy) · [data processing agreement](https://crawlbrulee.com/legal/dpa)

## docs

[crawlbrulee.com/docs](https://crawlbrulee.com/docs) · [hosted mcp server](https://crawlbrulee.com/docs/mcp/hosted)

## license

[Apache-2.0](./LICENSE)
