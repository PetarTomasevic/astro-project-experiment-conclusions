# 1. Technical cost–benefit: one monolith vs. microservices and rented services

[← Back to the overview](README.md)

The question: what does it cost to build and run the same product, **Universal Divination**, in three ways?

| | Option | Architecture | Team | AI |
|---|---|---|---|---|
| **A** | **What we did** | Modular monolith: ASP.NET Core, Blazor Server, PostgreSQL. E-mail engine, job queues, caching, a custom HTML-to-PDF converter, payments, fiscalisation and alerts written in-house. | 1 senior developer | Claude Pro, then Claude Max for the last weeks |
| **B** | Same monolith, conventional team | Same architecture; a bought PDF converter instead of the custom one | Small classic team | Light: a coding-assistant seat each |
| **C** | The "modern default" | Microservices, React/Angular SPA, REST APIs, Kafka, Redis, Kubernetes + Terraform, CircleCI, Datadog, a transactional-mail SaaS, a bought PDF converter | Cross-functional Scrum team | Light: a coding-assistant seat each |

A vs. B shows mostly what **one senior person with AI and a written spec** changes. B vs. C shows mostly what **the architecture and the rented stack** change.

---

## 1.1 The scope being compared

The same product in all three options. What has to exist before it can go live:

- **Account and identity.** Registration, two-factor sign-in, consent records, GDPR erasure.
- **Calculation engines.** Astrology (ephemeris, houses, transits), numerology, tarot (25 spreads, a personalised shuffle) and I Ching.
- **Paid products.** 15 personalised PDF reports, written by an AI provider and rendered to PDF; a Premium subscription, monthly and yearly, with plan switching.
- **Money and law.** Stripe checkout, webhooks and refunds; Croatian fiscalisation of every sale through Solo; EU withdrawal rights with pro-rata refunds; a price list with base prices; a VAT threshold monitor.
- **Messaging.** A transactional e-mail engine with templates and retention.
- **Search.** About 1,100 public search-engine pages, a sitemap, IndexNow and canonical tags.
- **Operations.** Development, staging and production environments; three pipelines with approvals; backups, restore, alerts.

## 1.2 What each architecture needs

| Concern | A / B: monolith | C: microservices stack |
|---|---|---|
| Front end | Blazor Server pages rendered by the same app, so search engines get real HTML for free | React/Angular SPA, plus server-side rendering or pre-rendering for search engines, plus an API layer for every screen |
| Back end | One application with clean internal layers (Domain, Application, Infrastructure, Web) | 6–9 services (identity, catalogue/checkout, payments, fiscal, reports, notifications, content/SEO, engines), each with its own repo, pipeline, database and contracts |
| Communication | Method calls inside one process; one database transaction | REST/gRPC between services, Kafka for events, an outbox/saga pattern for anything that must stay consistent (payment → fiscal invoice → e-mail) |
| Caching | In-process memory cache with explicit invalidation | Redis cluster, with cache-invalidation messages across services |
| Background work | Hosted background workers and a database-backed queue | Kafka consumers, dead-letter topics, retry policies per service |
| PDF | Custom in-house HTML-to-PDF converter (A) or a bought licence (B) | Bought licence, or a separate rendering service around one |
| E-mail | In-house engine over SMTP (Google Workspace relay) | Transactional-mail SaaS (e.g. Postmark) plus a notification service |
| Infrastructure | Azure App Service + managed PostgreSQL, scripted with the Azure CLI | Kubernetes (AKS), Terraform, a container registry, ingress, secrets, service mesh or gateway |
| CI/CD | Azure Pipelines: 3 pipelines | CircleCI (or similar): one pipeline per service, plus infrastructure pipelines |
| Observability | Structured logs and owner alerts | Datadog (or similar): distributed tracing across services is no longer optional |
| Typical failure | One process, one stack trace | A request crossing 4–6 services and a queue; debugging needs tracing first |

**What a microservice architecture buys:** independent deployment and scaling of each part, and independent teams that don't block each other. That pays off when there are **many teams** or **parts with very different load**. Universal Divination has one team and modest, even load. It needs neither, but would pay for both.

