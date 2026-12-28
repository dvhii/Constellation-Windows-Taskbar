# AI limits · Hạn mức AI

Constellation can show how much of an AI plan is left. It asks the official command-line tool of each service, only after you switch it on in **… → AI limits…**.

| Service | How it is read |
|---|---|
| Codex / ChatGPT | `codex app-server`, method `account/rateLimits/read` |
| Claude | `claude -p "/usage"`, answered locally by Claude Code |
| Antigravity | `agy usage --json` |
| Gemini | no official source; can be entered by hand |

No prompt is sent, no credit is bought, and no login file or cookie is read. If a reading fails, the ring turns gray instead of showing an old number.

Figures entered by hand are kept in `%LOCALAPPDATA%\Constellation\quotas.json`:

```json
{ "Gemini": { "remainingPercent": 42, "updatedAt": "2026-01-01T00:00:00Z", "resetsAt": "2026-01-01T04:00:00Z", "source": "Usage page" } }
```
