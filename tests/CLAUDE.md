# Testing guidelines (`tests/`)

**Test Framework**: Vitest

**Test File Organization**:
- Flat `tests/` directory (not mirrored to `app/`/`lib/` structure) — one file per concern, e.g. `groundingProvenance.test.ts`, `aspectTaxonomy.test.ts`, `resultsResponseSchema.test.ts`
- Test file naming: `<concern>.test.ts` — name it after what's being verified, not necessarily the source module name
- Use `describe`/`it` with prose descriptions of the scenario and expected outcome

**Mock Patterns**:
- Mock external calls (Gemini, Langfuse, Slack webhooks) — never hit real network calls in tests
- When mocking a module whose own helper functions are called internally by the code under test (e.g. `lib/groundings.ts`'s `compareEntryQuality`), use `vi.mock(path, async (importOriginal) => ({ ...(await importOriginal()), <overrides> }))` — a plain object-literal mock breaks as soon as the code under test calls a real export you didn't stub. See `docs/learnings/project/NEXTJS-REACT-PATTERNS.md`.

**Coverage**: No hard threshold enforced — use judgment. Prioritize regression tests for AI-route schema conformance (a recurring real bug class here, see CHANGELOG 2026-07-02) and grounding-data invariants (schema conformance, taxonomy conformance) over coverage percentage for its own sake.
