# Category D — Minimal-diff negative pairs (near-identical, one token apart)

**Label: `different`. Count for this batch: {N}.**

## What this category is

Two texts that are **byte-identical except for one or two tiny code-referent tokens** — different line number, different parameter name, different field, different constant, different array index. Everything else — sentence structure, vocabulary, framing, surrounding identifiers — is exactly the same.

This is the **hardest possible discrimination** for an embedding model. The only signal lives in a handful of identifier tokens. A bad embedder will land these pairs at cosine ≈ 0.99+ and call them duplicates. A good code-aware embedder must register the swap as a meaningful semantic shift.

## Hard rules

Each pair MUST satisfy:

1. **Word-level diff ≤ 4 tokens.** Run `diff` mentally — only a handful of words may differ.
2. **The diff is a code referent.** Allowed differences (pick ONE per pair, or at most two adjacent ones in the same clause):
   - **Line number only**: `line 87` → `line 142`.
   - **One parameter name**: `parseConfig(rawInput)` → `parseConfig(rawBuffer)`.
   - **One field/property name** inside the same class/struct: `user.email` → `user.username`.
   - **One index/offset constant**: `chunks[0]` → `chunks[1]`, `args[2]` → `args[3]`.
   - **One numeric literal that changes meaning**: timeout `30s` → `300s`, retry count `3` → `30`, chunk size `8MB` → `64MB`.
   - **One file path segment**: `services/auth/foo.ts` → `services/billing/foo.ts`.
3. **Everything else must match exactly.** Same sentence structure, same surrounding identifiers, same line breaks, same casing, same punctuation. Copy textA into textB and apply only the allowed swap.
4. **Label is always `different`.** Even though the texts are 99 % overlapping, the underlying code referent differs — that's a different bug, a different code location, a different concrete issue. Production dedup systems should NOT collapse them.
5. Both texts respect the common-header style/length rules.

## Anchor examples

**Example D1** — line number swap (4-token diff):

- textA: "The function `parseConfig(rawInput: string*)` in `src/config/loader.c:87` accepts an unsafe pointer argument that is dereferenced without a null check on line 87, which can lead to a memory leak when the upstream caller passes a stale buffer from the connection pool."
- textB: "The function `parseConfig(rawInput: string*)` in `src/config/loader.c:142` accepts an unsafe pointer argument that is dereferenced without a null check on line 142, which can lead to a memory leak when the upstream caller passes a stale buffer from the connection pool."

**Example D2** — single parameter swap:

- textA: "`writePacket(headerBuf: byte[])` in `net/wire.go:218` does not validate the slice length before copying into the framing buffer, which corrupts the next frame when the slice exceeds 1500 bytes."
- textB: "`writePacket(payloadBuf: byte[])` in `net/wire.go:218` does not validate the slice length before copying into the framing buffer, which corrupts the next frame when the slice exceeds 1500 bytes."

**Example D3** — single numeric literal swap (changes meaning):

- textA: "`StreamHandler.flush()` in `io/stream.py:74` uses a hardcoded `chunk_size=8MB`, forcing the server to allocate large buffers per concurrent stream and risking memory exhaustion."
- textB: "`StreamHandler.flush()` in `io/stream.py:74` uses a hardcoded `chunk_size=64MB`, forcing the server to allocate large buffers per concurrent stream and risking memory exhaustion."

**Example D4** — single field swap:

- textA: "`UserSerializer` in `api/serializers/user.py:33` exposes the `email` field via the public `me` endpoint without consent checks, leaking it to any authenticated caller in the same workspace."
- textB: "`UserSerializer` in `api/serializers/user.py:33` exposes the `phoneNumber` field via the public `me` endpoint without consent checks, leaking it to any authenticated caller in the same workspace."

**Example D5** — single path-segment swap:

- textA: "`apps/auth/views.py:54` constructs the redirect URL from `request.GET['next']` without validating it against an allow-list, exposing an open-redirect vulnerability to phishing."
- textB: "`apps/billing/views.py:54` constructs the redirect URL from `request.GET['next']` without validating it against an allow-list, exposing an open-redirect vulnerability to phishing."

## Output

Write **exactly {N} JSONL lines** to the path I specify. Each line is **just** `{"textA": "...", "textB": "..."}` — nothing else. Do not emit commentary before, between, or after lines.
