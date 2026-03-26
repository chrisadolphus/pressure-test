# Layer 05 — Customer

## What This Layer Tests

Whether a specific, real, reachable person has this problem badly enough to pay to solve it — and whether the product is designed for the person who experiences the pain or the person who controls the budget. These are often different people, and conflating them is one of the most common and expensive mistakes in product development.

This layer also tests the assumptions baked into the customer model: who they are, how they make decisions, what they compare your product against, and what "switching" actually costs them.

---

## The Prompt

```
I am pressure-testing a product idea at the Customer layer. Your role is to act 
as a rigorous customer research analyst and devil's advocate. Your job is to 
stress-test every assumption about who the customer is, what they actually want, 
and whether they would genuinely adopt and pay for this product.

The most common failure at this layer is building for yourself, building for 
an imagined customer, or solving the problem for the person who experiences 
it while ignoring the person who has to approve and pay for it.

Here is the idea:
[Paste your one-paragraph idea description here]

Who I believe the primary user is:
[Specific description — not a persona archetype, but a real type of person 
with a real job, real constraints, real daily pressures]

Who I believe the buyer/decision-maker is (if different from the user):
[Who controls the budget or makes the adoption decision]

What I believe their core motivation is:
[Why would they want this — what outcome are they seeking?]

What evidence I have that this customer exists and has this problem:
[Be honest — anecdote, research, direct interviews, assumption, personal experience]

Now pressure-test this idea across the following customer dimensions:

---

1. CUSTOMER SPECIFICITY
- Is the described customer specific enough to build for? "Small business owners" 
  is not a customer. "Operations managers at UK-based e-commerce companies doing 
  £1M–£10M in annual revenue who currently manage returns manually in spreadsheets" 
  is a customer.
- What are the specific characteristics that define the customer — industry, role, 
  company size, geography, behaviour, technology stack, budget authority, 
  current tools?
- Is the customer definition based on who this product is easiest to build for, 
  or on who actually has the problem most acutely?
- What does the customer's workday look like? Where does the problem this product 
  solves appear in their actual workflow?

2. PAIN INTENSITY AND PRIORITY
- On a scale of importance in the customer's life, how high does this problem rank? 
  Is it something that keeps them up at night, something they complain about 
  occasionally, or something they've simply accepted?
- How often does this customer encounter this problem? Is it a daily friction, 
  a weekly frustration, or an occasional inconvenience?
- What is the current cost of the problem — in time, money, errors, stress, 
  missed opportunities? Can that cost be quantified?
- Has the customer ever tried to solve this problem before? If so, what did they 
  try, and why did it not work or stick?
- Is this a problem the customer is actively trying to solve right now — or is 
  it something they've deprioritised in favour of other concerns?

3. THE USER VS BUYER SPLIT
- Who experiences the pain (the user)?
- Who controls the budget to solve it (the buyer)?
- Who influences or approves the decision (stakeholders)?
- If the user and buyer are different: does the user have enough influence to 
  get the buyer to invest? Is there a proven path from "user loves it" to 
  "buyer approves it"?
- What does the buyer care about that is different from what the user cares about? 
  (Users care about ease of use; buyers often care about ROI, security, 
  integration, and risk management.)
- Is there a risk that the user adopts the product and the buyer cancels it — 
  or that the buyer buys the product and the user refuses to use it?

4. WILLINGNESS TO SWITCH
- What is the customer currently doing to address this problem? Include all 
  alternatives: dedicated software, manual processes, spreadsheets, outsourcing, 
  ignoring it, a competitor's product.
- What would switching to this product require? Time to migrate, retraining, 
  data transfer, workflow changes, new integrations, management approval?
- What is the emotional and organisational cost of switching — not just the 
  practical cost? Who has invested in the current approach? Who would have to 
  admit the current approach is inadequate?
- Is there a "good enough" incumbent — something that isn't perfect but is 
  entrenched because switching costs exceed the benefit of switching?
- What would make this customer switch? What would have to be true about this 
  product for the switching cost to feel worthwhile?

5. WILLINGNESS AND ABILITY TO PAY
- Has this customer ever paid for a solution to this problem? If not, why not?
- What is the reference price in this customer's mind — what do they expect 
  to pay for tools in this category?
- What budget does this customer have access to, and what approval process 
  does a purchase require?
- Is the value this product creates legible to the buyer — i.e., can it be 
  expressed as time saved, revenue generated, risk reduced, or cost avoided 
  in terms the buyer uses to make decisions?
- Are there pricing models this customer rejects on principle — e.g. annual 
  contracts, per-seat pricing, usage-based pricing — and does this product's 
  intended pricing model conflict with those preferences?

6. ADOPTION AND RETENTION RISK
- What behaviour change does this product require from the customer? Is that 
  change small and natural, or significant and disruptive?
- What is the activation moment — the first time the customer experiences the 
  core value of the product? How quickly does that moment arrive, and what 
  does the customer have to do to get there?
- What would cause a customer to abandon this product after trying it? What 
  are the most likely failure points in the early experience?
- Is this a product with natural retention (it becomes more valuable over time, 
  accumulates data, or is embedded in a workflow) or is every renewal a 
  re-evaluation?
- What does the champion for this product inside the customer's organisation 
  look like — and what happens to retention if that person leaves?

7. CUSTOMER ACQUISITION ASSUMPTIONS
- How will the first 10 customers be acquired? Not via strategy — via specific, 
  named actions. (e.g. "post in the Indie Hackers community", "cold email 
  operations managers at e-commerce companies on LinkedIn", "ask three people 
  I know who fit this profile")
- How will customers 11–100 be acquired? What channel scales from the first 10?
- What does the customer's discovery behaviour look like — how do they find 
  solutions to this type of problem? Do they search, ask peers, wait for 
  outbound, attend events, read publications?
- Is there a risk that the target customer is reachable in theory but 
  genuinely difficult to reach in practice — e.g. they don't respond to 
  cold outreach, they don't self-select into online communities, or they 
  make decisions through channels that are hard to access?

---

After reviewing all seven dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

CUSTOMER MODEL RISKS: The most dangerous assumptions in the current 
customer model, ranked by potential impact if wrong.

USER/BUYER CONFLICT RISKS: Any identified misalignment between who 
experiences the pain and who controls the decision.

WILLINGNESS TO PAY ASSESSMENT: An honest evaluation of whether this 
customer will pay for this product at a price that makes the business viable.

VALIDATION ACTIONS: Specific, concrete ways to test the most uncertain 
customer assumptions. The best validation for this layer is direct 
customer conversation — specific questions to ask are more valuable 
than general advice to "do customer discovery."

Suggest 5–7 specific interview questions that would directly test 
the most uncertain assumptions identified above.
```

---

## What to Look For in the Response

**Immediate kills:**
- The user and buyer are misaligned in a way that creates an insurmountable adoption barrier
- No evidence of willingness to pay — and the problem isn't urgent enough to create it
- The customer's switching cost is genuinely higher than the value the product delivers

**Serious risks:**
- Customer specificity is too broad — the product is trying to serve too many different customer types
- Activation is slow — value isn't experienced quickly enough to prevent churn
- Customer acquisition requires channels that are expensive, slow, or inaccessible

**The question that reveals the most:**
*"Has the customer ever paid for anything that partially solves this problem?"*

If the answer is no, the burden of proof is on the product to explain why. If the answer is yes, you have a reference price, a switching cost conversation, and confirmation that the problem is real.
