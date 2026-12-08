# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## *LEARNING SYSTEM - READ THIS FIRST*

**Purpose**: learnings change Claude's behavior. If a principle doesn't affect how Claude works, it's documentation (belongs in docs/ or comments), not a learning.

**Structure**:
- **Universal disciplines** are lazy-loaded skills from the `dev-workflow` plugin (source of truth: the `claude-code-template` repo): `coding-principles`, `debugging-discipline`, `testing-discipline`, `collaboration-process`, `ai-prompt-engineering`, `competitive-research`, `second-opinion`. Invoke the relevant skill when work touches its area — don't pre-read everything.
- `docs/learnings/project/` — this repo's patterns and incidents (created during development)
- `docs/learnings/INDEX.md` — thin map of project topic files (read at session start)

**When Claude reads learnings**: session start (`/start`) → INDEX.md + the topic file matching the TODO item; session end (`/wrapup`) → route new insights (project file vs plugin-skill edit).

**After context compaction**: continue the work in flight using the summary; if project-specific context feels missing (unrecognized patterns, about to violate a guideline, re-asking things REQUIREMENTS.md answers), run `/relearn` — a light re-read of CLAUDE.md + INDEX.md + REQUIREMENTS.md — rather than guessing.

---

## *IMPORTANT ARCHITECTURAL GUIDELINES*
- Always prioritize user value and simplicity
- Always ensure that solutions maintain security
- **AVOID WORKAROUNDS AT ALL COSTS** - When encountering issues, find and fix the root cause instead of adding workarounds, fallbacks, or complex parsing logic that masks the real problem
- **TRUST AI-EXTRACTED DATA** - When the AI has already validated and extracted data, don't add unnecessary formatting or parsing logic. Just display it with proper treatment
- **DON'T OVER-ENGINEER** - Avoid creating unnecessary utility functions, complex formatters, or modules when simple logic suffices. If it's already structured data, use it as-is
- **ROOT CAUSE INVESTIGATION OVER SYMPTOM FIXING** - When something appears wrong or requires complex processing to be usable, trace the issue back through the entire pipeline to find where it gets corrupted
- **NEVER DECLARE SUCCESS WITHOUT VERIFICATION** - Do not mark debugging sessions or fixes as "complete" or "working perfectly" until you have confirmed the solution actually resolves the issue. Build success ≠ functional success. Always test the actual user flow that was broken before claiming victory
- Ask me before adding workarounds and defaults (especially when those might hide issues in the flow)

### **MANDATORY: Root Cause Investigation Checklist**

Before fixing ANY test failure, error, or unexpected behavior, complete this checklist:

1. **Trace the value back to source**:
   - WHERE is this value created? (file:line)
   - WHAT formula/logic produces it?
   - CAN it mathematically produce the observed value?

2. **Question the symptom**:
   - Is this value SUPPOSED to be possible?
   - If "no" → Fix the source, not the test
   - If "yes but rare" → Still fix the source with defensive logic

3. **Before modifying tests** (tolerance, type changes, assertions):
   - Ask: "Am I hiding a bug in application code?"
   - Propose the test change to user FIRST
   - Explain WHY the value can occur and WHERE it's created

4. **Red flags that indicate workaround thinking**:
   - "Just increase the tolerance to..."
   - "Add a try/catch around..."
   - "Parse the output with regex..."
   - "Add a fallback for when..."
   - **STOP**: Investigate root cause instead

