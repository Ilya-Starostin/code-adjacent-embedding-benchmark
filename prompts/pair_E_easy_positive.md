# Category E — Easy positive pairs (near-identical, same code)

**Label: `same`. Count for this batch: {N}.**

## What this category is

Two texts that are **byte-near-identical** — overall sentence structure identical, almost all words identical, but with one or two **non-semantic wording tweaks** (synonym swap on a function word, article change, light reordering of a phrase, terse vs verbose connector). They describe **the same defect at the same code location** — every identifier, file path, line number, and code referent matches exactly.

This is the symmetric counterpart to Category D. D pairs are near-duplicate text where the small diff is on a **code referent** (line `87` vs `142`) and the label is `different`. E pairs are near-duplicate text where the small diff is on **non-code wording** (e.g. "on line 87" vs "at line 87") and the label is `same`.

This is the sanity ceiling: every reasonable embedding model should land these pairs at cosine ≈ 1.0 and correctly call them duplicates.

## Hard rules

Each pair MUST satisfy:

1. **Word-level diff ≤ 4 tokens.** Run `diff` mentally — only a handful of words may differ.
2. **The diff is on non-code wording.** Allowed differences (pick ONE per pair, or at most two adjacent ones in the same clause):
   - **Preposition / connector swap**: `on line 87` → `at line 87`; `because of X` → `due to X`; `which can lead to` → `that can cause`.
   - **Article change**: `a memory leak` → `the memory leak`; `the function` → `function` (drop article entirely).
   - **Synonym on a non-code noun/verb**: `accepts` → `takes`; `passes` → `forwards`; `connection pool` → `connection cache` (must NOT change the technical meaning).
   - **Minor reordering**: `dereferenced without a null check` → `dereferenced with no null check`; `for each entry` → `for every entry`.
   - **Singular ↔ plural on a non-referent noun**: `buffer` → `buffers` (only if the meaning is preserved).
3. **Every code referent MUST be byte-identical between the two sides.** Function names, file paths, line numbers, parameter names, fields, constants, indices — **all identical**. If any code referent differs, this is a Category D pair, not E.
4. **Sentence structure is preserved overall** — same paragraph shape, same length within a few tokens, same emphasis order.
5. **Label is always `same`.** The two texts describe the same bug at the same code point, with only cosmetic wording variation.
6. Both texts respect the common-header style/length rules.

## What separates E from D

| Aspect          | D (minimal-diff negative)                                                               | E (easy positive)                                               |
| --------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Word-level diff | ≤ 4 tokens                                                                              | ≤ 4 tokens                                                      |
| The diff is on… | a **code referent** (line number, parameter name, field, constant, index, path segment) | **non-code wording** (preposition, article, synonym, connector) |
| Code referents  | **differ** between sides                                                                | **byte-identical** between sides                                |
| Label           | `different` (different bug at different code point)                                     | `same` (same bug, cosmetic wording variation)                   |

## What separates E from B

B is "same bug, very different wording" — ≤ 40 % non-identifier word overlap, different sentence structure, different framing. E is "same bug, almost identical wording" — ≥ 99 % overlap, identical sentence shape, only 1–2 cosmetic tweaks.

## Anchor examples

**Example E1** — preposition swap (4-token diff):

- textA: "The function `parseConfig(rawInput: string*)` in `src/config/loader.c:87` accepts an unsafe pointer argument that is dereferenced without a null check on line 87, which can lead to a memory leak when the upstream caller passes a stale buffer from the connection pool."
- textB: "The function `parseConfig(rawInput: string*)` in `src/config/loader.c:87` accepts an unsafe pointer argument that is dereferenced without a null check at line 87, which can lead to a memory leak when the upstream caller passes a stale buffer from the connection pool."

**Example E2** — synonym on a verb:

- textA: "`writePacket(headerBuf: byte[])` in `net/wire.go:218` does not validate the slice length before copying into the framing buffer, which corrupts the next frame when the slice exceeds 1500 bytes."
- textB: "`writePacket(headerBuf: byte[])` in `net/wire.go:218` does not check the slice length before copying into the framing buffer, which corrupts the next frame when the slice exceeds 1500 bytes."

**Example E3** — article change + minor reorder:

- textA: "`StreamHandler.flush()` in `io/stream.py:74` uses a hardcoded `chunk_size=8MB`, forcing the server to allocate large buffers per concurrent stream and risking memory exhaustion."
- textB: "The `StreamHandler.flush()` method in `io/stream.py:74` uses a hardcoded `chunk_size=8MB`, forcing the server to allocate large buffers per concurrent stream and risking memory exhaustion."

**Example E4** — synonym on a noun (preserves meaning):

- textA: "`UserSerializer` in `api/serializers/user.py:33` exposes the `email` field via the public `me` endpoint without consent checks, leaking it to any authenticated caller in the same workspace."
- textB: "`UserSerializer` in `api/serializers/user.py:33` exposes the `email` field via the public `me` endpoint without consent verification, leaking it to any authenticated caller in the same workspace."

**Example E5** — connector swap:

- textA: "`apps/auth/views.py:54` constructs the redirect URL from `request.GET['next']` without validating it against an allow-list, exposing an open-redirect vulnerability to phishing."
- textB: "`apps/auth/views.py:54` builds the redirect URL from `request.GET['next']` without validating it against an allow-list, exposing an open-redirect vulnerability to phishing."

## Output

Write **exactly {N} JSONL lines** to the path I specify. Each line is **just** `{"textA": "...", "textB": "..."}` — nothing else. Do not emit commentary before, between, or after lines.
