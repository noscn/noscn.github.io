---
title: "\"Revenue in March\" is a decision, not a query"
subtitle: "Why I think AI agents should call your metric definitions instead of guessing them"
description: "Four revenue traps in a made-up shop, and why metric definitions belong in a tool that agents call."
date: 2026-12-18
draft: false
tags: ["semantic-layer", "ai", "sql"]
featured: true
---

Ask an AI agent hooked up to your database for "revenue in March by market" and you'll get
something that looks great: a tidy table, a confident paragraph, a query that runs. It might also
be wrong, and nothing in the schema will warn you.

The model isn't really the problem. "Revenue in March" just isn't a fact sitting in a table. It's
a pile of decisions somebody at your company made, probably years ago, and probably wrote down in
a Google Sheet somewhere, if anywhere. Is revenue booked when the order is placed, or when it's
invoiced? If a March invoice gets refunded in April, which month takes the hit? Do you convert
euros at today's rate, or at the rate on the day the money moved? Do the orders your QA team
places count?

You can defend either answer to every one of those. A smarter model will guess better, but it's
still guessing, and if you ask again tomorrow you may get a different guess.

## A made-up shop with four traps in it

I wanted to see how far apart the numbers actually drift, so I built a small demo. It's a fake
online shop: three markets, three currencies, 2,000 customers (46 of them internal), 14,433 orders
and 1,122 refunds over 2026. Next to the data sits a "trusted report", the version finance would
sign off on: 12 months by 3 markets, so 36 cells per column.

Then I wrote four first-draft queries, the kind anyone reading the schema cold might write. Each
one falls into exactly one trap:

| Column | First draft | What the report does |
|---|---|---|
| gross revenue | books revenue on the order date | books it on the invoice date |
| refunds | converts at the latest exchange rate | converts at the rate on the day the refund was paid |
| net revenue | takes each refund off the month of its invoice | takes it off the month it was paid |
| invoiced orders | counts every customer | leaves out staff and QA accounts |

