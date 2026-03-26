# Example Walkthrough — AI Meeting Summariser for Legal Teams

This example shows how the pressure-test framework is applied to a real product idea. It demonstrates what a rigorous analysis looks like at each layer, including what kills, what passes, and what survives with conditions.

**The idea being tested:**  
An AI-powered meeting summariser and action item tracker, specifically designed for in-house legal teams at mid-sized UK companies. It transcribes meetings, generates structured summaries, identifies action items and owners, and stores them in a searchable archive.

---

## Quick Kill Results

**Layer 1 — Policy: CONDITIONAL**  
No immediate platform kills. However, enterprise IT policies at legal departments are typically extremely strict about routing any meeting content (which often contains privileged information) through external cloud services. This is a deployment risk, not a product kill — but it affects the go-to-market significantly. Legal teams are the hardest enterprise segment to sell into on data grounds.

**Layer 2 — Legal: CONDITIONAL**  
Meetings in legal teams frequently contain legally privileged content. The legal question of whether routing privileged communications through a third-party AI service waives privilege is unresolved in UK law and varies by jurisdiction. This needs a formal legal opinion before proceeding. Not necessarily a kill, but not something to assume away.

**Layer 3 — Market: PASS**  
In-house legal teams are a real, under-served market for productivity tooling. Manual note-taking in meetings is a genuine pain. The segment is growing (in-house legal team growth has outpaced external counsel growth for a decade). There is willingness to pay — legal operations software is a recognised category with established vendors. The beachhead is specific and accessible.

**Quick Kill Verdict: Conditional**  
Two conditions to resolve before proceeding:
1. Get a legal opinion on privilege implications in the UK context
2. Identify 5 in-house legal teams willing to discuss their current meeting workflow (to validate the pain and the procurement path)

---

## Full Pressure Test Results

### Layer 4 — Domain: CONDITIONAL

**Root cause analysis:**  
The stated problem is "legal teams waste time on manual meeting notes." The Five Whys reveals the root cause is actually "in-house legal teams are under-resourced relative to their workload, and administrative tasks take time away from substantive legal work." The AI summariser addresses a symptom of that root cause.

**This is acceptable** — addressing a symptom can still create real value, as long as the value is sufficient relative to the cost and complexity. The risk is that removing this particular symptom only marginally improves the underlying problem, and the product delivers less value than assumed.

**Domain gap identified:**  
Legal meeting summaries are not generic. They require understanding of matter references, legal terminology, action item types (instructions to external counsel, regulatory deadlines, litigation milestones). A generic summariser will produce outputs that experienced lawyers find inadequate and won't trust. Domain-specific fine-tuning or prompt engineering is required.

### Layer 5 — Customer: CONDITIONAL

**User vs buyer split:**  
User: junior lawyers and legal operations staff who take notes.  
Buyer: Head of Legal Operations or General Counsel.  
These are different people with different motivations. The user wants to save time. The buyer wants to reduce risk and demonstrate ROI on legal operations investment. The product needs to speak to both.

**Willingness to pay:**  
Legal operations is an established budget category. Mid-sized UK companies with in-house legal teams of 5–20 typically have £20K–£80K/year budgets for legal operations tooling. Willingness to pay is real — but procurement is slow (3–9 month sales cycles are common) and requires IT security review.

**Customer acquisition risk:**  
Legal teams don't respond to inbound marketing. They buy through referrals, legal operations communities (CLOC, ACC), and trusted peer recommendations. Building a sales motion that reaches this audience is a significant go-to-market challenge that needs to be planned before the product is built.

### Layer 6 — Technology Feasibility: CONDITIONAL

**Core technical risks:**  
1. Speaker diarisation (identifying who said what in a meeting) is technically challenging and degrades with more speakers, background noise, and non-native English accents. Legal meetings often have external counsel on calls who may speak quickly in technical language. Quality may be insufficient.
2. Legal-domain accuracy of AI summaries needs to be validated. General-purpose LLMs may miss nuance, mischaracterise legal positions, or summarise privileged strategy in ways that create risk.
3. Integration with calendar and meeting platforms (Teams, Zoom) requires API access — and enterprise Teams deployments often have admin restrictions that prevent third-party integrations without IT approval.

**Recommended POC before full build:**  
Test transcription quality and summarisation accuracy on 20 real legal meetings (anonymised) before committing to the full product. This is a 2-week experiment, not a multi-month build.

### Layer 7 — Performance & Scale: PASS

