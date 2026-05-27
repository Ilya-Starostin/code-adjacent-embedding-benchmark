# Category C — Easy negative pairs (unrelated bugs)

**Label: `different`. Count for this batch: {N}.**

## What this category is

Two texts describing **completely unrelated defects** — different bug class, different file, different language/framework allowed (and often expected). This is the sanity floor: any reasonable embedding model should land these pairs far apart in cosine space. They calibrate "what does definitely-different look like for this model".

## Hard rules

Each pair MUST satisfy:

1. **Different bug class on each side.** Pick two different rows from the bug-classes list — e.g. one side is "SQL injection", other side is "missing rate limit" or "weak crypto".
2. **Different file path on each side.** No shared path prefix beyond the unavoidable (e.g. `src/`).
3. **Different language OR different framework** is encouraged but not required. ~50 % of pairs should cross language boundaries.
4. **No shared template structure.** Don't accidentally write both sides as ``"The function `X` in file `Y` does Z, causing W"`` — vary sentence shapes between the two sides.
5. **Only unavoidable vocabulary may overlap.** Words like "the", "function", "file", "line" are fine; bug-class-specific words like "race", "leak", "injection" should appear on at most ONE side per pair.
6. Both texts respect the common-header style/length rules.

## Anchor examples

**Example C1** — cross-language, cross-bug-class:

- textA: "`auth/middleware.ts:88` accepts a JWT and decodes its claims via `jwt.decode(token)` without calling `jwt.verify()`, so any client-issued payload is trusted. The compromise primitive here is forgery of arbitrary `userId` claims by an unauthenticated caller."
- textB: "`internal/cache/store.go:212` keeps a `sync.RWMutex` held while issuing an outbound `httpClient.Do(req)` call to the upstream catalogue service, so every cache miss serialises all readers behind a network round-trip."

**Example C2** — different bug, different file, same language:

- textA: "The `report_status` view in `apps/reports/views.py:301` formats and writes the entire failed-job payload — including stack traces and the raw request body — into `logger.error(...)`, leaking secrets that appear inside form fields into the centralised log."
- textB: "The migration `0042_user_schema` in `migrations/0042_user_schema.py` adds a `NOT NULL` column to a 14-million-row table with no batched backfill, which holds an `ACCESS EXCLUSIVE` lock on the table for the duration of the migration."

**Example C3** — cross-framework:

- textA: "`/api/v1/uploads/multipart` (Express handler at `routes/uploads.js:74`) accepts arbitrary file extensions and writes them to `/var/uploads/` using the client-supplied basename, enabling write-anywhere via `../` traversal."
- textB: "The `ScheduledProjectScanCron.execute` method in `cron/ScheduledProjectScanCron.kt:13-80` mixes orchestration (selecting due tasks), per-task error handling, and Slack alert formatting in one 68-line method that's impossible to unit-test."

## Output

Write **exactly {N} JSONL lines** to the path I specify. Each line is **just** `{"textA": "...", "textB": "..."}` — nothing else. Do not emit commentary before, between, or after lines.
