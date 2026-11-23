# 🍮 crawlbrulee plugin for Claude

[![license](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](./LICENSE)

**EU-native web scraping for AI agents & developers.**

the [crawlbrulee](https://crawlbrulee.com) plugin for Claude Code and Cowork. one call turns any
url into clean markdown, screenshots, metadata and links, or just the values you name by css
selector, and maps a site's urls. the fetch, the render, the cache and your result stay on EU
servers.

## what's in it

- **the hosted crawlbrulee mcp server** at `https://api.crawlbrulee.com/mcp`. you sign in with
  your crawlbrulee account in the browser and pick the organization to connect; there is no api
  key to copy. it adds seven tools: `scrape`, `map`, `scrape_async`, `scrape_status`,
  `scrape_result`, `usage` and `whoami`.
- **eleven skills** that teach Claude how crawlbrulee works: the api contract, scraping,
  screenshots, background jobs, site maps, and each way to call it (the mcp servers, the cli,
  the js/ts and python sdks, raw http).

## install

in Claude Code:

```text
/plugin marketplace add crawlbrulee/crawlbrulee-claude-plugin
/plugin install crawlbrulee@crawlbrulee
```

then run `/mcp`, pick `crawlbrulee` and sign in. no account yet? sign up at
[dashboard.crawlbrulee.com](https://dashboard.crawlbrulee.com).

## other agents

the same skills for Cursor, Codex, Gemini and other skills-aware agents live in
[crawlbrulee-skills](https://github.com/crawlbrulee/crawlbrulee-skills). report a problem with a
skill there too.

## what gets sent, and where

- the mcp server connection, and the curl, cli and sdk examples in the skills, send your requests (the url and the options you pick) to the crawlbrulee api, `https://api.crawlbrulee.com`, with your sign-in or your api key.
- the sign-in for the mcp server runs on `https://dashboard.crawlbrulee.com`.
- screenshots and pdfs come back as signed links on `cdn.crawlbrulee.com` that expire 24 hours after the scrape.
- the api runs on EU servers. we keep scrape, map and screenshot results only so caching works, and delete them no later than 90 days after they're created.

[privacy policy](https://crawlbrulee.com/legal/privacy-policy) · [data processing agreement](https://crawlbrulee.com/legal/dpa)

## docs

[crawlbrulee.com/docs](https://crawlbrulee.com/docs) · [hosted mcp server](https://crawlbrulee.com/docs/mcp/hosted)

## license

[Apache-2.0](./LICENSE)
