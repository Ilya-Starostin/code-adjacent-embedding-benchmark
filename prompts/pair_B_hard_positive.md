# Category B — Hard positive pairs (different wording, same code)

**Label: `same`. Count for this batch: {N}.**

## What this category is

Two texts that **read very differently** — different phrasing, different sentence structure, different surface vocabulary — but describe **the same underlying defect at the same code location**. This is what happens when an LLM re-scans the same code on two different days and produces two paraphrased findings of one bug.

This is the failure mode where a generalist embedder fails to recognise paraphrase and lets a real duplicate through — the bad-models-give-false-negatives class.

## Hard rules

Each pair MUST satisfy:

1. **Same code location on both sides.** The function name, file path, and (approximately) the line/region referenced must match. Identifiers may be aliased (`runTask` vs ``the `runTask` invocation`` is fine; line `54` vs `lines 50-60` is fine).
2. **Lexical overlap is LOW.** At most 40 % overlap on **non-identifier** words. Use different verbs, different framing, different sentence shapes. One side can be terse, the other verbose.
3. **Same underlying bug** — both texts describe the same root cause and same consequence, even if they emphasise different aspects.
4. Both texts respect the common-header style/length rules.
5. Identifiers (function/file/symbol) should appear in both texts, but **wrapped in different syntactic positions** — e.g. one says ``calls the `commit()` method``, the other says ``the `commit()` call inside the transaction block``.

## Anchor examples

**Example B1** — sequential I/O in a loop:

- textA: "Sequential I/O operations within a loop can lead to significant performance degradation. The `for…of` loop in `worker/runner.ts:37` iterates over the task list and performs `await runTask(task);` for each entry, causing total latency to scale linearly with the number of pending tasks."
- textB: "`worker/runner.ts` (lines 37–65) processes enqueued tasks one at a time inside an async iteration that awaits `runTask(task)` on every step, so end-to-end duration grows proportional to the queue size — a problem the moment burst traffic arrives."

**Example B2** — debug flags enabled in shared config:

- textA: "Global `DEBUG` and `DB_DEBUG` flags are explicitly enabled in `config/settings/common.py:18-19`, potentially exposing sensitive environment details and database queries to any environment that inherits from this base file."
- textB: "`config/settings/common.py` has debug switches (`DEBUG`, `DB_DEBUG`) turned on around line 18, which means downstream environments — staging and prod included — end up with verbose stack traces and SQL output leaking into the response."

**Example B3** — race condition in a worker:

- textA: "Race condition in `background_file_worker` (lines 142–160 of `core/workers/file.py`): `file_operations_event.clear()` happens after the queue-empty check but `wait()` runs outside the lock, so a producer adding work between the two ops will see its event swallowed."
- textB: "`core/workers/file.py` contains a TOCTOU-shaped bug in `background_file_worker` around line 145: clearing the event flag and waiting on it are split across the lock boundary, which makes it possible to lose wakeups when a new task is enqueued mid-cycle."

## Output

Write **exactly {N} JSONL lines** to the path I specify. Each line is **just** `{"textA": "...", "textB": "..."}` — nothing else. Do not emit commentary before, between, or after lines.
