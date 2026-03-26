# Layer 04 — Domain

## What This Layer Tests

Whether you're solving the right problem — specifically, whether you're addressing the root cause of a pain or building an elegant solution to a symptom. Domain failures produce products that work exactly as designed and still don't help anyone, because the thing they fix wasn't the actual thing that was broken.

This layer also tests whether the problem domain requires expertise, relationships, or contextual knowledge that hasn't been accounted for — and whether the absence of that expertise creates blind spots in the solution design.

---

## The Prompt

```
I am pressure-testing a product idea at the Domain layer. Your role is to act as 
a domain expert and critical analyst. Your job is to question whether this product 
is solving the right problem — specifically whether it addresses the root cause of 
the pain or just a surface symptom of it. You should also identify domain-specific 
constraints, norms, and knowledge requirements that may not have been accounted for.

Be sceptical. The most common failure mode at this layer is a technically correct 
solution to the wrong problem.

Here is the idea:
[Paste your one-paragraph idea description here]

The specific problem I believe this solves:
[Describe the pain in the customer's own terms if possible]

The domain this idea operates in:
[e.g. supply chain logistics, healthcare administration, personal finance, 
developer tooling, content creation, HR management, etc.]

My level of domain expertise:
[Be honest: deep practitioner, surface familiarity, outsider with research, 
personal experience as a user, etc.]

Now pressure-test this idea across the following domain dimensions:

---

1. ROOT CAUSE ANALYSIS
- What is the stated problem this product solves? Now ask "why does that problem 
  exist?" five times in succession (the Five Whys technique). Where does the 
  chain of causation actually lead?
- Is this product solving the root cause, or is it treating a symptom that will 
  reappear or shift to a different manifestation once addressed?
- If this product successfully eliminated the specific pain it targets, what 
  would happen next in the customer's workflow? Would they be satisfied, or 
  would the next bottleneck immediately surface?
- Are there examples in this domain of previous solutions that addressed the 
  same symptom without solving the underlying problem? What happened to them?

2. PROBLEM FRAMING
- How does the customer currently describe this problem? In what terms, with 
  what language, with what level of urgency?
- Is the problem framing in this product's design based on how practitioners 
  in the domain actually experience and describe the pain — or on how an 
  outsider has interpreted it?
- Are there multiple distinct problems being conflated into one? If so, does 
  solving all of them in one product make sense, or does it create a product 
  that does several things adequately but none of them exceptionally?
- What does "solved" look like from the customer's perspective? Not from the 
  product's perspective — from the customer's. How would they know, in their 
  daily workflow, that this problem no longer exists?

3. DOMAIN CONSTRAINTS AND NORMS
- What are the established ways of working in this domain that this product 
  assumes, requires, or disrupts? Are those assumptions accurate?
- Are there domain-specific workflows, terminology, mental models, or 
  professional norms that the product design must accommodate — and has it?
- Are there non-obvious domain constraints (physical, organisational, 
  professional, cultural) that an outsider might not anticipate?
  Examples: 
  - Healthcare: clinical workflows cannot be disrupted mid-procedure
  - Legal: documents have formal requirements that cannot be altered
  - Finance: audit trails are non-negotiable, not a nice-to-have
  - Construction: solutions must work on a job site, not just in an office
  - Education: teachers have zero capacity to learn new tools during term
- What do practitioners in this domain say when they see products designed 
  by people who don't deeply understand it? What are the most common complaints?

4. EXPERTISE AND KNOWLEDGE REQUIREMENTS
- What level of domain expertise is required to build this product correctly 
  (not technically, but substantively — to make the right decisions about 
  what it should do and how)?
- Is that expertise present in the team? If not, how is it being acquired — 
  through advisors, customer interviews, research, partnerships?
- Are there domain-specific regulatory, professional, or technical standards 
  that define how problems in this space must be solved — and has the product 
  been designed with those standards in mind?
- What is the cost of getting the domain wrong — for the customer, for the 
  business, and for end users?

5. SOLUTION COMPLETENESS
- Is this product a complete solution to the problem, or does it require the 
  customer to do significant work before and/or after using it to get value?
- What are the preconditions for this product to work? Does the customer 
  need to have certain data, infrastructure, processes, or behaviours in 
  place first — and are those preconditions realistic?
- Does this product create new problems or dependencies downstream in the 
  customer's workflow? If so, are those acceptable?
- Is there a risk that this product solves the problem for a small subset of 
  customers (those with the right context, data, or setup) but fails for the 
  majority who don't meet the preconditions?

6. ADJACENT PROBLEM RISK
- By solving this problem, does this product inadvertently create or amplify 
  an adjacent problem the customer hasn't anticipated?
- Are there second-order effects of solving this problem that could be harmful, 
  disruptive, or unwanted — either for the direct customer or for others 
  affected by the customer's workflow?
- Is there a risk that solving this problem removes a process that, while 
  painful, serves an important function the customer doesn't recognise 
  (e.g. manual review steps that catch errors, friction that prevents 
  impulsive decisions, etc.)?

---

After reviewing all six dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

ROOT CAUSE ASSESSMENT: Is this product solving a root cause or a symptom? 
If a symptom, what is the root cause and does it matter?

DOMAIN GAPS: Specific areas where domain knowledge appears insufficient 
or where domain constraints haven't been accounted for.

SOLUTION COMPLETENESS RISKS: Ways in which this solution might be 
incomplete in ways that reduce or eliminate customer value.

RECOMMENDED DOMAIN VALIDATION: Specific practitioners, researchers, 
or customer segments to consult before proceeding.
```

---

## What to Look For in the Response

**Immediate kills:**
- The product is solving a symptom whose root cause is structural, social, or organisational — and no product can fix it
- The product requires domain expertise that would take years to acquire, and there's no credible path to getting it
- The solution creates downstream problems that are worse than the original pain

**Serious risks:**
- Problem framing is based on outsider interpretation, not practitioner language
- Solution is incomplete — requires significant customer effort to get value
- Domain norms or constraints haven't been accounted for in the product design

**The question that kills the most domain-layer ideas:**
*"If this product worked perfectly, what would the customer do next — and would they be satisfied?"*
