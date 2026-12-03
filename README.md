# One developer, one AI, three months: specifications and a monolith vs. the "modern" default

*An experiment run from late August to early December 2026, and three analyses of what it shows.*

---

## What the experiment was

Most companies today build software the same way: a cross-functional Scrum team, a backlog of short tickets, two-week sprints with the full set of ceremonies, a microservice architecture, a JavaScript single-page front end, and a stack of rented third-party services for everything from queues to e-mail to PDF generation. It is treated as the only professional way to work.

This experiment did the opposite, on purpose, to see what happens:

- **Specifications first (Waterfall-style).** Before any code was written, the product was written down: a product requirements document, a 12-week roadmap, the data model, the service contracts, page-by-page specifications, a UI design system, and detailed engine specifications (a 55-page tarot spread specification, a 36-page numerology specification, a 46-page I Ching specification).
- **One modular monolith.** A single ASP.NET Core / Blazor Server application on PostgreSQL. It has one deployable unit and one database, and no service bus, no Kubernetes and no separate front-end framework.
- **Build it ourselves where it matters.** E-mail sending, background jobs, caching, the payment and fiscalisation flows, the astrology calculations, and even the HTML-to-PDF engine were written in-house instead of being rented or bought.
- **One person plus AI.** One experienced developer (about 40 hours a week) working with Claude (Anthropic) as a pair programmer: one Claude Pro plan (about €20 a month) for the first two months, then one Claude Max plan (€80) for the last weeks. There was no Scrum Master, no Product Owner, no separate QA, DevOps or front-end team, and no daily stand-up.

Delivery was **not** one big bang. The specification was fixed up front; the code then went in in small, reviewed steps, about 600 of them. Every change was first proposed in writing, then approved, built, tested and delivered. So this is "Waterfall" in the sense that matters: **the thinking happened before the typing, and it was written down.**

## What came out of it

**Universal Divination** (<https://www.universaldivination.com>). It went live in production on **1 December 2026**.

- **What it is.** A complete commercial web product: astrology, numerology, tarot and I Ching readings, a personal journal, a Premium subscription, and 15 personalised PDF reports for sale.
- **Payments.** Stripe subscriptions and one-off purchases, with monthly ↔ yearly plan switching.
- **Croatian legal and tax requirements, built in:**
  - fiscalisation of every sale through Solo;
  - EU consumer-law withdrawal rights with pro-rata refunds;
  - GDPR consent records and erasure;
  - legally versioned Terms;
  - a price list with base prices;
  - a VAT threshold monitor.
- **Content.** About 1,100 search-engine pages, with canonical tags, link previews, IndexNow and Search Console.
- **Running it.** Three deployment pipelines: development, a staging gate, and production with an approval step. Owner alerts, and backups with a documented restore procedure.
- **Size:**
  - about 90,000 lines of production code and 72,000 lines of tests;
  - 57 versioned database scripts;
  - 90 design and decision documents.
- **4,015 automated tests** (2,963 unit, 122 component, 930 integration against real PostgreSQL), run in two locales before every delivery.

**A custom, in-house HTML-to-PDF converter**, built in the same three months by the same person.

- **What it is.** A complete HTML/CSS → PDF engine in .NET 10. It does its own layout (block, flex, grid, tables) and has its own OpenType font reader with subsetting and kerning.
- **Text handling.** Unicode line breaking (UAX #14), bidirectional text (UAX #9) and logical PDF text.
- **Size.** About 80,000 lines of C# with about 1,100 tests and 13 architecture decision records.
- **Status.** It already renders every Universal Divination PDF report in production. Its commercial v1 scope is closed, and it is in final qualification before it is sold on its own. It is the in-house replacement for a PDF component that would otherwise have been bought.

**What it cost so far:**

| | |
|---|---|
| Labour | one developer, about 560 hours (14 weeks × 40 h) |
| AI | about €125 in total |
| Cloud | a few hundred euros (development about €35 a month; production budgeted at up to €200 a month) |

## The three analyses

Each compares the approach used here with the "modern default", in people, hours and money, separately for **building it** and for **running it afterwards**. Each ends with a short conclusion.

1. **[Technical: one monolith vs. microservices and rented services](01-technical-monolith-vs-microservices.md)**
   Monolith + Blazor Server + in-house components vs. microservices, React/Angular, Kafka, Redis, Kubernetes/Terraform, CircleCI, Datadog and a bought PDF converter.
2. **[Organisational: Waterfall vs. cargo-cult Agile](02-organisational-waterfall-vs-cargo-cult-agile.md)**
   What the organisation around the code costs: roles, meetings, ceremonies and their overhead.
3. **[Project leadership: detailed specifications vs. vague tickets](03-project-leadership-specifications-vs-vague-tickets.md)**
   Leading from written specifications vs. leading from half-explained tickets, and what rework, clarification and missing documentation cost.

## How to read the numbers

- **This is one project, not a controlled study.** The "our way" numbers are real. The other columns are **estimates** for a typical European team building the same scope, with every assumption stated so you can redo the sums with your own.
- **Salaries** are European gross figures anchored to published data: Germany's 2026 IT median is €66,750, with software developers at €65,250 and project managers at €74,250 (Stepstone, via heise); the median for software engineers in Croatia is €36,755 (Levels.fyi). Employer costs add about 25%. One full-time person is about 140 productive hours a month.
- **Tool and service prices** are the vendors' published list prices, read on 3 December 2026, in USD where the vendor quotes USD.
- **The AI matters.** Part of the difference here is the architecture and the process, and part is one capable person working with a capable AI. The analyses try to keep those separate rather than give all the credit to Waterfall or to the monolith.
- **Agile is not the enemy.** The target is the *cargo cult*: the ceremonies, roles and tools adopted because everyone else has them, without the problem they were meant to solve. Where the evidence favours Agile, the reports say so.

## The short version

For a product whose requirements can be known and written down, which covers most business software:

- **Writing the specification first** removes most of the cost that other methods spend on rediscovering the requirements in meetings and rework.
- **A modular monolith** removes most of the cost of running a distributed system that the business never needed.
- **A small, senior team with AI and a written spec** now does what used to take a department.

The modern default is not wrong everywhere. Very large organisations with many independent teams, products with truly unknown requirements, and systems with real scaling limits get value from it. It is wrong as a **default**, and for most companies it is a default.

---

*Built by [Petar Tomašević](https://www.linkedin.com/in/petartomasevic/), founder of Universal Divination, with Claude (Anthropic). The numbers and assumptions in these documents are open to challenge; corrections are welcome.*
