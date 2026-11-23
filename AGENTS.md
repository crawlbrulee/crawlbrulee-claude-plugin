# Agent context

This file is auto-loaded by coding agents (Claude Code, Codex, Gemini CLI, and others).

## what this repo is

The crawlbrulee plugin for Claude Code and Cowork, as listed in Anthropic's plugin
directory. It connects to the hosted crawlbrulee mcp server (browser sign-in) and carries the
crawlbrulee agent skills. The skill text comes from `crawlbrulee-skills`, kept here by hand,
with one difference: there are no `npx` or other download-and-run commands; each one points
to the install steps in the docs instead. Start with `README.md`.

Rules for every change here:

- no symbolic links in git: the directory refuses a plugin that has one. `CLAUDE.md` is a
  regular file that imports this one (`@AGENTS.md`), not a link
- no `npx`, `curl … | sh` or other download-and-run commands, not even in documentation
- one mcp server, the hosted one over https, with no headers and no api key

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
