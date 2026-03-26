# Example Walkthrough — AI Code Review Tool for Security Vulnerabilities

This example shows how the framework applies to a developer tool targeting B2B buyers. This is a well-funded, technically sophisticated category — which makes it a useful test of how the framework handles ideas in competitive but genuinely valuable markets.

**The idea being tested:**  
A code review tool that uses AI to automatically detect security vulnerabilities in pull requests, explain them in plain English to developers who aren't security specialists, and suggest specific fixes. Integrates with GitHub, GitLab, and Bitbucket. Priced at £25/developer/month for teams of 10–200.

---

## Quick Kill Results

**Layer 1 — Policy: PASS**  
GitHub Marketplace, GitLab Partner Program, and Bitbucket Connect all permit third-party code review and security tools. No policy conflicts. Enterprise IT policies may require security review before approval — expected and manageable.

**Layer 2 — Legal: CONDITIONAL**  
Code submitted to the AI for analysis may contain proprietary trade secrets, unreleased product code, or sensitive business logic. The terms of service must clearly address: (a) data retention — is code stored, and for how long? (b) model training — is customer code used to train or fine-tune models? (c) data isolation between customers. This is not a kill, but these terms must be clearly defined and technically enforced before enterprise sales are possible. Many engineering teams will ask these questions directly in security reviews.

**Layer 3 — Market: CONDITIONAL**  
The market is real and growing. Application security is a genuine problem — the OWASP Top 10 hasn't changed dramatically in years, which means the vulnerabilities developers introduce are well-understood and persistent. Engineering teams without dedicated security staff (the majority of companies under 500 employees) have a real need for automated security guidance.

However: this is not an empty market. Snyk, Semgrep, GitHub Advanced Security, Veracode, Checkmarx, and SonarQube all operate in this space with established market positions and enterprise relationships. The AI angle is differentiating but not unique — Snyk and GitHub have both announced AI-enhanced vulnerability detection.

The beachhead question is critical: which specific customer type is most underserved by current solutions? The answer is likely **mid-market engineering teams (20–150 developers) who have security requirements but no dedicated security team** — too large to ignore security, too small to afford Veracode or Checkmarx enterprise contracts. This segment is real and reachable.

**Quick Kill Verdict: Conditional**  
Resolve: (1) Data handling terms and technical data isolation, (2) Define the specific beachhead segment and verify they're reachable before full commitment.

---

## Full Pressure Test

### Layer 4 — Domain: PASS

**Root cause analysis:**  
The root cause of security vulnerabilities in code is not "developers don't know about security" — it's "security expertise is a specialist skill that most developers don't have and most teams can't afford to hire." The product addresses this correctly: it brings security expertise to the point of code review, where developers are already operating, rather than creating a separate security review process.

This is a root cause solution, not a symptom treatment. The insight — that security should be embedded in the developer workflow rather than bolted on as a separate audit — is structurally sound and supported by the industry shift towards DevSecOps.

**Domain constraint identified:**  
False positive rate is a critical domain concern. Security tools that generate too many false positives are ignored or disabled by developers within weeks. This is a documented failure mode of earlier-generation static analysis tools (SAST). The AI layer helps here — AI can provide context-aware analysis that reduces false positives — but the product must be benchmarked against false positive rates before claiming superiority to existing tools.

### Layer 5 — Customer: CONDITIONAL

**User vs buyer split:**  
User: individual developers who receive security feedback in PRs  
Champion: engineering manager or VP Engineering who wants to improve security posture without hiring a security engineer  
Buyer: CTO, VP Engineering, or (in larger companies) CISO  

The champion and buyer are aligned here — this is not a product that buyers purchase over users' objections. Engineering leaders want this; developers benefit from it. Clean alignment.

**Critical customer risk: Developer resistance**  
Developers have a complicated relationship with automated code review tools. They resist tools that feel like surveillance, generate too much noise, or slow down their workflow. If the AI feedback is perceived as a blocker rather than a helper — too many false positives, too slow to run, too pedantic on low-severity issues — developers will push back, champions will face internal resistance, and churn will be high.

The product design question this raises: is the default configuration conservative (fewer, higher-confidence findings) or comprehensive (more findings, higher noise)? For adoption, conservative wins. For the buyer's security mandate, comprehensive is preferred. This tension needs to be designed for explicitly.

**Recommended interview questions for customer validation:**
1. "Walk me through what happens when a vulnerability is found in your codebase today — from detection to fix."
2. "Have you tried any automated security scanning tools before? What made you stop using them (or keep using them)?"
3. "If a security tool flagged 20 issues in a pull request, how would your developers respond?"
4. "Who in your organisation currently owns the decision to add a new tool to the engineering workflow?"
5. "What would a security tool have to do differently for you to trust its recommendations without double-checking them?"

### Layer 6 — Technology Feasibility: CONDITIONAL

**Core technical risk: Accuracy and false positive rate**  
The central value claim — that AI can detect security vulnerabilities accurately enough to be trusted in a developer workflow — needs empirical validation before committing to a full product build. The claim is plausible (LLMs have demonstrated reasonable security vulnerability detection in benchmarks) but benchmark performance and production performance diverge, especially on proprietary codebases with unusual patterns.

