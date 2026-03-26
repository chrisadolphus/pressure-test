# Anti-Patterns Library

These are the most common ways teams bypass the pressure-test framework — consciously or not. Each anti-pattern has a signature phrase, an explanation of why it's dangerous, and the specific question that exposes it.

If you hear yourself or a teammate saying any of these, stop. Run the corresponding layer.

---

## 1. "We'll figure out the legal stuff later"

**What it sounds like:**  
"We're too early to worry about compliance." / "Let's get traction first, then clean it up." / "Plenty of companies launched before they had their legal house in order."

**Why it's dangerous:**  
Some legal problems are fixable retroactively with effort and cost. Others are not — they require the product to be fundamentally redesigned, the business model to change, or the product to be shut down. The companies that "figured it out later" either got lucky, operated in jurisdictions with weak enforcement, or quietly pivoted away from the non-compliant behaviour before anyone noticed. The ones that didn't are case studies in how not to build a company.

More specifically: data protection violations aren't just regulatory risk — they're user trust risk. When a product is caught doing something it shouldn't with user data, the damage to user trust is permanent.

**The question that exposes it:**  
*"If a regulator looked at what this product does today, would they have a problem with it? Not in theory — specifically, which regulation, which clause, which lawful basis?"*

**Run:** Layer 02 — Compliance & Legal

---

## 2. "The market is huge — even 1% is enough"

**What it sounds like:**  
"The global project management market is £12 billion. We only need 1% of that." / "There are 50 million small businesses in the US — if we capture 0.1%, that's 50,000 customers."

**Why it's dangerous:**  
1% of a large market is not a strategy. It's an arithmetic exercise that obscures the real question: how do you get from zero customers to that 1%? What is the acquisition path? What does customer 1 look like, customer 100, customer 10,000? Large market size does not mean the market is accessible. It does not mean customers are willing to switch. It does not mean the competitive dynamics allow a new entrant to win any of that market.

This anti-pattern is especially dangerous because it feels rigorous — there are numbers, there is research, there is a market sizing slide. But the numbers are doing no analytical work. They're providing false comfort.

**The question that exposes it:**  
*"Name ten specific companies or people who would pay for this today, explain exactly why they'd choose this over their current solution, and describe how you'd reach them."*

If you can't name ten specific potential customers with specific reasons, the market thesis hasn't been validated — it's been assumed.

**Run:** Layer 03 — Market, Layer 05 — Customer

---

## 3. "Users told us they'd pay for it"

**What it sounds like:**  
"We interviewed 20 people and they all said they'd definitely use this." / "Everyone we've talked to loves the idea." / "We showed it to people and they were excited."

**Why it's dangerous:**  
People say they'd pay for things they won't pay for all the time. It's not dishonesty — it's the difference between imagining a future behaviour and committing to it. The question "would you use this?" is almost always answered with optimism. The question "will you pay £30/month for this right now, here is the checkout link?" is answered with reality.

The research literature on this is consistent: stated preference (what people say they'd do) and revealed preference (what people actually do) diverge dramatically, especially for new products that require behaviour change.

**The question that exposes it:**  
*"Have any of the people you spoke to given you money, signed a letter of intent, or agreed to be a design partner with contractual commitment? If not, you have expressions of interest, not validated demand."*

**Run:** Layer 05 — Customer (specifically Section 5: Willingness and Ability to Pay)

---

## 4. "We don't have any real competitors"

**What it sounds like:**  
"Nothing exists that does exactly what we're building." / "We searched and couldn't find a direct competitor." / "Our combination of X and Y is unique."

**Why it's dangerous:**  
The absence of direct competitors usually means one of three things:
1. The market doesn't exist (the problem isn't painful enough to support a business)
2. Others have tried and failed (the market exists but has structural barriers)
3. The competition is indirect — spreadsheets, manual processes, existing tools used in non-obvious ways

"No competitors" is a warning sign, not a green light. Real, large markets almost always have some form of existing solution, even if it's imperfect. The question is not "does a direct competitor exist?" but "how do people solve this problem today, and why is our solution better enough to justify switching?"

**The question that exposes it:**  
*"How do your target customers solve this problem today? Include everything: spreadsheets, manual processes, workarounds, other tools used in non-obvious ways, simply not solving it. Now explain why a customer would abandon their current approach for yours."*

**Run:** Layer 03 — Market (Section 3: Competition and Substitutes)

---

## 5. "AI will get better by the time we launch"

**What it sounds like:**  
"The current model can't quite do this, but GPT-5 / Claude 4 / the next generation will." / "We're building for where AI is going, not where it is." / "The technology is almost there."

**Why it's dangerous:**  
Two compounding problems:

First, you cannot build a product on a technology that doesn't exist yet. Timelines for AI capability improvements are genuinely unpredictable — the "six months away" breakthrough has been six months away for years in some areas. A product whose core value depends on capabilities that don't exist is a bet on a specific technology roadmap you don't control.

Second, when AI does improve, the improvement is available to everyone simultaneously — including well-resourced incumbents who can integrate the new capability faster than a cash-constrained startup. The competitive advantage from "being ready when AI is good enough" rarely materialises because the incumbents are also ready.

