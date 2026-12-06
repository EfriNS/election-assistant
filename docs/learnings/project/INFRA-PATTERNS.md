# Infrastructure Patterns (election-assistant)

**Purpose**: Vercel, cron, and operational infrastructure patterns discovered during development.

---

## Cron Jobs

### Vercel Hobby plan: daily crons only (#first:2026-06-28)

Vercel Hobby plan limits crons to **once per day** maximum. This affects the design of any polling/monitoring logic.

**Implication**: De-duplication patterns designed for sub-hourly crons (e.g., "compare current vs 1-hour-ago to detect newly-crossed thresholds") are wrong for a daily cron. A daily cron runs once — there is no "previous run today" to compare against.

**Rule**: For a daily cron that monitors a quota or metric:
- Always send the summary (don't gate it on "did the value change?")
- Use emoji/severity levels to indicate alerting state inline
- Don't try to de-dup across runs; there's only one run per day

### Gemini quota reset time (#first:2026-06-28)

Gemini API daily quota resets at **midnight Pacific Time** = **07:00 UTC** (PDT) / 08:00 UTC (PST).

Cron schedule for end-of-day quota summary: `0 6 * * *` (06:00 UTC — 1 hour before reset, captures full day's usage).

**Watch out**: A schedule of `0 0 * * *` (midnight UTC) fires when `todayStart === now`, making the Langfuse query window 0 seconds wide → 0 tokens → nothing to report. Always schedule quota checks well within the quota day.

### "Since UTC midnight" windows silently exclude non-UTC daytime usage (#first:2026-07-03)

The `0 0 * * *` fix above (moving the cron to `0 6 * * *`) only fixed the *0-second* window case. It left a subtler version of the same bug: the query window was `[UTC midnight, now]`, so on a cron firing at 06:00 UTC that window is *always* exactly `00:00–06:00 UTC` — 6 fixed hours, not a rolling day. For a team in Israel (UTC+2/+3), that's 2–9 AM local: the one stretch when the app has no traffic. Verified against real Langfuse data across 4 consecutive days: full-day generation counts were 8/100/17/14, but the `00:00–06:00 UTC` slice was **0 every single day** — the report wasn't broken, it was accurately summarizing an always-empty window.

**Rule**: A once-daily cron reporting "usage since X" should query a **rolling window** (`now - 24h` to `now`), not "since the start of the UTC calendar day." The UTC-midnight boundary has no relationship to either the app's usage timezone or (usually) the upstream quota's own reset time — anchoring the query to it is almost always wrong for a non-UTC audience.

**How this was caught**: user reported the Slack message showed "0 requests" despite knowing Gemini had been called recently. Before touching code, queried Langfuse directly (via `langfuse-cli`) for the same time window the route computes, across several past days, to confirm the window itself — not a delivery/auth/credentials issue — was empty every time. Cheap way to distinguish "this specific run had no traffic" from "this window can structurally never have traffic."

### Async threshold alerts vs. cron (#first:2026-06-28)

Real-time threshold alerts (e.g., "80% of quota used") should be sent **by the app asynchronously** during actual API calls — not by a daily cron. Doing it in a daily cron means you only find out at 06:00 UTC regardless of when the threshold was crossed.

**Constraint**: Async alerting requires a KV store for de-duplication (otherwise every call after crossing 80% sends a Slack message). On Vercel Hobby without a KV store, async alerts would spam Slack. Decision: implement async alerts only when a KV store is available.

### Vercel CRON_SECRET — not auto-injected; must be set manually (#first:2026-06-28, corrected 2026-07-09)

**Correction to this entry's original claim.** It used to say "Vercel automatically injects a `CRON_SECRET` system env var" — **false**, and this false belief caused a real 2-day production outage (see the incident below). What's actually true: `CRON_SECRET` is an ordinary project env var *you* must create (any value, e.g. `openssl rand -hex 32`) in Vercel's dashboard/CLI. The only thing Vercel does automatically is *forward* whatever value is stored there as `Authorization: Bearer <value>` when it invokes the cron — scheduled runs, the dashboard "Run" button, and `vercel crons run <path>` all send it. If the var doesn't exist, Vercel has nothing to send, and `process.env.CRON_SECRET` is `undefined` in your function regardless of what any *other*, differently-named var contains.

**Incident (2026-07-09): this wrong belief silently broke the quota-check cron for ~2 days.** Timeline: 2026-06-28 rename commit (`eb9298a`) switched the code from a custom `QUOTA_CRON_SECRET` to `process.env.CRON_SECRET`, and — believing the false claim above — deleted `QUOTA_CRON_SECRET` from Vercel without ever adding `CRON_SECRET` in its place. At the time, the auth check was `if (cronSecret) { ...401 check... }` with no else-branch, so a missing secret just skipped the check entirely — the endpoint was quietly *unauthenticated* but still worked, so the daily Slack report kept arriving and nobody noticed. On 2026-07-07, an unrelated security review correctly closed that "fails open when unset" hole by adding a fail-closed 503 for any Vercel deployment missing `CRON_SECRET` — a good fix in isolation, but since the var still didn't exist, every invocation from that point on 503'd before ever reaching Langfuse/Slack. Nobody caught it until the user noticed the daily Slack message was missing, two days later. Diagnosis path: confirmed via `vercel crons ls`/`vercel crons run` (cron *was* correctly registered/enabled) and runtime logs (zero invocations at all before the fix — ruling out an app-level failure, since even a rejected request would have logged a status code) — the failure was invisible until a manual trigger surfaced the 503.

**Rule**: never trust a claim about platform "automatic" behavior in a past commit/changelog entry at face value, even your own — verify it against current official docs before relying on it, especially when it's used to justify deleting or renaming a credential. Vercel's own doc snippet for securing a cron route (`if (!cronSecret || authHeader !== ...)`) makes clear the value must already exist; there's no auto-provisioning path.

### Vercel env var changes require a redeploy to take effect (#first:2026-07-09)

Adding or changing a Vercel environment variable (via dashboard or `vercel env add`) does **not** update an already-running production deployment. Env vars are baked into a deployment at build time; the currently-live deployment keeps serving with whatever env vars existed when *it* was built.

**Symptom**: added `CRON_SECRET` via `vercel env add CRON_SECRET production`, then immediately re-triggered `/api/quota-check` via `vercel crons run` — still got the same 503 as before, because the request hit the deployment that existed before the var was added.

**Fix**: `vercel redeploy <deployment-url> --target=production` rebuilds the exact same already-pushed commit (no code changes) so functions pick up the current env var set. This is different from `vercel deploy` (which would push new/uncommitted local state) — safe to use as the standard way to make an env-var-only fix take effect without waiting for the next natural git push.

### Gemini API keys: one Google project per app; handle keys without ever printing them (#first:2026-10-02)

**Billing and rate limits belong to the Google project; a key belongs to exactly one project.** A key shared across repos silently moves every app's usage onto whichever project it lives in — when billing was enabled for the election project (2026-09-29), Contendre's and cv-refinery's Gemini calls (same key in their `.env`/Supabase secrets) started billing there too, visible only as unexpected models in AI Studio. Each app gets its own project; a second key in the *same* project separates nothing. Since 2026-10-02 the election project has two keys (`-vercel`, `-local`).

**New Google projects can't use 2.x Gemini models** (404 "no longer available to new users"), so moving an app to a fresh project can force a model bump — probe the target model with the new key before switching.

**Comparing keys across repos/services**: fingerprint with `printf %s "$v" | sha256sum | cut -c1-10` — `printf %s`, not `echo`/pipelines that keep the trailing newline (that produced a false mismatch once). `supabase secrets list -o json` returns the full sha256 of each value, so its prefix compares directly.

**Setting a secret via CLI**: pipe it on stdin from the shell builtin — `printf %s "$(tr -d ' \r\n' < keyfile)" | npx vercel env add NAME production --force --sensitive`. Never `--value "$(…)"`: the expanded value is in the process's argv. **Incident**: a `pgrep -fa` check on a hung `vercel env add --value` printed ~30 of the key's 53 chars into the session; the key had to be regenerated. Don't list process command lines while a secret may be in one.

**Verifying a redeploy picked up a new env value**: confirm the serving deployment was *created after* the env change (`vercel inspect <dpl>` → `created`), and match the Langfuse generation's `version` (the `dpl_…` id) to it. A test call against the previous deployment still succeeds — on the old key.

### Diagnosing cron jobs: `vercel crons ls` / `vercel crons run` (#first:2026-07-09)

The installed global `vercel` CLI in this environment (48.4.1) predates the `crons` subcommand — `vercel crons ls` silently mis-parses as `vercel deploy crons ls` ("Can't deploy more than one path"). Use `npx vercel@latest crons ls` / `npx vercel@latest crons run <path>` instead (beta command, works even though the global CLI is outdated).

- `vercel crons ls --format json` confirms whether a cron is actually registered/enabled on Vercel's side and which deployment it's currently pointed at — useful for ruling out a config/registration problem before suspecting the app code.
- `vercel crons run <path>` triggers a real cron invocation (correct auth header included) on demand — the fastest way to test whether a cron route actually works right now, without waiting for the schedule. Note it has real side effects if the route does something on success (e.g. posts to Slack) — treat it like any other production action, not a pure dry-run.
- Absence of any log lines for a cron's path (checked via runtime-log `requestPath`/`route` grouping) means the invocation never reached the function at all — distinct from, and diagnosed before, an application-level failure (which would still show a non-2xx status).

### A long-idle Vercel project can fail on an unchanged `vercel.json` (#first:2026-10-02)

Vercel tightens its `vercel.json` schema over time: `nattelshay-landing`'s first deploy in ~11 months failed with "should NOT have additional property `public`" (a legacy property, removed). The GitHub status only says "Deployment failed" and links to generic docs; the real message is in `npx vercel api /v13/deployments/<url>` → `errorMessage` (`vercel inspect --logs` showed nothing for a config-validation failure). After pushing to a rarely-deployed repo, wait for the commit status before reporting it live.

### Vercel `framework` key in vercel.json (#first:2026-06-28)

`framework: "nextjs"` in `vercel.json` IS required (despite not being documented as a standard key). Removing it causes Vercel to fall back to static-site mode → "No Output Directory named 'public'" build error.

### `memory` and `maxDuration` ignored on Fluid Compute (#first:2026-06-28)

Vercel warns at build time: "Provided `memory` setting in `vercel.json` is ignored on Active CPU billing." Both `memory` and `maxDuration` in the `functions` block are no-ops on Fluid Compute. The default `maxDuration` is 300s — don't set it lower thinking you're capping cost.

### "Functions storage" on the Vercel dashboard = retained deployments × ~100 MB (#first:2026-10-11)

The team-level figure (6.15 of 10 GB Hobby) is almost all this project: every retained deployment stores its own function bundle, and ours carries `@sparticuz/chromium` (~67 MB) plus ~25 MB of Next server output. 62 ready deployments in the 30-day retention window ≈ 6 GB (per-deployment size estimated from the local build). It is a rolling window, not growth — it scales with deployments per month (every push to main incl. docs-only commits, every Dependabot PR/rebase); ~100/month would reach the limit, where Vercel can block deploys and prunes old ones immediately (current production + 3 latest are always kept). Count with `vercel api "/v6/deployments?projectId=…&teamId=…&limit=100"`.

---

## PDF Generation (@sparticuz/chromium)

### break-inside-avoid on large elements forces page-per-element (#first:2026-06-28)

`break-inside-avoid` on an element that's taller than one page (e.g., a party card with full grounding quotes) doesn't compress it — it forces a page break before the element, leaving a large blank gap. Each card then gets its own page.

**Rule**: Apply `break-inside-avoid` only to the compact "header" portion of a card (name, score, chips, short description). Let tall content sections (grounding quotes, long text) flow naturally across pages. Use per-section `break-inside-avoid` within the long content to keep logical sub-units (e.g., topic label + its quotes) together.

### @sparticuz/chromium doesn't reliably render CDN-loaded fonts (#first:2026-06-28)

Minimal Chromium + Tailwind CDN Play + external font CDNs creates a race: PDF is captured before the font loads. Unicode symbols like ✓ (U+2713) and ✕ (U+2715) in Noto Sans may not be loaded in time and render as rectangles.

**Rule**: For symbols in PDF templates, use ASCII equivalents (v/x, +/-) rather than Unicode or emoji. Emoji (🚨, ✅, etc.) should also be avoided; use text labels instead.

---

## Slack Webhooks

### Always-send vs. threshold-gated design (#first:2026-06-28)

Two valid webhook patterns:
1. **Always-send**: Every cron run sends a Slack message. Good for daily summaries. Easy to implement; no state needed.
2. **Threshold-gated**: Only send when a condition is newly met. Good for real-time alerts. Requires state (to detect "newly crossed").

For a **daily cron on Hobby plan**: use always-send. The single daily run is the natural summary moment.

For **real-time alerts**: threshold-gated with KV-backed de-dup (future work).

### Shared notifySlack helper pattern (#first:2026-06-29)

All AI-calling routes share a single `lib/slack.ts` helper (`notifySlack(text)`). It reads `QUOTA_SLACK_WEBHOOK_URL`, fires the POST, and swallows all errors — Slack failures must never cascade into the route's error response.

**Rule**: Always `await notifySlack(...)` inside catch blocks (latency doesn't matter on the error path). Use `void notifySlack(...)` for non-blocking fire-and-forget within the success path (e.g., detecting a silent degradation after `parseScores` returns `{}`).

### Silent AI failure detection (#first:2026-06-29)

Some AI failures don't throw — they return a response where JSON extraction yields nothing (`parseScores` returns `{}`). These are invisible to Langfuse catch-block logging.

**Detection pattern**: After calling the AI and parsing, check if the result is empty despite a non-empty response:
```typescript
if (Object.keys(scores).length === 0 && text.length > 0) {
  void notifySlack(`⚠️ /api/score-topics — parse failure: AI returned no valid JSON\n${text.slice(0, 300)}`);
}
```

**Rule**: Whenever an AI call has a silent degradation path (returns a default/empty value instead of throwing), add explicit detection + Slack notification so the failure isn't invisible.

---

## Vercel Environment Variables & Langfuse Debugging

### `vercel env pull`/`ls` cannot verify "Sensitive" env var values (#first:2026-07-02)

Vercel env vars marked "Sensitive" (shown as "Encrypted" in `vercel env ls`, same as regular secrets) are **write-only from the CLI** — `vercel env pull` writes an empty placeholder (`VAR=""`) for them instead of the real value, even though the actual deployed function receives the real value at runtime. This is a deliberate security feature, not a bug.

**Failure mode**: comparing `LANGFUSE_SECRET_KEY` between local `.env.local` and a `vercel env pull` output to check whether local/prod point to the same account will always show local as non-empty and prod as empty — this looks like a real credential mismatch but proves nothing, since prod's pulled value is unconditionally empty regardless of what's actually configured.

**Rule**: don't use `env pull`/`ls` to verify sensitive-credential parity across environments. If you need to confirm two environments hit the same backend, compare *observable behavior* (e.g., query the same third-party service and see if the same data shows up) rather than the credential values themselves.

### Don't compare .env values via `grep | cut` — quoting produces false mismatches (#first:2026-07-02)

`.env` files may quote values (`LANGFUSE_BASE_URL="https://cloud.langfuse.com"`). Extracting the value with `grep "^VAR=" file | cut -d= -f2-` returns the value **including the literal quote characters**. Comparing that against an unquoted literal (`[ "$val" = "https://cloud.langfuse.com" ]`) will report a false mismatch, because `"https://cloud.langfuse.com"` (10 extra chars) ≠ `https://cloud.langfuse.com`.

**What actually happened**: this exact mistake led to incorrectly telling the user that local dev and Vercel Preview/Production pointed to different Langfuse hosts. They didn't — both resolved to the same default (`https://cloud.langfuse.com`). Correction required admitting the error and re-verifying properly.

**Rule**: to check an `.env` value programmatically, either (a) `source`/`.` the file in bash (which correctly strips quotes during variable assignment) and compare the resulting shell variable, or (b) parse it properly (e.g., Python's simple `line.split('=', 1)[1]` still needs quote-stripping — safest is a real dotenv parser). Never trust raw `grep`/`cut` output for equality comparisons against literals.

### Langfuse Cloud has a short ingestion-to-queryable indexing lag (#first:2026-07-02)

A `langfuse-cli api observations list` query run within roughly 1-2 minutes of an event occurring can return zero results even though the write is durable — the SDK's `await langfuse.flushAsync()` (called before the app's Slack notification fires) guarantees the event was *received*, but there's a separate delay before it becomes visible to the list/filter query endpoint.

**Symptom**: querying a narrow time window immediately after being told "an error just happened" comes up empty; re-querying the same window a couple of minutes later finds the exact same events. This looks like "wrong project/host" but is actually just timing.

**Rule**: if a Langfuse query for a very recent event (within the last 1-2 minutes) comes up empty, don't conclude the wrong host/project — wait a short interval and retry with the same query before investigating credentials/config.

### Manual `vercel deploy` is blocked by auto-mode when contradicting a stored preference (#first:2026-07-02)

When the user has a stored memory/feedback note like "never run `vercel deploy` manually — GitHub push triggers auto-deploy," the harness's auto-mode safety classifier will actively block a `vercel deploy` Bash call that contradicts it, even mid-session, even when the current request seems to justify an exception (e.g., "deploy a preview environment"). This is the memory system working as intended — surface the conflict to the user via `AskUserQuestion` rather than either silently complying or silently refusing; let them explicitly override if they want to.

---

## GitHub Security Alerts (Dependabot / CodeQL)

### `npm audit fix` can't cross a version boundary a direct dependency's own range caps (#first:2026-08-07)

22 Dependabot alerts: 21 were transitive packages already inside their direct parent's declared semver range (just a stale lockfile resolution) — `npm audit fix` picked up the patched versions with zero package.json changes. `sharp` (bundled under `next`'s `optionalDependencies`) was the exception: `next@16.2.11`'s own declared range for it is `^0.34.5`, which — since major is `0` — means `>=0.34.5 <0.35.0` and excludes `0.35.0`, the version that actually fixes the libvips CVEs. No `npm update`/`audit fix` can cross that boundary; it's not a stale-lockfile problem, it's the parent's declared range lagging the advisory.

**Rule**: when an alert survives `npm audit fix`, check whether the *direct* parent's own `package.json` range excludes the patched version (`npm view <parent>@<installed-version> dependencies` / `optionalDependencies`) before assuming something's broken. If so, add an `overrides` entry (`package.json`) pinning the sub-dependency to the patched version — this is the standard, non-hacky npm mechanism for exactly this case (a parent that hasn't bumped its own bound yet), not a workaround. Verify with `npm ls <pkg>` afterward — it should show `overridden`.

**Superseded 2026-11-06 — overrides are now off the table for transitive security fixes.** A scoped override (minimatch 11 under `@typescript-eslint/typescript-estree`, verified safe: its only call is unchanged in 11, and the code path isn't enabled in our eslint config) was rejected by the user as a workaround: it pins a version the parent never approved and has to be remembered and removed. The policy now: assess reachability, track the upstream condition in TODO, dismiss the alert with a reason after the user OKs it (`/dep-triage` encodes this). The `sharp` override above became redundant once `next` 16.4.x declared `^0.35.5` itself and was removed 2026-11-06; `package.json` has no `overrides` now.

### GitHub's "enable Dependabot" button can leave an incomplete config (#first:2026-08-07)

The auto-generated `.github/dependabot.yml` from GitHub's UI had `package-ecosystem: ""` (the doc-comment placeholder, never filled in) — syntactically present but functionally inert, so scheduled version-update PRs were never actually configured. This is separate from Dependabot *alerts* (security scanning via the dependency graph, which runs regardless of this file) — it only affects routine version-bump PRs.

**Rule**: after enabling Dependabot via the GitHub UI, open `.github/dependabot.yml` and confirm `package-ecosystem` actually names a real ecosystem (`"npm"`, `"github-actions"`, etc.), not the leftover placeholder string.

### CodeQL's taint analysis doesn't propagate "already validated" across a `.map()`-derived array into another function (#first:2026-08-07)

Fixed `js/prototype-polluting-assignment` (`result[t.topicId][party.id] = ...` with a client-supplied `topicId`) by validating `topicId` against a canonical `Set` early in the `POST` handler, before the array was `.map()`'d into the shape passed to a separate `parseScores` function. CodeQL's re-scan still flagged the same line — it doesn't prove the whole-array invariant "every element of `rawTopics` was checked, therefore every element of the derived `topics` array is safe" across a function boundary; that kind of reasoning is a known blind spot for taint-tracking static analysis generally, not specific to this query.

**Rule**: for CodeQL-flagged sinks (prototype pollution, injection, etc.), add the guard **immediately at the dangerous write/call**, inside the same function, even if the data was already validated upstream. This is also just better engineering regardless of the tool — a function shouldn't depend on a caller's earlier validation to be safe on its own. Keep the upstream check too if it produces a cleaner user-facing error (e.g. `INVALID_INPUT` before doing any work) — the two serve different purposes, not redundant.

### CodeQL alerts can need more than one pass — its counterexamples are stricter than the obvious fix (#first:2026-08-07)

Fixing `js/bad-tag-filter` (`</script>` regex not matching `</script >` with a trailing space) by adding `\s*` before `>` closed the *original* alert but CodeQL's re-scan raised a fresh instance with its own counterexample: `</script\t\n bar>` — arbitrary trailing content, not just whitespace, matching the `[^>]*` leniency already used on the *opening* tag. The fix converged once the closing-tag pattern was made symmetric with the opening one (`[^>]*` both places).

**Rule**: after pushing a CodeQL fix, don't assume the alert is closed until the re-scan confirms it (`gh api repos/:owner/:repo/code-scanning/alerts` — check `state`, and watch for a *new* alert number on the same rule/file, which means the first fix was too narrow). `results_count: 0` on the analysis for your exact commit SHA is the actual signal, not "I made a plausible-looking change."

### `patched_versions: null` in a GHSA advisory doesn't mean unfixable — the fix can be a dependency swap, not a version bump (#first:2026-08-14)

Dependabot alert #27 (`extract-zip`, symlink path traversal, `GHSA-jmr9-qjv8-65gv`) showed `first_patched_version: null` — no version of `extract-zip` itself fixes it, and none ever will (it's abandoned at `2.0.1`, last published 2020). The real fix was one level up: `@puppeteer/browsers` (the `puppeteer-core` dependency that pulls in `extract-zip`) replaced it entirely with `modern-tar` at its own major version 3.0.0 (shipped via `puppeteer-core@25.0.0`). `npm audit`/`fix` can't discover this — it only reasons about the flagged package's own version line.

**Rule**: when an advisory shows no patched version for the flagged package, check the *direct dependent's* changelog (`npm view <dependent> dependencies` across versions, or its GitHub releases/CHANGELOG) for a version that dropped or swapped the vulnerable sub-dependency, rather than concluding the vulnerability is unfixable. Same root idea as the `sharp`/`overrides` entry above — trace one level up the dependency graph — but the fix shape here is "bump the dependent past a version boundary" instead of an `overrides` pin, because there's no patched *version* of the leaf package to pin to.

### `puppeteer-core` and `@sparticuz/chromium` are version-coupled to a specific Chrome build — pin both exactly (#first:2026-08-14)

Fixing the `extract-zip` advisory meant bumping `puppeteer-core` off `24.43.1`. The obvious move — `^25.1.0` in `package.json` — actually resolved to `25.7.0` (latest satisfying the range) on `npm install`, which rolls to Chrome ~152. But `@sparticuz/chromium` (the serverless Chromium binary used in production via `app/api/export-pdf/route.ts`) only had a `149.0.0` release available — no version matching Chrome 152 existed yet. Caret ranges silently drift to whatever's newest at install time; for this pair, "newest" can outrun what the binary provider has actually shipped.

**Rule**: when bumping `puppeteer`/`puppeteer-core`, cross-reference the target version's own changelog ("roll to Chrome X.Y" lines, e.g. `puppeteer-core`'s CHANGELOG.md on GitHub) against `@sparticuz/chromium`'s available npm versions (`npm view @sparticuz/chromium versions`) and pick the highest `puppeteer-core` version whose Chrome build has a matching (or very close) `@sparticuz/chromium` release — then **pin both as exact versions, not caret**, so a future `npm install` can't drift the pair back out of sync. Verify the actual pairing worked by checking the PDF's own metadata (`/Producer (Skia/PDF m<version>)` in the raw PDF bytes) against the Chromium major version, not just that the build compiles.

**Local verification gotcha (#first:2026-09-30)**: `@sparticuz/chromium`'s `executablePath()` skips extraction when `/tmp/chromium` already exists — so after a version bump, a local run reports the *old* browser (`HeadlessChrome/149` with `@sparticuz/chromium@153` installed) and a pairing check "fails" for no real reason. Run the check with `TMPDIR=<fresh dir>` (or delete `/tmp/chromium`). Vercel instances extract fresh, so production isn't affected. The 149 → 153 bump was confirmed end-to-end with a POST to production `/api/export-pdf`, which returned a `Skia/PDF m153` PDF.

**Dependabot now groups this trio (#first:2026-09-30)**: `.github/dependabot.yml` groups `puppeteer`/`puppeteer-core`/`@sparticuz/chromium` into one PR (and `vitest`/`@vitest/*`, see below). Before that, Dependabot opened one PR per package, and merging any one alone would have deployed a mismatched pair. Grouping doesn't check the pair: still confirm that the grouped PR's puppeteer "roll to Chrome X" matches the Chromium version. **It happened on the very first grouped run**: PR #23 bumped `puppeteer`/`puppeteer-core` to 25.12.0 (Chrome 154.0.8037.57) while `@sparticuz/chromium` had no 154 release yet, so the group contained only the two puppeteer packages. Grouping can't include a Chromium release that doesn't exist. For the Chrome version, read the installed code (`npm pack puppeteer-core@X` → `grep 'chrome:' package/lib -r`), not the PR's release notes: a single puppeteer release can list several "roll to Chrome" lines. Hold such a PR open with a do-not-merge comment; Dependabot should add the Chromium bump to it once published.

**A `dependabot.yml` change on main triggers an immediate Dependabot run (#first:2026-09-30)**: 5 new PRs appeared about 1 minute after the config push. After pushing a config change, re-check `gh pr list` a few minutes later before reporting that no PRs are open.

**Triage with `/dep-triage`; supersede PRs by applying their bumps on main (#first:2026-10-02)**: `.claude/commands/dep-triage.md` encodes the flow: release notes, then actual usage of what changed, then the coupling rules above, then one combined branch, the full suite, and runtime smoke checks, stopping before merge. The tests mock Gemini, so a real `/api/follow-up` call on a local production build is the only check that a `@google/genai` bump still works. After the combined change reaches main, Dependabot closes the superseded PRs itself (observed within roughly an hour), so there's no need to close them manually.

### `vitest` and `@vitest/coverage-v8` are version-locked siblings — a Dependabot PR bumping only one breaks `npm install` (#first:2026-09-16)

Dependabot's PR bumping `vitest` `4.1.11 → 5.0.0` left `@vitest/coverage-v8` pinned at `^4.1.9` in `package.json` — that version strictly peer-requires `vitest@4.1.11`, so `npm install`/`npm ci` failed with an unresolvable `ERESOLVE` conflict, which is what actually broke the PR's Vercel build check (not any code issue). Dependabot only tracks and bumps the package named in the update — it doesn't know `@vitest/coverage-v8` must move in lockstep with `vitest`'s major version. Same shape as the `puppeteer-core`/`@sparticuz/chromium` pairing above, different mechanism (npm `peerDependencies` vs. a runtime binary version match).

**Rule**: when a Dependabot PR bumps a package that has sibling packages in the same family (`vitest` ↔ `@vitest/coverage-v8`, an ESLint core bump ↔ its plugin packages, etc.), check whether any other package in `package.json` peer-depends on the bumped package's *old* version before trusting a failing build to CI/deploy logs alone — `npm install` reproduces the real `ERESOLVE` error locally in seconds. Bump the sibling to match, verify `npm ls <pkg1> <pkg2>` resolves both to the same major, then push the fix onto the Dependabot branch — but expect Dependabot to possibly auto-close the PR right after a manual push (see debugging-discipline's note on this; `gh pr reopen` recovers it).

### A green Vercel check on a Dependabot PR only means `next build` passed — look for the CI check (#first:2026-09-30, CI added 2026-12-06)

Until 2026-12-06 this repo had no GitHub Actions CI; a PR's checks were CodeQL (neutral) plus the Vercel preview deploy. Since then `.github/workflows/ci.yml` runs vitest + tsc + eslint + build on every pushed branch, Dependabot's included. A push runs only the workflows present in the pushed commit, so a Dependabot branch created before `ci.yml` reached main shows no CI check until Dependabot rebases it: no CI check means unchecked, not passing. `next build` type-checks but does **not** run ESLint or vitest. The TypeScript 5.9 → 7.0.2 PR (#21) was all green, but `npx eslint .` crashed: `typescript-eslint` (via `eslint-config-next`) supports only TS `<6.1` (typescript-eslint#10940). Merging it would have broken the `/checkpoint`/`/wrapup` lint gate on every later branch.

**Rule**: before merging any Dependabot PR, run the full local pipeline (`vitest` + `tsc` + `eslint` + `next build`) on the bump applied to current main. Use a throwaway `git worktree` so the main checkout stays clean. For toolchain majors (TypeScript, ESLint), also check `npm ls <pkg>` for `invalid` peer ranges. When a major isn't supported yet, prefer a `dependabot.yml` `ignore` with `versions: [">=N"]` over closing the PR by hand. Dependabot auto-closes the open PR as soon as the ignore rule lands on main, so leave the explanation as a comment afterwards.

### Dependabot alerts lag `npm audit`; security PRs bypass version ignores (#first:2026-10-11)

With 0 open Dependabot alerts, `npm audit` reported `next` 16.3.6 (six advisories published four days earlier, fixed in 16.3.8) and `sharp` <0.35.5. No alert or PR existed for either. **Rule**: "0 open alerts" is not "nothing to patch" — run `npm audit` in every dependency pass (now step 1 of `/dep-triage`).

Minutes after that push, Dependabot opened security PR #36 (Tailwind 3 → 4, to drop `postcss-selector-parser`) although Tailwind's major had been ignored via `@dependabot ignore this major version` on PR #7: ignores apply to version updates, not security updates. A security PR whose only fix is a major migration fails its build by design — leave it open as the reminder and track the migration in TODO.

### The security fix can be newer than the Dependabot PR; GHSA revisions re-number alerts (#first:2026-11-06)

`next` PR #40 targeted 16.4.3. 16.4.4's release notes said "the announced security release for November will be published tomorrow", and 16.4.5 shipped with 7 advisories before GitHub raised a single alert for them, so applying it early meant no alerts ever opened. Separately, minimatch alert #42 (dismissed) was withdrawn (API returns 410) when GHSA-g3hv-75wg-m249's range was revised to `>=7 <11.0.1`, and re-raised as #43 for the remaining copy; the dismissal did not carry over.

**Rule**: in a dependency pass, check `npm view <pkg> time` for a patch newer than the PR, and read the release notes for pre-announced security releases. After any push or dismissal, re-list alerts, since a withdrawn-and-re-raised alert needs its own decision.

### `[skip ci]` is read from the push's last commit; Dependabot stalls at 5 open PRs (#first:2026-12-06)

GitHub skips a push's CI run when the **last** commit's message contains `[skip ci]`, whatever the earlier commits in that push are. Pushing a merge together with a `[skip ci]` docs commit on top left `main` with no CI run (the CI badge showed no status until a manual `gh workflow run ci.yml --ref main`). **Rule**: push the merge on its own, then commit and push the docs.

Dependabot opens at most 5 version-update PRs by default (`open-pull-requests-limit`). With #45–#49 open for weeks, no `next` 16.4.6/16.5 PR ever appeared (likely cause, not confirmed). Clearing the queue matters; `npm view <pkg> time --json` for the security-relevant packages (`next`) is the check that doesn't depend on the queue.

### An SDK major can carry an API-version change: Anthropic SDK 1.x removed `temperature` (#first:2026-12-06)

`@anthropic-ai/sdk` 1.0 switched requests to API version `2026-10-21`, which returns 400 for `temperature`/`top_p`/`top_k` on **every** model (newer models already accepted only defaults); there is no replacement setting. `tsc` caught it (`temperature` no longer in the request type) in `scripts/auto-score.ts`, the package's only consumer, which hasn't run since 2026-06 (no key). Replaced with structured outputs (`output_config.format`, a -2..2 enum per party), which also removed the regex JSON extraction. **Rule**: for an AI SDK major, read whether it changes the API version, not only the SDK's own API; and before spending effort on a bump, say whether its consumer is still used.

### npm 10 can crash resolving a peer-locked pair; Node 20 locally vs 24 on Vercel (#first:2026-10-11)

`npm install -D vitest@5.0.3 @vitest/coverage-v8@5.0.3` on npm 10.8.2 died with `Cannot read properties of null (reading 'edgesOut')` (arborist `#loadPeerSet`), also when installed alone. `npx -y npm@11 install …` worked; the lockfile stayed v3 and `npm ci` on npm 10 consumed it. The local toolchain is Node 20.19 / npm 10 while `@sparticuz/chromium` and `@puppeteer/browsers` declare `node >=22` (EBADENGINE warnings) and Vercel builds on Node 24 — an install-time failure seen only locally may be the old local npm, not the bump.

The two npm versions also write different lockfiles: npm 11 records `libc` (`glibc`/`musl`) on platform packages such as `@img/sharp-*`, and npm 10 strips it. Once npm 11 has written the lockfile (any `npx npm@11 install`), a later plain `npm install` on npm 10 shows a 30-line diff unrelated to the change (seen 2026-11-06 removing the `sharp` override, whose real lockfile diff was zero). **Rule**: if a lockfile diff contains only `libc` churn, regenerate it with `npx -y npm@11 install` (Vercel's npm) and commit only the real change.

### Testing a Vercel-protected preview deployment's API routes directly (#first:2026-08-14)

Preview deployments have Vercel Authentication (SSO) enabled by default, so a plain `curl -X POST <preview-url>/api/...` returns `401 {"error":{"code":"401"},"protection":{"vercel_auth_enabled":true}}` even for a route with no app-level auth of its own — this is platform-level, invisible from the app code. The `mcp__plugin_vercel_vercel__get_access_to_vercel_url` MCP tool mints a 23-hour bypass link (`?_vercel_share=<token>`); visiting it with `curl -c cookies.txt -L` sets an auth cookie, and subsequent requests with `-b cookies.txt` (including `POST`s with a JSON body) pass through normally.

**Rule**: for any route that can't be meaningfully verified by `tsc`/lint/unit tests alone (headless-browser rendering, anything needing real infra), don't stop at "the build succeeded" — get a bypass link, then `curl` the actual endpoint on the live preview with a real payload and inspect the real response (status, content-type, and — where possible — the response body's own fingerprint, like a PDF's embedded renderer version) before merging.

---

## Testing

### ?notrack=1 for analytics-clean testing (#first:2026-06-29)

Add `?notrack=1` to the production URL to suppress Mixpanel initialization entirely (`getMixpanel()` returns null). Allows manual test runs through the full quiz flow on production without polluting analytics data.

**Pattern**: Check `new URLSearchParams(window.location.search).get("notrack") === "1"` at the top of the analytics initializer. No cookie, no localStorage — purely URL-based so it's easy to share and revoke.

**Alternative considered**: Preview branch with `NEXT_PUBLIC_MIXPANEL_TOKEN` cleared in Vercel env vars. Rejected: Vercel project wasn't configured to deploy non-main branches, and the URL param approach is simpler.

---

## Data Flow

### PDF export inherits /api/results filtering automatically (#first:2026-06-29)

The PDF export button passes the `groundings` state variable directly to `/api/export-pdf`. That state is populated from the `/api/results` response. Any filtering applied in `buildGroundingsForParties` (e.g., `coveredAspects` filtering) flows through to the PDF with zero extra code.

**Rule**: When modifying what groundings are returned from `/api/results`, the PDF is automatically updated. Only if a future data path bypasses `/api/results` (e.g., a direct PDF-only fetch) would a separate PDF change be needed.

---

## Security Headers & CSP

### The `x-forwarded-for` rate-limit key is safe on Vercel — don't "fix" it (#first:2026-07-08)

`middleware.ts` derives the rate-limit key from `req.headers.get("x-forwarded-for")?.split(",")[0]`. The leftmost-value pattern is the classic *spoofable* one on a generic proxy — but on Vercel it's safe: Vercel **overwrites** `x-forwarded-for` with the real client IP and does not forward external values, unless an Enterprise "trusted proxy" is enabled (this project isn't). Confirmed via Vercel's request-headers docs.

**Rule**: on this deployment, leave it as-is — a security review flagging it as spoofable would be wrong here. It only becomes spoofable if the app is ever self-hosted behind a different proxy; at that point switch to `@vercel/functions`' `ipAddress()` helper.

### Enforced nonce CSP lives in middleware, is production-only, and forces dynamic rendering (#first:2026-07-08)

The enforced Content-Security-Policy (`buildCspHeader()` in `middleware.ts`) uses a per-request nonce + `'strict-dynamic'` so there's **no `'unsafe-inline'`** in `script-src`. Mechanics: the nonce is set on both the *request* headers (Next reads it from the request CSP header to stamp its own inline/hydration scripts) and the *response* headers (the browser enforces it). The one hand-written inline script (Clarity, `app/layout.tsx`) is nonced there via `(await headers()).get("x-nonce")`.

- **It's production-only** (`process.env.NODE_ENV === "production"` gate) — dev stays relaxed so HMR/eval/websockets aren't blocked. Verify it with `npm run build && npm start`, not `npm run dev`.
- **It forces dynamic rendering.** Reading the nonce in the *root* layout opts every route into dynamic rendering — `/`, `/about`, `/terms` went from `○ (Static)` to `ƒ (Dynamic)` in the build output. This is inherent to any nonce CSP in the App Router; there's no static-compatible path (Next's own inline scripts have no stable hash to allowlist).
- **To allow a new third-party script/pixel/embed**, add its origin to the right directive in `buildCspHeader()` (usually `connect-src` for beacons; script hosts are covered by `'strict-dynamic'` for browsers that support it). `/api/csp-report` logs violations to server logs (Vercel runtime logs) — the tripwire for anything silently blocked.
- Verified end-to-end on a preview browser session (2026-07-08): Clarity, Mixpanel (`api-eu.mixpanel.com` in `connect-src`), Vercel Analytics (same-origin), and all app routes work under the policy.
- **Vercel's own first-party packages (`@vercel/analytics`, `@vercel/speed-insights`) need zero CSP entries** — added Speed Insights 2026-07-09, confirmed no `buildCspHeader()` change needed. Both inject their script client-side (nothing in server-rendered HTML — check with `npm run build && npm start`, same as above) via same-origin `/_vercel/<product>/*` paths that Vercel's edge proxies internally, not a real third-party host. `'self'` covers the same-origin fetch/script, and `'strict-dynamic'` trusts the client-injected `<script>` tag transitively (it's inserted by Next's own already-nonced hydration script) — identical mechanism to Clarity's injected tag above, just first-party instead of third-party.

### Rate-limit coverage is a data table, not a comment (#first:2026-07-08)

Two Gemini/Slack routes (`/api/results`, `/api/feedback`) shipped uncapped because the rate-limit dispatch was a hand-maintained if/else chain whose comment said "the two AI-calling routes" while there were three. The matcher also had to broaden to all pages for the CSP nonce, so it can no longer serve as the coverage list.

**Rule**: rate-limit rules live in the exported `RATE_LIMIT_RULES` table (path → limiter → on-limit action), and `tests/middlewareRateLimit.test.ts` asserts every resource-spending route is in it. Any new route that spends a metered/external resource (Gemini quota, headless browser, Slack webhook) must be added there — the test, not a prose comment, is the guard.

The table can rot the other way too: `app/prototype-e` → `app/quiz` (2026-06-30) left the page rule on `/prototype-e`, so `/quiz` had no page limit for four months while the rule matched a 404 (found 2026-11-06 by smoke-testing production). The same test now asserts every rule path maps to a real `app/` route — **rename a route, and the test fails until its rule follows**.

### `RATE_LIMIT_RULES` (app-level) and Vercel Firewall (platform-level) solve different problems (#first:2026-07-09)

Prompted by a user question while fixing the quota-check incident above: "isn't there a DDoS risk on routes not in `RATE_LIMIT_RULES`?" The honest answer required distinguishing two layers that look similar but aren't:

- **`RATE_LIMIT_RULES` + Upstash** (`middleware.ts`) is a *cost-control* mechanism for specific routes that spend metered money per call (Gemini tokens, headless Chromium, Slack posts). It runs *inside* the request — every request, including ones that get rejected, still costs a full function invocation plus a Redis round-trip. It does nothing to stop a volumetric flood; it just caps sustained per-IP cost on the routes it lists.
- **Vercel's automatic DDoS mitigation** is a separate, always-on platform layer — enabled for every project on every plan (including Hobby) with zero configuration, covering L3/L4/L7 attacks, in front of *all* traffic before it reaches middleware or app code. Blocked traffic isn't billed. This already covers every route, including ones with no `RATE_LIMIT_RULES` entry (like `/api/quota-check`) — so "not in `RATE_LIMIT_RULES`" does not mean "unprotected from DDoS."
- **The real gap**: moderate-volume single-IP abuse that stays under the automatic-DDoS-mitigation threshold but above what's reasonable for one visitor. Adding a route to `RATE_LIMIT_RULES` wouldn't close this gap efficiently (still bills a function invocation per rejected request); the right tool is a **Vercel Firewall custom rule** with a `rate_limit` action, which enforces at Vercel's edge *before* the function runs — rejected requests aren't billed, and one rule covers every path instead of needing a per-route entry.

**What we added**: a blanket Firewall rule (all paths, 300 req/IP/60s, staged `log`-only first per the recommended rollout, then published) as a floor under the whole app — complementary to, not a replacement for, `RATE_LIMIT_RULES`. Managed via `vercel firewall rules add/list/diff/publish` (see `vercel:vercel-firewall` skill); mutating commands only stage a draft, the user publishes.

### Verify which server you're actually testing — Next silently moves ports (#first:2026-07-10)

Started `npm run dev` for an end-to-end verification run; port 3000 was already held by a stale dev server from an earlier session (running pre-change code), so Next silently fell back to **3001** — visible only in the server log ("Port 3000 is in use by an unknown process, using available port 3001 instead"). The verification script, pointed at :3000, produced a complete, internally-consistent, convincingly *wrong* result: every event fired, just with the old schema. Textbook stale-deployment trap, local edition (same failure shape as the 2026-07-03 RTL-debugging incident with a stale preview URL).

**Rule**: after starting any server for verification, read the startup log for the *actual* port/URL before pointing a client at it — and if results contradict code you just wrote, check *what* you're testing before doubting the code. Kill by port (`kill $(lsof -ti:3001)`), not by process name — `pkill -f "next dev"` would take down the user's other session too.
