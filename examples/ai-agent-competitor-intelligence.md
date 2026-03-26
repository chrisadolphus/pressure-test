# Example Walkthrough — AI Agent for Autonomous Competitor Intelligence

This example shows how the framework applies to a fully AI-native product — one where the AI is not a feature layer on top of a traditional product, but where the AI agent IS the product. This category is growing fast and failing fast for reasons that this walkthrough surfaces.

**The idea being tested:**  
An autonomous AI agent that continuously monitors competitor activity — tracking pricing changes, product updates, job postings, press releases, customer reviews, and social signals — and delivers a weekly briefing with analysis and strategic implications to the product and marketing teams at SaaS companies. No human in the loop after setup. Priced at £299/month per team.

---

## Quick Kill Results

**Layer 1 — Policy: CONDITIONAL**  
The agent scrapes publicly available competitor data. This is a policy and legal grey area. Most websites have Terms of Service that explicitly prohibit automated scraping. Enforceability varies — but if a competitor or a data source sends a cease-and-desist, the product's core data collection method may be disrupted. Additionally, LinkedIn, Glassdoor, and several other sources relevant to job posting monitoring actively block scrapers. The product needs a legal opinion on its data collection methods before launch.

**Layer 2 — Legal: CONDITIONAL**  
Web scraping legality is unsettled across jurisdictions. The US hiQ v. LinkedIn case established that scraping publicly accessible data may be permissible, but the decision is narrow and fact-specific. In the UK and EU, database rights and the Computer Misuse Act create additional complexity. The product should not be built on the assumption that all scraping is legally permissible — a legal review of the specific data sources and methods is required.

**Layer 3 — Market: PASS**  
Competitor intelligence is a real, established category with proven willingness to pay. Crayon, Klue, Kompyte, Crayon, and Battlecards are all funded companies in this space, confirming market existence. The differentiation angle — fully autonomous, no human curation required, lower price point — addresses a real gap (most tools require significant manual input to generate value). The target customer (product and marketing teams at SaaS companies) is specific and reachable.

**Quick Kill Verdict: Conditional — proceed to full test**

---

## Full Pressure Test

### Layer 4 — Domain: CONDITIONAL

**Root cause analysis:**  
The stated problem is "competitor intelligence takes too much time to collect and synthesise." The root cause is "product and marketing teams need to make decisions informed by competitive context, but the cost of maintaining that context is high relative to the frequency with which it directly influences decisions."

The product addresses the symptom (collection time) correctly. But the root cause surfaces a more important question: *how often does competitive intelligence actually change a decision?* If the answer is "rarely — most decisions are driven by customer feedback and internal priorities, not by what competitors are doing," the value of the automation is lower than assumed.

**Domain constraint: analyst quality vs analyst quantity**  
The value of competitor intelligence is not in the volume of signals collected — it is in the interpretation. A human analyst who has spent six months tracking a specific competitor has contextual knowledge (past positioning, leadership changes, strategic direction, customer sentiment patterns) that a fresh AI analysis each week cannot replicate. The product must address this: does weekly autonomous briefing replace the human analyst, or does it provide inputs that still require human synthesis?

### Layer 5 — Customer: CONDITIONAL

**User vs buyer:**  
User: product managers and marketing managers who consume the briefing  
Buyer: VP Product, VP Marketing, or CMO who approves the subscription

Alignment is reasonable — the buyer also benefits directly from the intelligence.

**Critical customer risk: Trust in AI-generated strategic analysis**  
This is the most important customer risk for this product. Product and marketing leaders are being asked to make strategic decisions based on AI-generated analysis. The tolerance for errors in this context is low — one significantly wrong competitive assessment that influences a bad decision will permanently damage trust in the product, regardless of the quality of subsequent output.

The trust question must be designed for explicitly:
- How does the product communicate uncertainty in its analysis?
- What is the process when a user knows a briefing contains a factual error?
- Is there any human review in the loop, even lightweight?

**Interview questions:**
1. "When was the last time competitor activity directly changed a product or marketing decision you made? Walk me through it."
2. "How do you currently stay informed about competitor activity, and what does that cost in time per week?"
3. "If an AI tool gave you a weekly competitive briefing, how would you decide whether to trust its analysis on a specific claim?"
4. "What would have to be in a competitive briefing for you to share it with your CEO without verifying it yourself?"
5. "What's the worst thing that could happen if the competitive briefing was wrong about something important?"

### Layer 6 — Technology Feasibility: CONDITIONAL

**Core technical risks:**

1. **Data source reliability and coverage**  
The product's value is proportional to the completeness and freshness of the data it collects. Many critical competitor signals are behind walls the agent cannot access: internal Slack communities, private beta announcements, sales conversations, analyst briefings, customer success interactions. The briefing will systematically miss the intelligence that is most valuable and most hidden. This creates a risk that users discover the briefing is incomplete for the signals they actually care about.

2. **AI hallucination in competitive analysis context**  
LLMs are known to confidently produce incorrect factual claims. In a competitive intelligence context, a hallucinated "competitor launched feature X" claim is not just inaccurate — it could directly influence product decisions. The product needs a robust factual grounding mechanism (every claim in the briefing must be traceable to a specific source) and this is technically non-trivial.

3. **Prompt to decision chain**  
The product is asking AI to go from raw signals (job postings, pricing pages, review sites) to strategic implications. This is a multi-step reasoning chain that is vulnerable to compounding errors. Each reasoning step introduces uncertainty, and the final output is the product of many uncertain steps.

**Recommended POC:**  
Before building the full autonomous pipeline, test the output quality manually. Have a human researcher gather competitor signals for three test companies for one month. Feed those signals to an AI and generate weekly briefings. Have five target customers rate the accuracy, relevance, and actionability of those briefings. If the average rating is below 3.5/5, the AI output is not yet good enough to support autonomous deployment.

