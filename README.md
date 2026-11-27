# Research & AI Lab

Personal science news reader and interactive AI/ML learning PWA.

## Features

- Scientific news feed and lessons in Russian
- Interactive linear regression playground
- Search, bookmarks, learning progress, local persistence
- JSON import/export and optional static feed `data/latest.json`
- Installable progressive web app with offline shell

## Publishing

On GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root) → Save**. The resulting URL is `https://ivanchumachenko-ai.github.io/Learn-and-news/`.

The site does **not** automatically read ChatGPT conversations or scheduled task outputs. To update the published feed, commit a new `data/latest.json` file or import JSON locally. A secure publishing integration is a separate step; never put GitHub credentials into browser code.

## Content format

```json
{"articles":[{"id":"article-1","date":"2026-11-27","category":"ML","title":"Article title","summary":"Short summary","url":"https://example.org"}],"lessons":[{"id":"lesson-1","date":"2026-11-27","title":"Lesson title","content":"Theory and practice","quiz":{"question":"Question?","options":["A","B"],"answer":0,"explanation":"Why"}}]}
```

All locally imported or completed material stays in the current browser's localStorage. Public repository content and published feed are public. No authentication or cross-device syncing is included.
