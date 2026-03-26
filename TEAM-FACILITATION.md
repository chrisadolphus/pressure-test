# Team Facilitation Guide

## Running the Pressure Test with a Team

The framework is designed to be used solo — one person, one AI session, working through the layers before committing to build. But it is more powerful when run with a team, because the most dangerous assumptions in a product idea are the ones the team holds unanimously.

This guide covers how to run the framework in three team configurations:

1. **Sync workshop** — team in a room (or video call) working through layers together
2. **Async review** — team members independently pressure-test assigned layers, then synthesise
3. **Stakeholder challenge session** — presenting an idea to a group specifically convened to kill it

---

## Configuration 1 — Sync Workshop

**Best for:** New idea evaluation, strategic planning sessions, quarterly idea reviews  
**Team size:** 3–8 people  
**Time required:** 2–3 hours for full framework; 45 minutes for Quick Kill + Scorecard

### Roles

**Facilitator** — Runs the session, asks the questions, prevents the group from moving on before a layer is genuinely resolved. Does not score the idea being evaluated. Ideally a PM or someone without attachment to the outcome.

**Idea owner** — Presents the idea, answers factual questions about it, but does not score or defend it. Their job in this session is to listen.

**Layer leads** — One person per layer who has done pre-reading on that layer's prompt and comes prepared to push on the key questions. In a smaller team, one person can cover multiple layers.

**Scribe** — Records verdicts, key concerns, open questions, and assumptions for each layer. This output becomes the pressure-test document for the idea.

### Session Structure (Full Framework — 3 hours)

**Opening (10 minutes)**  
Facilitator reads the critical instruction aloud:

> *"Our job today is to find every reason this idea might fail. This is not a planning session and it is not a pitch evaluation. The idea owner is not defending the idea — they are helping us understand it so we can stress-test it. Optimism is not welcome here. Specific concerns are."*

**Idea presentation (10 minutes)**  
Idea owner presents the one-paragraph idea description. No slides. No deck. One paragraph. Then silence — the first questions should come from the room, not be prompted by the presenter.

**Layer-by-layer review (2 hours)**  
For each layer:
- Layer lead runs through the key questions from the layer prompt (or uses AI to generate responses in real time, displayed to the group)
- Group discusses, challenges, and adds
- Facilitator drives to a verdict: Pass / Conditional / Fail
- Scribe records verdict, key reasoning, and open questions
- If Fail: document the specific kill reason and move to the retrospective

Time per layer: approximately 10 minutes. Some layers go faster (Layer 07 Performance may be obvious); some go longer (Layer 03 Market and Layer 05 Customer should not be rushed).

**Retrospective (20 minutes)**  
- What are the top three risks that survived all layers?
- What are the top three assumptions that need to be tested before the next decision point?
- What is the overall verdict, and what are the specific next actions?

---

## Configuration 2 — Async Review

**Best for:** Distributed teams, ideas that need deep research at specific layers, situations where the full team can't meet for 3 hours  
**Team size:** Any  
**Time required:** 1 week (distributed); 1-hour synthesis meeting

### How It Works

**Day 1 — Assignment**  
Facilitator assigns each team member 2–3 layers based on their domain expertise:
- Policy and Legal → most senior person, legal counsel if available
- Market → person closest to customers or most experienced in market research
- Technology Feasibility and Performance → most senior technical person
- Dependencies and Cost → finance lead or most commercially minded person
- Customer → most experienced in customer research or sales
- POC vs MVP, Priority, Phased Implementation → PM or most experienced product person
- Go-to-Market → marketing or GTM lead

Each person receives:
- The idea description (one paragraph)
- Their assigned layer prompts
- The async submission template (below)
- A deadline (typically 2–3 days)

**Days 2–4 — Independent Analysis**  
Each layer lead:
1. Reads the full layer prompt
2. Runs the prompt against the idea in their AI assistant of choice using the critical instruction
3. Reviews the AI output critically — pushes back, asks follow-up questions, adds domain expertise the AI didn't have
4. Completes the async submission template
5. Submits to the facilitator

**Day 5 — Synthesis**  
Facilitator compiles all layer verdicts, identifies kill flags and conditional passes, and prepares a synthesis document.

**Day 6 — Synthesis Meeting (1 hour)**  
Full team reviews the synthesis. Discusses disagreements between layers. Drives to overall verdict and next actions.

