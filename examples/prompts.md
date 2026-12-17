# Example prompts for Zyte Agent

Through Zyte MCP, name Zyte Agent in the prompt so your assistant uses the hosted agent rather than writing a scraper itself. In the Zyte dashboard chat, just ask. The tool in brackets is the Zyte MCP tool your assistant usually calls.

## Explore and sample
- `Explore https://books.toscrape.com and show me a sample of book titles, prices, availability and product URLs.` (`project_exploration_start`)
- `Collect product names, prices and availability from this site every morning. Show me a sample before building the scraper.`
- `Rename "cost" to "price" and drop the rating field.` (`agent_send`)

## Build
- `Build the spider.` (`project_change_start`)
- `Build the spider with scrapy-poet page objects.`
- `Get every quote from https://quotes.toscrape.com/js/ with the quote text, author and tags.`
- `What is the agent doing right now?` (`agent_updates`)
- `Merge the change and deploy it.` (`project_change_decide`, `change_deploy`)

## Run and change
- `Run my books spider now and show me the first 10 items.` (`scrapy_cloud_run_spider`, `scrapy_cloud_get_job_items`)
- `Run my books spider every Monday at 09:00 UTC.` (`scrapy_cloud_create_periodic_job`)
- `Add the product image URL to my spider's output.` (`project_change_start`)

## Monitor
- `Set up monitoring and self-healing for my product spider. Ask me to review fixes before they are deployed.` (`monitoring_setup_start`, `monitoring_heal_policy`)
- `What are the monitoring and self-healing settings for my project?` (`monitoring_rules_view`, `project_healing`)
- `Change the minimum item count for my product spider to 100.` (`monitoring_rule_change`)
- `How healthy are my spiders? Why did the last run fail its checks?` (`spider_health`, `run_verdict`)
- `Send alerts to our Slack channel when a run fails or a fix needs review.` (`monitoring_notifications`)

## Heal
- `Show me open issues and anything waiting for my approval.` (`monitoring_alerts`, `pending_decisions`)
- `Fix the open issue on my books spider.` (`monitoring_alert_heal`)
- `Show me the proposed fix and the test run.` (`heal_view`)
- `Always treat a missing price as an error, not an empty field.` (`spider_notes`)

## Bring your own spider
- `I have a Scrapy project in /path/to/scrapy-project. Deploy my spider to a new Scrapy Cloud project and set up monitoring and self-healing.`
