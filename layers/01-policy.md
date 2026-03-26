# Layer 01 — Policy

## What This Layer Tests

Whether your idea can exist and operate within the rules, norms, and constraints of the environment it is intended to live in. This includes platform policies, organisational policies, industry standards, community guidelines, and operating environment constraints.

Policy failures are among the fastest and most complete kills available. A product that violates a platform's terms of service can be removed without notice. A tool that conflicts with an organisation's internal policies will never see adoption regardless of quality. Catching these early costs nothing. Catching them after launch costs everything.

---

## The Prompt

Copy and paste the following into your AI assistant. Replace the bracketed sections with your idea details.

---

```
I am pressure-testing a product idea at the Policy layer. Your role is to act as a 
critical policy analyst — not a supportive advisor. Your job is to find every policy 
constraint, platform rule, or operating environment limitation that could prevent this 
idea from being built, launched, or adopted. Do not be optimistic. Assume constraints 
exist until proven otherwise.

Here is the idea:
[Paste your one-paragraph idea description here]

Intended deployment environment:
[e.g. iOS App Store, internal enterprise tool, web app, Chrome extension, Slack app, 
API product, marketplace, physical product, etc.]

Intended user environment:
[e.g. corporate employees, consumers, healthcare workers, minors, regulated industries, etc.]

Now pressure-test this idea across the following policy dimensions. For each one, 
identify specific risks, name the relevant policies or standards where possible, 
and state clearly whether this is a blocker, a risk, or likely clear.

---

1. PLATFORM POLICIES
- If this product lives on or integrates with any platform (App Store, Google Play, 
  Salesforce AppExchange, Slack, Chrome Web Store, Meta, LinkedIn, Twitter/X, etc.), 
  what are the specific policies that govern what can and cannot be built on that platform?
- Does this idea conflict with any of those policies — in its current form or in any 
  obvious near-future form?
- Are there monetisation restrictions on this platform that would affect the business model?
- Are there data access restrictions (e.g. API rate limits, prohibited data uses) that 
  would limit how this product can function?
- Has this platform previously removed or penalised similar products? If so, why?

2. ORGANISATIONAL AND ENTERPRISE POLICIES
- If this product will be used inside organisations, what internal IT, security, or 
  procurement policies are commonly enforced that could block adoption?
- Does this product require access to internal systems, data, or communications that 
  enterprise security policies typically restrict?
- Would an enterprise IT or legal team flag this product during a vendor security review?
- Are there common organisational policies (acceptable use, data classification, 
  bring-your-own-device) that conflict with how this product works?

3. CONTENT AND COMMUNITY POLICIES
- If this product involves user-generated content, does it have a viable moderation 
  and policy enforcement mechanism?
- Does the product create any risk of being used to generate, distribute, or amplify 
  content that violates platform or community standards?
- Could the product be weaponised or abused in ways that would force it to violate 
  policies it currently complies with?

4. INDUSTRY AND SECTOR-SPECIFIC STANDARDS
- Does the intended industry have governing bodies, standards organisations, or 
  certification requirements that this product would need to comply with?
- Are there specific operating standards (e.g. financial services conduct rules, 
  healthcare interoperability standards, education data standards like FERPA, 
  telecommunications regulations) that define what tools in this space must or must not do?
- Are there trade association guidelines or codes of conduct relevant to this industry?

5. OPERATING ENVIRONMENT CONSTRAINTS
- Are there physical, network, or infrastructure constraints in the environment where 
  this product will be used (e.g. air-gapped networks, low-bandwidth environments, 
  shared device contexts, specific hardware requirements)?
- Are there language, accessibility, or localisation requirements mandated by the 
  operating environment?
- If this is a B2B product, are there common procurement or vendor approval processes 
  that would delay or prevent adoption?

6. POLICY CHANGE RISK
- Are any of the relevant policies currently under review, subject to lobbying, or 
  likely to change in the next 12–24 months in ways that could affect this product?
- Is there a risk that a platform this product depends on could change its policies 
  in ways that would break or restrict this product's functionality?
- Has there been regulatory or political attention on the category this product 
  operates in?

---

After reviewing all six dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

CRITICAL BLOCKERS (if any): Specific policy violations that would prevent this 
product from operating as described.

KEY RISKS: Policy risks that don't immediately kill the idea but could do so if 
not managed.

ASSUMPTIONS TO VERIFY: Specific policy questions that cannot be answered without 
consulting the actual policy documents, legal counsel, or platform representatives.

WHAT WOULD HAVE TO CHANGE: If this idea fails the policy layer, what specific 
policy or environmental change would allow it to pass?
```

---

## What to Look For in the Response

**Immediate kills:**
- Direct violations of App Store or platform guidelines that cannot be resolved with a product change
- Requirements for certifications or approvals that are genuinely inaccessible (e.g. requires a banking licence, medical device certification, etc.)
- Operating in an environment where the product simply cannot function (e.g. requires internet connectivity in an offline-only environment)

**Serious risks worth investigating:**
- Platform policy areas that are ambiguous and could be interpreted against you
- Enterprise security policies that would require significant product changes to clear
- Industries where policies are actively changing in ways that could affect the product

**Common false alarms:**
- "This might violate GDPR" — GDPR compliance is a Layer 02 (Legal) question, not a policy kill
- "Enterprise procurement is slow" — this is a sales/GTM challenge, not a policy blocker
- "App Store review is unpredictable" — this is a risk to manage, not a binary pass/fail

---

## Example Policy Kills

- A productivity app built as a Chrome extension that requires access to all page data — violates Chrome Web Store policy on broad host permissions without justification
- An AI writing assistant that generates content for social media campaigns — several platforms (Meta, LinkedIn) have policies against AI-generated content in ads without disclosure
- An internal knowledge base tool that routes company data through a third-party AI API — violates enterprise data classification policies at most large organisations without explicit IT approval
- A financial coaching app that gives personalised investment recommendations — in most jurisdictions, this requires a financial adviser licence before a single line of code is written
