# API route guidelines (`app/api/<name>/route.ts`)

- Validate request body shape before use (see `app/api/score-topics/route.ts`'s `INVALID_INPUT` check)
- Sanitize any user-supplied free text before it reaches an AI prompt (`lib/sanitize.ts`'s `sanitizeUserInput`; `sanitizeOptionList` for client-supplied answer options)
- Any prompt that carries a user's answer must also carry the numbered options the user was shown when the answer can be free text — users cite options by number ("3+1"), and a model that can't see them guesses
- Return a structured `{ errorCode, ... }` on failure, not a bare error string — the frontend switches on `errorCode` (`QUOTA_EXCEEDED`, `SERVER_ERROR`, `AUTH_ERROR`, `INVALID_INPUT`)
- Every Gemini-backed route: use `responseMimeType: "application/json"` + `responseJsonSchema`/`responseSchema` — never rely on prompt instructions alone to produce valid JSON (see CHANGELOG 2026-07-02 for the production incident this fixed)
- Wrap the Gemini call in a Langfuse trace/generation; never pass raw user answers as trace `input` (PII) — pass only metadata
- On error: log to Langfuse (`generation?.update({ output: msg, level: "ERROR" })`) and notify Slack via `lib/slack.ts`'s `notifySlack()` for anything user-facing

**Testing API Routes**:
- Test exported pure functions directly (`buildScoringPrompt`, `buildGroundingsForParties`, schema builders) rather than spinning up the route handler
- Mock `@google/genai`, `langfuse`, and `lib/slack.ts` — never call the real Gemini API or post to real Slack in tests
- Schema-conformance tests (`tests/*ResponseSchema.test.ts`) guard the exact shape sent to Gemini's `responseJsonSchema` — these exist because a subtly wrong schema silently produces malformed output in production, not because of a coverage target
