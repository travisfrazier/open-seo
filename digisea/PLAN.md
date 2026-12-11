# DigiSea Labs: OpenSEO plan

This fork (travisfrazier/open-seo, from every-app/open-seo, MIT) is a trial of OpenSEO as the DigiSea AI visibility tool for clients. This file is a plan only. Nothing is deployed, no accounts are created and no paid calls have been made.

Written Dec 11, 2026 against upstream release v0.1.35. Prices below are the ones coded in this repo (`src/shared/ai-visibility.ts`, `src/server/lib/dataforseo/pricing.ts`) and are estimates until checked against a real DataForSEO bill.

## 1. Deploying it for DigiSea

### Recommendation: Cloudflare self-host with password accounts

Run `pnpm deploy:selfhost` (docs/SELF_HOSTING_CLOUDFLARE.md) with the default password accounts.

- **Why not EveryApp:** in EveryApp mode (and in Cloudflare Access mode) share links and embed links are turned off, because `sharesEnabled()` only allows them when the app runs its own accounts. A client view needs them.
- **Why not Docker:** it needs a server with at least 4 GiB of memory running all the time. Cloudflare needs no server to look after.
- **Workers Paid is needed:** on the free plan a Workflow can make only 50 outgoing requests, and the docs say AI visibility setup and checks can fail with "Too many subrequests". Workers Paid is $5 a month.

### Accounts needed

| Account                                                        | What for                                                             | Cost                                                                    |
| -------------------------------------------------------------- | -------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Cloudflare (Workers Paid, R2 enabled, a workers.dev subdomain) | Hosting, D1 database, KV, R2, Workflows                              | $5 a month. R2 needs a card on file even inside its free tier           |
| DataForSEO                                                     | All SEO and AI answer data                                           | Pay as you go. New accounts get $1 free and the minimum top up is $50   |
| treg (instead of DataForSEO, optional)                         | Same DataForSEO calls at the same rates, no $50 minimum              | Pay as you go                                                           |
| A domain zone on the same Cloudflare account (optional)        | Serving it on something like seo.digisealabs.com via `CUSTOM_DOMAIN` | Set this before creating accounts; changing it later signs everyone out |

The first visitor after a deploy becomes the admin, so the admin account has to be created right after the deploy finishes.

### Monthly cost for a client the size of the first one

Assumes 25 tracked prompts, one market (United States, English). OpenSEO collects one answer per prompt and engine per check.

| Engine                                                                   | Price per answer (scheduled) | Weekly (4 checks) | Daily (30 checks) |
| ------------------------------------------------------------------------ | ---------------------------- | ----------------- | ----------------- |
| ChatGPT, Gemini, Google AI Overviews, Google AI Mode (all four together) | $0.0012 each                 | $0.48             | $3.60             |
| Perplexity                                                               | about $0.04                  | $4.00             | $30.00            |
| Claude                                                                   | about $0.18                  | $18.00            | $135.00           |

- **First baseline run** and any manual "Run now" use live pricing: $0.004 per answer for the four main engines (25 prompts × 4 engines = $0.40), plus Perplexity and Claude at the prices above.
- **Suggested starting setup:** the four main engines on a daily schedule, about $3.60 a month in DataForSEO plus $5 for Cloudflare. Add Perplexity or Claude only if the client asks about them, since one schedule covers every engine on a project.
- **Note:** ChatGPT and Gemini answers come from DataForSEO's LLM Scraper, which reads the consumer apps. Claude and Perplexity come from their model APIs.

## 2. Does its AI visibility cover what the first client needs?

### What it already does well

- **Prompts per project:** up to 300 prompts per project, grouped by topic, with pause and archive. Branded prompts are detected and can be filtered out.
- **Competitors:** the project's own brand plus competitor brands. Each answer records whether each brand was mentioned, where it was first mentioned, and whether its domain was cited.
- **Engines:** ChatGPT, Gemini, Google AI Overviews, Google AI Mode, Claude, Perplexity.
- **Schedule and history:** daily, weekly or monthly checks; every answer, its full text and its cited sources are stored.
- **Reporting:** mention rate, citation rate, share by brand, a sources view (which pages AI cites), a trend view comparing periods, and CSV export.
- **Agent access:** an MCP server with tools for all of the above, so a Claude session can read results and write client reports.

### The three gaps, checked against the code

1. **Client-only logins scoped to one project: partly there.** A teammate can already be invited to only the projects picked for them (the Member role, `member_projects` table, `src/server/auth/team-access.ts`). But a Member gets "full research access inside them" (`src/lib/org-permissions.ts`): they can edit prompts, run paid checks and use keyword, backlink and audit tools that spend DigiSea's DataForSEO money. There is no read-only role.
2. **Share and embed links don't cover AI visibility: confirmed.** Embed links offer only two widgets, Rankings and Search Console (`src/shared/embeds.ts`, `src/server/features/embeds/embedRoutes.ts`). Report share links (`/s/<token>`) do work, but they share a saved HTML report, not a live view.
3. **No repeated samples per prompt: confirmed, but trends soften it.** Each run stores one answer per prompt and engine (unique index `ai_observations_run_prompt_engine_idx`). The trend view, though, adds up every run in a period, so a daily schedule gives about 30 answers per prompt and engine in a 30 day trend.

