# Industry Addendum — Fintech

## Who This Is For

Use this addendum alongside the core layer prompts when your idea operates in financial services — payments, lending, investment, insurance, banking, cryptocurrency, personal finance, or any product that touches the movement or management of money.

Fintech is the most heavily regulated consumer and SMB software category. Products that would be straightforward to launch in other categories require licences, regulatory approvals, and compliance infrastructure that can take 12–24 months and significant capital to obtain. Many ideas in this space die not because the idea is wrong but because the regulatory cost is incompatible with the resources available.

---

## Layer 01 — Policy Additions

**Financial promotion rules**  
In the UK, any communication that promotes a financial product or service must either be approved by an FCA-authorised person or fall within a specific exemption. This applies to websites, app store listings, social media, and in-product messaging. A product that makes any claim about financial returns, savings, or investment performance is subject to these rules from day one — not from the point of FCA authorisation.

**Payment network rules**  
If the product touches card payments (accepting them, issuing them, or processing them), Visa and Mastercard have their own compliance frameworks (PCI DSS) and operating rules that apply to all participants in their networks, regardless of regulatory status. Violations can result in loss of the ability to process card payments — which is effectively a shutdown for most fintech products.

**Open Banking platform policies**  
In the UK, using Open Banking (PSD2 / OBIE) requires FCA registration as an Account Information Service Provider (AISP) or Payment Initiation Service Provider (PISP). The registration process takes 3–6 months. Products that assume Open Banking access without this registration cannot launch as described.

---

## Layer 02 — Compliance & Legal Additions

**FCA Authorisation and Registration**  
The FCA regulates most financial activities in the UK. Before building, determine which regulatory permissions your product requires:

- **Authorisation required (longer, more expensive):** Consumer credit, investment advice, insurance distribution, payment services above certain thresholds, e-money issuance, mortgage lending
- **Registration required (faster, less expensive):** Crypto asset businesses, certain payment services, some crowdfunding activities
- **No FCA permission required:** Pure financial education (no personalised advice), accounting tools that don't involve discretionary management, expense tracking

The FCA authorisation process typically takes 12–18 months. Registration is faster (3–6 months) but still significant. Neither is guaranteed. The FCA rejects applications that do not demonstrate adequate financial crime controls, sufficient capital, and a credible compliance function.

**Appointed Representative Route**  
An alternative to direct FCA authorisation is becoming an Appointed Representative (AR) of an existing FCA-authorised principal firm. The principal takes regulatory responsibility for the AR's regulated activities. This can reduce time to market to 3–6 months. The cost is ongoing commercial arrangements with the principal and constraints on the product's activities that the principal permits.

**Consumer Duty**  
The FCA's Consumer Duty (effective July 2023) requires that firms demonstrate good outcomes for retail customers across four areas: products and services, price and value, consumer understanding, and consumer support. This applies to any FCA-authorised or registered firm. It is not just a compliance exercise — it requires product design decisions about pricing, information architecture, and customer journey design.

**Financial Crime and AML**  
Any product that facilitates financial transactions must have Anti-Money Laundering (AML) and Know Your Customer (KYC) processes. This includes:
- Identity verification for all customers
- Ongoing transaction monitoring
- Suspicious activity reporting (SARs) to the National Crime Agency
- A nominated Money Laundering Reporting Officer (MLRO)

The cost of building and operating a compliant AML/KYC function — or integrating with a regulated third-party provider — must be accounted for in the unit economics from day one.

**BNPL (Buy Now Pay Later)**  
BNPL products are being brought into FCA regulation. Any product that offers deferred payment, instalment plans, or credit facilities should assume that FCA consumer credit regulation applies or will apply before launch.

**Crypto assets**  
Crypto asset businesses operating in the UK must register with the FCA for AML purposes under the Money Laundering Regulations. Additionally, any product that constitutes a "regulated activity" involving crypto (e.g. offering investment advice, operating an exchange for securities tokens) requires full FCA authorisation. The FCA has made clear that a high proportion of crypto registration applications are rejected for inadequate financial crime controls.

