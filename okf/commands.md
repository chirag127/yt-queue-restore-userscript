---
type: Reference
description: Local checks for the userscript and their healthy output.
tags: [commands, testing]
generated: {by: claude-code, at: 2026-12-07}
---

# Commands

Run from the repository root. Verified on 2026-12-07.

## Syntax check

```bash
node --check yt-queue-restore.user.js
```

Healthy output: nothing, exit code 0.

## Settings tests

```bash
node --test settings.test.cjs
```

Healthy output (tail):

```text
ℹ tests 5
ℹ pass 5
ℹ fail 0
```

Neither command tests live YouTube behavior. Install in a userscript manager and follow the live check in `AGENTS.md`.
