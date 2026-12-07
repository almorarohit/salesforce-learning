# Revenue Cloud Cert — 30-Day Plan

**Goal:** pass the exam by **Fri 2026-11-20** (Day 30). Learn just enough to pass, not to become a deep expert.

## The exam (official guide, checked 2026-10-22)

Salesforce renamed Revenue Cloud to **Agentforce Revenue Management**, and the exam is now called **Salesforce Certified Agentforce Revenue Management Consultant**. Some pages still call it the Revenue Cloud Consultant exam.

- 60 scored multiple-choice questions, plus up to 5 unscored ones
- 105 minutes
- Pass mark: **63%**, about 38 of 60 correct
- Questions align to the **Summer '25** release
- US$200 to sit, US$100 to retake. No prerequisites. Proctored online or at a test center.
- Exam guide: https://help.salesforce.com/s/articleView?id=005298978&type=1
- Official trail (about 20 hours): https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-salesforce-revenue-cloud-consultant-exam

| # | Section | Weight | ≈ Questions |
|---|---|---|---|
| 1 | Platform Concepts (flows, permission set licenses, Context Service, Omnistudio, Business Rules Engine, APIs, data model, reports) | 18% | 11 |
| 2 | Implementation Readiness (licenses, feature toggles, roles, scope of work, build/test/deploy/adopt) | 14% | 8 |
| 3 | Catalog Management | 16% | 10 |
| 4 | Configure, Price, Quote (configurator, pricing procedures, quoting) | 18% | 11 |
| 5 | Contracts and Orders | 11% | 7 |
| 6 | Asset Management | 16% | 10 |
| 7 | Invoice Management | 7% | 4 |

**Strategy:** sections 1, 3, 4 and 6 add up to 68% of the exam, so most of the time goes there. Section 7 is only 7%, so it gets one short day.

## Hands-on org

My training org (`ashardev`, a Developer Edition) does **not** have Revenue Cloud: none of its objects are there. Trailhead offers a **free special org** for this. Sign up from inside the module with an email address only; no payment is needed:
https://trailhead.salesforce.com/promo/orgs/revenue-cloud-product-catalog-management

Trailhead says each special org is built for its own module's challenges, so a later module may ask for a fresh signup. Once an org exists, log it into the CLI so Claude can check my work and set up data:

```
sf org login web -a rlm
```

## How a day works (about 60–90 min)

1. **Quest:** the Trailhead modules for the day. Skim the text and do the hands-on challenge.
2. **Play:** 10-minute flashcard or quiz round in the Study Hub (it earns XP).
3. **Ask Claude:** "explain X like I'm 5", or "check my org for Day N".

Each Sunday is a **Boss Battle**, a timed quiz on that week's sections.

## Calendar

| Day | Date | Quest | Section |
|---|---|---|---|
| 1 | Thu 10-22 | Intro video + **Revenue Management Foundations** | 1 |
| 2 | Fri 10-23 | **Revenue Management Design** + licenses article + billable usage types | 1, 2 |
| 3 | Sat 10-24 | **Context Service Basics** + **Omnistudio Basics** | 1 |
| 4 | Sun 10-25 | **Business Rules Engine** · Mini-boss: Platform | 1 |
| 5 | Mon 10-26 | Implementation article + **Adoption Strategies** + **UAT** | 2 |
| 6 | Tue 10-27 | **Catalog Quick Look** + sign up for the special org + Catalog module, units 1–2 | 3 |
| 7 | Wed 10-28 | Catalog module, remaining units (classifications, attributes, bundles, selling models) | 3 |
| 8 | Thu 10-29 | Catalog help article + Business API skim · flashcards | 3 |
| 9 | Fri 10-30 | **Product Configuration** | 4 |
| 10 | Sat 10-31 | **Pricing Quick Look** + **Price Management** (first half) | 4 |
| 11 | Sun 11-01 | Price Management (second half) · **Boss Battle 1** (sections 1–3) | 4 |
| 12 | Mon 11-02 | **Advanced Price Management** (derived, contract and subscription pricing) | 4 |
| 13 | Tue 11-03 | **Efficient Sales** (quotes and orders in Transaction Management) | 4 |
| 14 | Wed 11-04 | **Usage Management Foundations** | 4 |
| 15 | Thu 11-05 | **Contracts Foundations** + **Deep Dive into Contracts** | 5 |
| 16 | Fri 11-06 | **Generative AI for Contracts** + **Dynamic Revenue Orchestrator Foundations** | 5 |
| 17 | Sat 11-07 | **Simple Order Orchestration** | 5 |
| 18 | Sun 11-08 | **Complex Decomposition** (first half) · **Boss Battle 2** (section 4) | 5 |
| 19 | Mon 11-09 | Complex Decomposition (second half) | 5 |
| 20 | Tue 11-10 | **Asset Lifecycle Management** (first half) | 6 |
| 21 | Wed 11-11 | Asset Lifecycle (second half) + asset lifecycle article (amend, renew, cancel) | 6 |
| 22 | Thu 11-12 | **Billing Basics** + billing article | 7 |
| 23 | Fri 11-13 | Data model day: draw the full product-to-cash object map from memory | all |
| 24 | Sat 11-14 | **Mock exam 1** (60 questions, 105 min) | all |
| 25 | Sun 11-15 | Fix weak areas from Mock 1 · **Boss Battle 3** (sections 5–7) | weak |
| 26 | Mon 11-16 | **Mock exam 2** | all |
| 27 | Tue 11-17 | Fix weak areas + flashcard blitz | weak |
| 28 | Wed 11-18 | **Mock exam 3** (aim for 80% or more) | all |
| 29 | Thu 11-19 | Light review of cheat sheets only. Sleep early. | — |
| 30 | Fri 11-20 | **EXAM DAY** | 🏆 |

**Book the exam now** for Day 30. A fixed date keeps the plan honest. If a mock score is under 75% on Day 26, move the booking by a few days.

## Files

- `PLAN.md`: this plan
- `progress.md`: daily log (what I did, scores, confusing topics)
- `notes/`: one-page cheat sheets per section (Claude writes them as I go)
- `hub/index.html`: source of the Study Hub (game, flashcards, quizzes)