**Recommended POC:**  
Before building the full integration layer, test the core AI detection accuracy on a dataset of 200 real pull requests from volunteer teams — 100 with known vulnerabilities, 100 clean. Measure: precision (what % of AI-flagged issues are real), recall (what % of real vulnerabilities are caught), and false positive rate. If precision is below 70%, the developer experience will be too noisy to succeed. If recall is below 60%, the security value is insufficient to justify the cost.

**Integration complexity:**  
GitHub, GitLab, and Bitbucket all have well-documented APIs for PR integrations. This is standard territory with good tooling. Not a significant risk.

### Layer 7 — Performance & Scale: PASS

Code review analysis is inherently asynchronous — it runs on PR creation, not in real time. Latency tolerance is minutes, not milliseconds. At the target company size (10–200 developers), daily PR volume is typically 5–50 PRs. This is well within the performance envelope of current AI inference infrastructure. Scale risk is low at the target market segment.

One caveat: if the product expands into real-time coding assistance (not just PR review), latency requirements change fundamentally. Keep the scope to PR review for the initial build.

### Layer 8 — Dependencies & Cost: CONDITIONAL

**Cost model per developer per month:**
- AI inference: ~15 PRs/developer/month × ~3,000 tokens/PR analysis = 45,000 tokens × £0.000003/token = £0.14/developer/month  
- Infrastructure (hosting, storage, CI integration): ~£0.50/developer/month  
- **Total variable cost: ~£0.64/developer/month**

**Intended price: £25/developer/month**  
**Gross margin: ~97%** — excellent unit economics.

**Vendor risk:**  
Dependency on OpenAI/Anthropic for inference is the main vendor risk. Mitigation: build model-agnostic from day one. The analysis prompts should be abstracted from the specific model — switching models should require prompt tuning, not architectural changes.

**Critical dependency: GitHub/GitLab API access**  
Both platforms have history of restricting third-party integrations when they build competing native features. GitHub Advanced Security is a direct competitor to this product — GitHub could, in theory, make API restrictions that disadvantage third-party security tools. This is a real vendor risk that should be monitored, not ignored.

### Layer 9 — POC vs MVP: PASS

**Recommended structure:**

**POC (3 weeks):** Validate AI detection accuracy on real code. Success criterion: precision >70% and recall >55% on a test dataset of 200 PRs. Gate: do not proceed to MVP if this isn't met.

**MVP (8 weeks):** GitHub integration only (not GitLab/Bitbucket yet). Closed beta with 5 engineering teams. Automated PR scanning, inline comments with vulnerability explanation and fix suggestion. Success criterion: >60% of beta developers say they trust the findings "most of the time" in exit survey; >50% of beta teams activate 3+ weeks in a row.

**Phase 3 (12 weeks):** Expand to GitLab. Add severity scoring and suppression workflows. Pricing and billing infrastructure. Open to paying customers.

### Layer 10 — Priority: PASS

If the team has security domain expertise or deep developer tooling experience, this is a legitimate priority. The market window is real — AI code review is being commoditised quickly, but the mid-market segment with plain-English AI feedback and developer-first UX is not fully served yet. That window is 12–18 months.

### Layer 11 — Phased Implementation: PASS

Phase architecture is clean. Each phase resolves the next highest-risk uncertainty. Phase 1 (POC) resolves the technology risk before any build investment. Phase 2 (MVP) resolves the customer adoption risk. Phase 3 resolves the distribution risk.

---

## Final Summary

**Overall Verdict: CONDITIONAL GO**

| Layer | Result | Key Issue |
|-------|--------|-----------|
| Policy | Pass | — |
| Legal | Conditional | Data handling terms and code isolation required |
| Market | Conditional | Crowded; beachhead must be tightly defined |
| Domain | Pass | Root cause alignment; false positive management critical |
| Customer | Conditional | Developer resistance risk; interview 10 teams before building |
| Technology | Conditional | POC accuracy validation required first |
| Performance | Pass | — |
| Dependencies | Conditional | GitHub competitive vendor risk |
| POC vs MVP | Pass | Clear phase structure |
| Priority | Pass | Real window, right timing |
| Phased Impl. | Pass | — |

**Top 3 Risks:**
1. Developer false positive fatigue kills adoption from the inside even if the buyer is sold
2. GitHub restricts third-party PR integrations as GitHub Advanced Security expands
3. AI accuracy on real-world codebases is insufficient to meet the precision threshold required for developer trust

**Recommended next actions (2 weeks):**
1. Source 200 annotated PRs from 5 volunteer teams for the POC accuracy test — this is the single most important validation
2. Interview 8 engineering managers at companies of 20–150 developers specifically about their current security review process and tool evaluation criteria
3. Review GitHub's Marketplace developer agreement and Advanced Security roadmap to understand the vendor risk in detail
4. Get a legal opinion on code data retention and the question of whether customer code can be used for model improvement

**Kill criteria:**
- POC accuracy test: precision below 65% with standard prompting and no fine-tuning path
- Customer interviews reveal that engineering managers don't have budget authority for this category — it routes through CISO or security team (changes the entire sales motion)
- GitHub announces direct feature parity in GitHub Advanced Security within the next 6 months
