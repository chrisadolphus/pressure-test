# Layer 08 — Dependencies & Cost

## What This Layer Tests

Whether the product is financially viable to operate — specifically whether the cost of the APIs, services, infrastructure, and tools it depends on is compatible with the revenue model and budget available. This is the layer that kills ideas quietly and late: the product works, users like it, the market is real — and the third-party service that makes it function costs more than the business can ever generate at any realistic usage level.

This layer also tests vendor risk: what happens to the product if a critical dependency changes its pricing, restricts its API, or disappears.

---

## The Prompt

```
I am pressure-testing a product idea at the Dependencies & Cost layer. Your role 
is to act as a rigorous financial and vendor risk analyst. Your job is to identify 
every external dependency this product relies on, quantify the cost of those 
dependencies at different usage scales, and assess whether the unit economics 
of the product are viable.

The core question at this layer: is there a version of this product that can be 
operated profitably — or at least sustainably — given the cost structure of its 
dependencies?

Here is the idea:
[Paste your one-paragraph idea description here]

Intended pricing model:
[e.g. £29/month per user, £199/month per team, freemium with paid tier at £49/month, 
usage-based at £0.05 per query, one-time purchase at £299, etc.]

Known dependencies:
[List every API, SaaS tool, AI model, data provider, infrastructure service, 
and third-party component you know this product will use]

Available budget:
[Monthly operating budget available, or investment runway]

Expected initial user scale:
[Users or customers in month 1, month 6, month 12]

Now pressure-test this idea across the following dependency and cost dimensions:

---

1. DEPENDENCY MAPPING
- For each dependency identified: what specific functionality does this product 
  rely on it for? Is that a core capability (the product cannot function without 
  it) or an enhancement (the product is degraded but functional without it)?
- Are there dependencies that haven't been identified yet — capabilities the 
  product requires that will need a third-party solution?
- For each dependency: is it the only viable option, or are there alternatives 
  that provide similar functionality at different price points or with different 
  terms?
- What is the maturity and stability of each dependency? Is it a well-established 
  service with a track record, or a newer service that could change significantly?

2. COST MODELLING AT SCALE
For each critical dependency, estimate the cost at:
- 100 users / 1,000 API calls per month
- 1,000 users / 10,000 API calls per month
- 10,000 users / 100,000 API calls per month

For each scale point:
- What is the total cost of all dependencies per month?
- What is the cost per user or cost per transaction?
- What must the revenue per user or per transaction be to cover dependency 
  costs alone (before any other costs)?
- At what scale does dependency cost become the largest line item in 
  the cost structure?

3. AI COST SPECIFICALLY (if applicable)
- What is the cost per API call or per token for each AI service being used?
- What is the expected number of AI calls per user per month based on 
  the intended usage pattern?
- What is the total AI cost per user per month at each scale scenario?
- What percentage of the intended revenue per user does AI cost represent?
  (If AI cost exceeds 20–30% of revenue, the unit economics are fragile.)
- Is there a usage pattern (e.g. a power user who queries the AI 500 times 
  per day) that would make individual customers unprofitable?
- Are there AI model choices at different price/performance tradeoffs that 
  could reduce cost without unacceptably degrading quality?

4. UNIT ECONOMICS ANALYSIS
- At the intended price point, what is the gross margin per user after 
  all direct variable costs (dependencies, hosting, per-user tooling)?
- Is that gross margin sufficient to support the business — typically 
  60–80% for SaaS, lower for marketplace or services-heavy models?
- At what user or revenue scale does the business reach break-even on 
  variable costs alone (before fixed costs like salaries)?
- Is there a pricing model that would produce healthier unit economics — 
  e.g. usage-based pricing that passes AI costs to heavy users, tiered 
  pricing that allows a more profitable premium segment, or a per-seat 
  model that predictably caps per-customer cost?

5. VENDOR RISK ASSESSMENT
For each critical dependency:
- What is the risk that this vendor changes its pricing in a way that 
  would materially affect unit economics? Has it done so before?
- What is the risk that this vendor restricts or removes API access 
  for this use case? (Check the terms of service carefully for 
  prohibited uses, competitive clauses, or discretionary access 
  revocation rights.)
- What is the lock-in created by depending on this vendor? How much 
  work would it take to replace this dependency with an alternative 
  if the vendor became unviable?
- If this vendor was acquired, shut down, or pivoted away from this 
  product area, what is the contingency?
- Are any dependencies in the same competitive space as this product — 
  i.e., could a dependency vendor become a competitor and restrict 
  access?

6. BUDGET VIABILITY
- What is the total monthly operating cost of this product at launch 
  (before revenue)?
- What is the total monthly operating cost at 6 months, assuming 
  the growth trajectory planned?
- Is the available budget sufficient to fund operations until the 
  product reaches a revenue level that covers variable costs?
- What is the burn rate trajectory, and is there a credible path 
  to sustainability within the available runway?
- Are there costs that are being deferred or not yet accounted for 
  (e.g. customer support tooling, analytics, security tooling, 
  compliance tools, legal, accounting)?

7. COST REDUCTION PATHWAYS
- If the current cost structure is not viable, what are the specific 
  levers available to reduce costs?
  - Switching to lower-cost AI models for certain tasks
  - Caching common AI responses to reduce repeat API calls
  - Building internal capabilities to replace expensive external services
  - Renegotiating pricing at scale (volume discounts, enterprise agreements)
  - Restructuring the product to reduce dependency on expensive capabilities
- At what revenue or usage scale do volume discounts or enterprise pricing 
  become available from key vendors?
- Is there a version of this product with a significantly leaner cost 
  structure that still delivers the core value proposition?

---

VERDICT: Pass / Conditional Pass / Fail

UNIT ECONOMICS SUMMARY: The current gross margin per user and what it 
needs to be to build a viable business.

CRITICAL COST RISKS: The specific dependencies whose cost trajectory 
could make this product unviable.

VENDOR RISK SUMMARY: The dependencies with the highest vendor risk 
and the contingency for each.

COST REDUCTION ACTIONS: Specific changes to the product or technology 
approach that would improve unit economics.

BUDGET RUNWAY ASSESSMENT: Honest assessment of whether the available 
budget is sufficient to reach viability.
```

---

## The Number That Kills the Most Ideas at This Layer

**AI cost as a percentage of revenue per user.**

Take the intended monthly price per user. Calculate the expected AI API cost per user per month based on realistic usage. If AI cost is more than 30% of revenue at the usage levels that make the product valuable, the unit economics are extremely difficult to make work.

Example:
- Product price: £15/month per user
- Expected usage: 200 AI queries per user per month
- AI model cost: £0.04 per query
- Total AI cost per user: £8/month
- AI cost as % of revenue: 53%

That product has a fundamental cost problem. It either needs to be priced higher, needs a cheaper AI approach, needs to reduce per-user AI consumption, or needs to not be built.
