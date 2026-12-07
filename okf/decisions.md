---
type: Reference
description: Design decisions evident in the code and AGENTS.md.
tags: [decisions, userscript]
generated: {by: claude-code, at: 2026-12-07}
---

# Decisions

- Off by default. The UI is gated by `Ytk.featureOn('queueButtons', false)`. The Settings menu stays outside the gate, because the popup is the only way to turn it on.
- Only one write: `Ytk.addVideos('WL', [videoId])`. No remove, reorder or playlist creation.
- The checkbox (`queueButtons`) is mirrored into `features.queueButtons` on save. `onSave` reads stored settings, because core 1.4.0 passes only the defaults view.
- Hover visibility is a stylesheet rule, not inline style, so hover works and hidden buttons are click-through.
- The video id is read at click time, because YouTube recycles card elements.
- `mousedown` and `click` are both cancelled so the button does not drag or follow the thumbnail link.
- Auth stays in the core library; SAPISIDHASH is not re-implemented here.
- `GM_xmlhttpRequest` and `@connect *` stay for the shared AI settings section.
