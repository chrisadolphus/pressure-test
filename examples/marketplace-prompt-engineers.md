# Example Walkthrough — Freelance Marketplace for AI Prompt Engineers

This example shows how the framework applies to a two-sided marketplace — one of the most structurally difficult product categories to build, because it requires solving the chicken-and-egg problem of supply and demand simultaneously.

**The idea being tested:**  
A marketplace connecting businesses with vetted freelance AI prompt engineers — specialists who design, optimise, and maintain prompts for enterprise AI deployments. Businesses post projects; prompt engineers bid; the marketplace takes a 15% commission. Vetting includes a skills assessment and portfolio review.

---

## Quick Kill Results

**Layer 1 — Policy: PASS**  
No platform policies are violated. Standard freelance marketplace model. GDPR requirements for handling personal data of both buyers and sellers are standard and addressable.

**Layer 2 — Legal: CONDITIONAL**  
Two issues. First, the marketplace must determine whether it is a labour broker (regulated in some jurisdictions) or a technology platform (less regulated). UK IR35 rules create complexity when businesses engage freelancers — the marketplace may be seen as facilitating employment relationships and could face obligations it doesn't anticipate. Second, vetting and skills assessment may create implied warranties about the quality of talent — the terms of service must carefully disclaim responsibility for work quality while remaining usable.

**Layer 3 — Market: FAIL**

This is where the idea dies — and the reason is structural, not superficial.

**The category may not exist yet — or may already be over.**

Prompt engineering as a distinct, paid specialisation is in a transitional state. In 2022–2023, it emerged as a genuine skill gap — businesses needed help getting useful outputs from AI models, and the people who could do this reliably commanded real rates. By 2024–2025, three things happened simultaneously:

1. **AI models improved dramatically.** The gap between a well-crafted prompt and a mediocre one narrowed significantly as models became better at interpreting intent. The specialist value of prompt engineering — knowing how to coax a specific output from a model — diminished as the models required less coaxing.

2. **Tools commoditised prompt optimisation.** Products like DSPy, PromptLayer, and built-in model playground tools automated significant portions of what prompt engineers did manually. The work that required 10 hours of iteration can now be done in 1 hour with better tools.

3. **The skill became ubiquitous.** Prompt engineering is now taught in online courses, covered in YouTube tutorials, and built into the onboarding of every major AI product. The barrier to entry dropped from "specialist expertise" to "30 minutes of reading."

The result: the market for specialist freelance prompt engineers is either contracting (as the skill commoditises) or transitioning upwards (towards AI systems design and implementation, which is a broader skill set than prompt engineering). A marketplace built specifically around prompt engineering as a discrete billable service risks being built for a moment that is passing.

**Quick Kill Verdict: FAIL at Layer 3**

The timing risk is significant enough to prevent investment in the full build. The market may be real but it is directionally weakening, not strengthening.

---

## The Pivot That Might Pass

**Option A: Broaden to AI implementation specialists**  
Instead of prompt engineers specifically, a marketplace for freelance AI implementation specialists — people who design, deploy, and optimise AI integrations in business workflows. This is a growing category (businesses want AI but lack implementation expertise) and is not yet commoditised. The risk: the category is broader and harder to vet, so quality assurance becomes the harder problem.

**Option B: Verticalize**  
A marketplace for AI specialists in a specific industry where prompt quality still matters significantly — legal document review, clinical documentation, financial modelling, or code generation review. In these domains, the difference between a well-designed and poorly-designed AI workflow is large and consequential enough that specialists command real rates. The market is smaller but the problem is more durable.

**Option C: B2B only, no marketplace**  
Rather than a marketplace, an agency model — a curated team of AI implementation specialists who deliver projects end-to-end for enterprise clients. This avoids the chicken-and-egg problem of a marketplace, has higher ACV, and allows quality control to be maintained internally. The downside: it is a services business, not a software business, with different unit economics and scaling constraints.

---

## What This Example Teaches About Layer 3 Timing

The question this example surfaces is not "does the market exist?" but "in which direction is the market moving?"

A market that exists today but is contracting is a worse investment than a market that doesn't fully exist today but is growing. Building a business that requires 18–24 months to reach meaningful scale in a market that is contracting is a bet that the contraction will stop or reverse — which requires a specific thesis, not just optimism.

The timing questions that should have been asked before committing:

1. *"Two years from now, will a business be more or less willing to pay for a specialist freelance prompt engineer than today? What drives that direction?"*

2. *"What is the trend in rates charged by prompt engineers on Upwork and Fiverr over the last 12 months? Are they going up or down?"*

3. *"Is there a version of this product that is better positioned to grow with the AI skills market rather than against the direction it's moving?"*

If those questions had been asked first — before any build — the Layer 3 failure would have been visible in a day of research, not discovered after months of building.

---

## Full Layer Summary

| Layer | Result | Reason |
|-------|--------|--------|
| Policy | Pass | — |
| Legal | Conditional | IR35, labour broker classification, implied warranty risk |
| Market | **FAIL** | Category timing risk: prompt engineering is commoditising |
| Domain | Not reached | — |
| Customer | Not reached | — |
| Technology | Not reached | — |
| Performance | Not reached | — |
| Dependencies | Not reached | — |
| POC vs MVP | Not reached | — |
| Priority | Not reached | — |
| Phased Impl. | Not reached | — |
| Go-to-Market | Not reached | — |

**Overall Verdict: NO GO in current form. Pivot options available.**

---

## The Marketplace-Specific Questions This Example Highlights

Two-sided marketplaces have a structural challenge that single-sided products don't: the chicken-and-egg problem. Layer 3 (Market) must account for this explicitly.

For any marketplace idea, add these questions to Layer 3:

**Supply side:**
- Who are the sellers/service providers?
- Why would they choose this marketplace over existing channels (Upwork, LinkedIn, direct referrals)?
- How many supply-side participants are needed before the marketplace has enough supply to attract demand?
- How will the first 50 supply-side participants be recruited?

**Demand side:**
- Who are the buyers?
- Why would they come here instead of using an existing freelance platform or recruiting directly?
- How many demand-side participants are needed before supply-side participants see enough work to stay active?
- How will the first 50 demand-side participants be acquired?

**The cold start:**
- Which side is harder to acquire — supply or demand?
- Which side should be built first — and what does that first version look like without the other side?
- Is there a "single-player mode" for the marketplace that delivers value without requiring both sides to be present simultaneously?

A marketplace that cannot answer all of these questions before building will almost certainly face a cold start problem that kills it before network effects can develop.
