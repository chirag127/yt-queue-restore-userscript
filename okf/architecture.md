---
type: Architecture
description: Structure and runtime flow of the YT Queue Restore userscript.
tags: [userscript, youtube, architecture]
generated: {by: claude-code, at: 2026-12-07}
---

# Architecture

One file, `yt-queue-restore.user.js` (version 1.0.2), wrapped in an IIFE.

- Depends on `yt-core-lib-1.4.0.js` via `@require`. Exits with a console error if `Ytk` is missing.
- `ENABLED = Ytk.featureOn('queueButtons', false)` gates all page UI.
- `ON_SURFACE` limits UI to paths starting with `/`, `/results`, `/feed`, `/@`, `/c/`, `/channel/`, `/user/`, `/subscriptions`.
- Cards: `ytd-rich-item-renderer, ytd-video-renderer, ytd-grid-video-renderer`. Video id comes from the first `a[href*="v="]` matching an 11-char id.
- `ensureCss()` injects one stylesheet (`#ytk-queue-css`) that shows `.ytk-qbtn` on `.ytk-qhost:hover`.
- A `MutationObserver` schedules a rescan at most every 300 ms.
- `addToWatchLater()` optionally confirms (`queueConfirm`), then calls `Ytk.addVideos('WL', [id])` and toasts the result.
- `openQueue()` (toolbar button "Queue") opens a `Ytk.panel` listing up to 40 cards with Add buttons.
- `settingsPopup()` uses `Ytk.openSettings`; `onSave` mirrors `queueButtons` into `settings.features.queueButtons`.
- `GM_registerMenuCommand('Settings…')` is registered outside the gate.

Settings keys: `queueButtons` (off), `queueConfirm` (off), `queuePosition` (`top-right` or `top-left`).
