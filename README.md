# Three-Gate Release Kit Starter (MIT)

Give Claude, Gemini, Cursor, Codex, and Windsurf Fortune 500 release discipline in 5 minutes so rough AI edits never push straight to your live website.

Think of **Step 0 Review** like a developer checking rough ideas locally on their laptop before opening code review in Dev. Early AI layouts get inspected safely in private, real code builds inside Dev, approved updates batch inside Stage, and tested releases publish cleanly to Production.

## What Is Included in the Free Starter ($0, MIT Licence)

- `SKILL.md`: Portable workflow skill with the Day-1 Guided Setup Wizard and ongoing release rules across Claude, Gemini, Cursor, Codex, and Windsurf.
- `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`: Single shared instruction source so multiple AI assistants stay in sync.
- `_ops/STRATEGY.md` & `_ops/DECISIONS.md`: Strategic Alignment Gate keeping AI work tied to your 90-day goal and preventing agents from silently overriding prior decisions.
- `_ops/notes/` & `scripts/ai-notes.mjs`: Conflict-free handoff notes per task so separate AI sessions never collide.
- `.github/hooks/pre-push` & `.github/private-branches.txt`: Local safety hook blocking accidental pushes directly to `main`, `staging`, or private draft branches.
- `.github/ISSUE_TEMPLATE/deliverable.yml` & `.github/PULL_REQUEST_TEMPLATE.md`: Deliverable ticket and cross-AI review templates.
- `scripts/bootstrap.mjs` & `scripts/alignment-check.mjs`: One-command hook setup and alignment check.

## Day-1 Quick-Start (2 Steps)

1. Drop these files into your project repository and enable local hooks:

```bash
node scripts/bootstrap.mjs
node scripts/alignment-check.mjs
```

2. Paste this prompt into Claude, Gemini, Cursor, or Codex:

```text
Read SKILL.md and AGENTS.md in this repository. Help me fill _ops/STRATEGY.md with my 90-day goal and hard NOT-doing fences, activate .github/hooks/pre-push, and enforce the Review -> Dev -> Stage -> Production workflow cleanly.
```

## Want the Turnkey Multi-Host Release Infrastructure?

Upgrade anytime at **[pmohacks.com/release-kit/](https://pmohacks.com/release-kit/)**:

- **Pro Kit ($49 one-time):** Adds the Step 0 Review Worker (`review.`), private Stage `/release/` Control Hub (`stage.`), ready-to-drop adapters for **Cloudflare Pages, Vercel, Netlify, and GitHub Actions**, the automated `$0` live-payment blocker, the 6-stage Cloud AI Board, 15 security checks (`verify-kit.mjs`), and instant 15-second rollback tooling.
- **48-Hour Async Setup ($295 solo / $750 team):** We wire all four stages (`review.`, `dev.`, `stage.`, and your live site) end-to-end on your host inside 48 hours with zero live calls required.

## Licence

MIT Licence. See `LICENSE`.
