# changelog

all notable changes to the crawlbrulee plugin for Claude are documented here. up to 1.6.1 the
version followed the `crawlbrulee-skills` release whose skills it carried. from 2.0.0 the plugin
has its own skills and its own version.

## 2.0.3 (2026-12-11)

- the homepage and documentation links point to the hosted mcp server docs.
- the readme links only to the hosted mcp server docs and the privacy policy.

## 2.0.2 (2026-12-09)

- the changelog says only what changed in the plugin.

## 2.0.1 (2026-12-07)

- the description and the readme say only what the plugin does.
- the plugin icon moved to the folder where the directory looks for it.

## 2.0.0 (2026-11-23)

- the plugin now has its own skills, written for the connected tools: **crawlbrulee** (the seven
  tools, what they cost and their errors), and three task skills: **screenshot-a-page**,
  **find-changed-pages** and **pull-values-from-a-page**.
- the ten developer skills (the api, the cli, the sdks, the local mcp server) are gone from the
  plugin. they stay in the `crawlbrulee-skills` repository, for agents that write code against
  the api.
- the description says what the plugin does.

## 1.6.1 (2026-11-23)

- the readme says what gets sent, and where: the requests to the crawlbrulee api, the sign-in on the dashboard, and the screenshot and pdf links.

## 1.6.0 (2026-11-23)

- first version from this repository. the plugin connects to the hosted crawlbrulee mcp server,
  with a browser sign-in, and carries the eleven skills of `crawlbrulee-skills` 1.6.0.
- the crawlbrulee, crawlbrulee-cli, crawlbrulee-mcp-local, crawlbrulee-api, crawlbrulee-sdk-js and
  crawlbrulee-sdk-python skills point to the install steps in the docs instead of giving install
  commands.
