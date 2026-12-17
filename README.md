# Zyte Agent

**Zyte Agent is an AI agent from Zyte that builds, deploys, monitors and self-heals Scrapy spiders. Describe the data you need in plain words. Zyte Agent explores the website, shows you real sample rows, writes a standard Scrapy spider that uses Zyte API, runs it on Scrapy Cloud, checks every run, and sends you a tested fix to approve when the website changes.**

Use it in the [Zyte dashboard](https://app.zyte.com/) or from Claude, ChatGPT, Codex, Copilot, VS Code or any MCP client through [Zyte MCP](https://github.com/zytedata/zyte-mcp).

[Quick start](#quick-start) · [How it works](#how-it-works) · [Self-healing](#self-healing-what-it-fixes-and-what-it-doesnt) · [Pricing](#pricing) · [Example prompts](#example-prompts) · [FAQ](#faq) · [Videos](#videos) · [Docs](https://docs.zyte.com/zyte-agent/get-started.html)

**Try it free:** new Zyte accounts get $5 of trial credit for their first month, usable for Zyte Agent and Zyte API.

> **What this repository is.** Docs, example prompts and walkthroughs for Zyte Agent. Zyte Agent is a hosted service run by Zyte and is not open source. The spiders it builds for you are standard, open-source Scrapy projects that you own. For help, contact [Zyte support](https://support.zyte.com/support/tickets/new).

[![Video: Getting started with Zyte Agent (4 minutes). A product catalogue becomes a deployed Scrapy spider, then a broken price selector is caught by monitoring and fixed.](https://img.youtube.com/vi/E66tFdcae_4/maxresdefault.jpg)](https://www.youtube.com/watch?v=E66tFdcae_4)

*[Getting started with Zyte Agent](https://www.youtube.com/watch?v=E66tFdcae_4) (4 min): a coffee-equipment catalogue becomes a deployed Scrapy spider. Then the price selector breaks, monitoring catches the missing prices, and the fix is reviewed before it goes live.*

---

## Why Zyte Agent

A coding agent can write a scraper in an afternoon, but most of the cost comes after that. Websites change their layout, fields go empty, and someone has to notice, debug and redeploy. Zyte Agent builds the spider and then handles the upkeep: hosting, checks on every run, and tested fixes when the website changes.

Measured by Zyte (November 2026, [method](https://www.zyte.com/zyte-agent/)):

| What | Result |
|---|---|
| Time to a first 5-row sample | **47 seconds** median, 4.4× faster than a leading coding agent with a Zyte API key (196 s). The coding agent's samples were more accurate: 98% of values right, against 90%. Six websites, three runs each. |
| Time and model cost to build a spider for a complex shop | **8.8 minutes and $1.28** median, model cost only. Six complex e-commerce websites, three builds each. Every build scored 0.8 or above against a reference scraper. |
| Time from a monitoring alert to a tested fix | **29 minutes** median, on 22 real websites whose layout had changed. |

---

## Quick start

### Option 1: in the Zyte dashboard

1. [Sign up](https://app.zyte.com/account/signup?signup_pathway=agentic) or sign in at [app.zyte.com](https://app.zyte.com/).
2. Open the agent chat and describe the data you need:

   ```text
   Explore https://books.toscrape.com and show me a sample of book titles, prices, availability and product URLs.
   ```

3. Check the sample, rename, add or drop fields, then follow the agent's suggested next steps to build and deploy the spider.

### Option 2: from your AI assistant, through Zyte MCP

1. Add Zyte MCP. In Claude Code:

   ```shell
   claude mcp add --transport http zyte https://mcp.zyte.com/v1/mcp
   claude mcp login zyte
   ```

   Setup for claude.ai, ChatGPT, VS Code, Codex, Copilot and other clients: [zytedata/zyte-mcp](https://github.com/zytedata/zyte-mcp#set-up-your-client).

2. Ask for the data, and name Zyte Agent so your assistant uses the hosted agent rather than writing a scraper itself:

   ```text
   Use Zyte Agent to build a spider for the books on https://books.toscrape.com.
   ```

3. Your assistant starts the agent, follows its progress, and asks you before code is merged or deployed.

**Before you start:**
- Zyte Agent needs a Zyte API subscription. New accounts start on a trial with $5 of credit.
- On accounts created before 9 December 2026, an organization owner has to activate Zyte Agent in the dashboard first.
- Scheduled runs need a paid Scrapy Cloud unit ($9 per month).

---

## Which path do I need?

| You want to | Use |
|---|---|
| A recurring data feed, without building or maintaining the scraper yourself | **Zyte Agent** (this repo) |
| Monitoring and self-healing for Scrapy spiders you already have | **Zyte Agent**, [bring your own spider](#bring-your-own-scrapy-spider) |
| Your AI assistant to fetch, render or extract a page now | [Zyte MCP](https://github.com/zytedata/zyte-mcp) tools like `fetch_page` and `extract_from_http` |
| Your coding agent to write Scrapy code on your machine, following Zyte's practices | [Agentic Web Data plugin](https://docs.zyte.com/zyte-web-data/install.html) (skills) |
| To call a web scraping API from your own code | [Zyte API](https://docs.zyte.com/zyte-api/get-started.html) |

---

## How it works

```mermaid
flowchart LR
    A[Describe the data] --> B[Explore the website]
    B --> C[Sample rows to check]
    C --> D[Build a Scrapy spider]
    D --> E[Deploy to Scrapy Cloud]
    E --> F[Run on a schedule]
    F --> G[Check every run]
    G -- website changed --> H[Diagnose and write a fix]
    H --> I[Test the fix away from production]
    I --> J[You approve, or auto-merge]
    J --> E
```

1. **Explore.** Describe the data in plain words. The agent explores the website, finds the pages that hold the data and plans the build.
2. **Sample.** See real rows from the live website before anything is built. Rename a field, add one or drop one until it looks right.
3. **Build.** A coding agent writes the spider in Scrapy, in an isolated sandbox, and tests it on sample pages. You can steer it at any point.
4. **Deploy and run.** The agent deploys the spider to Scrapy Cloud. Run it once or on a schedule, with Zyte API handling bans, proxies and browser rendering.
5. **Monitor.** Every completed run is checked for missing records, changed fields and odd values.
6. **Self-heal.** When a website changes its layout, the agent diagnoses the break, writes a fix and tests it separately from the live spider. You approve it, or let verified fixes merge automatically.
7. **Change.** Ask for changes when your requirements change, for example "Add the product image URL to my spider's output."

Your data is stored in Scrapy Cloud. Download it as CSV, JSON, JSON Lines or XML from the dashboard or the API ([docs](https://docs.zyte.com/scrapy-cloud/usage/items/download.html)).

---

## What you get

- **A standard Scrapy project**, in a Zyte-managed Git repository. You can clone it to your computer with a coding assistant connected to Zyte MCP (needs Git and `shub` 2.19.0 or later), then read and change it.
- **Spiders that use Zyte API** for web access, through the `scrapy-zyte-api` add-on.
- **No AI at run time.** The spider collects the data with ordinary Scrapy code. The agent only builds and repairs it.
- **Page objects if you want them.** Ask for [scrapy-poet](https://scrapy-poet.readthedocs.io/) page objects in your prompt and the agent builds with them.

---

## Self-healing: what it fixes and what it doesn't

**Monitoring checks** ([docs](https://docs.zyte.com/zyte-agent/monitoring.html)):

| Rule type | What it checks |
|---|---|
| Item count | Did the run return at least a minimum number of items, or a count in line with previous runs? |
| Field coverage | Do fields still have values? Checked on a sample of up to 200 items. It checks that a field has a value, not that the value is correct. |
| Job completion | Did the job finish normally? |
| Errors and job stats | Error counts and other job statistics. |
| HTTP 403 responses | Is the website refusing requests? |

The agent proposes rules from the spider's previous runs. You can view and change them in plain words, for example "Change the minimum item count for my product spider to 100."

**What self-healing can fix:** supported layout and selector changes, for example when a field the spider reads moves or is renamed in the page's HTML, and cases where the spider can no longer follow pages as expected.

**What it can't fix by changing the spider:** a website that removed the data you need, blocked requests, or went offline. In those cases the agent tells you what it found and asks for your input.

**Your controls (heal policy):**

| Setting | Options |
|---|---|
| Approval | Review each verified fix, or let the agent merge verified fixes automatically. |
| Deployment | Deploy merged fixes yourself, ask the agent to deploy them, or deploy automatically after merging. |
| Verification | A full spider run, a shorter sampled run, or the default. |

You can also use monitoring without self-healing. Only the project owner can approve, reject or deploy a fix.

**Notifications:** connect through Zyte MCP and ask your assistant to send alerts to a Slack channel when a run fails or a fix needs your review.

Walkthrough with real runs: [How I build and maintain web scraping pipelines with Zyte Agent](https://www.zyte.com/blog/build-maintain-web-scraping-pipelines-zyte-agent/).

---

## Bring your own Scrapy spider

You don't have to rebuild your spiders to get monitoring and self-healing. Move the Scrapy project into a new Zyte Agent project with a Zyte-managed repository:

```text
I have a Scrapy project in /path/to/scrapy-project. Deploy my spider to a new Scrapy Cloud project and set up monitoring and self-healing.
```

Requirements ([docs](https://docs.zyte.com/zyte-agent/monitoring.html)):
- You can't turn these features on in an existing Scrapy Cloud project; the code moves to a new project.
- `scrapinghub.yml` must name a stack, and dependencies must be in a requirements file. Projects that use `Pipfile` or Poetry can't be deployed.
- To verify a fix for an empty field, each item needs its page URL in `_source` or a top-level URL field.
- Approve fixes through Zyte Agent. If you merge a fix with Git, the agent may not detect it.
- Test jobs appear in the Jobs Dashboard, so scripts that read the latest job may read a test job.

Walkthrough: [You don't have to rebuild your spiders to get self-healing](https://www.zyte.com/blog/self-healing-existing-scrapy-spiders/).

---

## Example prompts

**Explore and build**

```text
Explore https://example.com/products and show me a sample of product names, prices, availability and product URLs.
Collect product names, prices and availability from this site every morning. Show me a sample before building the scraper.
Get every quote from https://quotes.toscrape.com/js/ with the quote text, author and tags.
Build the spider with scrapy-poet page objects.
```

**Change and run**

```text
Add the product image URL to my spider's output.
Run my books spider every Monday at 09:00 UTC.
Why did the last job of my books spider fail?
```

**Monitor and heal**

```text
Set up monitoring and self-healing for my product spider. Ask me to review fixes before they are deployed.
What are the monitoring and self-healing settings for my project?
Show me the open issues for my spiders and any fixes waiting for my approval.
```

More, with the tool each one triggers: [`examples/prompts.md`](examples/prompts.md).

---

## Use cases

- **Price and stock monitoring:** product names, prices and availability from several shops, every morning.
- **Catalogue and listings data:** products, properties, jobs or events across paginated listings.
- **Content and article feeds:** every post from a blog or news site, kept current. Example: [one prompt, 523 articles, then a scheduled spider](https://www.zyte.com/blog/scraping-zyte-blog-with-zyte-agent/).
- **Clearing a backlog of scraper requests:** Scrapy Cloud teams can hand new sites to the agent instead of building each one by hand.
- **Keeping existing spiders alive:** bring your Scrapy spiders and let the agent watch and repair them.

---

## Zyte Agent vs a coding agent on its own

| | Zyte Agent | A coding agent on its own |
|---|---|---|
| A sample to check before it's built | Yes: 5 real rows in 47 seconds | Yes: 5 rows in 196 seconds |
| A working scraper for a hard website | Yes: a standard Scrapy project, tested on Scrapy Cloud | Yes: a script for you to run |
| Bans, proxies and browsers handled | Yes: Zyte API, built in | Partly: if you give it a proxy or API key |
| Safe when a website asks for your keys | Yes: never holds your real key; every request checked | Partly: holds your real key, which a website can try to trick it into sending |
| Hosted, scheduled runs | Yes: on Scrapy Cloud | No: you host and schedule it |
| Every run checked for missing or bad data | Yes: records, fields and values | No: write your own checks |
| Tested fixes when a website changes | Yes: sent to you to approve | Partly: if you notice and ask |

Source: [zyte.com/zyte-agent](https://www.zyte.com/zyte-agent/), November 2026.

---

## Pricing

Zyte Agent is priced by the AI work it does, billed through your Zyte API subscription ([docs](https://docs.zyte.com/zyte-agent/pricing.html)). Estimates, not guaranteed prices, and they don't include Zyte API requests:

| Activity | Typical | Higher cost |
|---|---|---|
| Explore a website | About $0.15 for one sample | About $0.60 for four rounds of samples and schema changes |
| Build a spider | About $0.50 for a simple website | About $1.30 for a complex website |
| Repair a spider | About $0.30 for a regular fix | About $0.90 after a website rewrite |

You also pay for:
- **Zyte API** requests made while the agent works and when the spider runs ([pricing](https://www.zyte.com/pricing/)).
- **Scrapy Cloud** hosting: Starter is free; Professional is $9 per unit per month, and scheduled runs need a paid unit.

**Free trial:** $5 of credit for the first month, for Zyte Agent and Zyte API.

**Spending limit:** Zyte Agent and Zyte API share your subscription spending limit. When you reach it, agent work other than chat and questions pauses. See your agent usage under **Agent ▸ Stats** in the dashboard.

---

## Security and privacy

- **Your Zyte API key stays out of the build.** Code is written in a fresh, isolated sandbox. A proxy supplies limited credentials, every request is checked, and an independent review blocks code that would send your key anywhere but Zyte.
- **No training on your code or data.** Your spiders, data and fixes are not used to train models and are not shared with other customers.
- **Third-party models.** Prompts and page content for a task can be sent to third-party AI model providers. Don't put API keys or passwords in prompts.
- **Public websites only.** Zyte Agent can't log in to websites.

---

## Limits

- Builds Scrapy spiders only (Python).
- Monitoring and self-healing need the spider to run on Scrapy Cloud.
- Publicly accessible websites only; no logins.
- Monitoring checks that fields have values, not that the values are correct. Keep reviewing your data.
- Bring-your-own projects can't use `Pipfile` or Poetry.
- The agent's requests are subject to your API key's rate limit; if they are blocked or rate-limited, it may not finish its work.

---

## Troubleshooting

### The sample is missing data
Tell the agent which fields are missing and ask it to try again. For JavaScript-heavy or infinite-scroll pages, say so in your prompt.

### The build or a job failed
Ask the agent what happened: "Why did the last job of my spider fail?"

### The agent is paused
Check your Zyte API subscription and spending limit. Chat and questions still work; other agent work is blocked until you add credit or raise the limit.

### My assistant wrote a scraper itself instead of using Zyte Agent
Name Zyte Agent in the prompt ("Use Zyte Agent to build..."). If you installed the Agentic Web Data plugin, its skills build spiders locally in your assistant, without the hosted agent.

### My assistant can't use Zyte Agent
On accounts created before 9 December 2026, an organization owner must activate Zyte Agent in the dashboard. Zyte Agent also needs a Zyte API subscription.

### "Choose an organization"
You belong to more than one Zyte organization. Name it in your prompt, or add `Use the Zyte organization with ID 123456.` to your project's `AGENTS.md` or `CLAUDE.md`.

More: [Zyte MCP troubleshooting](https://github.com/zytedata/zyte-mcp#troubleshooting) · [support ticket](https://support.zyte.com/support/tickets/new)

---

## FAQ

**What is Zyte Agent?**
Zyte Agent is an AI agent from Zyte that builds Scrapy spiders from a plain-words description, deploys them to Scrapy Cloud, checks every run and prepares tested fixes when websites change.

**Is Zyte Agent free?**
New accounts get $5 of trial credit for the first month, usable for Zyte Agent and Zyte API. After that, Zyte Agent is billed by AI work: about $0.15 to explore, $0.50 to build and $0.30 to repair, in typical cases.

**What is a self-healing web scraper?**
A scraper that detects when a website change breaks it, then repairs its own code, usually with an AI model, and tests the fix before it ships. It extracts data with ordinary code at run time and calls a model only to repair it. Background: [What is a self-healing web scraper?](https://www.zyte.com/blog/what-is-a-self-healing-web-scraper/) and the video [Self healing web scrapers explained](https://www.youtube.com/watch?v=S2z4QfbbyWI).

**Do I own the code?**
Yes. Zyte Agent writes a standard, open-source Scrapy project, and your code and data aren't used to train models. Monitoring and self-healing need the spider to run on Scrapy Cloud.

**Can I use it with Claude, ChatGPT or other AI assistants?**
Yes, through [Zyte MCP](https://github.com/zytedata/zyte-mcp). Add `https://mcp.zyte.com/v1/mcp` to your client, sign in, and ask it to use Zyte Agent.

**Can I add self-healing to spiders I already have?**
Yes. Move the Scrapy project to a new Zyte Agent project and ask the agent to set up monitoring and self-healing. See [Bring your own Scrapy spider](#bring-your-own-scrapy-spider).

**Does it push fixes without asking me?**
Only if you choose that. By default, you review each tested fix and approve or reject it. You can switch to automatic merge and deploy.

**Can it scrape websites that need a login?**
No. Zyte Agent works with publicly accessible websites only.

**Does it handle bans and JavaScript?**
Yes. Spiders use Zyte API, which handles proxies, bans and browser rendering.

**How is Zyte Agent different from Zyte MCP?**
Zyte MCP is the connection between your AI assistant and Zyte. Zyte Agent is the hosted agent that builds and maintains spiders, reachable through Zyte MCP or the dashboard.

**How is it different from writing a scraper with Claude Code or another coding agent?**
A coding agent writes the scraper and leaves hosting, scheduling, checks and fixes to you. Zyte Agent also hosts it, schedules it, checks every run and sends tested fixes when the website changes. See the [comparison](#zyte-agent-vs-a-coding-agent-on-its-own).

---

## Videos

| Video | Length | What it shows |
|---|---|---|
| [Zyte Agent is here](https://www.youtube.com/watch?v=EvwJjsYK44A) | 2 min | Overview: from a description of the data to a sample, a spider you own, monitoring and self-healing |
| [Getting started with Zyte Agent](https://www.youtube.com/watch?v=E66tFdcae_4) | 4 min | Build, deploy, break and repair a spider, end to end |
| [Zyte Extract Podcast EP15: Zyte Agent is here](https://www.youtube.com/watch?v=TNluKsQLJLU) | 34 min | The Zyte team on their experience with Zyte Agent and the gaps it fills |
| [Self healing web scrapers explained](https://www.youtube.com/watch?v=S2z4QfbbyWI) | 7 min | Background: what a self-healing scraper needs (failure signals, page objects, tests) |

More on the [Zyte YouTube channel](https://www.youtube.com/@zytedata).

---

## Documentation and links

| Resource | Link |
|---|---|
| Get started | https://docs.zyte.com/zyte-agent/get-started.html ([Markdown](https://docs.zyte.com/zyte-agent/get-started.md)) |
| Monitoring and self-healing | https://docs.zyte.com/zyte-agent/monitoring.html |
| Pricing | https://docs.zyte.com/zyte-agent/pricing.html |
| Product page | https://www.zyte.com/zyte-agent/ |
| Zyte MCP | https://github.com/zytedata/zyte-mcp |
| Launch post | [Introducing Zyte Agent](https://www.zyte.com/blog/introducing-zyte-agent/) |
| Videos | [Getting started with Zyte Agent](https://www.youtube.com/watch?v=E66tFdcae_4) · [more](#videos) |
| Walkthroughs | [Build and maintain pipelines](https://www.zyte.com/blog/build-maintain-web-scraping-pipelines-zyte-agent/) · [523 articles from one prompt](https://www.zyte.com/blog/scraping-zyte-blog-with-zyte-agent/) · [Self-healing for existing spiders](https://www.zyte.com/blog/self-healing-existing-scrapy-spiders/) · [Claude widgets for spider health](https://www.zyte.com/blog/claude-widgets-zyte-agent-monitor-scrapy-spiders/) |
| For AI agents | [`llms.txt`](llms.txt), [`AGENTS.md`](AGENTS.md) |

---

## Changelog

Last updated: 17 December 2026. Full history: [CHANGELOG.md](CHANGELOG.md).

- **16 December 2026:** Bring-your-own-spider walkthrough published.
- **9 December 2026:** Zyte Agent launched, in the Zyte dashboard and through Zyte MCP.

---

## Support

- Product help: [Zyte support](https://support.zyte.com/support/tickets/new)
- Community: [Zyte forum](https://forum.zyte.com/) and [Discord](https://discord.com/invite/DwTnbrm83s)

## License

The contents of this repository (docs and examples) are released under the [Apache License 2.0](LICENSE). The Zyte Agent service is governed by [Zyte's terms](https://www.zyte.com/terms-policies/).
