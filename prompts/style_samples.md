# Style samples (from real production code-review output)

These are real text snippets from our production code-review system — the exact style of text your generated pairs must mimic. Note: prose with code-adjacent tokens (function names, file paths, line numbers, framework names), 1-2 paragraphs, mix of `snake_case` / `CamelCase`, backticked identifiers, concrete consequences.

**Sample 1 — Django view, HTTP method confusion (security/correctness):**

> FetchCriticalReportsByBillView uses the non-standard 'allowed_methods' attribute instead of 'http_method_names', which may bypass framework-level method enforcement. Django's internal dispatch mechanism and most common base views in this project use 'http_method_names' to restrict which HTTP verbs a view accepts. By defining 'allowed_methods' instead, the framework's built-in 405 Method Not Allowed handling is not triggered, potentially allowing unexpected HTTP verbs (like POST or DELETE) to reach the 'get' method or causing confusion with custom middlewares that rely on 'http_method_names'.

**Sample 2 — Python worker race condition (concurrency):**

> Race condition in background file worker can cause tasks to be ignored or delayed indefinitely. In `background_file_worker`, the `file_operations_event.clear()` call occurs inside the lock but after checking if the queue is empty. However, the `wait()` call is outside the lock. If `save_queue_to_json` adds a task and sets the event immediately after the worker pops the last item but before it reaches the `clear()` call, the event will be cleared despite a new item being present.

**Sample 3 — Hardcoded payment response (correctness/contract violation):**

> GeneratePaymentIntent now returns a static hardcoded order and lab ID instead of preparing a real payment intent. The GeneratePaymentIntent view has been modified to return a fixed JSON response with a hardcoded order_id ('order_SJVJc1wZxEQ2j7') and transaction_id. This bypasses the prepare_payment_intent logic entirely, meaning the endpoint no longer functions as intended for real transactions despite its name and class signature.

**Sample 4 — Rate-limit removal (security/abuse):**

> The rate-limiting cooldown check for resending reports is disabled in `resend_reports_api`, allowing potential spam or resource exhaustion. The `should_resend_reports` check is intended to enforce a 4-hour cooldown between report resend requests. Disabling this check allows an authenticated user to trigger report submission tasks (SMS, Email, WhatsApp) repeatedly without restriction, leading to potential abuse or unnecessary cost/resource usage.

**Sample 5 — Vue front-end race (frontend/state):**

> Potential race condition or stale data in `handleCopyToThisPeriod` and `handleCopyToAllPeriods` due to asynchronous store synchronization. In `MultipleTimeInputCellRenderer.vue`, the `updateCellData` method now schedules store synchronization via `scheduleStoreReferenceSync` (using `requestAnimationFrame`) when `shouldSkipNodeCalls` is true. However, `handleCopyToThisPeriod` and `handleCopyToAllPeriods` call `updateCellData()` followed immediately by `copyToPeriod` or `copyToAll`. Since the store update is now deferred to the next animation frame, the copy utilities (which read directly from the store via `multipleContractorsStore.getContractorsRowData()`) may operate on stale data before the current cell's changes have been flushed to the store.

## What to copy

- **Voice**: third-person diagnostic — "X does Y, which causes Z". No "I" / "you" / "we".
- **Structure**: one or two paragraphs. Headline-style first sentence stating the problem; follow-on sentences explaining specifics and consequences.
- **Identifiers**: backtick inline symbols (`func`, `Class.method`), quote file paths and line numbers (e.g. `lines 81-87`).
- **Specificity**: always name a concrete file/function/line. Never vague ("this code", "the function" without further qualification).
- **Length**: 60–200 tokens per text (samples 1–4 are at the upper end of this range; sample 2 is at the lower end).