At the scale relevant to this product (hundreds to low thousands of enterprise users), performance and scale are not the primary risk. Meeting recordings are typically 30–90 minutes. Processing happens asynchronously. AI inference costs and latency are acceptable at this scale. Standard cloud infrastructure handles it comfortably.

One risk: if real-time transcription during live meetings becomes a required feature (rather than post-meeting processing), the latency and reliability requirements change significantly.

### Layer 8 — Dependencies & Cost: CONDITIONAL

**Cost model (per user, per month):**
- Transcription: ~£0.006/minute of audio → 5 meetings × 45 min = 225 min → £1.35/user/month
- AI summarisation: ~£0.003 per summary × 5 meetings = £0.015/user/month  
- Storage: negligible at this scale
- **Total variable cost: ~£1.37/user/month**

**Intended price: £35–£50/user/month** (enterprise legal ops pricing tier)

**Gross margin: ~96%** — this passes comfortably.

**Vendor risk:**  
Heavy dependency on OpenAI or Anthropic for summarisation. If pricing changes significantly or accuracy degrades with model updates, the product is affected. Mitigation: build model-agnostic architecture from the start.

### Layer 9 — POC vs MVP: PASS (with clear definition)

**Recommended structure:**

**POC (weeks 1–2):**  
Test AI summarisation quality on real legal meeting transcripts. Success criterion: 4 out of 5 in-house lawyers rate the summary as "accurate enough to use" on their own meetings. If this fails, the product doesn't work — stop here.

**MVP (weeks 3–10):**  
Closed beta with 3–5 in-house legal teams. Manual onboarding. Upload-based (no live meeting integration yet). Core features only: transcription, summary, action item extraction, basic search. Success criterion: 3 of 5 teams use it for >50% of their meetings for 4 consecutive weeks.

### Layer 10 — Priority: PASS

This is a real market, a real problem, technically achievable, and financially viable. If the team is specifically focused on legal operations tooling, this is a legitimate priority. The main caveat is the long enterprise sales cycle — this is not a fast-growth consumer product. Expectations about growth rate need to be set accordingly.

### Layer 11 — Phased Implementation: PASS

**Phase 1 (POC — 2 weeks):** AI quality validation on real transcripts. Go/no-go gate: 80% accuracy on legal summaries.

**Phase 2 (Closed MVP — 8 weeks):** 5 design partners. Upload-based. Manual onboarding. Go/no-go gate: 3/5 teams activate and retain for 4 weeks.

**Phase 3 (Private Beta — 12 weeks):** 20 teams. Automated onboarding. Calendar integration. Go/no-go gate: NPS >40, 70% month-2 retention.

**Phase 4 (General Availability):** Full go-to-market through legal operations communities.

---

## Final Summary

**Overall Verdict: CONDITIONAL GO**

| Layer | Result | Key Issue |
|-------|--------|-----------|
| Policy | Conditional | Enterprise IT/data policies in legal |
| Legal | Conditional | Privilege implications need legal opinion |
| Market | Pass | Real, accessible, willing to pay |
| Domain | Conditional | Generic summaries insufficient; legal-specific quality needed |
| Customer | Conditional | Long sales cycles; specific GTM needed |
| Technology | Conditional | Transcription quality needs POC validation |
| Performance | Pass | No scale risks at target size |
| Dependencies | Pass | Viable unit economics |
| POC vs MVP | Pass | Clear phase definition |
| Priority | Pass | Legitimate priority for focused team |
| Phased Implementation | Pass | Credible phase structure |

**Top 3 Risks:**
1. Legal privilege implications may require on-premise deployment or legal structural changes that significantly increase cost and complexity
2. AI summarisation quality in legal domain may not be sufficient without significant fine-tuning investment
3. Enterprise sales cycle length means this is an 18–24 month path to meaningful revenue — is the team and budget prepared for that?

**Recommended Next Actions (next 2 weeks):**
1. Get a formal legal opinion on privilege and cloud processing in the UK context — 3 days, ~£500
2. Source 20 anonymised legal meeting transcripts and test AI summarisation quality — 5 days
3. Have 5 conversations with in-house legal operations staff about their current meeting workflow — 5 days in parallel
4. Map the IT security requirements at 3 target companies — 3 days

**Kill Criteria:**
- Legal opinion concludes that privilege waiver is likely — kill unless on-premise deployment is viable within budget
- POC testing shows <60% accuracy on legal summaries with standard prompting — kill unless fine-tuning investment is available
- Customer interviews reveal the problem is not felt acutely by decision-makers (only by the juniors who take notes) — kill or pivot to a different buyer
