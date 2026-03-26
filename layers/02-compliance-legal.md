# Layer 02 — Compliance & Legal

## What This Layer Tests

Whether your idea can be built and operated without violating laws, regulations, or legal obligations — and whether the liability exposure it creates is manageable. This layer covers data protection, intellectual property, consumer rights, industry regulation, employment law, and contractual constraints.

Legal and compliance failures are uniquely dangerous because they often surface late, carry retroactive liability, and cannot always be fixed with a product update. A product that processes personal data without a lawful basis doesn't need a better privacy policy — it needs to not process that data. Catching this before building costs a conversation. Catching it after launch can cost the company.

---

## The Prompt

```
I am pressure-testing a product idea at the Compliance & Legal layer. Your role is 
to act as a critical legal risk analyst — not a supportive advisor. Your job is to 
identify every area where this idea could create legal exposure, violate regulations, 
or require compliance infrastructure that hasn't been accounted for. 

Do not tell me this is not legal advice — I know that. I am using this to identify 
the questions I need to take to counsel, not to substitute for counsel. Be specific, 
be direct, and do not soften risks.

Here is the idea:
[Paste your one-paragraph idea description here]

Primary operating jurisdictions:
[e.g. UK, EU, US (specify states if relevant), global, etc.]

Type of data this product will handle:
[e.g. personal data, health data, financial data, biometric data, children's data, 
business data, no personal data, etc.]

User type:
[e.g. consumers, businesses, employees, minors, healthcare professionals, etc.]

Now pressure-test this idea across the following compliance and legal dimensions:

---

1. DATA PROTECTION AND PRIVACY
- Under the relevant data protection laws (GDPR, UK GDPR, CCPA, HIPAA, PIPEDA, etc.), 
  what personal data will this product collect, process, or store?
- What is the lawful basis for processing each category of data? (consent, legitimate 
  interest, contract, legal obligation, etc.)
- Does this product involve any special category data (health, biometric, financial, 
  racial or ethnic origin, religious beliefs, sexual orientation, children's data)? 
  If so, what additional obligations apply?
- Will personal data be transferred across jurisdictions? If so, what transfer 
  mechanisms are required?
- What are the data subject rights obligations this product creates (right to access, 
  erasure, portability, rectification)?
- Does this product require a Data Protection Impact Assessment (DPIA)?
- Is there a data retention and deletion mechanism? Is there a lawful basis for the 
  retention period?
- If AI or ML is used: does it constitute automated decision-making with legal or 
  significant effects? What rights does this create for users under GDPR Article 22?

2. INTELLECTUAL PROPERTY
- Does this product use, reference, reproduce, or build upon any third-party 
  intellectual property (software, content, data, brand, design)?
- What are the licence conditions of any open-source software components being used? 
  Are any licences (GPL, AGPL) incompatible with the intended business model?
- If the product uses AI-generated content or AI-trained models: are there unresolved 
  IP ownership questions about the training data or outputs?
- Does the product's core functionality infringe any existing patents — particularly 
  in jurisdictions with software patent protection?
- If the product scrapes, aggregates, or reuses third-party content or data: is there 
  a legal basis for doing so? Does it conflict with the source's terms of service?
- Who owns the IP in the product itself, and is there a risk of ownership disputes 
  (e.g. built partly by employees, contractors, or co-founders without IP assignment 
  agreements)?

3. CONSUMER AND USER RIGHTS
- Does this product make claims (express or implied) about outcomes or performance 
  that it may not be able to deliver? What is the false advertising or misrepresentation 
  exposure?
- If this is a subscription or recurring payment product: what are the cancellation, 
  refund, and auto-renewal disclosure requirements in the operating jurisdictions?
- If this product is used by or marketed to minors: what specific regulations apply 
  (COPPA in the US, Age Appropriate Design Code in the UK, etc.)?
- Does this product involve any dark patterns in its UX (forced continuity, hidden 
  costs, confirm-shaming) that are increasingly regulated?
- If the product uses algorithmic recommendations, ranking, or personalisation: are 
  there disclosure requirements?

4. INDUSTRY-SPECIFIC REGULATION
- Does this product operate in a regulated industry? Identify the primary regulatory 
  body and the specific regulatory framework that applies.

  Finance: FCA (UK), SEC/FINRA (US), MAS (SG), ASIC (AU) — does this product 
  constitute investment advice, payment services, lending, insurance, or financial 
  promotion? What licences are required?

  Healthcare: Does this product qualify as a medical device under MDR (EU), FDA 
  (US), or MHRA (UK)? Does it handle protected health information under HIPAA? 
  Does it make any diagnostic or treatment claims?

  Education: Does it handle student data subject to FERPA (US), or equivalent 
  protections elsewhere?

  Legal: Does the product provide legal advice or assistance in ways that could 
  constitute unauthorised practice of law?

  Food/pharma/chemicals: Are there product safety, labelling, or registration 
  requirements?

  Crypto/Web3: Does the product involve tokens, exchanges, or financial instruments 
  subject to securities law?

5. EMPLOYMENT AND CONTRACTOR LAW
- If this product will be built using contractors: are IP assignment, confidentiality, 
  and work-for-hire agreements in place?
- If the product automates decisions about employees (performance, hiring, scheduling): 
  what employment law obligations apply?
- Does using this product create any employer liability for the businesses that 
  deploy it?

6. CONTRACTUAL AND TERMS RISK
- Are there existing contracts (employment, partnership, investor, customer) that 
  could restrict what this product is allowed to do or compete with?
- If this product depends on third-party APIs or services: what do their terms of 
  service allow and prohibit? Are there restrictions on commercial use, data 
  portability, or competitive use?
- What liability exposure does this product create for its users? Does the terms 
  of service adequately limit this, and is that limitation enforceable?

7. LIABILITY AND INSURANCE
- What happens when this product fails, makes an error, or is misused? Who bears 
  the liability?
- If the product gives recommendations, analysis, or information that users rely 
  on to make decisions: what is the professional liability exposure?
- Is product liability insurance, professional indemnity insurance, or cyber 
  liability insurance required or advisable?

---

After reviewing all seven dimensions, provide:

VERDICT: Pass / Conditional Pass / Fail

CRITICAL BLOCKERS: Legal or compliance issues that would require the product to 
be fundamentally redesigned or require licences/approvals that are inaccessible 
before launch.

HIGH PRIORITY RISKS: Issues that don't kill the idea immediately but require 
legal counsel, compliance infrastructure, or product design decisions before launch.

QUESTIONS FOR LEGAL COUNSEL: The specific questions that must be taken to a 
qualified lawyer in the relevant jurisdiction before proceeding.

COMPLIANCE INFRASTRUCTURE REQUIRED: Specific compliance mechanisms the product 
will need at launch (privacy policy, data processing agreements, cookie consent, 
terms of service, age verification, etc.).
```

---

## What to Look For in the Response

**Immediate kills:**
- Requires a licence or authorisation that is genuinely unavailable (e.g. banking licence, medical device approval) and cannot be redesigned around
- Fundamentally incompatible with GDPR or equivalent — no lawful basis exists for the core data processing
- Clear patent infringement with no design-around

**Serious risks worth addressing before proceeding:**
- Ambiguous regulatory status (e.g. "this might be a medical device") — needs a regulatory opinion
- IP ownership issues in the founding team or core codebase
- Jurisdiction-specific laws that apply to the target market but haven't been reviewed

**Common gaps builders miss:**
- Open source licence incompatibility with a commercial SaaS model
- Third-party API terms of service that prohibit the intended use
- Auto-renewal disclosure requirements for subscription products
- Data retention policies that were never actually designed — just assumed
