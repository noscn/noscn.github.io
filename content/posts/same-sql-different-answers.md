---
title: "Same SQL, different answers"
subtitle: "What four rows of data taught me about running one query on six SQL engines"
date: 2026-12-19
draft: false
tags: ["sql", "sqlglot", "testing"]
---

Here's a question that sounds too simple to get wrong: *what was revenue per week?*

I asked it, along with two other simple questions, of four rows of data on six SQL engines. Two
engines quietly moved revenue into a different week. One put an order in a group that a `NULL` check
can't find. Three refused to run at least one of the queries. Nothing crashed in a way that would
page anyone, and the wrong answers came back looking completely normal.

This post is about why that happens, and the small test I now run so it doesn't happen to me again.

## Four rows

This is the whole dataset. Four orders, two customers, one of the orders pointing at a customer that
doesn't exist:

| order | customer | ordered_at | amount |
|---|---|---|---|
| 1 | 1 | 2024-01-06 (Sat) | 10 |
| 2 | 1 | 2024-01-07 (Sun) | 20 |
| 3 | 2 | 2024-01-08 (Mon) | 30 |
| 4 | 99 (no such customer) | 2024-01-08 (Mon) | 40 |

The dates are picked on purpose. A Saturday, a Sunday and a Monday sit right on the edge of a week,
so any disagreement about where a week starts shows up immediately. Order 4 is there to see what
each engine does with a join that finds nothing.

