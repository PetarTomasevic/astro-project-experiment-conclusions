# 2. Organisational cost–benefit: Waterfall vs. cargo-cult Agile

[← Back to the overview](README.md)

[Report 1](01-technical-monolith-vs-microservices.md) asked what the *architecture* costs. This one asks what the *organisation around the code* costs: the roles, meetings, ceremonies and tools a company puts around its developers.

To keep the comparison fair, **the architecture is the same in all three columns** (one modular monolith) and **AI use is light** in the two team columns. Only the way of organising changes.

| | Organisation | What it looks like |
|---|---|---|
| **A** | **What we did** | One senior developer with AI, working from written specifications. Every change goes through **propose → approve → build → test → deliver**, in writing. No meetings. |
| **W** | Waterfall organisation (spec first) | A project manager and a business analyst write and own the specification. Developers build to it, QA tests against it, and changes go through a light change request. A weekly status meeting. |
| **G** | Cargo-cult Agile organisation | Scrum "by the book" plus everything bolted on around it: Product Owner, Scrum Master, an agile coach, two-week sprints, all ceremonies, story points, velocity charts, Jira hygiene, scaled planning events, a "definition of ready" nobody meets. |

**What "cargo cult" means here.** The rituals of Agile are copied without what makes it work: a real customer in the loop, a team allowed to decide, and the freedom to change the plan. The meetings stay; the empowerment goes. This is not a straw man. It is what most "Agile transformations" end up as, which is why the critique below is aimed at the cult and not the idea.

---

## 2.1 What the evidence says, both ways

Before the numbers, the evidence. It points in both directions.

**In favour of Agile.** The Standish Group CHAOS Report 2015 covered about 10,000 software projects from FY2011–2015, judged as on time, on budget and with a satisfactory result:

| Size | Method | Successful | Challenged | Failed |
|---|---|---|---|---|
| All sizes | **Agile** | **39%** | 52% | **9%** |
| All sizes | **Waterfall** | **11%** | 60% | **29%** |
| Small | Agile | 58% | 38% | 4% |
| Small | Waterfall | 44% | 45% | 11% |
| Large | Agile | 18% | 59% | 23% |
| Large | Waterfall | 3% | 55% | 42% |

