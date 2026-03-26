# Full Pressure Test — All 12 Layers

Use this template when you want to run a comprehensive pressure test in a single AI session. This is best for new ideas where no prior validation has been done.

**Estimated session time:** 45–90 minutes of iteration  
**Recommended AI:** Claude Opus or GPT-4 (reasoning depth matters here)  
**How to use:** Copy the entire prompt below, fill in the bracketed sections, and paste into your AI assistant.

---

## Critical Instruction (Read Before Running)

Add this line at the very start of your session and repeat it if the AI starts becoming encouraging:

> *Your role throughout this conversation is to find every reason this idea might fail, be wrong, be too early, or be too expensive. You are not a supportive collaborator. You are a rigorous critic. When I present an idea, I need you to find its weaknesses, not confirm its strengths. Do not be optimistic. Do not soften risks. If an idea fails a layer, say so clearly and explain why.*

---

## The Template

```
I am running a full product pressure test across 12 validation layers. 
Your role is to act as a rigorous, sceptical product analyst. 
Find every reason this idea might fail before I build it.

Do not validate this idea. Pressure-test it.

---

THE IDEA:
[Write your idea in one paragraph using this format:
"The idea is [description]. It is for [specific customer] who currently [problem/behaviour]. 
The value it creates is [outcome]. The reason it doesn't exist yet or why ours 
would be better is [honest answer]."]

---

LAYER 1 — POLICY
Intended deployment environment: [e.g. iOS app, web app, Chrome extension, enterprise tool]
Intended user environment: [e.g. corporate employees, consumers, healthcare workers]

Test: Can this product exist and operate within the rules and constraints of 
its environment?

- What platform policies govern this product? Does it conflict with any?
- What enterprise or organisational policies could block adoption?
- Are there industry standards or governing bodies this must comply with?
- Are there operating environment constraints (hardware, network, accessibility) 
  not accounted for?
- Are any relevant policies likely to change in the next 12–24 months?

Provide: Pass / Conditional Pass / Fail + critical blockers + key risks.

---

LAYER 2 — COMPLIANCE & LEGAL
Operating jurisdictions: [e.g. UK, EU, US]
Data handled: [e.g. personal data, health data, financial data, no personal data]
User type: [e.g. consumers, businesses, employees, minors]

Test: Can this product be built and operated without violating laws or 
creating unacceptable legal liability?

- What personal data is collected and what is the lawful basis for processing it?
- Does this involve special category data (health, biometric, financial, 
  children's)? What additional obligations apply?
- Are there IP risks — open source licences, third-party content, AI training data?
- Does this product operate in a regulated industry requiring licences or approvals?
- What liability does this product create and who bears it?
- What compliance infrastructure is required at launch?

Provide: Pass / Conditional Pass / Fail + critical blockers + questions for legal counsel.

---

LAYER 3 — MARKET
Who I believe the customer is: [specific description]
What I believe the problem is: [specific pain]
Current alternatives: [how people solve this today]

Test: Does a real, accessible, and monetisable market exist?

- Is there concrete evidence this problem exists beyond anecdote?
- What is the realistic TAM, SAM, and SOM?
- Who are the direct and indirect competitors? What is their position?
- Why does this market exist now? What makes it viable today?
- What is the customer's willingness to pay — and is there evidence they've 
  paid for anything adjacent?
- How will customers be acquired, and at what cost?

Provide: Pass / Conditional Pass / Fail + critical gaps + top assumptions to validate.

---

LAYER 4 — DOMAIN
The specific problem: [describe in customer's own terms if possible]
Domain: [e.g. supply chain, healthcare admin, developer tooling]
My domain expertise level: [honest assessment]

Test: Are we solving the root cause of the pain, not just a symptom?

- Apply the Five Whys to the stated problem. Where does the chain of 
  causation lead?
- Is this a root cause or a symptom? If a symptom, does the root cause matter?
- Are there domain constraints, norms, or knowledge requirements not 
  accounted for?
- What does "solved" actually look like from the customer's daily workflow?
- Does solving this problem create any downstream problems?

Provide: Pass / Conditional Pass / Fail + root cause assessment + domain gaps.

---

LAYER 5 — CUSTOMER
Primary user: [specific, detailed description]
Buyer/decision-maker (if different): [who controls the budget]
Evidence of customer and problem: [honest assessment of evidence quality]

Test: Does a specific real person have this problem badly enough to pay to solve it?

- Is the customer definition specific enough to build for?
- How frequently and acutely do they experience this problem?
- Is the user the same as the buyer? If not, what's the path from user 
  adoption to buyer approval?
- What is the customer currently doing? What would switching require?
- What would make them pay, and how much?
- What behaviour change does adoption require?

Suggest 5 specific interview questions that would most directly test 
the most uncertain customer assumptions.

Provide: Pass / Conditional Pass / Fail + customer model risks + validation actions.

---

LAYER 6 — TECHNOLOGY FEASIBILITY
Core technical approach: [main components, integrations, AI models used]
Team technical capabilities: [honest assessment]
Known technology requirements: [APIs, frameworks, AI services, etc.]

Test: Can this product actually be built by this team with current technology?

- What are the critical unvalidated technical assumptions?
- If AI/ML is used: has the specific capability been demonstrated in 
  this domain? What are its known limitations?
- What are the limitations of each critical API or service dependency?
- Has the riskiest technical component been prototyped?
- Does the team have the specific skills required?

Provide: Pass / Conditional Pass / Fail + critical technical risks + 
validation required before full build.

---

LAYER 7 — PERFORMANCE & SCALE
Expected usage: [concurrent users, API calls per day, data volumes]
Scale target: [users at 12 months, 24 months]
Infrastructure approach: [cloud provider, serverless, etc.]

Test: Does this product hold up under real-world usage?

- What happens at 10x expected peak load?
- What are the latency requirements and can they be met in production?
- What is the data volume growth trajectory and storage cost?
- If AI is in the critical path: what is the p95 latency and failure rate?
- What are the single points of failure?
- Does infrastructure cost scale linearly, sub-linearly, or super-linearly?

Provide: Pass / Conditional Pass / Fail + critical scale risks + 
unit economics at scale.

---

LAYER 8 — DEPENDENCIES & COST
Intended pricing: [price per user/month or transaction]
Known dependencies: [every API, SaaS tool, AI model, infrastructure service]
Available budget: [monthly operating budget or runway]
Expected users: [month 1, month 6, month 12]

Test: Is this product financially viable to operate?

- For each dependency: is it core or enhancement? What are its cost tiers?
- Model the total dependency cost at 100, 1,000, and 10,000 users.
- What is the gross margin per user after variable costs?
- What is the AI cost as a percentage of revenue per user?
  (>30% is a danger signal)
- What vendor risks exist — pricing changes, API restrictions, deprecation?
- Is the available budget sufficient to reach viability?

Provide: Pass / Conditional Pass / Fail + unit economics summary + 
vendor risk assessment.

---

LAYER 9 — POC VS MVP
What we plan to build first: [scope of first build]
What success looks like: [intended outcome of first build]
Timeline and resources: [how long, how many people, what budget]

Test: Do we know what we're trying to build and why?

- Is the first build a POC (testing feasibility) or an MVP (testing adoption)?
- Is the scope consistent with that intent?
- What is the riskiest assumption — and is the first build designed 
  to test it specifically?
- What are the defined success criteria, set before building starts?
- Is there a faster or cheaper way to answer the primary question?

Provide: POC / MVP / Ambiguous + scope recommendation + 
success criteria + faster alternatives.

---

LAYER 10 — PRIORITY
Other things competing for these resources: [other projects/features/opportunities]
Strategic goals this serves: [business or product objective]
Why now: [honest reason this is being considered at this moment]

Test: Should this be built now, by this team, ahead of everything else?

- What specific strategic objective does this advance, and how directly?
- What is not being done because this is being done?
- Is there a genuine timing driver, or could this be deferred without cost?
- Is the team's confidence in the underlying assumptions sufficient to 
  justify the resource commitment?
- Is this being prioritised for strategic reasons or for less rigorous ones 
  (stakeholder enthusiasm, recency bias, technical interest, convenience)?

Provide: Build now / Build later / Don't build + priority justification + 
opportunity cost assessment.

---

LAYER 11 — PHASED IMPLEMENTATION
Full product vision: [complete scope of what this becomes]
First version: [intended first release]
Overall timeline: [time to first release and phases]
Resources: [team, budget per phase]

Test: Is there a credible, risk-aware plan for building and shipping this?

- Can this be broken into phases where each delivers standalone value 
  and generates signal for the next?
- Does Phase 1 resolve the highest risks early, or defer them?
- What are the specific gate criteria between phases?
- What is the go-to-market plan for Phase 1 — specifically who are 
  the first users and how will they be reached?
- Is the team prepared to change direction if Phase 1 generates 
  a negative signal?

Provide: Pass / Conditional Pass / Fail + Phase 1 recommendation + 
phase gate criteria + risk map.

---

---

LAYER 12 — GO-TO-MARKET
Target customer acquisition approach: [channels, sales motion, partnerships, audience]
Initial pricing model: [free, freemium, subscription, usage-based, services-led]
Retention mechanism: [why customers keep using and paying]

Test: Can this product be launched, acquired, and retained with a credible go-to-market model?

- What is the clearest entry channel for the first 100 customers?
- Is the launch motion self-serve, sales-led, partner-led, or a hybrid? Is that realistic?
- Does the pricing model fit the customer's buying behaviour and perceived value?
- What must happen in the first user session or first week for activation to occur?
- What would cause retention to fail even if acquisition works?
- Are there early signs that CAC, payback period, or onboarding friction will break the model?

Provide: Pass / Conditional Pass / Fail + GTM risks + first-customer plan + retention risks.

---

FINAL SUMMARY

After completing all 12 layers, provide:

1. OVERALL VERDICT: Go / Conditional Go / No Go

2. LAYER RESULTS TABLE:
   Layer | Result | Critical Issue (if any)
   --- | --- | ---

3. TOP 3 RISKS: The three most significant threats to this idea's success, 
   ranked by severity.

4. TOP 3 ASSUMPTIONS: The three beliefs that most need to be validated 
   before committing further resources, ranked by uncertainty.

5. RECOMMENDED NEXT ACTIONS: The 3–5 most important things to do in the 
   next 2 weeks before any build begins — specific, actionable, ordered.

6. KILL CRITERIA: The specific conditions under which this idea should 
   be abandoned entirely, even if some investment has already been made.
```