### Layer 7 — Performance & Scale: PASS

Web scraping and AI synthesis are inherently asynchronous. Weekly briefings tolerate hours of processing time. No real-time latency requirements. At the target scale (hundreds of SaaS teams), infrastructure is standard. Manageable.

### Layer 8 — Dependencies & Cost: CONDITIONAL

**Cost model per team per month (monitoring 5 competitors):**
- Web scraping infrastructure: ~£15/team/month
- AI synthesis (5 competitors × 4 weeks × ~10,000 tokens/synthesis): £8/team/month  
- Data enrichment sources (Clearbit, LinkedIn, G2, etc.): £20–40/team/month
- **Total variable cost: ~£45–60/team/month**

**Intended price: £299/team/month**  
**Gross margin: ~80%** — acceptable, though lower than pure SaaS due to data costs.

**Critical vendor risk: Data source disruption**  
The product depends on accessing competitor data from sources that actively work to prevent automated access. G2, LinkedIn, Glassdoor, and App Store reviews all have bot detection and scraping countermeasures. If multiple sources simultaneously increase blocking effectiveness, the product's data quality degrades materially. This is not a theoretical risk — it has happened to multiple competitor intelligence tools.

Mitigation: partnership with a legitimate data provider (Bombora, G2 API, LinkedIn API) reduces legal and technical scraping risk but increases data costs significantly.

### Layer 9 — POC vs MVP: PASS

**Recommended structure:**

**POC (3 weeks):** Manual simulation — human researcher + AI synthesis for 3 test companies, 4 consecutive weeks. Success criterion: 4/5 target customers rate the output as "more useful than my current process" after 4 weeks.

**MVP (10 weeks):** Semi-automated pipeline. Automated collection from 5–7 reliable sources. Human QA review of each briefing before delivery. 15 design partners. Success criterion: 12/15 renew past week 8; average NPS >40.

**Phase 3:** Full automation with spot-check QA. Remove human review from standard pipeline. Expand to 10+ sources.

### Layer 10 — Priority: PASS

Competitor intelligence tooling is an established category with growing demand from SaaS teams. The autonomous angle is differentiating. No timing pressure to rush, but no reason to delay — the window for a well-executed product in this space is real.

### Layer 11 — Phased Implementation: PASS

Phase architecture is logical. The POC specifically tests the highest risk (output quality and user trust) before infrastructure investment. The semi-automated MVP de-risks data source reliability before full automation. Each phase gate is specific.

### Layer 12 — Go-to-Market: CONDITIONAL

**Positioning gap:**  
"AI competitive intelligence" is becoming crowded. The positioning must be more specific: not "AI competitive intelligence" but "the only competitor tracker that requires zero ongoing maintenance." The value proposition is time savings, not just intelligence quality — and the message to buyers should lead with the time cost of their current process, not the quality of the AI output.

**Channel:**  
Product Hunt + SaaS community distribution (Indie Hackers, Product-Led Growth community, Lenny's Newsletter) is appropriate for the self-serve motion. The £299/month price is high enough to support outbound email to relevant buyers (VP Product, VP Marketing at SaaS companies of 20–200 employees) but low enough that outbound must be high-volume automated rather than field sales.

**LTV:CAC concern:**  
At £299/month, assuming 12-month average lifetime and 80% gross margin, LTV = £2,870.  
At a typical outbound email CAC of £150–300, LTV:CAC = 10:1 to 19:1 — strong.  
But 12-month assumed lifetime may be optimistic for a product in a competitive intelligence category that historically sees significant churn when users don't see intelligence translate to decisions. Conservative 6-month lifetime brings LTV to £1,435 and LTV:CAC to 5:1 — still viable but requires monitoring.

---

## Final Summary

**Overall Verdict: CONDITIONAL GO**

| Layer | Result | Key Issue |
|-------|--------|-----------|
| Policy | Conditional | Web scraping legal grey area; cease-and-desist risk |
| Legal | Conditional | Jurisdiction-specific scraping legality; database rights |
| Market | Pass | Established category; clear differentiation angle |
| Domain | Conditional | Analyst context depth vs weekly fresh analysis |
| Customer | Conditional | Trust in AI strategic analysis is critical design requirement |
| Technology | Conditional | Hallucination risk + data source access reliability |
| Performance | Pass | — |
| Dependencies | Conditional | Data source disruption is the primary vendor risk |
| POC vs MVP | Pass | Clear phase structure |
| Priority | Pass | — |
| Phased Impl. | Pass | — |
| Go-to-Market | Conditional | Positioning needs sharper "zero maintenance" angle; churn rate assumption |

**Top 3 Risks:**
1. AI hallucination in competitive analysis produces a high-profile error that destroys user trust before the product can build a track record
2. Key data sources increase scraping countermeasures, degrading the quality of the product's core inputs
3. Users find the briefing interesting but not actionable — it doesn't influence decisions, so it doesn't justify renewal

**Recommended next actions:**
1. Get a legal opinion on the specific scraping approach for the five core data sources — 1 week, ~£1,000
2. Run the 4-week manual POC with 5 real potential customers — this answers the output quality question definitively
3. Interview 10 VP Product / VP Marketing at SaaS companies specifically on the question: "when did competitive intelligence last change a decision?" — understand how much the intelligence is actually used before building the engine

**Kill criteria:**
- Manual POC: fewer than 3/5 customers rate weekly briefing as "more useful than current process"
- Legal opinion: core data sources are clearly off-limits under applicable law with no viable alternative
- Customer interviews: competitive intelligence rarely influences decisions — the problem being solved has lower value than assumed
