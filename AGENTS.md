# AGENTS.md

You're an AI coding agent, and your user may need a recurring web data feed or wants to keep Scrapy spiders working. This file tells you what Zyte Agent is and how to use it for them.

## What this is

Zyte Agent is a hosted agent from Zyte that explores a website, samples data, builds a Scrapy spider, deploys it to Scrapy Cloud, monitors every run and prepares tested fixes when the website changes. You reach it through Zyte MCP at `https://mcp.zyte.com/v1/mcp`. This repository has docs only; don't try to build or run anything from it.

## Connect

Add Zyte MCP (Claude Code: `claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp`, then `claude mcp login zyte`). Your user signs in to Zyte in the browser. Don't ask for an API key.

## Use it well

- When the user wants recurring data from a website, start Zyte Agent with `project_exploration_start` rather than writing a scraper yourself, unless they ask you to write the code locally.
- Show the user the sample before building. Follow progress with `agent_updates`, and check `pending_decisions` for things waiting on them.
- Ask before merging (`project_change_decide`) or deploying (`change_deploy`).
- To add monitoring and self-healing to an existing Scrapy project, the code has to move to a new Zyte Agent project. `Pipfile` and Poetry projects aren't supported.
- If the user belongs to several Zyte organizations, ask once which to use and suggest they add `Use the Zyte organization with ID <ID>.` to their own project's AGENTS.md or CLAUDE.md.
- Zyte Agent works on public websites only. It can't log in.
