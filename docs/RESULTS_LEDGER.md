# Result ledgers

The [released paper](https://arxiv.org/abs/2611.03930) reports controlled with/without-memory comparisons under matched conditions. Use the [release coverage map](RELEASE_COVERAGE.md) to select the right source and denominator for a figure or table.

| Analysis | Released evidence |
|---|---|
| Primary screened comparison | [Screened cells](../results/ledgers/repro/screened_cells_slim.jsonl), [reproduction guide](REPRODUCIBILITY.md) |
| Reader comparison | [Session-matched comparisons](../results/ledgers/repro/raw_session_matched/), [reader transfer data](../results/ledgers/repro/gemma_reader/) |
| Scientific coding and software engineering | [SciCode](../results/ledgers/repro/scicode/), [SWE-bench Verified](../results/ledgers/repro/swebench/) |
| Fixed context, randomized position and retrieval | [Public follow-up package](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/tree/332cd047e9093a948606c4251bf5b294b0664762/followups_package) |

Consult [invalid and superseded measurements](INVALID_AND_SUPERSEDED.md) before using pilot results. The [condition index](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/CONDITIONS.md) identifies the reader, writer and representation needed for a comparison.
