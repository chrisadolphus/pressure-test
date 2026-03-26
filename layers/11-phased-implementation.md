# Layer 11 — Phased Implementation

## What This Layer Tests

Whether there is a credible, sequenced plan for getting this product from idea to launch — and beyond — without betting everything on a single build. Phased implementation is not a project plan. It is a learning architecture: a sequence of decisions, each informed by the outcome of the previous one, that progressively reduces risk while building towards the full vision.

Products that skip this layer tend to be built in one large bet. They take too long, cost too much, launch into an environment that has changed, and have no mechanism for course-correction along the way.

---

## The Prompt

```
I am pressure-testing a product idea at the Phased Implementation layer. Your role 
is to act as a critical product and delivery strategist. Your job is to pressure-test 
whether there is a credible, risk-aware plan for building and shipping this product — 
one that generates learning at each stage, limits the cost of being wrong, and 
creates genuine decision points rather than a single irreversible commitment.

Here is the idea:
[Paste your one-paragraph idea description here]

What we currently believe the full product looks like:
[Describe the complete vision — all features, all user types, full scope]

What we believe the first version looks like:
[Describe the intended first release]

Timeline we have in mind:
[Overall timeline to first release and subsequent phases]

Team and resources available:
[Team size, composition, budget per phase]

Now pressure-test this idea across the following phased implementation dimensions:

---

1. PHASE ARCHITECTURE
- Can this product be broken into meaningful phases — where each phase 
  delivers standalone value and generates signal that informs the next phase?
- Is the proposed first phase truly the smallest version that delivers 
  core value — or has scope accumulated that could be deferred?
- Does each phase have a clear hypothesis it is testing and a clear 
  decision it enables? (e.g. "Phase 1 tests whether users will engage 
  with AI-generated summaries before we invest in personalisation in Phase 2")
- Are the phases genuinely sequential — where Phase 2 decisions depend 
  on Phase 1 outcomes — or are they arbitrary divisions of a single build?
- Is there a gate between each phase — a specific outcome that must be 
  achieved before the next phase is funded and started?

2. PHASE 1 SCOPE AND DEFINITION
- What is the core value hypothesis of Phase 1? In one sentence: 
  "We believe that [specific user] will [specific behaviour] because [specific reason]."
- What is the minimum feature set required to test that hypothesis?
- What is explicitly out of scope for Phase 1 — and what is the risk 
  that excluding those elements prevents the hypothesis from being tested?
- What does the user experience of Phase 1 look like from the user's 
  perspective — including the parts that are rough, manual, or incomplete?
- Is Phase 1 deliverable within the available resources and timeline? 
  If not, what gets cut?

3. RISK DISTRIBUTION ACROSS PHASES
- What are the three highest-risk elements of this product?
- At what phase is each risk resolved — and is that phase early enough 
  to avoid investing heavily before the risk is understood?
- Is there a risk that Phase 1 avoids the hardest problems (because they 
  are hard) and leaves them for Phase 2 or 3, by which point significant 
  investment has been committed?
- Are there risks that can only be resolved by real user behaviour in 
  production — and is the plan to get to production fast enough to resolve 
  them before they become costly?

4. DEPENDENCY AND SEQUENCING
- Are there technical, regulatory, partnership, or infrastructure dependencies 
  that must be resolved before Phase 1 can launch?
- Are those dependencies within the team's control, or are they external 
  and uncertain?
- Is there a critical path — a sequence of work where one element blocks 
  all subsequent progress — and is that path clearly identified and resourced?
- Are there elements that should be built in parallel to avoid sequential 
  bottlenecks?

5. FEEDBACK AND ITERATION LOOPS
- How will learning be captured between phases? What metrics, user research, 
  or behavioural signals will inform the Phase 2 scope decision?
- Who is responsible for interpreting phase outcomes and making the 
  go/no-go decision for the next phase?
- Is there a structured retrospective process built into the plan — 
  not just "we'll review results" but a defined process for capturing 
  what was learned and how it affects the next phase?
- What is the fastest possible feedback loop for Phase 1? Can users 
  experience the core value in hours or days of first use, or does 
  value only emerge over weeks?

6. GO-TO-MARKET PHASING
- Is the go-to-market plan phased in parallel with the product plan — 
  starting with a small, specific audience for Phase 1 and expanding 
  as the product matures?
- What is the specific audience for Phase 1 — not "our target market" 
  but a named set of users or a specific channel through which they 
  will be reached?
- Is Phase 1 a closed beta, an open beta, or a general release? What 
  are the implications of each for the quality of feedback and the 
  cost of supporting users?
- What commitments, if any, are being made to Phase 1 users — and 
  are those commitments compatible with the product's maturity at launch?

7. RESOURCE AND BUDGET PHASING
- Is the budget allocated phase by phase with gates, or is the full 
  budget committed upfront to the complete vision?
- If phase gates exist: what specifically must be achieved to unlock 
  the next phase budget?
- Is the resource plan realistic — does it account for the time and 
  capacity consumed by supporting Phase 1 users while building Phase 2?
- Are there resource requirements in later phases that are not yet 
  funded — and is that gap understood and planned for?

8. FAILURE MODES AND PIVOTS
- If Phase 1 fails to achieve its success criteria, what are the 
  specific options available?
  - Pivot the product direction
  - Pivot the customer segment
  - Pivot the go-to-market approach
  - Reduce scope and extend the test
  - Shut down
- Is the team and organisation prepared to make one of those decisions 
  if Phase 1 generates a negative signal?
- What is the sunk cost exposure at the end of Phase 1 — and is that 
  an amount the organisation can absorb while changing direction?

---

VERDICT: Pass / Conditional Pass / Fail

PHASE 1 RECOMMENDATION: The recommended scope, success criteria, 
and timeline for Phase 1 based on this analysis.

PHASE GATE CRITERIA: The specific outcomes that must be achieved 
at each gate before the next phase is authorised.

RISK MAP BY PHASE: Which risks are resolved at each phase, and 
which risks persist into later phases.

TIMELINE AND RESOURCE ASSESSMENT: An honest view of whether the 
proposed timeline and resources are realistic for the proposed scope.

WHAT "GOOD" LOOKS LIKE: A clear description of what success looks 
like at the end of Phase 1 — in user behaviour terms, not feature delivery terms.
```

---

## The Most Important Question at This Layer

**"If Phase 1 generates a clear negative signal, will the team actually change direction?"**

The value of phased implementation is entirely dependent on the willingness to act on the signal each phase generates. A plan with phases but no real gates — where Phase 2 is started regardless of Phase 1 outcomes — is not a phased plan. It is a single bet divided into instalments.

Before finalising the implementation plan, confirm that the decision-making authority and the organisational will to call a phase a failure and change direction actually exists.