**The question that exposes it:**  
*"Does this product deliver meaningful value with today's AI capabilities? If not, what is the specific capability gap, what evidence is there that it will close in the timeframe required, and what happens to the business if it doesn't close on that schedule?"*

**Run:** Layer 06 — Technology Feasibility

---

## 6. "Let's just start with the MVP and see what happens"

**What it sounds like:**  
"We'll build something quick and learn from it." / "Move fast and iterate." / "We don't need to overthink this — let's just ship."

**Why it's dangerous:**  
In isolation, "start with an MVP" is good advice. In practice, this phrase is most commonly used to avoid the harder work of defining what the MVP is for, what it needs to prove, and what decision will be made based on its outcome. An MVP without defined success criteria is not a learning tool — it is a build with no accountability.

The question "what did we learn from the MVP?" almost always has a post-hoc answer shaped by whatever the MVP produced, not a pre-hoc hypothesis that was either confirmed or refuted. That's not learning. That's confirmation bias with extra steps.

**The question that exposes it:**  
*"Before we build: what specific outcome would cause us to change direction after the MVP? Write it down now, before we see the results. If you can't write it down, we don't have success criteria — we have a build plan."*

**Run:** Layer 09 — POC vs MVP

---

## 7. "The team is really excited about this"

**What it sounds like:**  
"The whole team is energised by this idea." / "People are working on this in their spare time." / "There's a lot of internal momentum."

**Why it's dangerous:**  
Team excitement is a leading indicator of motivated execution. It is not evidence of market need, technical feasibility, or business viability. Some of the most committed, talented teams in the history of startups have worked on ideas that the market didn't want. Team enthusiasm is necessary but deeply insufficient.

More dangerously: team excitement can suppress internal dissent. When everyone is excited, the person who raises a concern about market size or unit economics is the one raining on the parade. This makes critical questions less likely to be asked, and less likely to be taken seriously when they are.

**The question that exposes it:**  
*"If the team were equally excited about three different ideas, what criteria would you use to choose between them? Apply those criteria to this idea now — not the fact that you're excited about it, but the criteria themselves."*

**Run:** Layer 10 — Priority

---

## 8. "A big company would acquire us for this"

**What it sounds like:**  
"Salesforce would buy something like this." / "This is exactly what [large platform] is missing." / "The exit strategy is acquisition."

**Why it's dangerous:**  
Large companies acquire products that have proven user bases, proven technology, or proven market positions. They very rarely acquire ideas. Building a product primarily as an acquisition target — rather than as a business that creates genuine value — leads to product decisions optimised for appearing attractive to an acquirer rather than for serving customers. Those decisions are usually different decisions.

More practically: an acquisition that "would obviously happen" almost never does. M&A pipelines are complex, slow, and subject to strategic changes that have nothing to do with the product's quality.

**The question that exposes it:**  
*"If acquisition never happens — if this must succeed as a standalone business — does the economics of this product make sense? If not, why are we building it?"*

**Run:** Layer 03 — Market, Layer 08 — Dependencies & Cost

---

## 9. "We'll figure out the business model later"

**What it sounds like:**  
"Right now we're focused on growth." / "We'll monetise once we have users." / "Revenue is a phase 2 problem."

**Why it's dangerous:**  
This anti-pattern has been validated by a small number of very high-profile outliers (Twitter, Instagram) who grew without a monetisation model and figured it out later. What is not visible is the vastly larger number of products that grew without a monetisation model and never figured it out.

More specifically: monetisation is not separate from product design. The way a product makes money shapes what it optimises for, what data it collects, what user behaviours it encourages, and what user behaviours it discourages. Retrofitting a business model onto a product that was designed without one requires redesigning the product — sometimes fundamentally.

**The question that exposes it:**  
*"Who pays for this product, how much, and why? If the answer is 'we don't know yet,' what is the plan for finding out, and what happens to the product if the answer turns out to be 'nobody pays enough'?"*

**Run:** Layer 03 — Market (Section 5: Willingness to Pay), Layer 08 — Dependencies & Cost

---

## 10. "This is our unfair advantage"

**What it sounds like:**  
"We have access to unique data that nobody else has." / "Our team has domain expertise nobody else can replicate." / "We have an existing distribution channel that gives us a head start."

**Why it's dangerous:**  
Not because advantages don't exist — they do. But because "unfair advantage" is often claimed for things that are neither unfair nor advantage:

- "Unique data" that is actually available to competitors or will be once the market develops
- "Domain expertise" that is individually held and would leave with a single person
- "Distribution channel" that requires significant negotiation to activate and whose terms could change
- "First mover advantage" in a market where being first doesn't actually create a moat

**The question that exposes it:**  
*"If a well-funded competitor launched a version of this product tomorrow with a team of 20 experienced people, how long would it take them to neutralise your advantage? If the answer is less than 18 months, you don't have a durable moat — you have a head start."*

**Run:** Layer 03 — Market (Section 3: Competition and Substitutes)
