---
title: "I ran my dbt importer on five real projects"
subtitle: "It worked on my examples. Here's what broke on other people's code, and the rule I took from it."
date: 2026-12-20
draft: false
tags: ["dbt", "semantic-layer", "testing"]
---

ostrict, the semantic layer I maintain, can draft its definitions from a dbt project. You point
`ostrict scaffold --from-dbt` at your project, and it reads your models, your column docs and your
tests, and writes a first draft: which tables there are, how they join, what each column is. You then
add the rules only your business can decide, like what counts as revenue.

The feature had tests, and the tests passed. But they ran on examples I wrote myself, and a dbt
project I write myself looks the way I expect a dbt project to look. So I took five public projects I
had nothing to do with, built each one, drafted a view from it, and ran every metric in the draft
against the built data.

It found more than I'd like to admit.

## The setup

All five projects are Apache 2.0 and built on DuckDB with `dbt-duckdb`, from their own sample data:

| Project | Models |
|---|---|
| dbt Labs' `jaffle_shop_duckdb` | 5 |
| Fivetran's Stripe package | 65 |
| Fivetran's Shopify package | 240 |
| Fivetran's HubSpot package | 176 |
| Fivetran's GitHub package | 47 |

For each one, a script picks a few marts, drafts a view, runs the linter, checks that every drafted
column exists in the built tables, then compiles and runs every metric. The script is in the repo
(`scripts/dbt_corpus.py`) and pins each project to a commit, so anyone can run it again.

A sixth project, Tuva, never got that far: its packages have file names longer than Windows allows by
default. That's a limit of my machine, not of the project.

## The first surprise: the docs and the tables disagree

The smallest project found the first problem. Its yml documents a column called `total_order_amount`
on `customers`. The model doesn't build that column any more; it builds `customer_lifetime_value`.
The scaffold trusted the yml, so the draft offered agents a column that didn't exist. It passed the
linter and failed the moment anyone asked for it.

This isn't a sloppy project. It's normal. Docs drift. The maintained Fivetran packages had the same
kind of drift: a documented `media_id` on Shopify order lines and `merged_deal_ids` on HubSpot deals,
neither of which the built models have.

The fix was to trust the database over the docs. `dbt docs generate` writes `catalog.json`, which
lists the columns each model really has. The scaffold now drafts from that list and tells you where
your yml disagrees, so you can fix it in dbt.

## The bad one: a wrong key that passed every check

The four Fivetran packages are where it got serious.

A semantic layer has to know each table's primary key. The key decides which joins are safe and what
a count counts. The scaffold looked for it in dbt's `unique` tests, and when it found none, it fell
back to a guess. The guess was the first column in the table.

On Fivetran's models, the first column is often bookkeeping. The drafts came out keyed by
`_fivetran_synced` (a sync timestamp), `is_deleted` (a boolean) and `source_relation` (which
connector a row came from). Any join built on those keys would have been wrong.

The packages do declare their keys, just not the way I expected. They use a test from `dbt_utils`
that says a *combination* of columns is unique: `source_relation` plus `customer_id`, for example.
The scaffold now reads that test, and dbt's `primary_key` constraints as well.

Then I looked at my own examples and found the same bug there. One test table holds order lines:
several rows per order, no key column of its own. The scaffold had quietly keyed it by `order_id`.
The draft passed the linter, and my test asserted that it did.

So the guess is gone. If a table has no key metadata and no column named like its key (`customer_id`
on a customers table, or plain `id`), the draft leaves the key empty and says so. The linter then
refuses the view until you set one. That's more work for you, but it's honest. A missing key gets
caught right away. A wrong key passes every check and gives you wrong numbers later.

## No relationships, so nothing joined

None of the four packages declare `relationships` tests, the dbt tests that say "this column points at
that table". Without them the scaffold made no joins, every table stood alone, and ostrict refused
every metric. That's the correct behavior for a view whose tables don't connect, but it's not
useful.

I still didn't want the scaffold to join tables on its own. A join is a claim about the business:
*each order belongs to one customer*. So the draft now *suggests* joins in its header, for you to check
and paste. A suggestion has to use the parent's whole key, composite keys included. The run also
caught the scaffold suggesting a join from `order_id` to a table keyed by a hashed surrogate key, a
join that would have matched nothing: that key is a hash of `source_relation` and `order_id`, not the
order number. Suggestions like that are now skipped.

## Smaller things the run turned up

- **A date that disappeared.** GitHub's daily metrics table is keyed by source, repository and day.
  The scaffold treated every key column as plumbing and dropped the day, so the table had no date to
  group by. Only the ID-like parts of a key are plumbing now.
- **Sums that mean nothing.** Drafts included `SUM(order_number)`, `SUM(issue_number)` and
  `SUM(avg_order_value)`. Each one runs and returns a confident number. They're gone too.
- **An email that slipped through.** The default deny-list blocked `customer_email` but not a column
  called just `email`. Now it blocks both.

## After the fixes

I picked marts that actually join, then pasted the one join each draft suggested:

| Project | Lint errors as drafted | Lint errors after pasting the suggested join | Metrics that run |
|---|---|---|---|
| Stripe | 3 | 0 | 16 of 16 |
| Shopify | 3 | 0 | 36 of 36 |
| GitHub | 3 | 0 | 12 of 12 |

The HubSpot deals table and the jaffle shop came out clean without any pasting. No drafted column is
missing from the built tables.

"Runs" means each metric compiled and returned rows. It doesn't mean the numbers are the ones your
business wants. A drafted metric is `SUM(total_price)`, not "revenue", and deciding what revenue
means is still your job.

## What I took from it

**Test on code you didn't write.** My examples were shaped by what I expected a dbt project to look
like, so they couldn't find the gaps in those expectations. Five public projects found bugs my tests
had passed straight over.

**A draft that passes the checks while being wrong is the worst result.** Each serious bug here had
the same shape: the output looked fine, the linter agreed, and it was wrong. The fixes go the same
way. If the tool doesn't know, the draft says so and the checks fail, so you have to decide.

**Suggest, don't decide.** A tool can read keys, types and docs. It can't know that an order belongs
to one customer, or that returns don't count as revenue. Those are the parts a person has to sign
off on.

The fixes are in ostrict 0.8.3. If you have a dbt project, the
[walkthrough](https://github.com/noscn/ostrict/blob/main/docs/FROM_DBT.md) goes from `dbt build` to
an agent answering questions. If the scaffold gets your project wrong,
[tell me](https://github.com/noscn/ostrict/issues). That's how this round of bugs got found.
