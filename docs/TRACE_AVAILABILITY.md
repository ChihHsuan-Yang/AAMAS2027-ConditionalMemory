# Availability of paired measurements

| Benchmark | Available for reuse | Coverage limit |
|---|---|---|
| LongMemEval-V2 | Paired with/without scores by condition, representation and reader in the [public dataset](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory). Fixed-context, randomized-position and retrieval analyses have [separate files](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/tree/332cd047e9093a948606c4251bf5b294b0664762/followups_package). | Match readers and sessions, preserve replicate grouping and exclude cache-affected pairs in the fixed-context analysis. |
| SciCode | Raw memory text and derived measurements for 154 released rows. | Reader output text was not retained. The original Summary and Structured memory text was not retained, so those rows are absent. |
| SWE-bench Verified | Identifiers and derived measurements for 127 released rows. | Restricted text is withheld. The record identifies the affected fields. |

Use [release coverage](RELEASE_COVERAGE.md) to match paper results to public data and [reproduction instructions](REPRODUCIBILITY.md) for scripts that require separately obtained benchmark inputs. Apply the [benchmark-specific licenses](BENCHMARK_LICENSES.md).
