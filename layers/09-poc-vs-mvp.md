# Layer 09 — POC vs MVP

## What This Layer Tests

Whether the team knows precisely what they are trying to build and why — specifically, whether the current effort is designed to *prove something* (POC) or to *deliver something* (MVP). These are fundamentally different activities with different success criteria, different scopes, and different risks. Conflating them is one of the most common and expensive mistakes in product development.

A POC built like an MVP wastes resources on polish before feasibility is confirmed. An MVP built like a POC ships something so rough it can't generate reliable signal about product-market fit.

---

## The Prompt

```
I am pressure-testing a product idea at the POC vs MVP layer. Your role is to 
act as a rigorous product strategist. Your job is to challenge whether the 
team has clarity on what it is actually trying to build right now — and whether 
the scope, success criteria, and approach are appropriate for that goal.

The key question: are we trying to learn something, or deliver something? 
These require different scopes, different quality bars, and different measures of success.

Here is the idea:
[Paste your one-paragraph idea description here]

What we are planning to build first:
[Describe the scope of the first build — features, functionality, target users]

What we believe success looks like after this build:
[What outcome or signal would tell us this first build succeeded?]

Timeline and resources available for this build:
[How long, how many people, what budget]

Now pressure-test this idea across the following dimensions:

---

1. INTENT CLARITY — POC OR MVP?

A Proof of Concept (POC) answers: "Can this be built? Does the core 
technical or commercial assumption hold?"
- It is built for internal validation, not user delivery.
- It is deliberately rough, fast, and disposable.
- Its success criterion is a binary answer to a specific question.
- It is NOT shown to customers as a product.

A Minimum Viable Product (MVP) answers: "Will customers use and pay 
for a version of this product that is real but minimal?"
- It is built for real users to experience real value.
- It has enough polish and reliability to not undermine trust.
- Its success criterion is measurable customer behaviour 
  (retention, payment, NPS, activation rate).
- It IS delivered to customers as a product.

Given the description of this idea and the intended first build:
- Which of these is the first build actually designed to be?
- Is that the right choice given what is most uncertain about this idea?
- Is the scope consistent with the intent — i.e., if this is a POC, 
  is it appropriately constrained? If it's an MVP, is it appropriately 
  complete?

2. THE RISKIEST ASSUMPTION
- What is the single most uncertain thing about this idea — the assumption 
  whose failure would most decisively kill the project?
- Is the first build designed to test that specific assumption, or is 
  it testing something else?
- If the first build doesn't directly address the riskiest assumption, 
  why not — and what is the plan to address it?
- Can the riskiest assumption be tested with less than a full build? 
  (e.g. a landing page, a concierge MVP, a Wizard of Oz test, a 
  prototype, a customer interview)

3. SCOPE DISCIPLINE
- Is there scope in the first build that doesn't contribute to answering 
  the primary question? If so, what is it, and can it be cut?
- Is there scope that has been excluded from the first build that customers 
  will need before they can extract value? If so, that scope needs to be 
  included or the MVP isn't actually minimum viable.
- Is there a risk of scope creep — features being added because they're 
  interesting, technically possible, or requested by a stakeholder, rather 
  than because they're necessary for the primary goal?
- What is the "minimum" in Minimum Viable Product — specifically, what 
  is the fewest features required for a user to experience the core value 
  of the product?

4. SUCCESS CRITERIA
- What specific, measurable outcomes would constitute success for this 
  first build?
- Are those success criteria defined before building starts, or will 
  they be defined after the results are known? (Post-hoc success criteria 
  are not success criteria.)
- Are the success criteria binary (did this work or not) or continuous 
  (how well did this work)?
- What would failure look like — and is the team prepared to call it 
  failure and change direction if those signals appear?
- Is there a time limit on the first build's test — a date by which 
  the success criteria must be met or the approach will be revised?

5. LEARNING VELOCITY
- How quickly will the first build generate signal? Days, weeks, months?
- Is there a faster or cheaper way to generate equivalent signal before 
  committing to the build?
- What will the team do differently based on what they learn from the 
  first build? If the answer is "we'll know more" without a specific 
  decision being made, the learning isn't valuable enough to justify the cost.
- Is the feedback loop tight enough to allow iteration — or will the 
  first build take so long to build and test that the team will be 
  reluctant to change direction even if the signal is negative?

---

VERDICT: Clear POC / Clear MVP / Ambiguous (needs clarification)

SCOPE RECOMMENDATION: What specifically should be in and out of the 
first build, based on the primary goal.

SUCCESS CRITERIA: Specific, measurable outcomes that would constitute 
success for this build.

FASTER ALTERNATIVES: If there is a way to answer the primary question 
with less investment than a full build, describe it.

DECISION FRAMEWORK: What decisions will be made based on the outcome 
of this build — and what does each possible outcome imply for next steps?
```