A well-known example from the other direction: in 2023 Amazon's Prime Video team moved one monitoring service from a distributed serverless design to a single process and reported a **90% cut in operating cost** ([InfoQ](https://www.infoq.com/news/2023/05/prime-ec2-ecs-saves-costs/)). That was one service, not all of Prime Video. Adrian Cockcroft's comment on it is fair: the lesson is to fit the architecture to the workload, not that one style always wins ([The Stack](https://www.thestack.technology/prime-video-monolith-architecture-debate-bad-takes-adrian-cockcroft/)).

## 1.3 People needed: development, from zero to production

Salary assumptions (gross a year, European blend; employer costs +25% on top):

| Role | Gross / year | Loaded / month |
|---|---|---|
| Senior developer / tech lead | €70,000 | €7,292 |
| Developer (back end / full stack) | €60,000 | €6,250 |
| Front-end developer | €58,000 | €6,042 |
| DevOps / platform engineer | €72,000 | €7,500 |
| QA / test automation | €50,000 | €5,208 |
| Software architect | €85,000 | €8,854 |
| Project / delivery / engineering manager | €74,000 | €7,708 |
| Product owner | €72,000 | €7,500 |
| Scrum master | €65,000 | €6,771 |
| UX/UI designer | €55,000 | €5,729 |

*Anchors: Stepstone Salary Report 2026 (Germany): IT median €66,750, software developer €65,250, project manager €74,250 ([heise](https://heise.de/-11134457)). Levels.fyi median for software engineers in Croatia: €36,755 ([Levels.fyi](https://www.levels.fyi/t/software-engineer/locations/croatia)). Western Europe developer average about $84,250, senior engineers $73,000–120,000 ([Qubit Labs](https://qubit-labs.com/average-software-developer-salaries-salary-comparison-country/)). The table sits between Croatia and Germany; in Germany or the Netherlands multiply by about 1.1–1.3, in Croatia by about 0.6.*

**A. What we did**

| Role | FTE | Duration |
|---|---|---|
| Senior developer (owner) + Claude | 1.0 | 14 weeks (24 Aug → 1 Dec 2026) |

**B. Monolith, conventional team**

| Role | FTE |
|---|---|
| Delivery manager | 0.5 |
| Tech lead | 1.0 |
| Developers | 2.0 |
| QA | 1.0 |
| DevOps | 0.5 |
| UX/UI | 0.5 |
| **Total** | **5.5** |

Duration: **7–11 months** (most likely 9).

**C. Microservices, Scrum team**

| Role | FTE |
|---|---|
| Engineering/delivery manager | 1.0 |
| Product owner | 1.0 |
| Scrum master | 0.5 |
| Architect | 1.0 |
| Back-end developers | 4.0 |
| Front-end developers | 2.0 |
| DevOps/platform | 1.5 |
| QA | 1.5 |
| UX/UI | 1.0 |
| **Total** | **13.5** |

Duration: **10–15 months** (most likely 12).

Why C needs more than twice as many people:

- **A second application.** The SPA front end is a separate application, with its own build, state management and API contract for every screen. It also needs server-side rendering for the 1,100 search-engine pages that Blazor Server simply renders.
- **Cross-service flows.** Each one needs a contract, versioning, a retry policy and an idempotency story. Payment → fiscal invoice → confirmation e-mail is one database transaction in the monolith and a saga in C.
- **The platform.** Kubernetes, Terraform, the event bus and tracing are a product of their own. Someone has to build and own it before the first feature ships.
- **The rituals.** A team of 13 needs the coordination roles and meetings; a team of 5 can get by with less (see [report 2](02-organisational-waterfall-vs-cargo-cult-agile.md)).

## 1.4 Hours and money: development

| | A. What we did | B. Monolith, team | C. Microservices, team |
|---|---|---|---|
| People (incl. management) | **1** | 5.5 FTE (6–7 people) | 13.5 FTE (14–16 people) |
| Calendar time to production | **14 weeks** | 7–11 months | 10–15 months |
| Person-hours | **≈ 560** | 5,400–8,500 (≈ 6,900) | 18,900–28,400 (≈ 22,700) |
| Labour cost | **≈ €29,000**¹ | €248,000–390,000 (≈ €319,000) | €893,000–1,340,000 (≈ €1,072,000) |
| AI | **≈ €125**² | ≈ €1,500³ | ≈ €5,000³ |
| PDF component | €0 (custom in-house converter) | ≈ €4,400 (IronPDF Professional + SaaS/OEM, $4,898)⁴ | same, or Aspose Site OEM ($16,450)⁴ |
| Cloud and SaaS before launch | ≈ €300 | ≈ €1,000 | ≈ €10,000–20,000⁵ |
| **Total to production** | **≈ €30,000** | **≈ €255,000–400,000** | **≈ €0.9–1.4 million** |

¹ 560 h at the loaded senior rate (€70,000 × 1.25 / 1,680 h ≈ €52/h). It is the *value* of the owner's time, not money paid out.
² One Claude Pro plan (about €20 a month) for the first two months, then one Claude Max plan at €80 for the last weeks (published prices: [Max pricing](https://support.claude.com/en/articles/11049744-how-much-does-the-max-plan-cost), [Pro pricing](https://www.eesel.ai/blog/claude-pro-pricing)).
³ About €30 per person a month for a coding-assistant seat.
⁴ [IronPDF](https://componentsource.com/product/ironpdf/prices) and [Aspose.PDF for .NET](https://componentsource.com/product/aspose-pdf-net/prices) list prices. A SaaS product needs the OEM/SaaS tier.
⁵ Development and staging clusters, event bus, cache, CI and monitoring running for months before any customer arrives; see 1.6.

And **in the same 560 hours, A also produced the custom HTML-to-PDF converter.** A conventional team building a comparable HTML/CSS → PDF engine would take 2–3 specialists for 12–18 months: roughly **€0.25–0.6 million**. B and C get a licence instead of an asset.

## 1.5 People and hours: maintenance (per year, after launch)

"Maintenance" here means keeping it running, safe and legal: bug fixes, framework and security updates, legal changes such as new fiscal or consumer rules, small features, on-call.

**A. Monolith + AI**

| Role | FTE |
|---|---|
| Owner + AI | 0.25 |

**B. Monolith, team**

| Role | FTE |
|---|---|
| Developer | 1.0 |
| QA | 0.25 |
| DevOps | 0.25 |
| Delivery manager | 0.2 |
| **Total** | **1.7** |

**C. Microservices**

| Role | FTE |
|---|---|
| Back-end developers | 2.0 |
| Front-end developer | 1.0 |
| Platform/SRE | 1.0 |
| QA | 0.5 |
| Product owner | 0.5 |
| Scrum master | 0.25 |
| Engineering manager | 0.25 |
| **Total** | **5.5** |

| | A | B | C |
|---|---|---|---|
| Person-hours / year | **≈ 420** | ≈ 2,860 | ≈ 9,240 |
| Labour / year | **≈ €22,000** | ≈ €132,000 | ≈ €432,000 |
| AI / year | ≈ €1,000 (Max at €80/month) | ≈ €600 | ≈ €2,000 |
| Cloud, SaaS and licences / year | **≈ €2,500–3,000** | ≈ €6,000–9,000 | ≈ €22,000–30,000 |
| **Total / year** | **≈ €26,000** | **≈ €140,000** | **≈ €460,000** |

Why maintenance stays expensive in C even with no new features:

- **Upgrades.** 6–9 services × their dependencies × their base images all need patching. Every Kubernetes, Kafka client and front-end framework upgrade is a project of its own.
- **Contracts.** Every contract between services has to stay backward-compatible while each side changes.
- **On-call and debugging.** Both need someone who understands the whole distributed system, and that is the platform role nobody can drop.

## 1.6 The rented stack, priced

Monthly list prices for a small production setup (read 3 December 2026):

| Service | Typical small setup | Price |
|---|---|---|
| Kafka: Confluent Cloud Standard | 1 cluster | from **~$385 / month** ([Confluent](https://www.confluent.io/confluent-cloud/pricing-v2/)) |
| Redis Cloud Pro | 1 database | **minimum $200 / month** ([Redis](https://redis.io/pricing/)) |
| Datadog: infrastructure + APM | 6 hosts | $15/host infra + about $31/host APM (annual), ≈ **$280 / month**, plus logs at $0.10/GB ([Datadog](https://www.datadoghq.com/pricing/list/?lang_pref=en)) |
| CircleCI Performance | 15 users | $15 base + $15 per extra user + credits, ≈ **$165–250 / month** ([CircleCI](https://circleci.com/pricing/)) |
| Transactional mail: Postmark | 10k–50k mails | **$15–55 / month** ([Postmark](https://postmarkapp.com/pricing.txt)) |
| Kubernetes nodes, registry, load balancer, managed databases | — | ≈ **€400–900 / month** (estimate; depends on node size) |
| PDF licence renewal | — | ≈ **$2,000–10,000 / year** |
| **Total** | | **≈ €1,800–2,500 / month** |

The monolith on Azure: App Service P0v3 + PostgreSQL Burstable + storage + Key Vault, budgeted at **up to €200 a month** for production and about €35 a month for development.

## 1.7 Side by side

| | A. Monolith + AI (what we did) | B. Monolith, team | C. Microservices, team |
|---|---|---|---|
| People to build | 1 | 6–7 | 14–16 |
| Time to production | 14 weeks | ~9 months | ~12 months |
| Cost to production | ~€30k | ~€320k | ~€1.07M |
| Running cost per year | ~€26k | ~€140k | ~€460k |
| **Build + 5 years of running** | **~€0.16M** | **~€1.0M** | **~€3.4M** |
| Independent scaling of parts | No (scales as a whole, which is enough here) | No | Yes |
| Independent deployment by many teams | Not needed | Not needed | Yes |
| Debugging | One process | One process | Distributed tracing required |
| Single point of knowledge | **Yes: the main risk of A** | Partly | No |
| Assets created besides the product | Custom HTML-to-PDF converter | — | — |

## 1.8 Honest risks of option A

- **The bus factor.** One person and one AI hold the knowledge. The countermeasure here: 90 design documents, 57 versioned database scripts, 4,015 tests and a decision log for every change. A new developer can read why things are the way they are, which is more than most teams can say.
- **Seniority.** It does not work with a junior developer. The AI multiplies judgement; it does not supply it.
- **Scaling.** It scales "as a whole". For this product, and for most business software, that is enough for years. A part that ever outgrows it can be split out then, behind the internal interface it already has.

## Conclusion

**For this product, and for most business software, the modular monolith is far more cost-effective.** On these estimates, a microservice stack costs about 3 times as much as the same monolith built by a team (B), both to build and to run. Compared with the monolith built by one senior developer with AI (A), it costs about 35 times as much to build and about 20 times as much over five years. Part of that gap is the architecture itself and part is the team and process that come with it. The costs come from the extra team members, the platform and the rented services. They buy independent scaling and independent teams, which a single product with one team does not need. Microservices are the right tool for large organisations with many teams and parts under very different load, and the wrong one as a default. **Start with a well-structured monolith, rent only what you cannot sensibly build, and split a service out only when you can name the problem it solves.**

---

### Sources

- Stepstone Salary Report 2026, via heise: <https://heise.de/-11134457>
- Levels.fyi, software engineers in Croatia: <https://www.levels.fyi/t/software-engineer/locations/croatia>
- Qubit Labs, developer salaries by country: <https://qubit-labs.com/average-software-developer-salaries-salary-comparison-country/>
- Qubit Labs, DevOps salaries: <https://qubit-labs.com/devops-engineer-salary/>
- IronPDF prices: <https://componentsource.com/product/ironpdf/prices>
- Aspose.PDF for .NET prices: <https://componentsource.com/product/aspose-pdf-net/prices>
- Confluent Cloud pricing: <https://www.confluent.io/confluent-cloud/pricing-v2/>
- Redis Cloud pricing: <https://redis.io/pricing/>
- Datadog list prices: <https://www.datadoghq.com/pricing/list/?lang_pref=en>
- CircleCI pricing: <https://circleci.com/pricing/>
- Postmark pricing: <https://postmarkapp.com/pricing.txt>
- Claude Max pricing: <https://support.claude.com/en/articles/11049744-how-much-does-the-max-plan-cost>
- Claude Pro pricing: <https://www.eesel.ai/blog/claude-pro-pricing>
- Prime Video's move to a single process (InfoQ): <https://www.infoq.com/news/2023/05/prime-ec2-ecs-saves-costs/>
- Adrian Cockcroft on the Prime Video debate: <https://www.thestack.technology/prime-video-monolith-architecture-debate-bad-takes-adrian-cockcroft/>