I first ran into this while trying the alpha of a semantic-layer compiler that's built on
[sqlglot](https://github.com/tobymao/sqlglot), the library a lot of Python tools use to move SQL
between dialects. The SQL in this post is what sqlglot itself writes, so you can reproduce it with
one `sqlglot.transpile` call. I ran it on real engines in Docker: Trino, DuckDB, ClickHouse 24.8,
MySQL 8.4, SQL Server 2019 and 2022, and Oracle 23ai.

## Where does a week start?

The query, written for Trino:

```sql
SELECT DATE_TRUNC('week', ordered_at) AS week, SUM(amount)
FROM orders
GROUP BY 1
```

On Trino, DuckDB and ClickHouse, weeks start on Monday, the ISO way. Saturday and Sunday fall in
the week of 1 January, Monday starts a new one:

| week | revenue |
|---|---|
| 2024-01-01 | 30 |
| 2024-01-08 | 70 |

Here's what the translated query did elsewhere:

| Engine | What sqlglot wrote | What came back |
|---|---|---|
| MySQL 8.4 | `DATE_ADD('0000-01-01 00:00:00', INTERVAL (TIMESTAMPDIFF(WEEK, '0000-01-01 00:00:00', ordered_at)) WEEK)` | weeks start on **Sunday**: 2023-12-31 → 10, 2024-01-07 → 90 |
| SQL Server 2022 | `DATETRUNC(WEEK, ordered_at)` | follows `@@DATEFIRST`, which is 7 (Sunday) by default: 10 and 90 |
| SQL Server 2019 | `DATETRUNC(WEEK, ordered_at)` | error: `DATETRUNC` only exists from SQL Server 2022 |
| Oracle 23ai | `TIMESTAMP_TRUNC(ordered_at, WEEK)` | error: ORA-00904, Oracle has no such function |

The two errors are the good outcome. You find out straight away.

The MySQL and SQL Server results are the dangerous ones. Same total, both rows look plausible, and
the Sunday order has quietly moved from one week to the other. If you compared this to a dashboard
built on Trino you'd see a 20 move between weeks and probably blame late-arriving data.

Neither translation is a bug in the usual sense. MySQL has no `DATE_TRUNC`, so sqlglot builds one
from week arithmetic counted from year zero, which MySQL treats as a Sunday. SQL Server's
`DATETRUNC` does exactly what its documentation says, and the documentation says it depends on a
session setting. The SQL is valid on both sides. The *meaning* changed in between.

## A date that's a string

The second query, written for BigQuery, filters on a date written as a string. BigQuery, DuckDB
and ClickHouse are all happy with it:

```sql
SELECT SUM(amount) FROM orders WHERE ordered_at >= '2024-01-07'
```

The right answer is 90. Two engines disagreed with the idea of the query entirely:

- **Trino:** `Cannot apply operator: date <= varchar(10)`. Trino won't compare a date with a string.
- **Oracle:** ORA-01861, *literal does not match format string*. Oracle reads the string using the
  session's `NLS_DATE_FORMAT`, which is `DD-MON-RR` by default, so `2024-01-07` isn't a date to it.

When sqlglot knows the column's type, its optimizer fixes the Trino case by adding
`CAST('2024-01-07' AS DATE)`. On Oracle that cast still goes through `NLS_DATE_FORMAT` and still
fails. The standard `DATE '2024-01-07'` literal, or `TO_DATE('2024-01-07', 'YYYY-MM-DD')`, works on
Oracle regardless of settings.

There's history here. The same thing was [reported in 2023](https://github.com/tobymao/sqlglot/issues/1409)
and fixed for SQL read *as* Oracle. A date literal arriving from any other dialect still becomes a
cast. I've opened that as [tobymao/sqlglot#9677](https://github.com/tobymao/sqlglot/issues/9677),
and the `TIMESTAMP_TRUNC` one as [tobymao/sqlglot#9676](https://github.com/tobymao/sqlglot/issues/9676).
Both were closed as low priority for the core team, so for now anyone generating Oracle SQL from
another dialect has to handle these two cases themselves.

## A join that finds nothing

The last query groups revenue by customer segment:

```sql
SELECT c.segment, SUM(o.amount)
FROM orders o LEFT JOIN customers c ON o.customer_id = c.customer_id
GROUP BY 1
```

Order 4 has no customer, so most engines put its 40 in a group whose segment is `NULL`.

ClickHouse puts it in a group whose segment is `''`, an empty string. By default (`join_use_nulls = 0`)
ClickHouse fills the missing side of an outer join with the column type's default value rather than
`NULL`. So `WHERE segment IS NULL` finds nothing, and a report that labels unknown segments as
"Unknown" won't label this one. Nothing failed. Nothing was translated wrong either; sqlglot passes
the join through unchanged, as it should. It's a server setting, and it changes the answer.

## What I take from this

**Translating SQL keeps the syntax, not always the meaning.** sqlglot is very good at what it does,
and I'd still use it for this. But week start, what an outer join fills in, and how a string turns
into a date are partly *conventions* of each engine or each session. A translator can't always know
which convention you meant, and in my query I never said.

**So say it.** If your weeks start on Monday, write the expression that makes them start on Monday
on each engine, rather than handing a generic `DATE_TRUNC('week', …)` to a translator and hoping.
On Oracle that's `TRUNC(x, 'IW')`. On SQL Server, something that doesn't depend on `DATEFIRST`. Set
`join_use_nulls = 1` on ClickHouse if you expect `NULL`s. Type your date literals.

**And test answers, not queries.** Everything above parses. Most of it runs. A test that checks the
SQL compiles would pass every case that returned a wrong number. What caught them was four rows of
data with the answer written down next to them: week of 1 January is 30, week of 8 January is 70,
the unknown segment is `NULL`. It takes a few minutes to set up and runs in seconds.

## I got this wrong too

I maintain [ostrict](https://github.com/noscn/ostrict), a semantic layer that compiles metric
definitions to native SQL for 11 engines, and this isn't me pointing at someone else's code. Until version
0.8.0, ostrict's week grain on BigQuery used `DATE_TRUNC(…, WEEK)`, which starts weeks on Sunday,
while every other engine I supported started them on Monday. Nobody noticed, me included, because
nothing ever compared the two.

What fixed it was the same idea as above, made bigger: a demo shop with known answers, loaded into
every engine in CI, with all 144 cells of its report checked against values computed in Python. It
now runs on nine engines on every change. It found the BigQuery week, the ClickHouse join, and a
ClickHouse quirk where a subquery's `o.market` column keeps the name `"o.market"`.

If you move SQL between engines, whether by hand, through a translator, or with a tool that does it
for you, I'd write the four rows first. Pick the edge cases you care about, write down what the answer
should be, and run it everywhere you ship. You'll be surprised which ones come back wrong, and
relieved that it was a test that told you.
