# weread-annual-summary

Reusable skill for generating a private-data-safe, shareable annual WeRead reading summary. It creates a consistent set of HTML pages and rendered PNGs, including the finished-books cover wall and an optional evidence-based annual-keyword page.

## Install

Copy this directory into the global skill directory supported by your agent, e.g. `~/.agents/skills/weread-annual-summary/`, and restart/reload the agent if required.

## Use

Ask: “生成我的微信读书年度总结” (or specify a year, cover wall, report pages, or annual keywords).

The skill requires an authorized WeRead API key in the runtime environment (`WEREAD_API_KEY`). Never commit real reading records, downloaded covers, generated private reports, API keys, cookies, or account identifiers to this repository.

See `SKILL.md` for the workflow and `references/` for API/data and design/export guidance.
