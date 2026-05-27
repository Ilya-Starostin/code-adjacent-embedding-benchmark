# Common header (referenced from every category prompt)

## Style & format

You are generating training data to evaluate **embedding models on text that describes code defects**. Imagine the text is the output of an automated code-review system (think: GitHub Copilot's review, SonarQube's narrative output, or an LLM scanning a PR).

Every generated text must:

1. Sound like **natural English prose with code-adjacent tokens embedded** — function names, file paths, line numbers, type signatures, identifiers in backticks. _Not_ a code snippet, _not_ a Stack Overflow answer, _not_ a tutorial. A diagnostic finding.
2. Length: **60–180 tokens per text** (one short paragraph or two).
3. Mention at least **one specific code location** — either a file path with line number (`src/foo.ts:142`), or a function/method name in backticks, or both.
4. Use realistic identifier conventions for the chosen language (snake_case in Python, camelCase in TS/JS, PascalCase classes, etc.).
5. Stay grounded — don't generate vague text like "this code has bugs". Each text should describe **one concrete issue with concrete consequences**.

## Output

Produce a **JSONL file** — one JSON object per line, no array wrapper, no leading commentary. **Minimal schema — only two keys per line:**

```json
{ "textA": "...", "textB": "..." }
```

That is the only thing the pipeline needs. The category (A/B/C/D) and the `same`/`different` label are derived from the output filename you write to — you do NOT need to include them in each row. No `pairId`, no `seed`, no `notes`, no `category`, no `label`. Just `textA` and `textB`. Saves tokens.

## Anti-patterns to avoid

- ❌ Duplicate pairs (different pairId, identical or near-identical texts on both sides → both pairs invalid).
- ❌ Recognisable template fillers (`<FUNCTION>`, `TODO`, `EXAMPLE`).
- ❌ Generic prose that doesn't reference any code location.
- ❌ Markdown lists or numbered headings _inside_ textA / textB.
- ❌ Cross-language mixing within one text (one text = one language).
- ❌ The literal example bug-classes from this prompt verbatim — paraphrase them.

## Diversity

Across your batch of {N} pairs, you must cover:

- ≥ 8 distinct languages (from the seed list).
- ≥ 15 distinct bug classes (from the seed list).
- A variety of framework contexts.
- A mix of severity flavours (security-critical, perf, correctness, code-style, observability).
