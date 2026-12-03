# 3. Project leadership: detailed specifications vs. vague tickets

[← Back to the overview](README.md)

[Report 2](02-organisational-waterfall-vs-cargo-cult-agile.md) looked at the organisation. This one looks at **how the work is led**: what the person in charge hands to the people doing the work, and what that costs.

| | Way of leading | What a developer receives |
|---|---|---|
| **A** | **What we did** | A written specification for every module, and for every change a written proposal that is approved before any code is written |
| **S** | Waterfall with detailed specifications | A specification with behaviour, data, edge cases, acceptance criteria and the decisions already made |
| **V** | Agile with vague tickets (what most "Agile" in companies looks like today) | A one-line user story, perhaps a screenshot, "details in refinement", no acceptance criteria, no specification, documentation "later" |

The claim tested: **the cost of a project is decided less by the method's name than by how well the work is described before someone starts building it.**

---

## 3.1 The same feature, led two ways

A real example from this project: **switching a Premium subscription between monthly and yearly** (board item #606).

**As a vague ticket**, which is what most teams would get:

> *As a subscriber I want to switch between monthly and yearly so that I can save money.*
> *Acceptance criteria: user can switch plan.*

**As it was actually specified here**, before any code:

- **Why it was off.** The existing code never updated the plan when Stripe changed it. A portal switch would have charged €99.99 while the site still said "Monthly".
- **What the code must do.** Move the plan from the provider's event, record the change, and treat an unknown price as an alert.
- **The decision on money.** Upgrade now with proration, or switch at the renewal? The specification asks which.
- **The fiscal invoice.** What a prorated amount does to it, and that a credit must not produce a negative invoice.
- **The legal question.** Is a switch a new contract term that needs the withdrawal-right consent? If yes, it cannot happen in Stripe's portal.
- **Pages.** What the Billing and Premium pages show.
- **Tests.** Five named cases, including "the same event twice changes nothing".

Then a written proposal answered those questions:

- **Monthly → yearly happens now.** It is charged at once, with a credit for the unused days of the month.
- **Yearly → monthly waits for the end of the year.** An immediate switch would leave credit that pays later invoices at €0, and those would escape fiscalisation.
- **There is a new consent tick**, recorded like the one at checkout.

**Spotted in advance, while writing the proposal:**

- The checkout page would have let a subscriber buy a **second** subscription.
- A withdrawal after an upgrade could not refund the credited part automatically.
- Stripe refuses to cancel a subscription that has a scheduled change.

**The difference.** With the vague ticket, every one of those points is found *later*: in refinement, in code review, in QA, or in production by a customer and the tax office. Each one is found by someone who then has to stop, ask, wait and redo.

## 3.2 What vague tickets cost: the mechanisms

| Mechanism | What happens | Typical cost |
|---|---|---|
| **Clarification loops** | The developer asks, the PO asks the stakeholder, the answer arrives two days later; meanwhile the developer starts something else | 10–20% of developer time lost to waiting and switching tasks |
| **Building the wrong thing** | The developer guesses and the guess is wrong; it is found in review or at the demo | 20–40% of features partly redone |
| **Untestable work** | QA has no criteria, so it tests what the developer built rather than what was needed | Defects reach production |
| **Late discovery** | Legal, tax, security or data issues are found after release | The most expensive defects there are |
| **Lost knowledge** | Decisions live in meetings and chat, not documents | Every newcomer and every maintainer rediscovers them |

**On the cost of finding problems late.** Boehm and Basili's widely cited "Software Defect Reduction Top 10 List" (IEEE Computer, 2001) says that finding and fixing a problem after delivery is often about **100 times** more expensive than during requirements and design. The exact multiplier is disputed, and the original data is old and thin. The direction is not disputed by anyone who has shipped software.

**On requirements before development.** The 2024 Engprax survey of 600 engineers found that projects with **clear requirements documented before development started were 97% more likely to succeed**. It also found that requirements accurate to the real-world problem raised success by about 55%. The study has limits; see [report 2](02-organisational-waterfall-vs-cargo-cult-agile.md#21-what-the-evidence-says-both-ways). Still, the finding agrees with everything above.

## 3.3 What specifications cost

Specifications are not free, and pretending otherwise is the Waterfall cargo cult.

- **Someone has to write them.** A business analyst or the lead spends about 10–15% of total project effort, most of it before development.
- **They can be wrong.** A wrong specification built faithfully is still wrong. The cure is short delivery steps and permission to challenge the specification, not abandoning it.
- **They must be kept current**, or they become fiction. Here that was cheap, because each change's proposal and delivery note *is* the update.

In this project the specifications came to eight planning documents before coding started, three engine specifications of 36–55 pages, 90 design and decision documents, and a written proposal for each of about 600 deliveries.

## 3.4 People needed

Same salaries as [report 1](01-technical-monolith-vs-microservices.md#13-people-needed-development-from-zero-to-production) and [report 2](02-organisational-waterfall-vs-cargo-cult-agile.md#23-people-needed), with employer costs +25%. Same product, same monolith.

**S. Detailed specifications**

| Role | FTE |
|---|---|
| Project manager | 0.5 |
| Business analyst | 0.75 |
| Tech lead | 1.0 |
| Developers | 2.0 |
| QA | 1.0 |
| DevOps | 0.5 |
| UX | 0.5 |
| **Total** | **6.25** |

Duration: **8–10 months**.

**V. Vague tickets**

| Role | FTE |
|---|---|
| Product owner (instead of the analyst) | 1.0 |
| Project manager | 0.5 |
| Tech lead | 1.0 |
| Developers | 2.0 |
| QA | 1.0 |
| DevOps | 0.5 |
| UX | 0.5 |
| **Total** | **6.5** |

Duration: **11–14 months**: the same build plus about 30–50% rework and waiting.

**A. What we did:** 1 senior developer + AI, 14 weeks.

**What the lead spends time on:**

- **In S**, the lead's hard work is done before development: deciding, writing, getting sign-off. During the build they answer few questions, because the answers are already written down.
- **In V**, the lead spends the build in meetings answering the same questions for different people, and decides things under time pressure in a refinement session.

## 3.5 Hours and money: development

| | A. What we did | S. Detailed specs | V. Vague tickets |
|---|---|---|---|
| People (incl. management) | **1** | 6.25 FTE | 6.5 FTE |
| Time to production | **14 weeks** | 8–10 months | 11–14 months |
| Person-hours | **≈ 560** | 7,000–8,750 (≈ 7,900) | 10,000–12,700 (≈ 11,400) |
| Labour cost | **≈ €29,000** | €323,000–403,000 (≈ €363,000) | €473,000–602,000 (≈ €537,000) |
| Of which: writing the specification | ≈ 10% | ≈ 10–15% | ≈ 3–5% (tickets) |
| Of which: rework and waiting | low | ≈ 10% | ≈ 30–50% |
| **Total to production** | **≈ €30,000** | **≈ €0.33–0.41 million** | **≈ €0.48–0.61 million** |

**Per feature.** For the plan-switch feature described in 3.1:

- **Specified first:** about 0.5 day of analysis, 5 days of development, 1 day of QA and about 0.5 day of rework, **≈ 7 person-days**.
- **As a vague ticket:** about 1 day of team time in refinement, 5 days of development, 1–2 days of QA finding the missing cases, 2–3 days of rework, and one production incident to fix, **≈ 11–14 person-days**.
- **Here**, with the specification and AI, it took **one working day** from proposal to delivered and tested code.

## 3.6 Hours and money: maintenance (per year)

| | A | S | V |
|---|---|---|---|
| Team | owner 0.25 FTE + AI | 1 dev, 0.25 QA, 0.1 analyst, 0.15 PM (1.5 FTE) | 1.5 dev, 0.4 QA, 0.25 DevOps, 0.5 PO (2.65 FTE) |
| Person-hours / year | ≈ 420 | ≈ 2,500 | ≈ 4,450 |
| Labour / year | **≈ €22,000** | **≈ €112,000** | **≈ €205,000** |
| Onboarding a new developer | Days: read the docs and run the tests | 2–4 weeks | 2–3 months of asking around |
| Answering "why is it like this?" | Look it up | Look it up, if the spec is current | Find the person who remembers, if they still work there |

Maintenance is where vague tickets cost most. The decisions were never written down, so every change starts with archaeology, and every departure from the team takes part of the system's meaning with it.

## 3.7 Side by side

| | A. What we did | S. Detailed specs | V. Vague tickets |
|---|---|---|---|
| Cost to production | ~€30k | ~€0.36M | ~€0.54M |
| Running cost per year (incl. AI, tools, cloud) | ~€26k | ~€117k | ~€211k |
| **Build + 5 years of running** | **~€0.16M** | **~€0.95M** | **~€1.6M** |
| Predictability | High | High | Low |
| Defects that reach production | Few (4,015 automated tests, written to the spec) | Few to moderate | Moderate to many |
| Speed of the first visible demo | Weeks | Slower (specification first) | **Fastest** |
| Copes with "we don't know what we want yet" | Needs someone who decides | Needs a discovery phase first | Seems to, but mostly by postponing the decision |

## Conclusion

**Leading from detailed specifications is clearly better than leading from vague tickets: on these estimates about 30–40% cheaper to build and about half the cost to maintain.** Leading this way pays for its thinking once, up front, in writing. Vague tickets pay for the same thinking several times over: in meetings, rework and production defects, and again whenever someone new has to understand the system. The one thing vague tickets do better is produce an early demo. Where the requirements truly are unknown, the answer is a short, deliberate discovery phase that ends in a specification, not a backlog of guesses. **Decide first and write it down; then build in small steps that anyone can check against what was written.**

---

### Sources

- B. Boehm and V. Basili, "Software Defect Reduction Top 10 List", *IEEE Computer*, January 2001 (the "100×" figure; disputed in magnitude, e.g. by L. Bossavit, *The Leprechauns of Software Engineering*)
- Engprax / J.L. Partners study, The Register: <https://www.theregister.com/2024/06/05/agile_failure_rates/>
- The same study, Computer Weekly: <https://www.computerweekly.com/news/366587792/Lack-of-upfront-specifications-kill-agile-projects>
- J. Ali, arXiv 2410.20696: <https://arxiv.org/html/2410.20696v1>
- Criticism of the study: <https://www.theregister.com/2024/06/10/agile_opinion_column/>
- Standish Group, CHAOS Report 2015 (copy): <https://wiki.sj.ifsc.edu.br/images/3/3b/CHAOSReport2015_rev.pdf>
- Salary anchors: [heise / Stepstone 2026](https://heise.de/-11134457), [Levels.fyi Croatia](https://www.levels.fyi/t/software-engineer/locations/croatia)