### Async Submission Template

Each layer lead submits:

```
LAYER: [number and name]
ASSIGNED TO: [name]
DATE: [date]

VERDICT: Pass / Conditional Pass / Fail

KEY REASONING (2–4 sentences):
[Why this verdict? What specifically drove it?]

CRITICAL ISSUES (if Conditional or Fail):
[What specifically is the problem? Be precise.]

ASSUMPTIONS MADE:
[What did you have to assume because you couldn't verify it? 
 List each assumption explicitly.]

OPEN QUESTIONS:
[What would you need to know to increase your confidence in this verdict?]

RECOMMENDED NEXT ACTIONS:
[What specifically should happen in the next 2 weeks to resolve uncertainty at this layer?]
```

### Handling Disagreements in Async Review

When two team members reviewing different layers reach conflicting conclusions — e.g. Technology (Layer 06) says "Pass" but the layer lead who reviewed Market (Layer 03) has found no demand signal that would justify the technology investment — flag the conflict explicitly in the synthesis document. These conflicts are the most valuable output of an async review. They surface the places where the team's understanding of the idea is genuinely inconsistent.

---

## Configuration 3 — Stakeholder Challenge Session

**Best for:** High-stakes ideas with significant resource implications, ideas where internal consensus has formed and outside challenge is needed  
**Participants:** 3–5 people who are NOT the idea's proponents and who have relevant expertise  
**Time required:** 90 minutes

This is sometimes called a "Red Team" session. The explicit purpose is adversarial: participants are trying to kill the idea. The idea's proponents are present to provide information but are not permitted to defend.

### Session Rules

1. Challengers speak first. The idea owner speaks last, only to correct factual errors.
2. Every challenge must be specific: "this won't work because [specific reason]," not "this seems risky."
3. The idea owner may answer factual questions but may not rebut challenges during the session.
4. Facilitator tracks every challenge on a whiteboard or shared doc, grouped by layer.
5. At the end: for each challenge, the idea owner has 5 minutes to respond in writing (not in the room — after the session).

### Challenger Briefing (sent in advance)

```
You are attending a challenge session for [idea name]. Your role is to find 
every reason this idea should not be built. 

You are not here to be balanced. You are not here to acknowledge the 
strengths of the idea. You are here to stress-test it from every angle 
you have expertise in.

Come prepared with:
- The 3 most dangerous risks you see in this idea
- The question you most want answered that you don't currently have 
  an answer to
- A specific alternative approach that would avoid the risks you've identified

The idea:
[One paragraph description]

Background reading:
[Attach relevant market research, competitor information, or domain context]
```

### When to Use a Challenge Session

Use this format when:
- The team building the idea has been working on it for more than 2 weeks (attachment has formed)
- There is organisational pressure to proceed that is making internal dissent difficult
- The idea involves significant and irreversible resource commitment (a multi-month build, a major partnership, a significant hire)
- A previous internal review produced a suspiciously unanimous positive verdict

---

## The Most Important Rule for Team Pressure Tests

**The person who most wants to build the idea should not score the idea.**

This is not a slight on that person's judgement. It is an acknowledgement of how human cognition works: once we have invested in an idea emotionally, we process evidence about it differently. We weight confirming evidence more heavily. We find reasons why disconfirming evidence doesn't apply in our specific case. We tell ourselves the risk is manageable.

The idea owner's job in a pressure-test session is to make sure the team understands the idea accurately. The scoring and verdict should come from people without that attachment.

If the entire team is equally attached to the idea — because it is everyone's collective vision — bring in an external challenger who has no stake in the outcome.

---

## Documenting the Outcome

After every team pressure test, produce a single document with:

1. Idea description (one paragraph)
2. Date of review
3. Participants and their roles
4. Layer-by-layer verdict table
5. Kill flags (any Fails) and their specific reasons
6. Conditional passes and their specific resolution conditions
7. Overall verdict
8. Top 3 assumptions that must be validated
9. Top 3 risks that survived the review
10. Specific next actions, owners, and deadlines

This document is the record of the decision. If the idea is later killed, this document explains why. If the idea is later built successfully, this document shows the risks that were managed. If the idea is built and fails, this document shows what was missed — and that is the most valuable learning of all.
