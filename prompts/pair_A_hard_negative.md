# Category A — Hard negative pairs (similar wording, different code)

**Label: `different`. Count for this batch: {N}.**

## What this category is

Two texts that **read very similarly** — same template, same bug-class vocabulary, similar sentence structure — but describe **bugs in different parts of the codebase**. The literal words overlap heavily; the code references diverge.

This is the failure mode where a generalist embedder collapses two distinct bugs into one "duplicate" — the bad-models-give-false-positives class.

## Hard rules

Each pair MUST satisfy:

1. **Lexical similarity is high.** At least 60 % of the non-identifier words overlap between textA and textB. They follow the same template phrasing ("X function does Y, which can cause Z").
2. **Code references diverge.** At least all of these differ between the two sides:
   - Function / method name.
   - File path.
   - Line number (or line range).
   - At least one structural identifier (class, module, struct, variable).
3. **Same bug class on both sides.** Both texts describe, say, "memory leak from null deref" or "missing auth check" — same defect category, but instantiated in two different places. They are NOT the same bug.
4. **Same (language, framework) seed per pair.** Pick one language + framework combo per pair; both sides must stay in it.
5. Both texts respect the common-header style/length rules.

## Anchor examples

**Example A1** — same template, different functions/files:

- textA: "The function `parseConfig(rawInput: char*)` in `src/loader/parser.c:87` dereferences an unsafe pointer without a null check, which can lead to a memory leak when the upstream caller passes a stale buffer from the connection pool."
- textB: "The function `mergeBuffers(outBuf: byte*, inBuf: byte*)` in `src/io/buffer.c:142` dereferences unsafe pointer arguments without a null check, which can lead to a memory leak when the upstream caller passes a stale buffer from the serialization layer."

**Example A2** — same bug class in different services:

- textA: "`AuthService.login()` in `services/auth/auth.service.ts:54` constructs a SQL query by string-concatenating the user-supplied `email` field, exposing the endpoint to SQL injection."
- textB: "`BillingService.lookupCustomer()` in `services/billing/billing.service.ts:128` constructs a SQL query by string-concatenating the user-supplied `customerId` field, exposing the endpoint to SQL injection."

**Example A3** — same pattern, different routes:

- textA: "The `/pricing/quote` endpoint in `apps/pricing/views.py:31` uses an unbounded `Promise.allSettled` over an array of provider lookups, risking event-loop exhaustion under burst traffic."
- textB: "The `/notifications/dispatch` endpoint in `apps/notifications/views.py:88` uses an unbounded `Promise.allSettled` over an array of recipient lookups, risking event-loop exhaustion under burst traffic."

## Output

Write **exactly {N} JSONL lines** to the path I specify. Each line is **just** `{"textA": "...", "textB": "..."}` — nothing else. Do not emit commentary before, between, or after lines.
