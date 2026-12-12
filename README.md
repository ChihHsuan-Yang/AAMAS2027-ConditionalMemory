# What Should AI Agents Remember?

**Companion paper.** [What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory](https://arxiv.org/abs/2611.03930) (2026 preprint).

[Paper](https://arxiv.org/abs/2611.03930) · [PDF](website/paper.pdf) · [Project page](https://chihhsuan-yang.github.io/AAMAS2027-ConditionalMemory/) · [Dataset](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory) · [Citation](#citation)

Chih-Hsuan Yang\*, Anjir Ahmed Chowdhury\*, Feng Yan, Rajeev Thakur  
Argonne National Laboratory · University of Houston  
\* equal contribution. Corresponding author: Chih-Hsuan Yang.


A long-running agent has to store an experience before it knows which detail a future task will need.
This repository measures how much of that experience survives compression or retrieval. A writer
stores a page visit without seeing the later question. A frozen reader then answers the same question
with and without the memory, with identical filler. The difference in task scores is the memory’s
**paired reward gain**. A cost ledger records the resources used to form, store, retrieve and expose it.

## Findings

- On LongMemEval-V2 single-call factual recall, the same raw memory gained **+0.33 more reward**
  on answer-bearing questions than on matched controls (95% interval +0.21 to +0.46, paired within
  60 memories). The contrast stayed positive with a second reader and in a session with randomized
  memory position, although individual memory–question labels changed.
- The tested task-blind summaries and structured records yielded smaller gains than raw page visits,
  including when total context length was fixed. Dense retrieval recovered 40% of the screen-defined
  answer-bearing memories in its top ten, across 75 tasks. The screen used reference answers.
- On the tested **SciCode and SWE-bench Verified** tasks, even raw memory had no measurable benefit.
  These evaluations do not establish a retention policy for agents that act in an environment.
  See the [scope and limitations](https://arxiv.org/html/2611.03930v1#S6).

## Reproduce the main result

From a clean checkout, install the package with Python 3.10 or newer and run the offline analysis.

```bash
git clone https://github.com/ChihHsuan-Yang/AAMAS2027-ConditionalMemory
cd AAMAS2027-ConditionalMemory
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[analysis,dev]"
python scripts/reproduce_headline.py --bootstrap 10000
```

The script reads a [tracked data slice](results/ledgers/repro/screened_cells_slim.jsonl). It should
report `VERDICT: REPRODUCED`, a contrast of **+0.334861** and a memory-bootstrap interval of
**[+0.209, +0.463]**. Its 1,157 memory–question cells comprise 139 answer-bearing, 146 matched-control
and 872 random cells. For the package tests, run `python -m pytest -q`. The
[reproduction guide](docs/REPRODUCIBILITY.md) provides dataset-based checks, expected outputs, model
and hardware requirements for fresh inference, and files needed for other analyses.

## Use the data and code

| If you want to… | Start here |
|---|---|
| Find the data and script behind a figure or table | [Paper-to-artifact release map](docs/RELEASE_COVERAGE.md) |
| Compare representations, readers or resource costs | [Dataset and loading example](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory), [experimental conditions](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/blob/main/docs/CONDITIONS.md) |
| Inspect the writer, representations and scoring design | [Memory protocol](docs/MEMORY_PROTOCOL.md), [representations](docs/MEMORY_REPRESENTATIONS.md), [implementation](src/p1mem/) |
| Reproduce the fixed-context, position and retrieval follow-ups | [Follow-up package](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory/tree/332cd047e9093a948606c4251bf5b294b0664762/followups_package) |
| Examine the answer-bearing screen or analysis plan | [Screen definition](docs/BEARING_SCREEN_DISCLOSURE.md), [leakage checks](docs/LEAKAGE_AUDIT.md), [preregistration](docs/ANALYSIS_PREREGISTRATION.md) |
| Build the released paper | [Manuscript and build instructions](manuscript/) |

The public overview contains 16,816 evaluation rows, including replicates, across three benchmarks,
two readers and 29 conditions. Select a `condition_id` before comparing scores. Use `source_line` to
locate a row, keep missing scores null, and keep replicates of a memory or task together. The
[dataset card](https://huggingface.co/datasets/AgentsSci/AAMAS2027-ConditionalMemory#using-it-correctly)
explains identity controls, withheld text and partial cost measurements.
[Upstream benchmark licenses](docs/BENCHMARK_LICENSES.md) govern reuse.

## Related research

[Wrong but Useful](https://chihhsuan-yang.github.io/AAAI_Wrong-but-Useful/) measures how a message
can help agents working on the same problem. This paper measures what stored information helps with
a later task. Both are part of [four design choices for AI agents](https://chihhsuan-yang.github.io/projects/#agent-design).

## Citation

Chih-Hsuan Yang, Anjir Ahmed Chowdhury, Feng Yan and Rajeev Thakur (2026).
*[What Is This Memory Useful For? Measuring Task-Conditioned Utility in Long-Term Agent Memory](https://arxiv.org/abs/2611.03930)*.
arXiv:2611.03930. Download [paper and dataset BibTeX](CITATION.bib) or [citation metadata](CITATION.cff).
For data reuse, record the dataset revision analyzed.

## Acknowledgments

This research used resources of the Argonne Leadership Computing Facility, a U.S. Department
of Energy (DOE) Office of Science user facility at Argonne National Laboratory operated under
Contract No. DE-AC02-06CH11357, and was supported by the DOE Office of Science's Advanced
Scientific Computing Research Program and by Laboratory Directed Research and Development
(LDRD) funding from Argonne. The University of Houston coauthors were supported in part by the
National Science Foundation under grants CAREER-2305491 and CNS-2504762.

Contact: <bellayang@anl.gov>
