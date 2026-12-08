---
description: "Triage open Dependabot PRs: assess, apply the safe ones on one branch, verify, report — stops before merge"
argument-hint: "[PR numbers to limit to, optional]"
model: sonnet
---

Triage the open Dependabot PRs (or only `$ARGUMENTS` if given). Goal: one verified branch plus a decision table for the user. **Never merge, push, or close/comment on PRs in this command** — those happen only after the user approves the report, in a separate turn.

## 1. Inventory

- `gh pr list --state open --author app/dependabot --json number,title,createdAt,headRefName` — at 5 open PRs Dependabot stops opening new ones (default limit), so also `npm view next time --json` for patches no PR proposed
- `gh api "repos/{owner}/{repo}/dependabot/alerts?state=open" -q length` — open security alerts
- `npm audit` — Dependabot alerts lag it (2026-10-11: 0 open alerts while `next` had six advisories four days old). A finding with an in-range fix for a direct or overridden dependency → apply it as its own commit and lead the report with it.
- Find PRs deliberately held in earlier sessions: grep `CHANGELOG.md` / `TODO.md` for the PR numbers and "held" / "do not merge". Re-check each held PR's blocker — don't re-decide it from scratch.

## 2. Assess each PR

For each: `gh pr view <n> --json body -q .body` (release notes), then decide.

- **Already on main?** Compare the PR's target version with `npm ls <package>` on main. Already there → verdict "superseded", nothing to do (Dependabot closes it on its own).

- **Security fix?** (GHSA/CVE in notes) → apply, and say so first in the report.
- **Newer patch than the PR targets?** `npm view <pkg> time --json` — a PR can be days old, and release notes may announce an upcoming security release (`next` 16.4.4's notes pre-announced 16.4.5, published a day later with 7 advisories before any alert existed). Take the latest patch of the same minor.
- **Major bump or breaking changes?** → read the breaking-change list; usually hold for a user decision.
- **Do we use what changed?** `grep -rn "<package>" app lib components middleware.ts scripts` — map each fix/feature to our actual usage (e.g. a rate-limit fix in an algorithm `middleware.ts` doesn't use = no impact). Scripts-only deps (e.g. `@anthropic-ai/sdk` → `scripts/auto-score.ts`) are low risk. Also say whether the consumer is still used (`auto-score.ts` hasn't run since 2026-06, no key) before spending effort on a bump that needs code changes.
- **Known coupling rules** (see `docs/learnings/project/INFRA-PATTERNS.md` and `.github/dependabot.yml`):
  - `puppeteer`/`puppeteer-core` must match the Chrome build of `@sparticuz/chromium` — check `npm view @sparticuz/chromium version` against the Chrome version in puppeteer's release notes. Mismatch → hold.
  - `typescript` majors: check `typescript-eslint`'s supported range — a green Vercel build doesn't run eslint (CI does, but only on PR branches created after `ci.yml` landed, 2026-12-06).
  - `eslint` majors: check every lint plugin's `peerDependencies.eslint`, `eslint-plugin-react` included (it blocked eslint 10 as of 2026-12-06, TODO #24).
  - AI SDK majors (`@anthropic-ai/sdk`, `@google/genai`): check whether the major moves to a new API version (Anthropic 1.x → `2026-10-21` rejects `temperature`/`top_p`/`top_k` on every model).
  - `vitest` + `@vitest/*` move together.
  - `@langfuse/client`, `@langfuse/otel`, `@langfuse/tracing` move together (not grouped in `dependabot.yml`): a PR bumping one leaves a second `@langfuse/core`/`tracing` copy nested under it. Bump all three to the same version.

Verdict per PR: **superseded** / **apply** / **hold** (with the blocking condition) / **close** (with reason) / **ask** (needs a user decision).

**Transitive alert with no fix inside its parent's declared range** (e.g. zod under `chromium-bidi`, minimatch under `typescript-estree`, 2026-11-03/06): **no npm `overrides`** — the user rejected a scoped, verified-safe one as a workaround (2026-11-06). Instead: (1) check reachability — is the vulnerable code path actually loaded in our usage? (read the parent's call sites); (2) name the upstream condition in a TODO item; (3) propose a GitHub dismissal (`not_used` / `tolerable_risk`, comment ≤280 chars, pointing at the TODO). Dismiss only after the user confirms that specific alert number.

## 3. Apply

- `git fetch origin main`, start from an up-to-date `main`, branch `chore/deps-YYYY-MM-DD`.
- `npm install <pkg>@<version> ...` for every "apply" PR in one go — one combined change, superseding the individual PRs.
- If `npm install` crashes with `Cannot read properties of null (reading 'edgesOut')` (npm 10 peer resolver, seen on a vitest bump), run that install with `npx -y npm@11`; then confirm `lockfileVersion` is still 3 and `npm ci` works.
- **No code changes.** If an update requires one (breaking API change), stop and report it as "ask" instead.

## 4. Verify

- Full suite: `npx vitest run`, `npx tsc --noEmit`, `npx eslint .`, `npm run build`. Any failure → report, don't work around it.
- Runtime smoke on a local production build (`PORT=3100 npm start` in the background; stop it afterwards), only for the areas touched:
  - `next` → `curl localhost:3100/apple-icon` (200, image/png) + one Gemini route below.
  - `@google/genai` → one real Gemini call (costs ~$0.001, shows up in Langfuse as environment `default`):
    ```bash
    curl -s localhost:3100/api/follow-up -H 'content-type: application/json' -d '{"conversationSoFar":[],"currentTopic":{"label":"כלכלה","openerQuestion":"מה חשוב לך יותר?","openerAnswer":"הורדת יוקר המחיה","followUpQA":[]},"nextTopic":null,"tone":"neutral","depth":"standard","followUpsAskedThisTopic":0,"sessionId":"dep-triage-smoke"}'
    ```
    Expect 200 and a Hebrew `followUp.question`.
  - `puppeteer*` / `@sparticuz/chromium` → a real PDF export, per INFRA-PATTERNS (delete a stale `/tmp/chromium` first, or it reports the old Chrome).
  - `@upstash/*` → `middleware.ts` only rate-limits when `KV_REST_API_*` are set (not locally); rely on release notes + tests, and say so.
- Commit on the branch with a message listing each bump, the PRs it supersedes, and what verified it.

## 5. Report and stop

A table: PR | update | verdict | risk / why | how verified. Then held PRs with their blockers, then open security alerts. End by asking the user whether to merge (merge = production deploy).

**After approval (next turn)**: merge `--no-ff` to main and push main + branch **on their own**, before any `[skip ci]` docs commit (GitHub reads `[skip ci]` from a push's last commit, so a combined push skips CI for the merge). Wait for both the Vercel commit status and the CI run (`gh run list --workflow ci.yml --commit <sha>`) to succeed, then spot-check production. Dependabot closes superseded PRs on its own once main has the versions. Re-run `gh pr list` and the alert list after the push: the dependency-graph update can open a new security PR within minutes (#36, 2026-10-11), and a revised GHSA range can withdraw an alert (API 410) and re-raise it under a new number (minimatch #42 → #43, 2026-11-06) — a dismissal doesn't carry over. Add a CHANGELOG entry.
