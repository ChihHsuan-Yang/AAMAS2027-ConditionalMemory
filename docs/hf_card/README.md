---
pretty_name: "Conditional Memory Utility Dataset — Long-Term LLM Agent Memory"
license: other
license_name: mixed-per-row-see-data-card
task_categories:
  - question-answering
language:
  - en
size_categories:
  - 10K<n<100K
tags:
  - agent-memory
  - memory-utility
  - long-term-memory
  - counterfactual-evaluation
  - memory-compression
  - memory-retrieval
configs:
  - config_name: overview
    default: true
    data_files:
      - split: train
        path: data/overview.parquet
  - config_name: cells
    data_files:
      - split: train
        path: data/cells.jsonl
---

# Conditional Memory Utility Dataset — Long-Term LLM Agent Memory

Which details should an agent retain for a future task? Each row records how a frozen reader performed with and without one memory. Use the paired scores to compare raw page visits with task-blind summaries and structured records, study how utility varies across later questions, or inspect costs within a condition. Even raw memories showed no measurable benefit on the tested coding tasks.

**Read before use.** This mixed-source evaluation release follows [per-source reuse terms](#license-and-reuse). Some text is withheld. The [condition index](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/CONDITIONS.md) distinguishes readers, representations and controls. Rows include replicates.

**16,816 records · 3 benchmarks · 2 readers · 29 experimental conditions** (plus three follow-up runs in `followups_package/`)

Companion paper: [What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory](https://arxiv.org/abs/2611.03930), by Chih-Hsuan Yang, Anjir Ahmed Chowdhury, Feng Yan and Rajeev Thakur (2026 preprint).

[Project page](https://chihhsuan-yang.github.io/AAMAS2027-ConditionalMemory/) · [Code and reproduction](https://github.com/ChihHsuan-Yang/AAMAS2027-ConditionalMemory) · [Citation](#citation)

---

## Quick start

Use the compact overview for numeric scores and token counts. The example pins the dataset revision used by the paper’s reproduction guide.

```python
from datasets import load_dataset

REV = "332cd047e9093a948606c4251bf5b294b0664762"
df = load_dataset("AgentsSci/AAMAS2027-ConditionalMemory", "overview", split="train", revision=REV).to_pandas()
print(df.shape)            # (16816, 23)
print(df[["condition_id", "delta_utility", "memory_tokens_exposed"]].head())
```

`train` is only the Hub's name for the single stored split. It is not a validated training
partition. Do not randomly split replicate rows of the same memory or task into train and test.

### Example: the paper's headline contrast

Within each memory, compare the mean gain on answer-bearing task pairs with the mean gain on
matched-control task pairs, then average over memories.

```python
s = df[df.condition_id == "lmev2_raw_metis_gptoss120b_screened_v1"].dropna(subset=["delta_utility"])
cell = s.groupby(["memory_id", "future_task_id", "bearing_label"]).delta_utility.mean().reset_index()
per_memory = cell.groupby(["memory_id", "bearing_label"]).delta_utility.mean().unstack()
print((per_memory["BEARING"] - per_memory["MATCHED_CONTROL"]).dropna().mean())   # about +0.33
```

This is the screened primary run: 60 memories and 1,157 memory–task cells. The paper reports
**+0.33** (95% interval +0.21 to +0.46).

For the full 98-field records, including available text and nested provenance, use
[`data/cells.jsonl` at `v0.6-length-control`](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/v0.6-length-control/data/cells.jsonl)
(about 318 MB). The overview and follow-up tables are available at the commit pinned above.

## Interpreting the measurements

A record identifies a **memory**, a later **task**, a **representation**, a **reader**, an
**experimental condition** and a **replicate**, and stores the scores of both arms together:

```text
delta_utility = reward_with_memory − reward_without_memory
```

Positive means the memory raised the recorded score, negative means it lowered it, and zero
means the measured score did not change. These are observations under the recorded
conditions, not permanent properties of a memory.

- **Use the numeric scores.** All 16,816 values of `utility_label` are `undetermined`; this
  snapshot has no ready-made helped/hurt target.
- **Missing is not zero.** Paired scores exist for 16,638 records; 178 records have at least
  one missing score and are left `null`.

The [schema guide](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/SCHEMA.md) defines all overview columns and the full record.
For cost analyses, distinguish the tokens spent forming the memory from the tokens exposed to
the reader. Preserve missing measurements when comparing conditions.

## Coverage

| `benchmark` | Records | What is included |
|---|---:|---|
| `longmemeval_v2` | 16,535 | Raw, Summary and Structured memories; reader and writer comparisons; length controls |
| `scicode` | 154 | Raw-memory records. Reader output text was not retained |
| `swebench_verified` | 127 | Identifiers and derived measurements. Restricted text is withheld |

The two readers are `gpt-oss-120b` and `gemma-4-31B-it`. The [condition index](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/CONDITIONS.md)
gives counts by reader, writer and experimental condition.

The fixed-context, position and retrieval analyses have separate files in the
[follow-up package](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/tree/332cd047e9093a948606c4251bf5b294b0664762/followups_package).
These rows are outside the overview and full-record tables.

| Folder | Run | Paper items | Rows |
|---|---|---|---:|
| `followups_package/x1/` | Second session, randomized memory position (`lmev2_raw_metis_gptoss120b_screened_posrand_v1`) | Figures 5a and 6; session and position statistics in S11 | 855 |
| `followups_package/x2/` | Fixed total context, four arms (`lmev2_metis_gptoss120b_fixedctx_v1_{raw,summary,structured,trunc_last_matched}`) | Table S5, Figure 3b (right) | 2,216 |
| `followups_package/x3/` | Retrieval baselines scored against the screen's labels (`per_task.jsonl`, 75 tasks) | Table S6, Figure 4b, Figure S5c | 75 |

For the fixed-context run, pair records by `source_episode_metadata.memory_unit_locator`
and `future_task_id`, and select the representation with `provenance.arm`. The `*_lenctl_v1`
conditions match exposed memory tokens and use a different control. The
[release map](https://github.com/ChihHsuan-Yang/AAMAS2027-ConditionalMemory/blob/main/docs/RELEASE_COVERAGE.md)
links figures and tables to inputs and commands.

## Using it correctly

- **Select by `condition_id`.** Truncation arms keep `memory_representation = raw`, so that
  field alone does not separate arms.
- **`lmev2_trunclast_20000_lenctl_v1` is an A/A identity control.** It renders identically to
  Raw. Do not count it as independent evidence or pool it with Raw. The overview flags it with
  `is_identity_control`.
- **Compare matched conditions.** Reader, prompt, session and pairing design all matter. A
  comparison across unmatched conditions can mix a representation effect with other changes.
- **Do not deduplicate or join on `row_id`, `cell_id` or `memory_id`.** They are content
  hashes and some collide: `row_id` has 26 duplicate occurrences, which the overview
  preserves. Use `source_line` to locate a record.
- **`bearing_label` is a screening label, not a utility label.** It comes from an
  answer-aware screen, which is an evaluation instrument, not a deployable retriever.
- **A non-significant length-matched difference is not equivalence.** Read the historical
  reports together with the paper's controls and stated scope.

---

## Missing and withheld text

| Source | Available text and interpretation |
|---|---|
| SciCode | All 154 released Raw cells include verified memory text. Reader outputs were not retained and use `__OUTPUT_NOT_RETAINED_BY_THE_RUN__`. The 308 Summary and Structured cells are absent because their original memory text was not retained. |
| SWE-bench Verified | Identifiers and derived measurements are available. Restricted upstream text is withheld with `__WITHHELD_SEE_LICENSE__`, and affected fields are listed in `text_fields_withheld`. |

## Validation

On the released JSONL, the expected summary is `16816 rows | 0 errors | 6160 warnings`. The warnings cover incomplete provenance, withheld identifiers or missing token measurements.
Run it from a local dataset checkout:

```bash
PYTHONPATH=code python -B -m p1mem.validate data/cells.jsonl --max-print 0
```

## License and reuse

The Hub metadata says `license: other` because this mixed release is not covered by one
blanket license. Reuse follows the per-source terms in `license_source_reference` and in
[docs/BENCHMARK_LICENSES.md](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/BENCHMARK_LICENSES.md). Making this repository public does
not release restricted upstream text.

For provenance and checksums, see the [main manifest](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/MANIFEST.json) and
[follow-up manifest](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/followups_package/MANIFEST_followups.json). The
[dataset index](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/DATASET_INDEX.md) maps pinned snapshots to the analyses they support.

## Citation

Record the dataset revision you used alongside the companion paper.

```bibtex
@misc{yang2026memoryuseful,
  title         = {What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory},
  author        = {Yang, Chih-Hsuan and Chowdhury, Anjir Ahmed and Yan, Feng and Thakur, Rajeev},
  year          = {2026},
  month         = nov,
  eprint        = {2611.03930},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2611.03930}
}
```

Dataset:

```bibtex
@misc{yang2026conditionalmemorydataset,
  author       = {Yang, Chih-Hsuan and Chowdhury, Anjir Ahmed and Yan, Feng and Thakur, Rajeev},
  title        = {Conditional Memory Utility Dataset},
  year         = {2026},
  howpublished = {Hugging Face},
  url          = {https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory},
  note         = {Revision 332cd047e9093a948606c4251bf5b294b0664762}
}
```