**Example (real incident, 2026-07-02)**:
- ❌ Bad: "`JSON.parse` occasionally fails on Gemini's output — catch the error and retry, or regex-extract the JSON blob"
- ✅ Good: "Traced back → Gemini emits unescaped Hebrew gershayim (`צה"ל`) inside JSON string values when `responseMimeType: 'application/json'` is set without a schema → switched to `responseJsonSchema` (constrained decoding), which makes invalid escaping structurally impossible instead of parsing around it"

---

### 🛑 STOP - Coding Implementation Triggers

**BEFORE writing implementation code, invoke the `coding-principles` skill (dev-workflow plugin).**

**Critical checkpoints during implementation:**

**🛑 STOP - Before Adding Error Handling**
- If you're about to write `try/catch` or error handling → invoke `coding-principles`
- Ask: WHERE does this error originate? Can I fix the root cause?
- Use: Root Cause Investigation Checklist (above)

**🛑 STOP - Before Adding Data Parsing/Validation**
- If you're about to add parsing, regex, sanitization, or data validation → invoke `coding-principles`
- Ask: Why isn't this data already structured? Can I fix upstream (AI prompt, API, data source)?
- Remember: Trust validated data - don't re-validate internal data

**🛑 STOP - Before Extracting Functions/Creating Utilities**
- If you're about to extract a function or create a utility → invoke `coding-principles`
- Ask: Used in 3+ places? Adds actual user value? Simpler than inline?

**🛑 STOP - Before Adding Fallbacks/Defaults**
- If you're about to add fallback logic, default values, or "just in case" handling → invoke `coding-principles`
- Ask: "Are we adding a workaround again?" What's the root cause?
- Remember: Avoid workarounds at all costs

**🛑 STOP - After Completing Implementation (BEFORE moving to next phase)**
- **MANDATORY**: Add tests for all code changes (see the `testing-discipline` skill)
- Verify: Run tests and check coverage didn't drop
- Red flag: "I'll add tests later" → Add them NOW

---

- Make sure that changes are broken to small self-contained phases. Propose to commit and clear the context at the end of each phase
- Ask me clarifying questions if something (e.g., the requirements, role or directions) are unclear

## *AGENT USAGE GUIDELINES*
- For requests that are clearly "plan", "design", or "architect" a non-trivial feature — use plan mode (`EnterPlanMode`) or the `Plan` agent before writing implementation code, rather than jumping straight to code.

## *TESTING & DEPLOYMENT WORKFLOW*

### When to Run Tests (Realistic Balance)

**ALWAYS Test Before:**
- ✅ **Deployment** (Vercel preview/production) - NON-NEGOTIABLE
- ✅ **Pushing to main/shared branches** - Prevents sharing broken code
- ✅ **Completing a bug fix** - Add regression test, verify all tests pass

**Sometimes Test:**
- ⚠️ During iteration (5-10 commits while building) - use judgment
- ⚠️ For trivial changes (copy tweaks, comments) - low risk

### Mandatory Pre-Push Checklist

**⚠️ Run these three checks before pushing (`/checkpoint` and `/wrapup` should run them for you — verify they actually did if in doubt):**

```bash
# 1. Run all tests (NO EXCEPTIONS)
npx vitest run

# 2. Type check (NO EXCEPTIONS)
npx tsc --noEmit

# 3. Lint (NO EXCEPTIONS)
npx eslint .
```

**Why this is enforced:**
- `/checkpoint` - Ensures WIP branches are always in working state
- `/wrapup` - HARD REQUIREMENT before merging to main
- No manual checklist needed - automation prevents mistakes
- If checks fail: Fix before proceeding (no exceptions)

**Manual Push** (if not using `/checkpoint`/`/wrapup`):
If you need to push manually (rare), run all 3 commands above first.

---

### Pre-Deployment

Before deploying significant features, run `/pre-deploy` (full suite, regression-test check, readiness report).

### When to Add Regression Tests

**High Value (Always Propose)**:
- Bug that caused an API route to fail in production
- Bug that could silently corrupt grounding or scoring data
- Bug that only appears with specific queries/inputs (edge cases)
- Bug that took >30 minutes to debug

**Medium Value (Use Judgment)**:
- Bug in a well-tested module (gap in coverage)
- Bug that could affect multiple API routes (e.g. a shared schema-building helper)

**Low Value (Skip)**:
- One-off environment issue
- Typo in logging messages
- Documentation-only bug

**Test Effort Rule**: If test takes <15 minutes to write and prevents hours of future debugging → ADD IT

### Learning Resources

**Before any task**, consult:
- `docs/learnings/INDEX.md` - thin map of project topic files (read at session start)
- `docs/learnings/project/` - project-specific patterns (created as we work)
- **dev-workflow plugin skills** (invoke when the work touches the area, instead of pre-reading files): `coding-principles` (before implementation/error handling/parsing/fallbacks/utilities), `debugging-discipline` (bug investigation, destructive ops, before declaring success), `testing-discipline` (writing/fixing tests, coverage planning, pre-push), `collaboration-process` (non-trivial plans, phasing, user pushback), `ai-prompt-engineering` (prompt changes, malformed AI output), `competitive-research`, `second-opinion` (independent review when direction feels uncertain)

---

## *PROJECT-SPECIFIC CONFIGURATION*

### Development Commands

Standard scripts (`dev`, `build`, `test`, `test:watch`, `test:coverage`, `lint`) are in `package.json`; single test file: `npx vitest run tests/<file>.test.ts`. Non-obvious ones:

```bash
# Content/data tooling (Hebrew grounding data + questions)
npm run export:questions             # Generates docs/advisor-review/questions-review.{md,html}
npm run export:grounding-review      # Generates docs/advisor-review/grounding-review.html from data/groundings/*.json
npm run score:auto                   # AI-assisted scoring proposal (needs .env.local + ANTHROPIC_API_KEY)
npm run score:apply                  # Preview applying proposed scores to lib/questions.ts
npm run score:apply:write            # Apply proposed scores for real

