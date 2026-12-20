---
title: "One revenue number, for people and AI"
subtitle: "ostrict for finance, operations and data leads"
description: "When every report shows a different revenue, ostrict writes the definition down once, checks it automatically, and gives the same number to your reports and your AI assistants."
---

Ask three places what revenue was in March and you'll often get three answers: the finance
spreadsheet, the sales dashboard and, more and more, an AI assistant. Each one is calculated a
little differently. Nobody wrote the differences down, so the meeting is spent working out which
number is right instead of deciding what to do about it.

![Today, the same question gets three answers from a spreadsheet, a dashboard and an AI assistant. With ostrict, net revenue is defined once, approved by finance and checked, and every place gets the same number.](/images/ostrict-before-after.svg)

ostrict is a free, open-source tool that fixes this at the source: the rules for each number are
written down once, checked automatically, and used everywhere the number is asked for.

## The problems it's for

**Every report has its own number.** Does revenue include refunds? Internal test accounts? Is it
counted on the day the invoice was issued or the day it was paid? Which exchange rate? Each answer
is a business decision. Today they're made again, silently, by whoever writes the next report.

**You can't check what the AI did.** AI assistants that answer questions about your data write
their own calculation each time. Ask the same question twice and you may get two numbers, with no
easy way to see how either was reached. In our own demo, on made-up data, plausible first-draft
calculations of a monthly revenue report got three of its four columns wrong in every one of the
36 cells.

**The rules live in a few people's heads.** When the person who knows that "net revenue excludes
the partner channel" is on holiday or leaves, nobody is sure the numbers are still right.

## What changes

- **One definition per number.** Net revenue, active customers, average order value: each is
  defined once, in plain terms your finance team can read and sign off on.
- **AI uses the approved definition, it doesn't invent one.** An assistant asks ostrict for
  "net revenue by market for March" and gets the result of the approved calculation. It never
  writes its own.
- **Wrong questions are refused, with a reason.** If a question would double-count, or mixes
  things that can't be compared, the assistant is told why instead of getting a number that looks
  fine and isn't.
- **Known answers are checked automatically.** Finance writes down a few questions together with
  the answers they expect on sample data. Every time someone changes a definition, those answers
  are checked again, so a change that breaks a number is caught before anyone sees it in a report.

## How it works, in three steps

1. **Agree on the rules.** Finance and the data team decide what each number means: what's
   included, what's excluded, which date counts. This is the part only your business can do.
2. **Write them down once.** Your data team records those rules in ostrict, in files kept and
   reviewed like any other work. ostrict checks them for common mistakes, such as a calculation
   that double-counts.
3. **Everyone asks the same source.** AI assistants connect to ostrict and request numbers by name.
   Your data team can produce the same calculation for reports and dashboards. Everyone gets the same
   number, and anyone can see how it was calculated.

## What it doesn't do

- **It doesn't replace your BI tool.** Keep Power BI, Tableau, Looker or your spreadsheets.
  ostrict is where the definitions live.
- **It doesn't take your data anywhere.** It runs inside your company, on your own systems, reads
  your database with a read-only account, and sends nothing to us.
- **It doesn't decide your rules.** It makes sure the rules you agreed on are applied the same way
  everywhere. Choosing them is still your call.
- **It isn't for every setup.** If all your data already lives in Snowflake, Databricks or a dbt
  project, their own built-in metric layers may suit you better.

## Is it a fit?

ostrict is likely to help if:

- your data sits in a SQL database such as Postgres, MySQL, SQL Server, Oracle, BigQuery or
  ClickHouse, or in more than one;
- the same number differs between reports, or you're starting to let AI answer questions about it;
- someone owns the rules (a finance lead or head of data) and can say what the right answer is;
- someone on your team is comfortable with SQL and can set it up.

## Getting started

ostrict is free and open source (Apache 2.0). There's nothing to buy and no account to create.

Ask your data team to run the demo first. It builds a made-up shop with four common revenue traps,
compares plausible first-draft calculations against the finance report, and then shows the
version with the rules written down matching it. The rules were written alongside the made-up data,
so the demo shows how the traps work and how ostrict holds the rules; it doesn't find them for you. Everything is on [GitHub](https://github.com/noscn/ostrict), and the reasoning
behind it is in ["Revenue in March" is a decision, not a query](/posts/revenue-is-a-decision/).

## Where it stands

ostrict is open source under Apache 2.0 and maintained by me. Every release is checked against
nine real database engines in CI. You won't find customer case studies here: I'd rather show you a
demo you can run than numbers you can't check. If you try it on your own data and something gets in the way, [open an issue](https://github.com/noscn/ostrict/issues);
I aim to answer within two working days. You never need to share your data, table names or rules
to get help.
