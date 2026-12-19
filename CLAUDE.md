# Notes for Claude working on this repo

הגיגית — a Hebrew task app (PWA). You say or type a thought, and it lands in the right list on its own.
Owner: Gil (she writes in Hebrew; answer in Hebrew). Live at https://hagigit.vercel.app.

## Working with Gil
- **Propose first, then change.** Describe a change in words and wait for her OK before editing code,
  touching the database, or pushing (every push to `main` deploys to the live site via Vercel).
  A bug she reports with a clear fix can be fixed directly; anything beyond what she asked is proposed first.
- Ideas she is only brainstorming go into `ROADMAP.md`, not into code.
- Never type passwords, API keys or tokens anywhere; she enters secrets herself (Vercel env vars, logins).
- After a change, say briefly what changed and how it was checked. Keep it short.

## Layout
- `public/` — the whole app, no build step: `index.html`, `app.js` (UI, state, Supabase calls), `styles.css`,
  `sw.js` (network-first service worker), `lib/sorting.js` (shared sorting logic, used by the app and the server).
- `api/` — Vercel functions: `config` (public settings, no-store), `sort` (smart sort for the app),
  `capture` (the iPhone Shortcut / Action Button endpoint), `ics` (add-to-calendar file), `_env.js` (shared: Supabase admin, Claude calls).
- `supabase/migrations/` — schema, RLS, RPCs. Applied by hand in the Supabase SQL editor (or the Supabase MCP when connected);
  keep the file in the repo identical to what ran.
- Env vars (Vercel): SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_SECRET_KEY, ANTHROPIC_API_KEY,
  optional ANTHROPIC_MODEL (default Haiku 4.5) and ANTHROPIC_STRONG_MODEL (second look; off when empty).

## How sorting works (order matters; each step is code unless it says Claude)
1. `directMatch` — "קניות: חלב" (list name + colon) → that list.
2. `timeMatch` — a time word (היום, מחר, השבוע…) when exactly one list's name has it → that list, word removed.
   Lists named for a time (`isTimeList`) are hidden from Claude and the word guess: they get items only this way.
3. Claude (Haiku, temperature 0) sees the lists (short ids L1, L2… mapped back in `_env.js`) with up to 20 items each,
   and two rules: a list name said anywhere → that list; a time word with a matching list → that list.
   It places an item only at confidence ≥ `CLAUDE_SURE` (0.85); below that the app asks "לאן?" (Shortcut: inbox).
   Personal lists (e.g. ריסטרט) should be asked about, not guessed into. No catch-all default list.
4. `acceptCleanText` — Claude may drop a list mention from the text; any other dropped word means the original text is kept.
5. The word guess (`guessList`) is used only when Claude didn't answer at all.
- Labels: a label's name said anywhere (also with ו/ל/ב/מ/ה/ש) adds it and the text stays. The AI may suggest
  labels, but never priority/timing ones (`isPriorityLabel`: דחוף, חשוב, היום, 🔥 …).
- Items that came from a recording (Shortcut or the mic) get `tasks.fresh` = true: a dot in the list and a count on
  the cube, cleared when the recorder first opens that list.
- Every sort decision is written to `sort_log` (who decided, each step's list and confidence, errors). Read it first
  when Gil says something landed in the wrong list — it usually shows why (often a wrongly placed old item that Claude learns from).

## Testing
- UI: Playwright against `public/` with a fake Supabase module (route `cdn.jsdelivr.net/npm/@supabase/**` to an
  in-memory fake; serve `public/` and a stub `/api/config`). Chromium is at `/opt/pw-browsers/chromium` in the cloud workspace.
- Sorting on her real lists, without saving anything: `POST /api/capture?dry=1` with `{"text": "...", "dry": "1"}`,
  authenticated by the signed-in session (`Authorization: Bearer <access token>`) or the Shortcut token.
  The reply is JSON: where each line would go, the text, labels, who decided, confidence.
  Cases with expected lists are in `tests/sort-cases.json` (`"*"` = any list, `"?"` = should ask,
  `"!X"` = anything but X; optional expected text and label). Run them a few at a time, not all in parallel.
  Last run (Nov 2026): 40/42; the two misses were selling items going to ריסטרט.

## Supabase: new tables need explicit grants (since 2026-10-30)
Supabase no longer grants Data API access to new tables in `public` automatically.
Every migration that creates a table must also grant access in the same file, otherwise
the app gets "permission denied":

```sql
grant select, insert, update, delete on public.<table> to authenticated;
grant select, insert, update, delete on public.<table> to service_role;
```

Do not grant to `anon` (the app has no signed-out data access). Keep RLS enabled and add policies as usual.
Adding columns to an existing table is not affected.
Tables created before 2026-10-30 got full grants for anon/authenticated automatically; when tightening, `revoke all ... from anon` first.
An existing column must exist in the database before code that writes it is pushed (the app upserts whole rows).
