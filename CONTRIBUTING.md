# Contributing

Pull requests adding new papers, benchmarks, or open-source implementations on multi-agent organizations, shared memory, coordination protocols, and safety governance are welcome.

## Adding a Paper to `PAPERS.md`

1. Pick the single closest subsection in [`PAPERS.md`](PAPERS.md). Each entry should appear under one primary category.
2. Follow the existing four-column table format:

| Ref. | Year | Paper | Summary |
| ---: | ---: | --- | --- |
| - | 2026 | [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) | Classifies failure modes across system design, inter-agent coordination, and verification. [Code](https://github.com/multi-agent-systems-failure-taxonomy/MAST) |

3. Keep `Ref.` numbers `1` through `210` fixed to match the December 2026 bibliography of [arXiv:2612.31967](https://arxiv.org/abs/2612.31967). Use `-` in the `Ref.` column for newly added works.
4. Link the official proceedings, DOI, specification, or arXiv page, and append `[Code](https://github.com/...)` at the end of the summary when an official repository exists.
5. Keep the summary factual and concise (one sentence stating what the system builds or measures).

## Pull Request Checklist

- Check for duplicate entries (including preprints later renamed at a conference or journal).
- Verify that all external links and Markdown tables render properly.
- In the pull request description, briefly note why the work fits the target subsection and link any benchmark numbers or code repositories referenced.
