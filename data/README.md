# Feed format

Update `data/feed.json` with valid JSON:

```json
{"articles":[{"id":"paper-001","date":"2026-11-27","category":"Machine Learning","title":"Paper title","summary":"Summary","url":"https://doi.org/..."}],"lessons":[{"id":"lesson-001","date":"2026-11-27","category":"AI & ML","title":"Linear regression","content":"Theory and practice"}]}
```

The web app fetches this file on launch and imports new items locally, deduplicating by `id`. Avoid publishing private information in this public repository. ChatGPT recurring tasks are **not** automatically connected to GitHub by this file. A separate publisher/integration is required to send recurring outputs here.
