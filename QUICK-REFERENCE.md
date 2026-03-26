# Quick Reference — The 12 Layers at a Glance

A single-page summary of every layer, what it tests, the kill signal, and the single most important question at each gate.

Print this. Put it next to your desk. Run it before you open a code editor.

---

| # | Layer | Core Question | Kill Signal |
|---|-------|---------------|-------------|
| 01 | Policy | Can this exist in its environment? | Platform TOS violation, inaccessible licence required |
| 02 | Compliance & Legal | Are we allowed to build and operate this? | No lawful basis for core data processing, unresolvable regulatory block |
| 03 | Market | Is there a real, monetisable market? | No evidence of willingness to pay, entrenched incumbent with structural moat |
| 04 | Domain | Are we solving the root cause? | Solution treats a symptom whose root cause a product can't fix |
| 05 | Customer | Does a specific person have this problem badly enough to pay? | User ≠ buyer with no path between them; no willingness to pay evidence |
| 06 | Technology | Can this actually be built? | Core capability doesn't exist yet; critical API doesn't support the use case |
| 07 | Performance | Does it hold up under real usage? | Cost grows super-linearly; AI latency unacceptable in critical path |
| 08 | Dependencies | Can we afford to operate this? | AI cost >40% of revenue per user; vendor can unilaterally kill the business |
| 09 | POC vs MVP | Do we know what we're building? | No defined success criteria; POC and MVP conflated |
| 10 | Priority | Should this be built now? | Higher-confidence opportunity being traded off; no real timing driver |
| 11 | Phased Impl. | Is there a credible shipping plan? | No phase gates; single large bet with no course-correction mechanism |

---

## The One Question Per Layer

If you can only ask one question at each gate, ask this:

**01 — Policy**  
*"Has this category of product been removed from the App Store / restricted by this platform before? Why?"*

**02 — Legal**  
*"If a regulator reviewed this product today, which specific regulation would they cite and what would they require us to change?"*

**03 — Market**  
*"Name five specific people who would pay for this today and explain exactly why they'd switch from their current solution."*

**04 — Domain**  
*"If this product worked perfectly, what would the customer do next — and would they be satisfied?"*

**05 — Customer**  
*"Has anyone in the target customer profile ever paid for anything that partially solves this problem? If not, why not?"*

**06 — Technology**  
*"What is the single most technically uncertain element of this product, and what happens to the product if that element turns out to be harder than assumed?"*

**07 — Performance**  
*"What does this product cost to run per user per month at 10x expected scale, and is that still viable?"*

**08 — Dependencies**  
*"If the key API or service this product depends on doubled its price tomorrow, would the business still be viable?"*

**09 — POC vs MVP**  
*"What specific decision will we make based on the outcome of this build — and are we prepared to make the harder of those decisions?"*

**10 — Priority**  
*"What are we not building because we're building this — and is that the right trade-off?"*

**11 — Phased Impl.**  
*"If Phase 1 generates a clear negative signal, will the organisation actually change direction or will it find reasons to continue?"*

---

## The Critical Instruction for Every AI Session

Paste this at the start of every pressure-test session:

```
Your role is to find every reason this idea might fail, be wrong, 
be too early, or be too expensive. You are not a supportive collaborator. 
You are a rigorous critic. Find weaknesses, not strengths. 
Do not be optimistic. Do not soften risks. 
If an idea fails a layer, say so clearly and explain why.
```

Without this instruction, AI defaults to validation mode. That is the opposite of what this framework is for.

---

## Stage Gates

```
STAGE 1 — Survival     Layers 01–03    ~80% of ideas die here
STAGE 2 — Validation   Layers 04–05    Root cause + real customer
STAGE 3 — Viability    Layers 06–08    Buildable + affordable
STAGE 4 — Execution    Layers 09–12    Scoped + sequenced + launched
```

Run Stage 1 first, every time. Do not skip to Layer 6 because you find technology more interesting than market.

---

## Verdict Definitions

**Pass** — No significant issues identified. Proceed to next layer.

**Conditional Pass** — Specific risks identified that must be resolved, but they don't kill the idea. Name the condition. Set a deadline. Resolve it before the next stage completes.

**Fail** — A fatal flaw has been identified. Stop. Document what killed it and what would have to change for the idea to pass. Revisit when conditions change.

---

## The Kill Rate Benchmark

A healthy pressure-test process kills most ideas. If you're passing more than 20% of your ideas through all 12 layers, one of two things is true:

1. You are generating unusually high-quality ideas (possible, but uncommon)
2. You are not running the layers rigorously enough (more common)

The 99.999% kill rate is not a failure of creativity. It is evidence that the filter is working.
