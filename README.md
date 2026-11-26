# Amazon Ads AI Agent Platform

**An AI agent platform that lets an advertising team analyse and manage Amazon Ads accounts in plain English.**

> "Where am I wasting spend this week?"
> "Which search terms should become keywords?"
> "Pause the keywords that haven't converted in 30 days."

> **Showcase repository.** I designed and built this platform as a data engineer at an Amazon ads agency. The source code and design belong to my employer, so this repository gives a high-level overview only: no code, credentials, client data or implementation details. A walkthrough is available in interviews on request.

---

## At a glance

| | |
|---|---|
| **What it is** | An MCP (Model Context Protocol) platform used by an in-house team of analysts |
| **Scale** | 100+ seller accounts across 8 marketplaces |
| **AI clients** | Works with mainstream AI assistants through MCP |
| **Capabilities** | 60+ tools covering analytics, optimisation, diagnostics, campaign management and team workflows |
| **Data** | A cloud data lake on AWS, kept fresh by scheduled pipelines |
| **Stack** | Python, FastAPI, MCP, AWS (S3, Athena, EC2), Amazon Ads API, Selling Partner API |

---

## How it works

```mermaid
flowchart LR
    U([Analyst]) --> AI[AI assistant]
    AI -- MCP --> P["Agent platform<br/>(tools)"]
    P -- read --> D[("Cloud data lake")]
    P -- changes --> A["Amazon Ads"]
    PIPE["Scheduled data pipelines"] --> D
```

1. An analyst asks a question in their AI assistant.
2. The assistant calls the platform's tools.
3. Answers come from a data lake of advertising, sales and inventory data.
4. If the analyst wants to change something (a bid, a budget, a keyword's status), the platform can make the change on Amazon after the analyst agrees.

**MCP server or AI agent?** The platform supplies the tools and the data; the AI assistant supplies the reasoning. Together they behave as an agent that can investigate a problem across several steps and propose a fix.

---

## What analysts can do

| Area | Examples |
|---|---|
| **Performance analytics** | Campaign, keyword, search-term, product and placement performance for any date range |
| **Optimisation insights** | Wasted-spend detection, search-term opportunities, bid and budget suggestions |
| **Diagnostics** | Explaining *why* performance changed between two periods |
| **Real-time monitoring** | Intraday spend, traffic and budget usage |
| **Sales & inventory** | Total and organic sales, TACOS, stock levels |
| **Listing quality** | Spotting weak product listings |
| **Campaign management** | Creating campaigns and changing bids, budgets and statuses |
| **Team workflows** | Shared playbooks, support requests, daily team reports |

---

## Data foundation

The agent answers from a cloud data lake that scheduled pipelines keep up to date with advertising, sales and inventory data for every account. The pipelines handle the realities of Amazon data, such as reports that arrive asynchronously and sales that keep being attributed to ads for days after a click, so the numbers the agent reports are accurate and settled.

---

## My role

- Designed the overall architecture: data lake and agent platform
- Built the tool layer the AI uses
- Built and ran the data pipelines that feed the platform
- Deployed and operated it for the team

---

## Impact

- Analysts get answers in plain English instead of writing SQL or pulling reports by hand.
- Multi-step analysis that used to take an analyst a long time runs in a single conversation.
- Bulk changes go out in one batch instead of many manual console edits.
- One entry point for the whole team.

---

## Related work

- [amazon-ads-reporting-pipelines](https://github.com/Jyoti-op/amazon-ads-reporting-pipelines): the daily, weekly and MIS client reporting pipelines.
- [amazon-ads-elt-platform](https://github.com/Jyoti-op/amazon-ads-elt-platform): a modern ELT rebuild with dbt, Airflow and Snowflake / DuckDB.

---

## Disclaimer

High-level portfolio overview only. Built as an employee; all code, designs, client names, credentials and data remain the property of the employer and its clients and are not included. All rights reserved; see [LICENSE](LICENSE).
