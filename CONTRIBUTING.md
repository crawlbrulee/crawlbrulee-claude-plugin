# contributing

## what this repo is

The crawlbrulee plugin for Claude Code and Cowork, as listed in Anthropic's plugin
directory. It connects to the hosted crawlbrulee mcp server (browser sign-in) and carries its
own skills, written for the connected tools: `crawlbrulee` and three task skills. They are not
copied from `crawlbrulee-skills`, which keeps the developer skills (api, cli, sdks). The same
four skills are in `crawlbrulee-chatgpt-plugin`: change both together. Start with `README.md`.

Rules for every change here:

- only Markdown, text, JSON and PNG files in git, plus `LICENSE`, `NOTICE` and `.gitignore`. no
  scripts, no symbolic links, and no file named `AGENTS.md` or `CLAUDE.md`: the directory accepts
  those only from Verified organizations
- no install or download-and-run commands, not even in documentation: link to the install
  steps in the docs instead
- one mcp server, the hosted one over https, with no headers and no api key
- the skills only use the hosted tools: no api keys, no headers or cookies, no proxy tiers, no
  advice on getting past a site that turns a request away, and no claim about where data is
  processed

## crawlbrulee ecosystem

This repository is one component of the broader crawlbrulee ecosystem of related projects.
The authoritative `crawlbrulee-ecosystem` skill — the full map of related projects,
shared-code locations, and the cross-project conventions — lives one level up, in the
maintainer's umbrella checkout:

    ../.agents/skills/crawlbrulee-ecosystem/SKILL.md

Read it from there when you need the bigger picture. It may be absent if this repository
was cloned on its own.

## before a commit or release

this repository is public, and it has its own maintainer skill. reading that skill is part of
the pre-commit checks, and of every release. find it through the umbrella `crawlbrulee-ecosystem`
skill (path above), which names the skill for each repository, then check the change against it.
it may be absent if this repository was cloned on its own.