![ostrict demo output](https://raw.githubusercontent.com/noscn/ostrict/main/docs/demo.gif)

Three of the four columns match the report in 0 of 36 cells. Refunds get 12 of 36 right, and only
because US dollars need no conversion. The yearly totals are off by 0.7 to 6.1 percent. That's
small enough to look fine in a summary, and it's wrong in nearly every month.

I should be upfront about what this does and doesn't show. I wrote those first drafts myself to
illustrate the traps. They aren't output from any AI model, and I wrote the report's rules at the
same time as the data. So this isn't a benchmark. What it shows is narrower, and to me more
uncomfortable: every one of those queries is valid SQL that a careful person could write from the
schema, and none of them is what the business means.

## Let the agent call, not decide

Agents are good at the open-ended parts of analysis: making sense of a vague question, working out
what to look up, noticing that a number looks off, explaining what changed. I want them doing more
of that, not less.

What I don't want is an agent deciding, fresh on every request, what "revenue" means. That
question has one right answer per company. It has to come out the same every time, and somebody
has to be able to review it. Analytics teams already know this pattern: revenue is a measure in
Power BI or a calculated field in Tableau, written once and then reused by name in every chart.
Nobody retypes the formula for each dashboard.

So my rule of thumb is this. If something has to come out the same every time, it belongs in a
tool you can review, test and replay, and the agent calls the tool.

For metrics, that tool is a semantic layer. You write the definition once. The agent asks for
`gross_revenue` by `day__month` and `market`, and the SQL comes from the definition, not from the
model's reading of your schema.

## Where metric definitions live today

Most companies already have their definitions written down somewhere. The trouble is where, and
who can see them.

The most common place is the BI tool: DAX measures in Power BI, calculated fields in Tableau,
LookML in Looker. They work well for dashboards, but they belong to that tool. An agent that talks
to the database directly never sees them. It reads the raw tables and starts from zero, which is
exactly how the four first drafts above came about. And when a company has two BI tools, or a
few analysts each with their own report, the same metric tends to get defined more than once, a
little differently each time.

The second place is the data platform. Snowflake has semantic views and Databricks has metric
views, so the definitions sit next to the data and the platform's own agents can use them. That
works well, as long as all your data is on that platform.

The third is a dedicated semantic layer: the dbt Semantic Layer (built on MetricFlow) or Cube.
Definitions are code, reviewed in Git, and served to BI tools and, more and more, to agents. This
is the most complete answer, and it usually comes with a dbt project or a server to run.

Meanwhile a lot of agent setups skip all three. They hand the model a database connection and a
schema description, and let it write SQL. That's quick to set up, and it brings back every
question the company had already answered once.

## What that looks like in ostrict

ostrict is the open-source semantic layer I've been building around this idea. It takes the third
route, kept small. The definitions live in a file in your Git repository rather than inside a BI
tool or one platform. CI checks that file the way it checks code. The agent never touches the
tables directly: it sends a request, and ostrict turns it into SQL from the definitions.

![How ostrict works: an agent sends a request over MCP, the compiler builds SQL from a semantic view checked in CI, and the database runs it read-only](/images/ostrict-how-it-works.svg)

A metric is a few lines of YAML, or `CREATE SEMANTIC VIEW` DDL if you prefer SQL. In the demo, the
revenue rules live in the table the metric is defined on:

```yaml
tables:
  invoices:
    source: >-
      SELECT o.order_id, o.market, o.invoiced_on,
             CAST(CAST(FLOOR(o.amount_cents * fx.usd_rate_e4 / 10000.0) AS DECIMAL(18, 0))
                  * CAST(0.01 AS DECIMAL(4, 2)) AS DECIMAL(18, 2)) AS amount_usd
      FROM shop.orders o
      JOIN shop.customers c ON c.customer_id = o.customer_id
      JOIN shop.fx_rates fx ON fx.currency = o.currency AND fx.rate_date = o.invoiced_on
      WHERE o.invoiced_on IS NOT NULL AND c.is_internal = 0
    primary_key: [order_id]

metrics:
  invoices.gross_revenue:
    expr: SUM(amount_usd)
    comment: 'Invoiced revenue in US dollars, before refunds. Population: invoiced orders of external customers.'
```

Invoice date, the exchange rate on the invoice day, no internal accounts. All three decisions sit
in one file that someone has reviewed, and the rest follows from there.

`ostrict lint` runs in CI and checks the view the way tests check code: keys, a single join path
between tables, no double counting, sensitive columns. A broken view fails the build.

The compiler turns a request into one SQL statement, and the same request always gives the same
SQL, byte for byte. You can replay an answer later and audit it.

Agents reach it over MCP. They pick metrics, dimensions and filters, and they never write SQL.
Each metric lists the dimensions it can be grouped by, so the agent doesn't have to guess there
either. If a request would double count through a fan-out join, ostrict refuses it and says how to
fix it, instead of handing back a plausible wrong number.

The same view also compiles for eleven SQL engines. Nine of them run the same check against a live
database in CI, with the same data and the same expected numbers. What revenue was in March
shouldn't depend on which database you asked.

You can run the demo in about a minute:

```bash
pip install "ostrict[duckdb]"
ostrict demo          # the table above
ostrict demo --sql    # every query, first drafts and compiled
```

`ostrict demo --out DIR` also writes out the DuckDB file, the view and an MCP config, so you can
point your own agent at the same data and ask it the same questions. I'm curious what yours comes
back with.

## What it doesn't fix

A semantic layer won't find your definitions for you. Someone still has to sit down with finance
and agree that refunds land in the month they were paid. What ostrict does is make sure that once
you've agreed, every answer uses it. The demo matches the report because I wrote the view from the
report's rules, not because the tool worked them out.

It's also not the right choice for plenty of teams. If all your data is in Snowflake or
Databricks, use their semantic and metric views, since their agents already read them. If your
metrics already live in dbt, keep them there. MetricFlow (Apache 2.0) compiles them to many
dialects, and its version 2, in alpha since December 2026, adds a SQL interface that agents and BI
tools can query. And if you need a full semantic-layer server with caching, access control and
several APIs, Cube Core is the established open-source choice.

ostrict is for the gap in between: Postgres, MySQL, SQL Server and the like, or a mix of them,
where you want definitions checked like code and don't want to deploy anything beyond a Python
package. It's young, and right now I'm its only maintainer. I'd rather you hear that from me than
find out later.

## If you want to try it on your own data

Got a metric that two dashboards can't agree on? Or an agent you'd like to give database access
without letting it make up definitions? That's the case I built this for. You run everything
yourself: `ostrict scaffold` drafts a view from your database's catalog, you write the rules, and
ostrict only ever runs read-only queries from your machine or your CI. Nothing about your data or
your schema has to reach me.

In return, I'll answer issues from real use within two working days, and anything that blocks you
gets fixed before new features. When you report a problem, rename your tables and columns to
something generic (`orders`, `amount`). The bug almost always reproduces without your real names.

The code is at [github.com/noscn/ostrict](https://github.com/noscn/ostrict). If something gets in
your way, open an issue.
