# Quick Kill — Rapid Triage Prompt

Use this when you have a new idea and want to determine within 10–15 minutes whether it's worth investing time in a full pressure test. This covers the three layers that kill the most ideas fastest.

**If your idea survives this triage, run the [full pressure test](./full-pressure-test.md).**  
**If it doesn't, stop here. You just saved days or weeks.**

---

## When to Use This

- You have a new idea and haven't done any validation yet
- You want to quickly filter a backlog of ideas before deciding which ones to develop further
- You need to make a rapid go/no-go decision with limited time
- You want to kill obvious non-starters before presenting ideas to stakeholders

---

## The Prompt

```
I have a product idea I need to pressure-test rapidly. Run through the three 
fastest kill tests and give me a clear verdict on whether this is worth 
investigating further.

Your job is to find fatal flaws, not validate the idea. Be direct. Don't soften.
If this idea should be killed, say so clearly and explain why.

THE IDEA:
[One paragraph description: what it is, who it's for, what problem it solves]

---

KILL TEST 1 — POLICY & LEGAL (5-minute check)

Is there anything that would immediately prevent this product from being 
built, operated, or adopted?

Check for:
- Obvious platform policy violations (App Store, Google Play, major APIs)
- Requirements for licences or regulatory approvals that are genuinely 
  difficult to obtain (banking licence, medical device approval, 
  financial adviser registration)
- Fundamental conflicts with data protection law (GDPR/CCPA) 
  where no lawful basis exists
- Industry regulations that would require the product to be fundamentally 
  redesigned before it could legally operate

Verdict: Clear / Risky / Blocked
If blocked: what specifically kills it?

---

KILL TEST 2 — MARKET REALITY (5-minute check)

Is there concrete evidence that a real, accessible market exists?

Check for:
- Is there evidence this problem exists beyond the builder's own experience?
  (search volume, forum complaints, existing products, industry research)
- Are people currently paying for anything that partially addresses this 
  problem? If not, why not?
- Is there a specific, nameable type of person who has this problem 
  acutely enough to pay to solve it?
- Is the market growing or contracting? What is the direction of travel?
- Is there a well-entrenched incumbent with a structural moat that 
  makes entry genuinely difficult?

Verdict: Clear / Uncertain / No Market
If no market: what specifically is missing?

---

KILL TEST 3 — DEPENDENCY & COST (5-minute check)

Can this product be built and operated within a viable cost structure?

For this to pass, all three must be true:
1. The core functionality can be built using accessible technology 
   and services — no dependencies that don't exist, aren't accessible, 
   or require capabilities not yet available
2. The estimated cost of running this product (infrastructure, APIs, 
   AI inference, third-party services) per user is less than 40% of 
   the intended revenue per user
3. There is no single dependency whose pricing, availability, or terms 
   could unilaterally kill the business if changed

Estimate:
- What is the likely monthly cost per user to operate this product?
- What is the intended price per user per month?
- What percentage of revenue does operating cost represent?

Verdict: Clear / Marginal / Unviable
If unviable: what specifically makes the economics impossible?

---

OVERALL QUICK KILL VERDICT

Three possible outcomes:

PROCEED TO FULL TEST: All three kill tests pass. This idea has survived 
rapid triage and is worth the investment of a full 12-layer pressure test.

CONDITIONAL: One or more kill tests raised risks that need fast investigation 
(not months — days) before proceeding. Specify what needs to be resolved.

KILL: One or more kill tests found a fatal flaw. Describe exactly what 
killed it and what would have to change for the idea to be revisited.

Don't hedge. Give me a clear verdict.
```

---

## Interpreting Results

**Proceed to Full Test**  
The idea has no obvious fatal flaws in the fastest kill zones. This doesn't mean it's a good idea — it means it's worth the investment of deeper investigation. Run the full 12-layer pressure test next.

**Conditional**  
Something needs to be resolved quickly before proceeding. Common conditional outcomes:
- "Check whether this use case is permitted under [specific API's] terms of service"
- "Confirm whether this requires FCA registration before proceeding"
- "Find three examples of customers who have paid for something adjacent to this"

Set a 48-hour timer on conditional tasks. If you can't resolve them in 48 hours, treat it as a kill.

**Kill**  
Stop. Document exactly what killed the idea and under what conditions it could be revisited. Some kills are permanent (regulatory framework makes it impossible). Some are temporary (technology doesn't exist yet, but might in 12 months). Know which kind you have.

---

## The Most Common Quick Kill Outcomes

**Most common Policy/Legal kills:**
- Requires financial services licence
- Core use case prohibited by App Store guidelines
- Fundamental GDPR violation with no design-around

**Most common Market kills:**
- No evidence anyone has ever paid for this type of solution
- Market exists but is dominated by a platform-native feature (meaning a large platform has already built this for free)
- Problem is real but not painful enough — people have accepted it and won't pay to fix it

**Most common Dependency/Cost kills:**
- AI cost per user exceeds 40–50% of intended revenue per user at realistic usage levels
- Core functionality requires a third-party API that prohibits commercial use
- Infrastructure cost grows super-linearly with usage, making scale the enemy of profitability
