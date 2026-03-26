# PM Pressure Test

> **AI will almost always tell you your idea is great. That's the problem.**

This project is a self-contained set of structured prompts for pressure-testing product ideas before a single line of code is written. It is built on one core belief: **the most valuable thing a Product Manager does is kill ideas, not ship them.**

---

## The Problem This Solves

When engineers and designers build with AI, the feedback loop collapses. An idea surfaces on Monday. A prototype exists by Wednesday. A "product" is live by Friday. And by the following week, the question arrives: *why isn't anyone using this?*

The answer is almost always the same. The build phase happened without a validation phase. Not because the builder was careless — but because nothing in the AI-assisted workflow forced the hard questions to be asked.

AI is an enthusiastic collaborator. It will help you name the idea, spec it, build it, and market it. What it will not do — unless you explicitly structure it to — is tell you all the ways the idea is wrong before you've invested in making it real.

That's what this framework is for.

---

## What This Contains

The material is organised as 12 sequential pressure-test layers. Each layer is a gate. An idea should survive each gate before moving to the next. Most ideas should die in the first three layers. The ones that make it through all twelve are worth building.

**The kill rate should be high. That's not failure. That's the framework working.**

### The 12 Layers

| # | Layer | What it tests |
|---|-------|--------------|
| 01 | [Policy](./layers/01-policy.md) | Rules, platform constraints, operating environment |
| 02 | [Compliance & Legal](./layers/02-compliance-legal.md) | Liability, regulation, IP, data rights |
| 03 | [Market](./layers/03-market.md) | Size, timing, competition, real demand |
| 04 | [Domain](./layers/04-domain.md) | Root cause vs symptom, expertise required |
| 05 | [Customer](./layers/05-customer.md) | Who actually pays, and why |
| 06 | [Technology Feasibility](./layers/06-technology-feasibility.md) | Buildability, maturity, risk |
| 07 | [Performance & Scale](./layers/07-performance-scale.md) | Does it break when it works? |
| 08 | [Dependencies & Cost](./layers/08-dependencies-cost.md) | API/service costs, vendor risk, budget viability |
| 09 | [POC vs MVP](./layers/09-poc-vs-mvp.md) | What are we actually trying to prove? |
| 10 | [Priority](./layers/10-priority.md) | Why this, why now, why us |
| 11 | [Phased Implementation](./layers/11-phased-implementation.md) | How do we ship without betting everything? |
| 12 | [Go-to-Market](./layers/12-go-to-market.md) | Can we reach, convert, and retain customers? |

---

## How To Use It

### Option 1 — Full pressure test (recommended for new ideas)
Run the [full pressure test prompt](./templates/full-pressure-test.md) with your idea. This runs all 12 layers in one session. Expect the conversation to take 45–90 minutes of iteration.

### Option 2 — Quick kill (for rapid triage)
Run the [quick kill prompt](./templates/quick-kill.md) first. This covers the three layers that kill the most ideas fastest — policy, market, and dependencies. If your idea survives, continue with the full test.

### Option 3 — Layer by layer
Work through each layer file individually. This is best when you've already validated some layers and only need to pressure-test specific ones.

---

## Who This Is For

- **Product Managers** who want a structured validation system they can run solo or with a team
- **Founders and indie builders** who are building with AI and want to avoid fast, expensive mistakes
- **Engineers and designers** who have started shipping ideas and want to apply PM-level thinking before committing build time
- **Anyone** who has ever shipped something nobody used and wants to understand why — and prevent it next time

---

## Document Map

| File | What it contains |
|------|-----------------|
| [FRAMEWORK.md](./FRAMEWORK.md) | How to use the layers — stage gates, sequencing, team vs solo |
| [QUICK-REFERENCE.md](./QUICK-REFERENCE.md) | The entire framework on one page |
| [ANTI-PATTERNS.md](./ANTI-PATTERNS.md) | 10 failure phrases that bypass the framework — and the questions that expose them |
| [TEAM-FACILITATION.md](./TEAM-FACILITATION.md) | Running the framework in sync workshops, async reviews, and challenge sessions |
| [GLOSSARY.md](./GLOSSARY.md) | Every term used in the framework, defined plainly |

**Industry addenda** (extend specific layers for regulated sectors):
- [Fintech](./layers/addenda/02-compliance-legal-fintech.md) — FCA, PSD2, AML/KYC, Consumer Duty, BaaS costs
- [Healthtech](./layers/addenda/02-compliance-legal-healthtech.md) — MHRA, SaMD, NHS procurement, clinical safety

**Worked examples:**
- [AI legal meeting summariser](./examples/sample-idea-walkthrough.md) — Conditional Go
- [Consumer habit app](./examples/consumer-habit-app.md) — No Go (killed at Layer 3)
- [B2B developer security tool](./examples/b2b-developer-security-tool.md) — Conditional Go
- [Freelance marketplace](./examples/marketplace-prompt-engineers.md) — No Go (category timing)
- [AI competitor intelligence agent](./examples/ai-agent-competitor-intelligence.md) — Conditional Go

## The Philosophy

> *Speed without a kill mechanism isn't velocity. It's expensive iteration on ideas that should have been stopped earlier.*

The companies hiring PMs fastest right now aren't the ones struggling to build. They're the ones that built fast, shipped often, and are now learning — expensively — that speed without judgment isn't a strategy.

This repo is the judgment layer.
