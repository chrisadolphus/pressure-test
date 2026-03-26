# Layer 07 — Performance & Scale

## What This Layer Tests

Whether the product holds up under real-world usage — specifically whether it degrades, breaks, or becomes economically unviable when it starts working at the volume, load, and usage patterns it was designed for. Some products work beautifully in a prototype and collapse the moment they encounter real users, real data volumes, or real concurrent usage.

This layer also tests the specific failure modes of AI-assisted products: latency, consistency, cost per query, and what happens when the AI gets it wrong at scale.

---

## The Prompt

```
I am pressure-testing a product idea at the Performance & Scale layer. Your role 
is to act as a critical infrastructure and systems analyst. Your job is to identify 
every way this product could degrade, fail, or become unviable under real usage 
conditions.

The key question at this layer is: does this product break when it works?

Here is the idea:
[Paste your one-paragraph idea description here]

Expected usage patterns:
[e.g. 1,000 concurrent users, 10,000 API calls per day, 500MB average file size, 
real-time response required, batch processing acceptable, etc.]

Scale target:
[What does "successful" look like at 12 months, 24 months? How many users, 
requests, data volume?]

Current infrastructure approach:
[Cloud provider, serverless, self-hosted, third-party services, etc.]

Now pressure-test this idea across the following performance and scale dimensions:

---

1. LOAD AND CONCURRENCY
- What is the expected peak load — not average load, but the highest concurrent 
  usage scenario the product must handle?
- What happens to the product's performance, reliability, and cost at peak load?
- Is there a usage pattern (time of day, end of month, viral sharing event) 
  that could create sudden, unexpected spikes? How does the architecture handle 
  sudden 10x or 100x load?
- Are there bottlenecks in the architecture — single points that don't scale 
  horizontally — that would throttle performance under load?
- What is the behaviour when load exceeds capacity? Does the product fail 
  gracefully (queuing, degraded mode) or catastrophically (downtime, data loss)?

2. LATENCY AND RESPONSIVENESS
- What response time does the user experience today in the prototype or design?
- What response time will users experience under expected production load?
- What is the user's tolerance for latency in this specific use case? 
  (A real-time collaboration tool has different latency requirements than a 
  nightly report generator.)
- Are there latency-sensitive parts of the workflow that current technology 
  cannot reliably meet? (e.g. sub-100ms requirements, real-time video processing)
- If AI inference is in the critical path: what is the p95 latency of the 
  AI call under production conditions, and is that acceptable?

3. DATA VOLUME AND STORAGE SCALE
- What is the expected data volume at launch, at 12 months, and at scale?
- Does the data model and storage architecture scale proportionally with usage, 
  or does cost and complexity grow faster than usage?
- Are there query patterns (search, aggregation, real-time analytics) that 
  become prohibitively expensive or slow at scale?
- What is the data retention strategy — and what is the storage cost of that 
  strategy at full scale?
- If the product handles user-generated content: what are the storage, processing, 
  and moderation requirements at scale?

4. AI COST AND CONSISTENCY AT SCALE
- If the product uses AI inference: what is the per-query or per-user cost 
  of AI calls at the expected usage volume?
- Does that cost remain within the unit economics of the business at scale, 
  or does AI cost become the dominant cost line that makes the product 
  unviable?
- Is AI response quality consistent across the full range of inputs the 
  product will encounter in production — or does quality degrade for 
  edge cases, unusual inputs, or non-English languages?
- What is the failure rate of the AI component (errors, timeouts, 
  hallucinations, unhelpful responses) and how does that affect the 
  user experience at scale?
- If the AI model is updated or changed by the provider: is there a 
  regression testing process to ensure product behaviour doesn't change 
  unexpectedly?

5. RELIABILITY AND AVAILABILITY
- What is the required availability of this product? (99.9% uptime = 
  8.7 hours downtime per year; 99.99% = 52 minutes)
- What are the single points of failure in the current architecture — 
  components whose failure would take down the entire product?
- What is the disaster recovery plan? If the primary datastore is 
  corrupted or deleted, what is the recovery time objective (RTO) 
  and recovery point objective (RPO)?
- How are third-party dependency outages handled? If the primary 
  API dependency goes down, does the product degrade gracefully 
  or fail completely?
- What is the on-call and incident response plan at scale?

6. SECURITY AT SCALE
- As the user base grows, does the product's attack surface grow 
  proportionally? Are there specific security risks that become 
  more serious at scale (e.g. a target-rich environment for 
  credential stuffing, DDoS, data scraping)?
- Is there a risk of abuse at scale — users exploiting the product 
  in ways that weren't anticipated at small volumes?
- How is authentication and authorisation handled at scale? Are there 
  permission or access control models that break down when user 
  counts or organisation sizes increase?
- If the product handles sensitive data: what are the data isolation 
  guarantees between customers, and how are those guaranteed at scale?

7. OPERATIONAL COMPLEXITY
- What does the operational burden of running this product look like 
  at 10x current scale? What new tooling, staffing, or processes are required?
- Is the product observable at scale — are there metrics, logs, and 
  alerts that would surface performance degradation before it affects users?
- Are there manual operational processes that work at small scale 
  but become bottlenecks at larger scale (e.g. manual customer onboarding, 
  manual data review, manual support ticket triage)?
- What does the infrastructure cost growth curve look like? Does cost 
  scale linearly, sub-linearly (good), or super-linearly (dangerous) 
  with usage?

---

VERDICT: Pass / Conditional Pass / Fail

CRITICAL SCALE RISKS: The specific performance or infrastructure issues 
that represent the most serious risk at target scale.

UNIT ECONOMICS AT SCALE: An assessment of whether the infrastructure 
and AI costs remain viable as the user base grows.

ARCHITECTURE RECOMMENDATIONS: Specific changes to the current approach 
that would reduce scale risk — without requiring the changes to happen 
before launch, but ensuring they're planned.

LOAD TESTING REQUIREMENTS: Specific tests that should be run before 
launch to validate performance assumptions.
```
