# Data 360 Cert + Agentforce — Plan

**Restarted 2026-11-28** (the first start on 2026-10-30 didn't get going).

**Phase 1 (Days 1–30):** pass the **Salesforce Certified Data 360 Consultant** exam by **Sun 2026-12-27**. Data 360 is the new name for Data Cloud.
**Phase 2 (Days 31–44):** learn Agentforce, then decide whether to take the Agentforce Specialist exam.

Learn just enough to pass. Keep it fun.

## Why Data 360 comes first

Agentforce depends on Data 360, not the other way round. Data 360 Fundamentals (Data Library, chunking, indexing, retrievers) is 20% of the Agentforce exam. The Data 360 exam tests AI only lightly. So Phase 1 also covers part of Phase 2.

## The exam (official guide, checked 2026-10-30)

- 60 scored multiple-choice questions, plus up to 5 unscored ones
- 105 minutes
- Pass mark: **70%**, about 42 of 60 correct. That's strict, so aim for 80% or more on mock exams.
- Questions align to the **Spring '26** release
- US$200 to sit, US$100 to retake. No prerequisites. Proctored online or at a test center.
- Exam guide: https://help.salesforce.com/s/articleView?id=005298940&type=1
- Official trail: https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-salesforce-data-360-consultant-exam

| Code | Section | Weight | ≈ Questions |
|---|---|---|---|
| S | Solution Positioning (terms, business value, AI role, use cases, ethics) | 14% | 8 |
| T | Setup and Administration (permissions, governance, dev lifecycle, troubleshooting) | 13% | 8 |
| G | Data Source Connection and Ingestion (transforms, ingestion, Zero Copy) | 18% | 11 |
| H | Harmonization and Unification (data modeling, identity resolution) | 17% | 10 |
| E | Data Enhancements, Sharing, and Analysis (insights, enrichments, reports, AI tools) | 18% | 11 |
| A | Data Activations and Utilization (segments, activations, data actions, flows) | 20% | 12 |

The weights are fairly even, so the plan gives each section about 3–4 days. Activation gets the most time.

## Hands-on org

My training org (`ashardev`) has **no Data 360**. Use Trailhead's free **custom playground** instead. Open the project [Explore Data 360 Core Functionality](https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-data-streams-1) and click **Create Playground**. It comes with Data 360 and sample data, and attaches to my Trailhead account automatically. No payment is needed.

- **It expires:** write down the expiry date when it's created. The plan creates it on Day 8, and the project's last unit is on Day 19.
- **Let Claude see it:** run `sf org login web -a d360` so Claude can check my work.
- **A free option that lasts longer:** a [Developer Edition with Agentforce and Data 360](https://developer.salesforce.com/free-trials). It has usage caps, such as 150 AI generation requests per hour. Use it for Phase 2.

## How a day works (about 60–90 min)

1. **Quest:** the day's Trailhead modules. Skim the text and do the challenge.
2. **Play:** 10 minutes in the Study Hub (flashcards, quiz or match).
3. **Ask Claude:** "explain X like I'm 5", or "check my org for Day N".

Once a week (Days 3, 10, 17, 24) there's a **Boss Battle**: a timed quiz at exam pace.

## Phase 1 calendar

| Day | Date | Quest | Sec |
|---|---|---|---|
| 1 | Sat 11-28 | About Data 360 (article) + **Explore the Data Landscape** + **Discover the Value** | S |
| 2 | Sun 11-29 | **Credit Consumption: Quick Look** + **Real-Time Use Cases** + **Data + AI + CRM: Quick Look** | S |
| 3 | Mon 11-30 | **AI + Data: Project Planning** + **Ethical Data Use: Quick Look** · Mini-boss: Positioning | S |
| 4 | Tue 12-01 | **Data 360 Setup** | T |
| 5 | Wed 12-02 | **Data Governance Strategies** + **Data Spaces: Quick Look** | T |
| 6 | Thu 12-03 | **Data Cloud One** + **Packaging and Data Kits** + **Solutions on AgentExchange** | T |
| 7 | Fri 12-04 | **Connectors and Integrations** | G |
| 8 | Sat 12-05 | 🛠 Create the playground + project units 1–2 (create data streams, map data). **Parked 12-10: theory first, hands-on after all sections are learned** | G |
| 9 | Sun 12-06 | **Data 360 with Zero Copy** | G |
| 10 | Mon 12-07 | **Batch Transforms** + **Streaming Transforms** quick looks · **Boss Battle 1** (S, T, G) | G |
| 11 | Tue 12-08 | **Customer 360 Data Model** | H |
| 12 | Wed 12-09 | **Fully Qualified Keys: Quick Look** + **Data and Identity** (first half) | H |
| 13 | Thu 12-10 | Data and Identity (second half) + 🛠 project unit 3 (unify your data) | H |
| 14 | Fri 12-11 | **Data 360 Insights** + 🛠 project unit 4 (create an insight) | E |
| 15 | Sat 12-12 | **Enrichments** + **Data Graphs** | E |
| 16 | Sun 12-13 | **Introduction to Data 360 Reports** + **Tableau Next: Quick Look** | E |
| 17 | Mon 12-14 | **ML Predictions: Quick Look** + **Predict with AI Models** · **Boss Battle 2** (H, E) | E |
| 18 | Tue 12-15 | **Segmentation in Data 360** | A |
| 19 | Wed 12-16 | 🛠 Project unit 5 (build a segment and report) + **Communication Capping: Quick Look** | A |
| 20 | Thu 12-17 | **Advertising with Data 360** + **Interactions in Marketing Cloud Engagement** | A |
| 21 | Fri 12-18 | **Agentforce Sales + Data 360** and **Service + Data 360** quick looks + **Data 360-Powered Agentforce** | A |
| 22 | Sat 12-19 | 🛠 **Unstructured Data in Data 360** project (the bridge to Agentforce) | E |
| 23 | Sun 12-20 | **Mock exam 1** (60 questions, 105 min) | all |
| 24 | Mon 12-21 | Fix weak areas · **Boss Battle 3** (A) | weak |
| 25 | Tue 12-22 | **Mock exam 2** | all |
| 26 | Wed 12-23 | Fix weak areas + flashcard blitz | weak |
| 27 | Thu 12-24 | **Mock exam 3** (aim for 85% or more) | all |
| 28 | Fri 12-25 | Glossary blitz: say every term out loud and explain it | all |
| 29 | Sat 12-26 | Light review only. Sleep early. | — |
| 30 | Sun 12-27 | **EXAM DAY** | 🏆 |

**Book the exam now** for Day 30. If Mock 2 is under 78%, move the booking by a few days.

## Phase 2 — Agentforce (Days 31–44)

Mon 12-28 to Sun 01-10. Start from the official [Become an Agentblazer](https://trailhead.salesforce.com/agentblazer) path. Claude will turn it into daily quests on Day 30. These are the exam topics to cover, by weight:

| Topic | Weight | Days |
|---|---|---|
| AI Agents: building blocks, Agent Script, topics and actions, channels, Employee vs Service agents, Agent API | 35% | 31–35 |
| Prompt Engineering: Prompt Builder, template types, grounding, Trust Layer | 20% | 36–38 |
| Data 360 for agents: Data Library, chunking, indexing, retrievers (mostly known by then) | 20% | 39 |
| Testing, deployment and maintenance: Testing Center, moving from sandbox to production | 10% | 40–41 |
| Governance and observability: monitoring, analytics, optimization | 10% | 42 |
| Multi-agent setups, MCP and A2A | 5% | 43 |
| Build one small agent end to end, then decide on the exam (72% to pass) | — | 44 |

Exam guide: https://help.salesforce.com/s/articleView?id=005298924&type=1

## Files

- `PLAN.md`: this plan
- `progress.md`: daily log
- `notes/`: one-page cheat sheets per section
- `hub/index.html`: Study Hub source
