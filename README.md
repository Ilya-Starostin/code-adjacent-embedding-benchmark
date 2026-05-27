# code-adjacent-embedding-benchmark

Supplementary data for the paper:

> **Code-Specialised versus Generalist Embedding Models for Semantic Deduplication of Code-Adjacent Natural-Language Text: An Empirical Comparison.**
> Ilya Starostin, 2026.

The paper compares eight off-the-shelf text-embedding configurations on a
synthetic 10 000-pair benchmark engineered to expose specific failure modes
that arise when embedding text that *describes* code (bug reports,
code-review findings, incident post-mortems, etc.). This repository holds
the verbatim generation prompts and the resulting datasets so that the
benchmark can be reproduced or extended.

## Contents

```
prompts/
  _common_header.md            Shared style and format header given to every generation agent
  pair_A_hard_negative.md      Category A — same wording, different code (label: different)
  pair_B_hard_positive.md      Category B — different wording, same code (label: same)
  pair_C_easy_negative.md      Category C — unrelated defects (label: different)
  pair_D_minimal_diff_negative.md  Category D — ≤2-token code-referent diff (label: different)
  pair_E_easy_positive.md      Category E — ≤2-token non-code wording diff (label: same)
  seed_topics.md               Languages, frameworks, bug classes, file-path patterns
  style_samples.md             Anchor examples for tone calibration

data/
  pairs.raw.jsonl              All 10 000 generated pairs with category + ground-truth label
  pairs.tuning.jsonl           Stratified 15 % split (1500 pairs) for per-model threshold tuning
  pairs.eval.jsonl             Stratified 85 % split (8500 pairs) for evaluation
```

Each line in the dataset files is a single JSON object of the form:

```json
{
  "pairId": "...",
  "category": "A" | "B" | "C" | "D" | "E",
  "label": "same" | "different",
  "textA": "...",
  "textB": "...",
  "seed": { "language": "...", "framework": "...", "bugClass": "...", "codeLocation": "..." },
  "notes": "..."
}
```

The category label is encoded structurally by which generation prompt
produced the pair; the agent itself never sees or writes a `label` field.

## How the pairs were produced

A fleet of parallel agents running Anthropic Claude Sonnet 4.6 produced
the pairs. Every agent received: the shared style/format header
(`prompts/_common_header.md`), one of the five category prompts
(`prompts/pair_*.md`), a non-overlapping slice of the seed-topics list
(`prompts/seed_topics.md`), and a target batch size. After generation,
pairs were deduplicated on a content hash and each category was truncated
to its 2000-pair target. See §3 of the paper for the full protocol.

## License

The prompts and datasets in this repository are released under
[Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
You are free to use, modify, and redistribute them, provided you cite the
paper above.

## Contact

Ilya Starostin · `ilyastarostind@gmail.com` · [ORCID 0009-0001-5686-0814](https://orcid.org/0009-0001-5686-0814)
