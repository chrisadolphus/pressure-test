# Layer 03 — Market

## What This Layer Tests

Whether a real, accessible, and monetisable market exists for this idea — and whether the timing, competitive landscape, and demand signals support building now. This layer is where most ideas reveal themselves as solutions looking for a problem, or as real problems that are already solved.

Market failures are painful because they often arrive after significant investment. The product works. The technology is solid. The team is proud of what they built. And nobody wants it badly enough to pay for it, switch from their current solution, or change their behaviour. This layer exists to find that out before any of that investment happens.

---

## The Prompt

```
I am pressure-testing a product idea at the Market layer. Your role is to act as a 
rigorous, sceptical market analyst. Your job is to find every reason this market 
might not exist, might be too small, might be too crowded, might be too early, or 
might be structurally inaccessible. Do not help me build a business case. Help me 
find the holes in one.

Here is the idea:
[Paste your one-paragraph idea description here]

Who I believe the customer is:
[Describe in as much specificity as possible — not "SMBs" but "operations managers 
at logistics companies with 10–50 employees"]

What I believe the problem is:
[Describe the specific pain, friction, or unmet need]

What I believe the current alternatives are:
[How do people solve this today — including "they don't solve it at all"]

Now pressure-test this idea across the following market dimensions:

---

1. PROBLEM REALITY CHECK
- Is there concrete evidence that this problem exists beyond anecdote? What does 
  that evidence look like — search volume, forum complaints, failed products, 
  industry reports, customer interviews?
- How frequently does this problem occur for the target customer? Is it daily, 
  weekly, quarterly, once? Frequency directly affects willingness to pay and 
  retention.
- How acutely does the target customer experience this problem? Is it a source of 
  significant pain, moderate inconvenience, or mild annoyance? People pay to 
  relieve pain. They don't reliably pay to remove mild inconvenience.
- Is this a problem customers are aware they have, or is it a latent problem they 
  haven't named? Latent problems require market education, which dramatically 
  increases the cost of customer acquisition.
- Are there "hair on fire" signals — places where people are expressing this problem 
  desperately, paying for imperfect solutions, or building workarounds? What are they?

2. MARKET SIZE AND ACCESSIBILITY
- What is the realistic total addressable market (TAM)? Not the theoretical global 
  market, but the specific segment that actually has this problem.
- What is the serviceable addressable market (SAM) — the portion of the TAM that 
  can be reached with this product's go-to-market approach?
- What is the serviceable obtainable market (SOM) — a realistic share of SAM 
  achievable in the first 2–3 years?
- Is the market growing, stable, or contracting? What is driving the direction?
- Is the market geographically, demographically, or behaviourally concentrated 
  in ways that make it easier or harder to reach?
- Is this a market where a small number of large customers (enterprise) or a large 
  number of small customers (consumer/SMB) defines the opportunity? How does that 
  affect the economics?

3. COMPETITION AND SUBSTITUTES
- Who are the direct competitors — products that explicitly address the same problem 
  for the same customer?
- Who are the indirect competitors — products that address the problem differently, 
  or alternative behaviours (including doing nothing, using spreadsheets, hiring 
  a person, etc.)?
- What is the current market leader's position? How entrenched are they? What does 
  switching away from them require?
- What have failed competitors in this space done wrong? Is there a graveyard of 
  similar products? If so, what killed them?
- Is this a market where incumbents have structural advantages (data moats, 
  network effects, switching costs, regulatory approvals, distribution relationships) 
  that are genuinely difficult to overcome?
- What would prevent a well-resourced incumbent from copying this product if it 
  gains traction?

4. TIMING
- Why does this market exist now? What has changed recently (technology, regulation, 
  behaviour, economics) that makes this idea viable today when it wasn't before?
- Is this idea too early — is the enabling technology, behaviour, or infrastructure 
  not yet mature enough for the market to adopt it?
- Is this idea too late — has the market already consolidated around solutions, 
  making it extremely difficult to displace the established players?
- Are there macro trends (economic cycles, regulatory changes, demographic shifts, 
  technology adoption curves) that will accelerate or decelerate this market in 
  the next 3–5 years?
- If this is an AI-driven product: how quickly will the underlying technology 
  commoditise? Is there a window of competitive advantage, and how long is it?

5. WILLINGNESS TO PAY
- Have potential customers ever paid for anything that partially addresses this 
  problem? If not, why not — and what does that signal?
- What is the reference price in this category? What do customers currently spend 
  (in money, time, or resources) on the problem and its workarounds?
- What is the maximum a customer would plausibly pay for a complete solution? 
  What is the minimum price that would signal quality rather than disposability?
- Does the willingness to pay vary significantly across customer segments? Is there 
  a premium segment that would pay substantially more?
- Are there structural reasons this market resists pricing — e.g. "this should be 
  free" expectations, procurement rules that cap spend, or budget owners who don't 
  feel the pain directly?

6. DISTRIBUTION AND CUSTOMER ACQUISITION
- How does the target customer currently discover solutions to this problem? 
  What channels do they use — search, communities, referrals, salespeople, 
  conferences, publications?
- What does customer acquisition look like for this product? Is it self-serve, 
  sales-led, or partner-led?
- What is a realistic cost to acquire one customer? Is that number sustainable 
  given the expected lifetime value?
- Are there distribution advantages available — existing relationships, partnerships, 
  platforms, or communities that provide access to the target customer?
- Are there distribution barriers — hard-to-reach customers, long sales cycles, 
  complex procurement, or markets dominated by referral networks?

7. MARKET ENTRY RISK
- What is the minimum viable beachhead — the smallest, most specific market 
  segment where this product could win decisively and use that win as a platform 
  to expand?
- Is there a risk of being stuck in the beachhead — winning a small segment but 
  unable to expand because the adjacent markets have different needs, different 
  buyers, or different competitive dynamics?
- What network effects, if any, exist in this market? Does early traction compound, 
  or does every new customer require the same acquisition effort?
- What does "winning" look like in this market — and is it a winner-take-all 
  dynamic, a market with multiple viable players, or a market where niches 
  can be sustainably profitable?

---

After reviewing all seven dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

CRITICAL GAPS: Specific areas where there is no credible evidence the market 
exists as assumed.

KEY ASSUMPTIONS: The beliefs about the market that must be true for this idea 
to work, ranked by how confident you are in each.

VALIDATION EXPERIMENTS: Specific, low-cost ways to test the most uncertain 
market assumptions before investing further. (e.g. landing page with email 
capture, customer interviews, search volume analysis, community observation)

BEACHHEAD RECOMMENDATION: If the market as described is too large or diffuse, 
what is the most defensible specific entry point?
```

---

## What to Look For in the Response

**Immediate kills:**
- No evidence the problem exists at scale — only personal anecdote or assumption
- Market is genuinely too small to build a sustainable business (not "small for venture" but small in absolute terms)
- Incumbent has a structural moat that cannot be overcome without resources this project doesn't have
- Market is contracting due to a structural shift (regulation, technology, behaviour) that makes the problem disappear

**Serious risks to investigate:**
- Customers are aware of the problem but have accepted their current solution — switching cost is the challenge
- Market exists but willingness to pay is structurally low
- Go-to-market requires expensive sales motion that the economics don't support
- Timing risk — idea is plausibly early or late

**The most common market validation mistakes:**
- Using TAM as evidence of opportunity — a $50B market doesn't mean there's room for another entrant
- Confusing interest with intent — "people said they'd use it" is not the same as "people paid for it"
- Ignoring the cost of changing behaviour — the competition is often "do nothing" and that's a hard competitor to beat
- Building for yourself and assuming you represent the market
