# Strategy Anchor (`_ops/STRATEGY.md`)

Read this file BEFORE creating a branch, writing code, or spinning up a new feature.
When AI drops the cost of building to near zero, your main bottleneck is staying aligned instead of scattering effort across 10 unrelated side quests.

---

## 1. 90-Day North Star

- **Target Outcome:** `[Replace with one measurable 90-day goal, e.g., Reach 500 weekly active teams and $2,000/month recurring revenue by YYYY-MM-DD]`
- **Target User:** `[Replace with one specific person, e.g., Solo agencies and working project leads managing 3+ parallel initiatives]`
- **Primary Value Promise:** `[Replace with the core pain you remove in plain English]`

---

## 2. Active Top 3 Priorities (Right Now)

Only work on items that move one of these three bets forward:

1. **Priority 1:** `[Core user acquisition or flagship workflow improvement]`
2. **Priority 2:** `[Core reliability, activation, or conversion fix]`
3. **Priority 3:** `[Distribution or repeat retention loop]`

---

## 3. Hard "NOT Doing" Fences (Do Not Build Without Owner Pivot)

Every AI agent MUST flag a task and stop before coding if it touches any fence below:

- **Fence 1:** `[Example: Do NOT add multi-tenant enterprise SSO or custom billing portals during the first 90 days]`
- **Fence 2:** `[Example: Do NOT redesign navigation or branding without an explicit ticket and side-by-side preview]`
- **Fence 3:** `[Example: Never commit real client data, private keys, or live payment keys into Staging or Git]`

---

## 4. The 10-Second Alignment Check

Before opening a Dev branch, answer these three lines in your GitHub Issue (`deliverable.yml`):

1. **Goal link:** Which Priority (`1`, `2`, or `3`) above does this directly move?
2. **Fence check:** Does this cross any Hard "NOT Doing" Fence or override `_ops/DECISIONS.md`?
3. **Classification:**
   - `Aligned`: Normal delivery path (`Dev -> Staging -> Production`).
   - `Sandbox / Drift`: Exploratory detour (`drift-experiment` label). Stays on an isolated Dev branch and NEVER merges to `staging` or `main` unless the owner explicitly promotes it and updates this file.
