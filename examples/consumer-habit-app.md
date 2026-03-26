# Example Walkthrough — Habit Tracking App with AI Coaching

This example shows how the framework applies to a consumer B2C product — specifically a mobile habit tracker with an AI coaching layer. This is one of the most over-built categories in the App Store, which makes it a useful stress test.

**The idea being tested:**  
A mobile habit-tracking app that uses AI to personalise coaching messages based on the user's history, mood check-ins, and progress patterns. Instead of generic reminders, the AI sends contextually relevant encouragement and reframes habits when users are struggling. Monetised via a £6.99/month subscription with a 14-day free trial.

---

## Quick Kill Results

**Layer 1 — Policy: CONDITIONAL**  
App Store allows this category. However, Apple's guidelines restrict apps that make therapeutic or mental health claims — if the AI coaching language drifts towards "this will improve your mental health" or "manage your anxiety," it risks rejection or removal. The product must stay firmly in the productivity/self-improvement category, not the health/medical category. Language will need to be reviewed by someone who understands App Store review patterns before submission.

**Layer 2 — Legal: CONDITIONAL**  
If the app collects mood data, this may constitute health data under GDPR, which is special category data requiring explicit consent and a higher standard of processing justification. The lawful basis for processing mood data needs legal review. Also: if AI coaching messages ever suggest professional help for mental health, there are duty-of-care questions. Not a kill, but needs legal input before launch.

**Layer 3 — Market: FAIL**

This is where the idea dies.

The habit-tracking app market is among the most saturated categories in the App Store. Streaks, Habitica, Habit Tracker, Done, and dozens of others have been in the market for years with established user bases. Fabulous has raised significant venture funding. Noom, Headspace, and Calm all have habit-forming components within larger products with massive distribution.

The AI coaching angle is not differentiated enough. Every major competitor has either already added AI coaching or is adding it now. The category is experiencing a wave of AI feature parity that is commoditising what was unique about this idea.

Most critically: the data on consumer subscription churn in this category is brutal. Habit apps have notoriously low 30-day retention — users download them during a motivational moment, use them for 1–3 weeks, and abandon them. The median user does not complete the free trial period. Willingness to pay at £6.99/month for a general-purpose habit app, in a world where Apple and Google both offer free habit tracking in their default health apps, is extremely low for a new entrant.

**Quick Kill Verdict: KILL at Layer 3**

The market as described does not support a new general-purpose habit app, even with an AI coaching layer. Stop here.

---

## What Kills This Idea at Layer 3

This idea fails on three compounding market problems:

**1. Incumbent saturation with network moats**  
The leading apps have years of user data that trains their recommendation engines. A new entrant cannot replicate that data advantage quickly. Users who have already built streaks in Streaks or Habitica have a switching cost — their history is there. This is not a data moat in the traditional B2B sense, but it is a meaningful retention anchor.

**2. Platform commoditisation**  
Apple Health and Google Fit offer habit and health tracking natively. As both platforms deepen their health features (Apple's focus on wellness metrics is explicit in their roadmap), the justification for a third-party subscription erodes. A feature that platform giants are building for free is hard to monetise at £6.99/month.

**3. Behaviour economics of habit apps**  
Habit apps are uniquely susceptible to the "fresh start effect" — users download them at resolution moments (New Year, Monday, post-holiday) and abandon them within weeks. This creates a category with very high download volumes but very low LTV. The AI coaching layer does not fundamentally change this behaviour pattern — it might improve 30-day retention slightly, but it doesn't change the structural motivation problem.

---

## The Pivot That Might Pass

The general habit app is dead. But the underlying technology and insight has a narrower version that might survive:

**Pivot: AI habit coaching for a specific, high-stakes vertical**

Examples:
- Habit tracking for people in addiction recovery (clinical partner distribution, HIPAA-compliant, professional oversight — a real problem with real willingness to pay and no strong consumer app solution)
- Habit and routine tracking for people with ADHD (underserved, high WTP, specific enough that AI personalisation matters more than in the general case)
- Professional habit and routine tracking for elite athletes or executives (B2B distribution through coaches, high-ticket pricing, accountability structures that general apps don't have)

Each of these would pass Layer 3 more cleanly — smaller market, but real problem, real WTP, and no dominant incumbent.

**The lesson:** "Habit tracking + AI" is a feature, not a product. To be a product, it needs a specific customer with a specific high-stakes problem that existing solutions don't solve.

---

## Full Layer Summary (for completeness)

| Layer | Result | Reason |
|-------|--------|--------|
| Policy | Conditional | Mental health claim risk in App Store review |
| Legal | Conditional | Mood data may be special category under GDPR |
| Market | **FAIL** | Saturated category, platform commoditisation, low retention economics |
| Domain | Not reached | Killed at Layer 3 |
| Customer | Not reached | — |
| Technology | Not reached | — |
| Performance | Not reached | — |
| Dependencies | Not reached | — |
| POC vs MVP | Not reached | — |
| Priority | Not reached | — |
| Phased Impl. | Not reached | — |

**Overall Verdict: NO GO**

---

## What This Example Teaches About Layer 3

The most important thing this example illustrates is that Layer 3 (Market) is not just about size — it is about **timing and structural dynamics**.

The habit app market has money in it. There are successful habit apps. "There are successful apps in this category" is not evidence that the market is accessible to a new entrant. It is evidence that incumbents have won the market.

The questions that should be asked before investing in this idea:

1. *Why would a user switch from their current habit app to this one?* Not "why might they try it" — why would they switch and stay?
2. *What specifically is broken about the leading apps that AI coaching fixes?* Not "AI is better" — what specific user problem does the leading app fail to solve that this product would solve?
3. *Is there evidence that users are actively looking for what this product offers?* Not Google Trends for "habit tracking" — specific searches, complaints, or forum discussions about the gap this fills.

If those three questions don't have strong, specific answers before building starts — the idea should not proceed.