# Deployment
# Vercel auto-deploys on push (preview on branches, production on main).
# Never run `vercel deploy` manually — GitHub push is the trigger.
```

### Model Tiering

The session default is **Sonnet**. Calibrate per task instead of running everything on one tier:
- **Down-level (haiku)**: mechanical run-and-report work — `/build`, `/test`, `/ci` already carry `model: haiku` frontmatter; suggest `/model haiku` for sessions that are purely copy tweaks/config.
- **Up-level (opus)**: design- or judgment-heavy work — `/start` suggests it when the TODO item is architecture-shaped; the `second-opinion` skill and the product-review `pm-contrarian`/`pm-synthesis` agents run on opus by definition.
- Suggest a switch once at session start (`/start` does this); don't nag mid-session.

### Project Architecture

**Generated files**: `docs/advisor-review/` is generated — regenerate via the npm scripts above, don't hand-edit.

**Key domain files in `lib/`**:
- `groundings.ts` — grounding data types + accessors; the `Provenance` × `Concreteness` quality model and `getBestEvidenceForTopic()` (the official-material-first selection rule used everywhere quotes are chosen), plus `getBestEvidenceForAspect()` (the same rule for one sub-topic) and `entryAspects()` (an entry's `aspect` + `secondaryAspects`)
- `score-topics-prompt.ts` — pure builders for `/api/score-topics` (prompt, response schema) and `getScoringEntries()`, which narrows the party text to the sub-topics the follow-ups probed
- `questions.ts` — opener questions per topic + `TOPIC_KEY_DIMENSIONS` (canonical follow-up dimension taxonomy)
- `topics.ts` — canonical topic list (`security`, `economy`, `housing`, `education`, `health`, `religion`, `justice`, `equality`, `ecology`)
- `parties.ts` — party metadata; must stay in sync with `data/groundings/*.json` (see `docs/learnings/project/VAA-DESIGN.md` item 63)
- `scoring.ts` — topic scoring math (power-curve weighting)
- `grounding-types.ts` — API-facing "lite" types returned by `/api/results`

**Key Architectural Patterns**:
- **Quiz flow**: fixed opener question per topic (manually written) → AI-generated follow-up question (Gemini, structured output) → both feed topic scoring
- **Scoring pipeline**: opener answer (pre-calibrated) + follow-up answer (AI-scored against the grounding quotes on the sub-topics the follow-ups probed; whole topic for a free-text opener; no text on the sub-topic → no AI score, opener only; free-text opener with no AI score → the topic counts as neutral for that party) → per-topic score → power-curve-weighted overall ranking (`lib/scoring.ts`)
- **Grounding quality model**: every quote has `provenance` (official-current/official-outdated/joint-list/third-party) × `concreteness` (quantified/named-mechanism/specific-stance/generic); `getBestEvidenceForTopic()` is the single selection rule for scoring, quoting, and follow-up dimension selection — official material only when it exists, third-party/joint-list strictly as a fallback. An entry has one primary sub-topic (`aspect`) and optionally more (`secondaryAspects`), all from `TOPIC_KEY_DIMENSIONS`; match with `entryAspects()`, never `e.aspect ===`
- **Gemini structured output is mandatory, not optional**: all 3 AI routes (`follow-up`, `score-topics`, `results`) use `responseJsonSchema`/`responseSchema` — prompt instructions alone do not reliably produce valid JSON for Hebrew text with acronyms (two production incidents, see CHANGELOG 2026-07-02)

**Environment**: variables are listed in `.env.example`; Langfuse is optional (routes degrade gracefully if unset). Local-only and not in `.env.example`: `CHROME_PATH` (PDF-export dev only; `@sparticuz/chromium` is used on Vercel).

### Code Style Guidelines

**TypeScript/Next.js Style**:
- **Strict mode** (`tsconfig.json`) — no implicit `any`; run `npx tsc --noEmit` before considering a change done
- **ESLint**: `eslint-config-next` flat config (`eslint.config.mjs`) — run `npm run lint`
- **No separate formatter configured** — match the existing file's formatting rather than reformatting wholesale
- **Path alias**: `@/*` maps to the repo root (e.g. `@/lib/groundings`)

**Naming Conventions**:
- `camelCase` for functions and variables
- `PascalCase` for components and types
- `kebab-case.ts` for files in `lib/` (e.g. `grounding-types.ts`); `PascalCase.tsx` for components
- `UPPER_CASE` for module-level constants (e.g. `TOPIC_KEY_DIMENSIONS`)

**Hebrew/RTL content** (this app is Hebrew-first):
- All user-facing strings are Hebrew; set `dir="rtl"` at the appropriate container level, not per-element
- Never interpolate a dynamic value into the middle of a Hebrew sentence unless every possible value produces grammatical Hebrew — see `docs/learnings/project/NEXTJS-REACT-PATTERNS.md`
- Hebrew abbreviations containing a quotation mark (e.g. `רע"מ`) must use the Hebrew gershayim character `״` (U+05F4), not a plain `"`, inside any JSON string value — a recurring source of `JSON.parse` failures, both hand-authored (grounding files) and AI-generated (Gemini routes)

**Comment Style**:
- Prefer clear naming over comments; comment only non-obvious *why*, not *what*

### Testing Guidelines

Test-file conventions (organization, mock patterns, coverage) live in `tests/CLAUDE.md`, loaded when working in `tests/`.

---

## *VERY IMPORTANT OPERATIONS GUIDELINES*

### Branching Workflow (Feature-Based Development)

**IMPORTANT**: All development work should happen on feature branches, not main.

**Branch Strategy**:
- **Main branch**: Protected, always deployable, tests must pass
- **Feature branches**: Short-lived (0.5-3 days), one per TODO item
- **Branch naming**: Auto-generated from TODO items with type prefixes
  - `feature/` - New features (default)
  - `fix/` - Bug fixes
  - `test/` - Test additions
  - `docs/` - Documentation
  - `refactor/` - Code refactoring

**Key Principles**:
- ✅ **Always start with `/start`** - Auto-creates feature branch from TODO
- ✅ **Checkpoint frequently** - Enables safe multi-session work
- ✅ **Tests must pass** - Cannot checkpoint/wrapup with failing tests
- ✅ **Sync with main** - Reduces merge conflicts (offered at checkpoint/wrapup)
- ✅ **Keep branches** - Remote branches kept for 30 days (historical reference)
- ✅ **Use vi for conflicts** - WSL-friendly conflict resolution workflow

**Emergency Hotfix** (rare - main branch work):
- If you need to work directly on main (hotfix), just commit as before
- `/wrapup` detects main branch and skips merge workflow
- Consider using `/start` even for hotfixes (creates `fix/hotfix-name` branch)

---

### Standard Operations

- **Context compacting**: CLAUDE.md stays auto-loaded — don't re-read it; run `/relearn` only if project context is actually missing
- **Wrapping up behavior**: Use `/wrapup` slash command which handles:
  1. **Feature branch merge** (if on feature branch - see workflow above)
  2. Session retrospective assessment
  3. CHANGELOG updates with all work done
  4. TODO cleanup (see TODO maintenance rules below)
  5. Learning files updates in `docs/learnings/` (distilled principles, not narratives)
  6. Commit and push documentation changes
  7. Report completion summary
- **Session start**: Use `/start` command (reads TODO, loads relevant learnings, **creates feature branch**, executes or plans)
- **Crash recovery**: Use Claude Code's native session resume (`claude --resume` / `--continue`) — it restores the full conversation transcript, which is more complete than a hand-written summary
- **Learning system**:
  - Universal disciplines: `dev-workflow` plugin skills (source of truth in the `claude-code-template` repo — propose edits there via `/wrapup`, never create per-repo universal files)
  - Project learnings in `docs/learnings/project/` (evolves with this project)
  - INDEX.md provides the thin project map (read at session start)
  - **Primary consumer**: Claude Code (these change how I work, not user documentation)

### TODO.md Maintenance Rules

**Structure** (3 sections, do not add others):
- **✅ Recently Completed** → **📋 Backlog** → **📚 Reference**

**Recently Completed**:
- Exactly 3 items, one line each (brief: what + date)
- When adding: remove oldest (bottom), add newest at top
- Moved-from items go to CHANGELOG.md (keeping detail)

**Backlog**:
- Single numbered list, ordered by priority (top = do next)
- Blocked/conditional items marked inline with ⏸️ and `— _blocked on: [condition]_`
- When completing an item: move to Recently Completed (rotating out oldest), remove from Backlog
- New items: insert at appropriate priority position, not just appended
- Item numbers are stable IDs, not positions: a new item gets the highest existing number + 1 (grep the whole Backlog first — the list is priority-ordered, so the highest number is rarely at the bottom), and a completed item's number is not reused
- When user approves a plan: add as backlog item(s) at appropriate priority

**Reference**:
- Strategy doc links, completed milestones, guardrails, future ideas
- Rarely changes — only during strategy shifts or milestone completion

---

## *API ROUTE GUIDELINES*

Rules for `app/api/*` routes and their tests live in `app/api/CLAUDE.md`, loaded when working under `app/api/`.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
