# Layer 06 — Technology Feasibility

## What This Layer Tests

Whether the product can actually be built — with the current state of the technology, by the team that exists, within the constraints of time and resources available. This layer separates ideas that are technically possible in principle from ideas that are technically achievable in practice.

Technology feasibility failures often arrive late and expensively. A team spends months building towards a capability that doesn't exist yet, or hits a fundamental limitation in the underlying technology that was never validated, or discovers that the third-party API they're building on doesn't support the core use case.

---

## The Prompt

```
I am pressure-testing a product idea at the Technology Feasibility layer. Your 
role is to act as a critical technical advisor. Your job is to identify every 
technical assumption that hasn't been validated, every technology risk that could 
prevent this product from being built as described, and every area where the 
intended approach may not be achievable with current technology, tools, or team.

Do not assume that because something is theoretically possible it is practically 
achievable. Be specific about limitations, timelines, and unknowns.

Here is the idea:
[Paste your one-paragraph idea description here]

Core technical approach (as currently understood):
[Describe the main technology components, integrations, and technical approach]

Team technical capabilities:
[Be honest about what skills and experience are available]

Technology components I know will be required:
[List key technologies, APIs, frameworks, AI models, databases, etc.]

Now pressure-test this idea across the following technology dimensions:

---

1. CORE TECHNICAL ASSUMPTIONS
- What are the critical technical assumptions this product is built on — things 
  that must be true for the product to work as designed?
- Which of these assumptions have been validated through a proof of concept, 
  prototype, or prior art — and which are theoretical?
- What is the single most technically uncertain element of this product? What 
  happens to the product if that element turns out to be harder, slower, more 
  limited, or more expensive than assumed?
- Are there any parts of this product that have never been built before at any 
  scale? What does that imply for development risk and timeline?

2. AI AND ML FEASIBILITY (if applicable)
- If this product uses AI or machine learning: what specific capability is 
  the product relying on, and has that capability been demonstrated in the 
  specific domain and context this product operates in?
- What are the known limitations of the AI model or approach being used 
  (hallucination, reasoning errors, domain-specific accuracy, latency, 
  context window limits, etc.) — and does the product design account for them?
- What training data, fine-tuning, or domain adaptation is required? Is that 
  data available, accessible, and of sufficient quality?
- What is the expected accuracy, reliability, or quality of the AI output — 
  and at what accuracy/reliability threshold does the product become viable 
  or unviable?
- How will the product handle AI errors or outputs the user doesn't trust? 
  Is there a graceful fallback?
- Is the AI capability being relied upon stable, or is it a rapidly changing 
  frontier where today's working approach may be superseded or deprecated?

3. THIRD-PARTY DEPENDENCIES
- What external APIs, services, platforms, or data sources is this product 
  dependent on for its core functionality?
- For each critical dependency: does the API or service support the specific 
  use case required, at the required volume, with the required latency?
- What are the documented limitations of each dependency — rate limits, 
  data access restrictions, supported file types, geographic restrictions, 
  SLA guarantees?
- Has the integration with each critical dependency been prototyped or 
  tested, or is it assumed to work based on documentation?
- What happens to the product if any critical dependency is deprecated, 
  changes its API, or becomes unavailable?

4. TECHNICAL COMPLEXITY AND BUILD RISK
- Is the technical architecture of this product well-understood and 
  straightforward to implement — or does it involve novel approaches, 
  complex integrations, or significant technical risk?
- What are the highest-risk technical components from a build perspective 
  (not just "it's hard" but specifically: what makes it hard, what could 
  go wrong, how long could it take)?
- Are there technical problems this product will need to solve that don't 
  have well-established patterns or solutions?
- What is the realistic build timeline for a working MVP, and what are 
  the assumptions that timeline is based on?
- What is the probability that the build timeline will slip, and by how much?

5. TEAM CAPABILITY
- Does the team have the specific technical skills required to build this 
  product — not general software skills, but the specific expertise needed 
  (e.g. ML engineering, mobile development, embedded systems, security 
  engineering, data engineering)?
- Are there technical skill gaps that would require hiring, contracting, 
  or a significant learning curve? What is the timeline and cost implication?
- Has the team built anything of comparable technical complexity before? 
  What does that track record suggest about execution risk?
- Are there areas where the team's technical assumptions may be over-optimistic 
  because they haven't worked at this layer of the stack before?

6. INTEGRATION AND ECOSYSTEM
- What existing systems, tools, or data sources will this product need to 
  integrate with — and has the complexity of those integrations been assessed?
- Are the integration targets well-documented with stable APIs, or are they 
  legacy systems, poorly documented APIs, or tools known for breaking changes?
- Does this product need to interoperate with security architectures 
  (SSO, directory services, firewalls, data loss prevention tools) that 
  could create significant integration complexity?
- What is the long-term integration maintenance burden — how often do these 
  integrations require updates when upstream systems change?

7. TECHNOLOGY RISK HORIZON
- Is any core technology component at risk of becoming obsolete, being 
  discontinued, or being superseded in the next 2–3 years?
- Is there a risk that a technology platform shift (e.g. a new AI model 
  capability, a new operating system version, a platform policy change) 
  could invalidate the technical approach before the product reaches scale?
- Are there open-source projects or platform-native features being built 
  that would commoditise the core technical differentiation of this product?

---

VERDICT: Pass / Conditional Pass / Fail

CRITICAL TECHNICAL RISKS: The specific technical unknowns or limitations 
that represent the highest build risk.

VALIDATION REQUIRED BEFORE PROCEEDING: Specific technical experiments or 
prototypes that should be completed before committing to the full build.

BUILD COMPLEXITY ASSESSMENT: An honest estimate of build complexity and 
the main factors that could cause timeline or scope deviation.

TECHNOLOGY BETS: The specific technology choices this product is making 
that could prove right or wrong — and the implication of each.
```