*([CHAOS Report 2015](https://wiki.sj.ifsc.edu.br/images/3/3b/CHAOSReport2015_rev.pdf))*

On those figures, Agile *as Standish recorded it* beat classic Waterfall clearly. The "Waterfall" in that data is mostly the big-bang kind: one long plan, one delivery at the end, the customer seen twice.

**Against what Agile has become.** A 2024 survey of 600 software engineers in the UK and the US, commissioned by Engprax and run by J.L. Partners, reported:

- projects with **clear requirements documented before development** were **97% more likely to succeed**;
- projects with a specification before development started were 50% more likely to succeed;
- projects whose requirements were accurate to the real-world problem were about 55% more likely to succeed;
- engineers who felt **free to raise and fix problems** were 87% more likely to succeed;
- projects run with "Agile requirements engineering" failed **65% of the time**, a figure reported as **268% higher** than the alternative.

*([The Register](https://www.theregister.com/2024/06/05/agile_failure_rates/), [Computer Weekly](https://www.computerweekly.com/news/366587792/Lack-of-upfront-specifications-kill-agile-projects), [paper](https://arxiv.org/html/2410.20696v1))*

That study is a survey, not an experiment. Its author sells a competing method, and critics called it "one study" that measures culture as much as method ([The Register, opinion](https://www.theregister.com/2024/06/10/agile_opinion_column/)).

**What both have in common.** Read together, the two sources are less contradictory than they look:

- **Big-bang Waterfall fails.** Planning everything, delivering once and learning at the end does not work.
- **Agile without written requirements also fails.** Skipping the thinking and calling it "emergent" does not work either.
- **What wins:** requirements written down before the work, delivered in small steps, by people who are allowed to say "this is wrong".

That is the combination this experiment used.

## 2.2 Where the time goes: ceremonies and overhead

**Scrum by the book.** The Scrum Guide (2020) sets maximum timeboxes for a one-month sprint and says they are shorter for shorter sprints:

| Event | Per 1-month sprint | Per 2-week sprint (proportional) |
|---|---|---|
| Sprint planning | up to 8 h | ~4 h |
| Daily scrum | 15 min a day | ~2.5 h |
| Sprint review | up to 4 h | ~2 h |
| Sprint retrospective | up to 3 h | ~1.5 h |
| Backlog refinement | "usually no more than 10% of capacity" (Scrum Guide 2017) | up to ~8 h |

For one developer that is **~10 hours of the four events in every 80-hour sprint (≈12.5%)**, and **≈22% with refinement**. That is Scrum *done correctly*.

**The cargo cult adds more.** A typical extra load per developer per sprint:

| Extra | Hours per sprint |
|---|---|
| Separate status or "sync" meetings with management | 1–2 h |
| Estimation poker and story-point debates | 1–2 h |
| Jira grooming, re-labelling, sub-tasks for the burndown chart | 1–2 h |
| Demo preparation | 1 h |
| Scaled-agile planning events (e.g. 2 days every 10–12 weeks) | ≈ 3 h a sprint |
| Context switching around all of the above | 2–4 h |

That is **another 9–14 hours**, so in total **≈ 30–40% of a developer's paid time is spent on process rather than product**. These extras are our working estimates, not published figures; check them against your own calendar.

**The Waterfall organisation (W)** spends its process time differently:

- **Specification work:** a business analyst for about 10–15% of total effort, mostly up front.
- **Meetings:** a weekly 1-hour status meeting, plus design and test reviews, about 5–8% of developer time.
- **Change requests:** when the specification is wrong, about 3–5%.

**What we did (A):** no meetings. Each change starts as a written proposal and needs an explicit approval before any code; that takes **≈ 10% of the time**, and it doubles as the project's documentation.

| Overhead (share of paid developer time) | A | W | G |
|---|---|---|---|
| Meetings and ceremonies | 0% | 5–8% | 22% (by the book) to 35%+ (cargo cult) |
| Writing down what will be built | ~10% (proposals) | 10–15% (specification, mostly up front) | 5–10% (tickets, often re-written) |
| Re-work from unclear requirements | low | low–medium | high (see [report 3](03-project-leadership-specifications-vs-vague-tickets.md)) |

## 2.3 People needed

Same salary table as [report 1](01-technical-monolith-vs-microservices.md#13-people-needed-development-from-zero-to-production), plus business analyst €62,000 and agile coach €70,000 gross a year, with employer costs +25%.

**W. Waterfall organisation**

| Role | FTE |
|---|---|
| Project manager | 0.5 |
| Business analyst / specification owner | 0.75 |
| Tech lead | 1.0 |
| Developers | 2.0 |
| QA | 1.0 |
| DevOps | 0.5 |
| UX/UI | 0.5 |
| **Total** | **6.25** |

Duration: **8–10 months**, made of about 1.5 months of specification, 6 of build and 1.5 of test. Most likely 9.

**G. Cargo-cult Agile organisation**

| Role | FTE |
|---|---|
| Product owner | 1.0 |
| Scrum master | 1.0 |
| Engineering manager | 0.5 |
| Agile coach (shared) | 0.2 |
| Tech lead | 1.0 |
| Developers | **3.0** (one more, to absorb ~35% overhead) |
| QA | 1.0 |
| DevOps | 0.5 |
| UX/UI | 0.5 |
| **Total** | **8.7** |

Duration: **10–14 months**, because requirements are rediscovered sprint by sprint and scope drifts. Most likely 12.

**A. What we did:** 1 person, 14 weeks.

**Where the management layer differs:** W has 1.25 FTE of management and analysis for 4.5 FTE of builders (≈ 22%). G has 2.7 FTE of PO, SM, EM and coach for 6 FTE of builders (≈ 31%), and the builders themselves lose a third of their week to process on top of that.

## 2.4 Hours and money: development

| | A. What we did | W. Waterfall org | G. Cargo-cult Agile org |
|---|---|---|---|
| People (incl. management) | **1** | 6.25 FTE (7–8 people) | 8.7 FTE (9–10 people) |
| Time to production | **14 weeks** | 8–10 months | 10–14 months |
| Person-hours | **≈ 560** | 7,000–8,750 (≈ 7,900) | 12,200–17,000 (≈ 14,600) |
| Labour cost | **≈ €29,000** | €323,000–403,000 (≈ €363,000) | €574,000–804,000 (≈ €689,000) |
| AI and tools | ≈ €125 | ≈ €2,000 | ≈ €4,000 (adds Jira/Confluence-type seats) |
| **Total to production** | **≈ €30,000** | **≈ €0.33–0.41 million** | **≈ €0.58–0.81 million** |
| Of which spent on process, not product | ≈ 10% | ≈ 20–25% | ≈ 35–45% |

## 2.5 Hours and money: maintenance (per year)

| | A | W | G |
|---|---|---|---|
| Team | owner 0.25 FTE + AI | 1 dev, 0.25 QA, 0.25 DevOps, 0.2 PM, 0.1 analyst (1.8 FTE) | 1.5 dev, 0.5 QA, 0.25 DevOps, 0.5 PO, 0.5 SM (3.25 FTE) |
| Person-hours / year | ≈ 420 | ≈ 3,000 | ≈ 5,500 |
| Labour / year | **≈ €22,000** | **≈ €139,000** | **≈ €252,000** |
| What happens to knowledge | In the documents and the tests | In the specification, *if* it is kept up to date | In people's heads and old tickets |

Why G stays expensive after launch: a Scrum team does not shrink below "PO + SM + some developers" without abandoning the framework. So a product in maintenance keeps paying for planning ceremonies for a backlog that is mostly bug reports. W can scale down to a developer and a part-time manager. A scales down to a fraction of one person.

## 2.6 Side by side

| | A. What we did | W. Waterfall org | G. Cargo-cult Agile org |
|---|---|---|---|
| People to build | 1 | 7–8 | 9–10 |
| Cost to production | ~€30k | ~€0.36M | ~€0.69M |
| Running cost per year (incl. AI, tools, cloud) | ~€26k | ~€144k | ~€258k |
| **Build + 5 years of running** | **~€0.16M** | **~€1.08M** | **~€1.98M** |
| Share of time spent on process | ~10% | ~20–25% | ~35–45% |
| Copes with requirements nobody knows yet | Poorly: needs someone who can decide | Poorly | **Better, *if* the Agile is real** |
| Predictability (date and cost) | High | High, once the spec is right | Low |
| Developer experience | Deep work, few interruptions | Deep work, some bureaucracy | Fragmented days |

## Conclusion

**For organising work on a product whose requirements can be written down, a lean specification-first organisation beats cargo-cult Agile.** On these estimates it costs about half as much to build and to run, and it gives a date and a budget you can believe. It also gives developers their days back for actual development.

Genuine Agile is a different thing from the cargo cult. Small, empowered teams with a real customer, delivering in small steps, deserve their good record in the CHAOS data, especially where requirements truly are unknown. What does not deserve it is the rituals without the empowerment. That buys meetings, roles and velocity charts, and pays for them twice: in salaries and in lost focus.

**Write the requirements down, deliver in small steps, keep the management layer thin, and let the people doing the work say when the plan is wrong.**

---

### Sources

- Standish Group, CHAOS Report 2015 (copy): <https://wiki.sj.ifsc.edu.br/images/3/3b/CHAOSReport2015_rev.pdf>
- Scrum Guide 2020 (timeboxes); Scrum Guide 2017 (refinement ≤ 10% of capacity): <https://scrumguides.org/>
- Engprax / J.L. Partners study, reported by The Register: <https://www.theregister.com/2024/06/05/agile_failure_rates/>
- The same study, Computer Weekly: <https://www.computerweekly.com/news/366587792/Lack-of-upfront-specifications-kill-agile-projects>
- J. Ali, *Mitigating Software Project Failure With Loss-Aversion-Aware Development Methodologies* (arXiv 2410.20696): <https://arxiv.org/html/2410.20696v1>
- Criticism of that study, The Register (R. Goodwins): <https://www.theregister.com/2024/06/10/agile_opinion_column/>
- Salary anchors: [heise / Stepstone 2026](https://heise.de/-11134457), [Levels.fyi Croatia](https://www.levels.fyi/t/software-engineer/locations/croatia), [MojaPlaća.hr](https://www.mojaplaca.hr/en/placa-u-zemlji)
