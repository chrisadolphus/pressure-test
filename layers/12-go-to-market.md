# Layer 12 — Go-to-Market

## What This Layer Tests

Whether there is a credible, specific, and executable plan to get the product in front of the right customers — and whether the business can survive the time and cost it takes to acquire them. A product that passes all eleven previous layers can still fail here: because it couldn't be found, because the sales cycle was longer than the runway, because the distribution channel required a relationship the team didn't have, or because the pricing model created friction that killed conversion.

Go-to-market is not marketing. It is the complete system by which value is exchanged between a product and a customer — covering positioning, pricing, channel, sales motion, launch strategy, and the feedback loops that improve all of them over time.

---

## The Prompt

```
I am pressure-testing a product idea at the Go-to-Market layer. Your role is 
to act as a rigorous GTM strategist and critic. Your job is to find every 
reason the go-to-market plan might fail — channels that won't work, pricing 
that won't convert, positioning that won't land, sales motions that won't 
scale, and timing assumptions that won't hold.

Do not help me build a marketing plan. Help me find the holes in one.

Here is the idea:
[Paste your one-paragraph idea description here]

Intended customer:
[Specific description from Layer 05]

Intended pricing:
[Price, model, and rationale]

Intended primary distribution channel:
[How you plan to reach customers — SEO, paid, sales, community, partnerships, etc.]

Current stage:
[Pre-launch / just launched / early traction / scaling]

Now pressure-test this idea across the following go-to-market dimensions:

---

1. POSITIONING AND MESSAGING

- What is the single clearest statement of what this product does and 
  who it is for? Not a tagline — a specific, jargon-free sentence a 
  target customer would immediately understand and recognise themselves in.
- Is the product positioned against a specific alternative — either a 
  direct competitor or the status quo — or is it positioned in the abstract? 
  Positioning without a contrast point is not positioning.
- What is the primary reason a target customer would choose this product 
  over their current solution? Is that reason meaningful enough to overcome 
  inertia and switching cost?
- Does the messaging speak to the buyer's language and priorities, or to 
  the builder's language and priorities? (Builders talk about features. 
  Buyers talk about outcomes, risk, and cost.)
- Is there a risk of positioning in a crowded category that already has 
  strong incumbents and well-defined positioning — making it difficult to 
  stand out without significant marketing investment?
- What does the customer think they're buying? What are they actually 
  buying? Are those the same thing?

2. PRICING STRATEGY

- Is the pricing model (subscription, usage-based, one-time, freemium, 
  per-seat, per-outcome) aligned with how customers perceive and 
  experience value — or is it aligned with what is easiest to implement?
- Is the price point calibrated to the customer's reference price for 
  this category — what they currently pay for adjacent solutions? 
  If significantly higher, what justifies the premium? If significantly 
  lower, does the price signal low quality or low ambition?
- Does the pricing model create the right incentives? Does it reward 
  customers who get more value with more cost (fair) or punish heavy 
  users who generate the most value (churn risk)?
- Is there a free tier, trial, or low-friction entry point? If not, 
  what evidence exists that the target customer will pay before experiencing 
  value? If yes, what is the conversion path from free to paid, and what 
  is the evidence it will work?
- What is the annual contract value (ACV) of a single customer? Does 
  that ACV justify the sales motion required to acquire them? (A £200/year 
  customer cannot support a field sales process. A £50,000/year customer 
  can support significant sales investment.)
- Are there pricing tiers that capture different segments — a starter tier 
  for smaller customers, an enterprise tier for larger ones — or is it 
  one-size pricing that optimises for neither?

3. DISTRIBUTION AND CHANNEL

- What is the primary channel for acquiring the first 100 customers? 
  Not the eventual channel — the one that works right now, with the 
  resources available right now.
- Is that channel proven for this type of product in this category, 
  or is the channel selection based on preference rather than evidence?
- What is the realistic cost per lead and cost per acquisition in 
  the primary channel?
- Is the CAC (customer acquisition cost) sustainable relative to LTV 
  (lifetime value)? A healthy ratio is LTV:CAC of 3:1 or better. 
  What is the projected ratio for this product?
- Are there distribution advantages available — an existing audience, 
  a platform integration, a partnership, a community — that provide 
  privileged access to the target customer?
- What is the channel dependency risk? If the primary acquisition 
  channel became significantly more expensive or unavailable (e.g. 
  a Google algorithm change, an App Store policy change, a platform 
  API restriction), what is the backup channel?
- Is the product designed in a way that creates organic distribution — 
  referrals, word of mouth, virality, integrations — or does every 
  new customer require the same acquisition cost as the first?

4. SALES MOTION

- Is this product self-serve (customer discovers, tries, buys without 
  human involvement), sales-assisted (customer needs help during evaluation 
  or onboarding), or sales-led (customer will not buy without a relationship, 
  demo, and negotiation)?
- Is the intended sales motion appropriate for the ACV? Low ACV products 
  require self-serve. High ACV products can support (and often require) 
  sales investment.
- If sales-led or sales-assisted: who does the selling? Is that capacity 
  available at launch, or is there a gap between when customers need to 
  be sold and when selling resources are in place?
- What is the expected sales cycle length — from first contact to signed 
  contract or first payment? Is the runway sufficient to survive multiple 
  sales cycles before revenue arrives?
- What objections will come up in every sales conversation, and are 
  there credible responses to each?
- If enterprise: what is the procurement process — how many stakeholders, 
  what security reviews, what legal reviews, what procurement rules — 
  and has the timeline for that process been accounted for?

5. LAUNCH STRATEGY

- What does the launch event look like? Is there a specific moment — 
  a Product Hunt launch, a press release, a community post, a conference 
  announcement — or is the launch a gradual rollout?
- Who are the first users, and how are they acquired before launch? 
  A launch without a warm audience is a launch into silence.
- Is there a pre-launch waitlist, beta programme, or design partner 
  cohort that creates momentum and provides launch-day social proof?
- What is the launch goal — a specific number of sign-ups, a specific 
  revenue milestone, a specific PR outcome? Is that goal realistic 
  given the audience size and channel strength available?
- What happens the week after launch, when the launch spike fades? 
  Is there a plan for sustaining acquisition beyond the launch moment?

6. ACTIVATION AND ONBOARDING

- What does the first user session look like? How quickly does a new 
  user experience the core value of the product?
- What is the time-to-value — the duration from sign-up to the moment 
  a user first understands why the product is worth their time?
- What percentage of users who sign up are expected to reach activation? 
  (Activation = first experience of core value.) What happens to users 
  who don't activate?
- Is there an onboarding flow that guides new users to their first 
  value moment, or does the product assume users will figure it out?
- What is the expected 30-day retention rate? What drives users to 
  return after the first session?

7. FEEDBACK AND ITERATION LOOPS

- How will early customer feedback be collected systematically — not 
  just anecdotally from users who reach out, but from a representative 
  sample including users who churned without ever saying why?
- What metrics will be tracked at launch — and are those the right 
  metrics for the current stage? (Vanity metrics like page views and 
  sign-ups tell you less than activation rate, 7-day retention, 
  and revenue per user.)
- What is the process for turning customer feedback into product 
  decisions? Who owns it, how often does it happen, and how are 
  decisions documented?
- Is there a customer success or support function — even lightweight — 
  that will catch struggling users before they churn silently?

8. GTM UNIT ECONOMICS

- At the intended price and expected conversion rate, what is the 
  monthly revenue at 100 customers, 500 customers, 1,000 customers?
- What is the monthly marketing and sales spend required to reach 
  each of those milestones?
- At what customer count does the business become cash-flow positive 
  on a unit economics basis (ignoring fixed costs)?
- What is the payback period — how long until the gross profit from 
  a customer exceeds the cost to acquire them?
- Is the payback period shorter than the average customer lifetime? 
  If payback takes 18 months but average customer lifetime is 12 months, 
  the business model does not work.

---

After reviewing all eight dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

POSITIONING GAPS: Specific weaknesses in how the product is positioned 
or messaged that would reduce conversion or create confusion.

CHANNEL RISKS: The primary acquisition channel risks and what the 
backup channels are.

GTM UNIT ECONOMICS SUMMARY: CAC, LTV, LTV:CAC ratio, and payback 
period at the intended scale.

LAUNCH READINESS ASSESSMENT: What must be in place before launch 
that isn't currently in place.

FIRST 90 DAYS PLAN: The specific, sequential actions required in 
the first 90 days after launch to establish traction — not a strategy, 
but a sequence of concrete actions.
```

