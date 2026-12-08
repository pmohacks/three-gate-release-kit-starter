# Conflict-Free AI Handoff Notes (`_ops/notes/`)

Every parallel AI session writes **one dedicated file per push** instead of editing a single shared log file. This eliminates merge conflicts when two or three AI assistants build features concurrently.

## Usage

Before pushing any Dev branch:

```bash
node scripts/ai-notes.mjs add \
  --ai claude \
  --area "checkout test guard" \
  --summary "Added payment key blocker and unit test coverage for Staging." \
  --next "Ready for second-AI review on Issue #12."
```

Read the latest notes across `main` and open branches at startup:

```bash
node scripts/ai-notes.mjs recent
```