### One more gap found

4. **No brand aliases.** A brand counts as mentioned when its exact name, its domain or its domain's root word appears (`aiVisibilityMatching.ts`). An abbreviation or other spelling of the client's name is missed.

## 3. Closing the gaps with small, separate changes

### How to keep upstream updates easy

- **Main tracks upstream:** use GitHub's "Sync fork" button (or `git fetch upstream && git merge upstream/main`) and keep DigiSea changes few and small.
- **One branch and pull request per change:** each one below lands on its own branch, reviewed before merge.
- **New files over edits:** put new code in new files and limit edits to existing files to a few lines (a registry entry, an enum value).
- **Dual database:** any schema change needs both the SQLite and Postgres migrations (`drizzle/sqlite.config.ts`, `drizzle/pg.config.ts`), as the repo's AGENTS.md requires.
- **Offer generic changes upstream:** the AI visibility embed and brand aliases are useful to anyone. If upstream merges them, there is nothing left for DigiSea to maintain.
- **Rebrand last:** keep the name, logo and colors in one small change near the end, and keep the LICENSE file.

### The changes, in suggested order

| Order | Branch                        | Change                                                                                     | Size                             | Upstream risk                    |
| ----- | ----------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------- | -------------------------------- |
| 1     | none                          | Daily schedule on the four main engines for repeated samples (gap 3)                       | Settings only                    | None                             |
| 2     | `digisea/ai-visibility-embed` | AI visibility embed widget (gap 2)                                                         | Medium                           | Low, good upstream candidate     |
| 3     | none                          | Client login in front of the embed (gap 1, option A)                                       | Cloudflare settings and one page | None                             |
| 4     | `digisea/brand-aliases`       | Brand aliases (gap 4)                                                                      | Small                            | Low, good upstream candidate     |
| 5     | `digisea/viewer-role`         | Read-only Viewer role (gap 1, option B), only if clients need to sign in to the app itself | Large                            | High                             |
| 6     | `digisea/samples-per-prompt`  | Several answers per prompt in one run (gap 3), only if the daily schedule isn't enough     | Medium                           | Medium to high                   |
| 7     | `digisea/rebrand`             | DigiSea name and logo                                                                      | Small                            | Low if kept to assets and config |

**2. AI visibility embed.** Add an `AiVisibility` value to `EmbedWidget` (`src/shared/embeds.ts`) and a matching `WidgetTool` entry (`src/shared/mcp-contracts.ts`). Allow the existing read-only `get_ai_visibility_trend` and `get_ai_visibility_results` tools in the embed tool list (`embedRoutes.ts`). Add a new `src/client/widgets/AiVisibilityWidget.tsx` showing mention rate, citation rate, brand share and the trend. The embed page already sends `frame-ancestors *`, so it can be framed on a DigiSea domain.

**3. Client login without code.** Put a small page on a DigiSea domain (for example clients.digisealabs.com/wps) that frames that client's embed link, behind Cloudflare Access with email one-time codes. Each client signs in with their own email and sees only their page. Cloudflare Zero Trust is free for up to 50 users. The embed link itself is an unguessable token, so it should only appear on the protected page.

**4. Brand aliases.** Add a nullable aliases column for brands (both dialects) and include the aliases in `aiBrandNames()` in `aiVisibilityMatching.ts`. Add the field to the brand form.

**5. Viewer role (only if needed).** Add a `viewer` role in `src/lib/org-permissions.ts` without research access. Block paid calls for it at the one billing seam (`meterDataforseoCall` in `src/server/lib/dataforseo/client.ts`). Then block every change for it, which touches most of the 166 POST server functions or needs a list of allowed reads. This is why option A comes first.

**6. Samples per prompt (only if needed).** Add `samples_per_prompt` to `ai_trackers` (default 1) and a `sample` column to `ai_observations`, widen the unique index to include it, loop in `prepareAiRun`, and multiply the cost estimate. Results and trends already count answers, so rates average across samples.

## Before going live

- **This fork is public.** GitHub doesn't allow a private fork of a public repo. Client data lives in the database, not the repo, so that's fine as long as no client names, prompts or keys are committed. If DigiSea's changes should be private, the alternative is a private copy (not a fork) that pulls upstream by hand.
- **Keys stay out of the repo.** `DATAFORSEO_API_KEY` goes only in `.env.selfhost`, which is ignored by git.
- **Check the bill.** After the first baseline run, compare the DataForSEO charge with the estimates above.