---

## The Number That Kills the Most Ideas at This Layer

**The LTV:CAC ratio.**

Calculate it honestly:

- **LTV** = Average revenue per customer per month × Average customer lifetime in months × Gross margin
- **CAC** = Total sales and marketing spend ÷ Number of new customers acquired

If LTV:CAC is below 1:1, you are spending more to acquire a customer than that customer will ever generate. The business is structurally unprofitable regardless of scale.

If LTV:CAC is 1:1 to 2:1, the economics are marginal. You can survive but not invest in growth.

If LTV:CAC is 3:1 or above, you have a business that can invest in acquisition and grow.

Most early-stage products don't know their LTV:CAC. That is itself a warning signal. Estimate it honestly before committing to a GTM plan.

---

## Common GTM Kills

- **The enterprise sales trap:** A product priced at £200/month that requires a 6-month enterprise sales cycle. The ACV (£2,400/year) cannot support the cost of enterprise sales. Either the price needs to go up or the sales motion needs to go self-serve.
- **The launch without an audience:** A Product Hunt launch with no warm leads, no waitlist, no community presence. Launch day produces a spike in curiosity, not customers. The week after is silence.
- **The wrong channel for the buyer:** Building SEO content to attract decision-makers who don't use search to find software — they use peer referrals, analyst reports, or trusted advisor recommendations.
- **The freemium death spiral:** A generous free tier with a weak conversion path. Users get value from free, have no urgency to upgrade, and the free tier costs real money to serve. Freemium works when free creates a genuine pain that paid resolves — not when free is simply a limited version of paid.
- **The word-of-mouth assumption:** "We'll grow organically through referrals." Organic word-of-mouth works when the product is remarkable, when users have natural opportunities to share it, and when the sharing creates value for both the sharer and the recipient. If none of those conditions exist, word-of-mouth is a hope, not a channel.
