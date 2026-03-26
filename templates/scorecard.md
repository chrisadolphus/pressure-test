# Scorecard — Comparing Multiple Ideas

Use this template when you have 2–5 ideas competing for the same resources and need a structured way to compare them. The scorecard runs a fast version of each layer for every idea simultaneously, then produces a ranked comparison.

**This is not a replacement for a full pressure test.** It is a triage tool that tells you which ideas are worth the investment of a full test — and which should be dropped before that investment is made.

---

## When to Use the Scorecard

- You have a backlog of ideas and need to prioritise which ones to develop further
- You are choosing between two competing directions for the same product
- A team has generated multiple ideas in a brainstorm and needs to filter before going deep
- A stakeholder has requested that multiple options be evaluated before committing

---

## The Prompt

```
I need to compare [NUMBER] product ideas and determine which is most worth 
developing further. Your role is to act as a rigorous product analyst. 
Score each idea across 12 dimensions. Be sceptical. Look for reasons ideas 
fail, not reasons they succeed.

For each dimension, score each idea from 1–5 where:
1 = Critical problem — likely kills the idea
2 = Significant risk — requires major work to resolve  
3 = Moderate risk — manageable with focused effort
4 = Minor concern — small issues, mostly clear
5 = Strong — no significant issues identified

Do not round up. Do not give everyone a 3. Force differentiation.

---

THE IDEAS:

Idea A: [One paragraph description]
Idea B: [One paragraph description]
Idea C: [One paragraph description]
[Add more as needed]

---

SCORING DIMENSIONS:

For each idea, score and provide a 1–2 sentence justification:

1. POLICY VIABILITY
   Can this exist in its intended platform/environment without policy conflicts?
   1 = Clear policy violation or inaccessible licence required
   5 = No policy risks identified

2. LEGAL AND COMPLIANCE VIABILITY  
   Can this be built and operated without unresolvable legal exposure?
   1 = Fundamental regulatory block or no lawful basis for core processing
   5 = No significant legal risks

3. MARKET REALITY
   Is there concrete evidence of a real, monetisable market?
   1 = No evidence of willingness to pay; entrenched incumbent moat
   5 = Clear market with proven demand and accessible entry point

4. PROBLEM DEPTH
   Is this solving a root cause rather than a symptom? Is the pain acute?
   1 = Treating a symptom; root cause is structural/unresolvable
   5 = Root cause solution; customer pain is acute and frequent

5. CUSTOMER CLARITY
   Is there a specific, real, reachable person who will pay for this?
   1 = No specific customer; user/buyer misalignment with no path
   5 = Specific customer defined; willingness to pay evidenced

6. TECHNOLOGY ACHIEVABILITY
   Can this be built with current technology by the available team?
   1 = Core capability doesn't exist; team missing critical skills
   5 = Standard technology; team capable; no significant tech risk

7. UNIT ECONOMICS
   Can this be operated at a viable gross margin given dependency costs?
   1 = AI/API costs exceed 50% of revenue per user; unviable
   5 = Strong gross margin (>70%); no cost structure risks

8. COMPETITIVE DEFENSIBILITY
   Is there a credible reason customers would choose this over incumbents?
   1 = Undifferentiated in a crowded market; no switching driver
   5 = Clear differentiation; switching driver is strong and specific

9. EXECUTION RISK
   Can this team execute this idea given current skills, time, and resources?
   1 = Requires skills/capacity/resources the team doesn't have
   5 = Well within team capability; clear path to execution

10. TIME TO VALUE
    How quickly can customers experience meaningful value?
    1 = Weeks or months to first value; high abandonment risk
    5 = Value within first session; fast activation

11. GTM CLARITY
    Is there a specific, credible plan to acquire the first 100 customers?
    1 = No clear channel; CAC likely exceeds LTV; no distribution leverage
    5 = Specific channel with evidence; strong LTV:CAC ratio; distribution advantage

12. STRATEGIC FIT
    Does this align with current strategic priorities and stage?
    1 = Competes with higher-priority work; wrong timing; no strategic leverage
    5 = Directly advances core strategy; right timing; builds on existing strengths

---

SCORING TABLE:

After scoring all dimensions, present results in this format:

| Dimension              | Idea A | Idea B | Idea C |
|------------------------|--------|--------|--------|
| Policy viability       |        |        |        |
| Legal/compliance       |        |        |        |
| Market reality         |        |        |        |
| Problem depth          |        |        |        |
| Customer clarity       |        |        |        |
| Technology             |        |        |        |
| Unit economics         |        |        |        |
| Defensibility          |        |        |        |
| Execution risk         |        |        |        |
| Time to value          |        |        |        |
| GTM clarity            |        |        |        |
| Strategic fit          |        |        |        |
| **TOTAL**              |        |        |        |
| **Kill flags (1s)**    |        |        |        |

---

ANALYSIS:

For each idea:
- Total score (max 60)
- Number of 1s (kill flags — any single 1 warrants serious reconsideration)
- Weakest dimension (the single biggest risk)
- Strongest dimension (the clearest competitive strength)

RANKING: Order the ideas from most to least viable based on total score 
AND kill flag count. An idea with a score of 45 and two kill flags 
may rank below an idea with a score of 40 and no kill flags — 
a kill flag is a potential fatal flaw, not just a low score.

RECOMMENDATION: Which idea(s) are worth a full 12-layer pressure test 
and which should be dropped or significantly rethought before any 
further investment?

Be direct. If all three ideas have fatal flaws, say so.
```

---

## Interpreting Scorecard Results

### Score Bands

| Total Score | Interpretation |
|-------------|----------------|
| 50–60 | Strong candidate — proceed to full pressure test |
| 40–49 | Viable with named conditions — resolve kill flags before full test |
| 30–39 | Significant rework needed — idea may need to be repositioned |
| Below 30 | Multiple structural problems — consider dropping or major pivot |

### Kill Flag Rule

A kill flag (score of 1) in any dimension means the idea has at least one potentially fatal flaw. **Do not let a high total score obscure a kill flag.** An idea that scores 5 on 11 dimensions but 1 on Legal Compliance (because it requires an inaccessible banking licence) is not a 56/60 idea — it is a dead idea with good scores on dimensions that don't matter.

Kill flag triage:
- **1 kill flag**: Investigate specifically before proceeding. May be resolvable.
- **2 kill flags**: Requires significant redesign before the idea is viable.
- **3+ kill flags**: Drop or fully reconceptualise. The current version of the idea is not viable.

### When the Top-Scoring Idea Still Scores Low

If the highest-scoring idea in a comparison still scores below 35/60, the right answer may be to drop all of the current ideas and generate new ones — rather than proceeding with the "best of a weak set."

The scorecard is not a permission slip. It is a filter. Passing the scorecard means an idea is worth deeper investigation. It does not mean the idea is good.

---

## Team Scorecard Workshop Format

For running this with a team (45–60 minutes):

**Step 1 — Individual scoring (15 min)**  
Each team member scores all ideas independently, without discussion. Record scores before sharing.

**Step 2 — Reveal and variance discussion (20 min)**  
Share scores. For any dimension where scores vary by 2+ points between team members, discuss why. The disagreement is more valuable than the score — it surfaces assumptions the team holds differently.

**Step 3 — Consensus scores and action (15 min)**  
Agree on a consensus score for each dimension. Identify the kill flags. Decide which ideas proceed to full pressure tests and who owns each one.

**Rule for the workshop:**  
The person who wants to build an idea cannot score that idea. They can answer questions, but scoring must be done by people who don't have attachment to the outcome.