**Insurance**  
Insurance distribution (selling, arranging, or advising on insurance contracts) requires FCA authorisation. This includes embedded insurance (e.g. adding device insurance to a software product). The insurer must also be FCA-authorised. Any product that bundles insurance must review this carefully.

---

## Layer 03 — Market Additions

**Regulatory moats in fintech**  
The strongest incumbents in financial services have regulatory moats — not just brand moats or technology moats. A challenger bank must obtain a banking licence; an investment platform must obtain investment firm permissions; a lending product must obtain consumer credit authorisation. These moats take time and capital to overcome, and they raise the effective cost of market entry beyond what a typical early-stage startup can absorb without specific funding for regulatory costs.

**The B2B2C model in fintech**  
Many fintech products that appear to be B2C are actually B2B2C: they are infrastructure or embedded features sold to regulated firms (banks, insurers, lenders) who then offer them to their customers. This model sidesteps direct regulatory requirements for the fintech and opens access to large, established customer bases. The trade-off is longer sales cycles, complex integration requirements, and dependence on the regulatory permissions of the distribution partner.

**Switching costs in financial products**  
Financial product switching costs are among the highest in software. Current accounts, ISAs, pension pots, and mortgage facilities all have friction, lock-in, or tax implications associated with switching. A fintech product that requires a user to change their primary financial relationship faces a significantly higher switching barrier than a productivity tool.

---

## Layer 08 — Dependencies & Cost Additions

**Compliance infrastructure costs**  
The ongoing cost of regulatory compliance must be modelled into unit economics from the start. Typical cost items:

| Item | Estimated monthly cost |
|------|----------------------|
| KYC/AML provider (e.g. Onfido, Jumio, Sumsub) | £1–£5 per verification + ongoing monitoring fees |
| Transaction monitoring software | £500–£5,000/month depending on volume |
| Compliance officer / MLRO | £5,000–£15,000/month (salary or outsourced) |
| FCA annual fee (post-authorisation) | £1,000–£50,000+/year depending on permissions |
| Legal and regulatory counsel | £2,000–£10,000+/month for ongoing advice |
| PI/PII insurance | £5,000–£50,000+/year |

These costs do not scale with users — they are largely fixed. This means the cost per user is very high at low user counts and must be modelled carefully.

**Banking-as-a-Service (BaaS) provider costs**  
Products that need banking infrastructure (accounts, cards, payments) without a banking licence typically use a BaaS provider (Railsr, Modulr, Solaris, etc.). BaaS pricing typically includes:
- Setup fees: £10,000–£50,000
- Monthly platform fees: £2,000–£20,000
- Per-transaction fees: variable
- Per-account fees: £0.50–£5/month per account

Model these costs at target scale before committing. Many fintech business models become unviable when BaaS costs are included.

---

## Additional Kill Tests Specific to Fintech

**The regulatory timeline test**  
*"How long will it take to obtain the regulatory permissions required to launch, and does the available runway cover that timeline plus 6 months of buffer?"*

If the answer is no, the product cannot launch as described within the available resources. This is a kill unless an Appointed Representative route or a regulatory partnership with an existing authorised firm is available.

**The financial crime liability test**  
*"If a user of this product were to use it to launder money or finance terrorism, what is the regulatory exposure of the company and its directors?"*

Financial crime liability in fintech is personal — directors can be held personally liable for AML failures. This is not a risk to be managed solely with T&Cs.

**The Consumer Duty test**  
*"Can we demonstrate that this product delivers good outcomes for retail customers across pricing, understanding, and support — and do we have the documentation and monitoring to prove it to the FCA?"*

Consumer Duty is an ongoing obligation, not a one-time compliance exercise. Products that cannot demonstrate customer outcome measurement at launch are not ready for FCA authorisation.
