# Model arms — who wrote each memory, who read it

**Purpose: no future agent should have to infer which model produced which
result.** Every result row carries these identities in its schema fields
(`memory_writer_model`, `memory_writer_cluster`, `reader_model`,
`reader_cluster`, `reader_prompt_version`, `reader_reasoning_effort`); this
table is the human-readable index of them.

> 🔴 **Cluster and serving configuration are experimental identity.** A change
> to any pinned value defines a **new arm**, never additional data for an
> existing one. Do not backfill across a config change.

## Executed arms

| Arm | Writer | Reader | Cluster | Prompt version | Temp | Max output | Workers | Status |
|---|---|---|---|---|---|---|---|---|
| **A1** LongMemEval Raw | deterministic (`RawExtractiveWriter`, 0 model calls) | `gpt-oss-120b` | metis | `p1_deltau_raw_v1` | 0 | 512 | 16 | **DONE** |
| **A2** LongMemEval Summary | `gpt-oss-120b` | `gpt-oss-120b` | metis | `p1_deltau_raw_v1` | 0 | 512 | 16 | **DONE** |
| **A3** LongMemEval Structured | `gpt-oss-120b` | `gpt-oss-120b` | metis | `p1_deltau_raw_v1` | 0 | 512 | 16 | **DONE** |
| **B1–B3** SciCode Raw/Summary/Structured | deterministic / `gpt-oss-120b` | `gpt-oss-120b` | metis | `scicode_deltau_v1` | 0 | 1024 | 16 | **DONE** (154 pairs, full pool) |
| **C1–C3** SWE-bench Raw/Summary/Structured | deterministic / `gpt-oss-120b` | `gpt-oss-120b` | metis | `swebench_v2_symmetric` | 0 | 2048 (reader) / 1024 (writer) | 16 (writer), sequential (reader) | **DONE** — 321 rep-cells (django 288 + sympy 33) over 107/107 attempted items; **40 matched CELLS** (django 37 + sympy 3). `results/swebench/representations_multirepo_final.json` |

Structured variant: `procedural` on SciCode, `general` on LongMemEval and
SWE-bench.

## Writer × Reader factorial — EXECUTED 2026-10-01

Gemma-written memories are an **additional** writer arm; they never replace or
overwrite the gpt-oss-written memories. `results/repr_scaleup/memories.jsonl`
was asserted byte-unchanged (sha256 `b342151c7f3cac5a…`) before **and** after
the Gemma write pass.

| | Reader gpt-oss | Reader Gemma |
|---|---|---|
| **Writer gpt-oss** (Summary, Structured) | A2/A3 — **DONE** | R2/R3 — **DONE** |
| **Writer Gemma** (Summary, Structured) | W1/W2 — **DONE** | W3/W4 — **DONE** |
| **Writer deterministic** (Raw) | A1 — **DONE** | R1 — **DONE** |

🔴 **Raw has no writer axis and is NOT in the factorial.** It is a
deterministic span with **zero model calls**, so "writer gpt-oss raw" and
"writer Gemma raw" are the same bytes. The factorial covers Summary and
Structured only — and raw is the strongest representation under both readers,
so the factorial does not speak to the project's headline representation.

### FROZEN Gemma WRITER configuration

| Arm | Writer | Reader | Cluster | Writer prompt version | Temp | Max output | Workers |
|---|---|---|---|---|---|---|---|
| **W1** Summary | **`gemma-4-31B-it`** | `gpt-oss-120b` | metis | `summary_v1@1.0.0+6ee16b28b818` | 0 | 512 | 16 |
| **W2** Structured | **`gemma-4-31B-it`** | `gpt-oss-120b` | metis | `structured_v1@1.0.0+163d4cd3eb70` | 0 | 512 | 16 |
| **W3** Summary | **`gemma-4-31B-it`** | **`gemma-4-31B-it`** | metis | `summary_v1@1.0.0+6ee16b28b818` | 0 | 512 | 16 |
| **W4** Structured | **`gemma-4-31B-it`** | **`gemma-4-31B-it`** | metis | `structured_v1@1.0.0+163d4cd3eb70` | 0 | 512 | 16 |

The writer prompt versions are **byte-identical** to the gpt-oss arms' — the
version string is a digest of the prompt file, so equality of the string is
equality of the bytes. Only the writing MODEL differs.

🔴 **`truncation_is_always_an_error` is OFF on the WRITE pass for BOTH
writers, deliberately.** `representations.py` records `finish_reason` and keeps
a truncated-but-parseable memory on purpose, and gpt-oss's 7 truncated
summaries and 3 truncated structured writes are in the published arm on that
basis. Enabling the strict guard for Gemma's writes alone would make the two
writer arms differ in their **admission rule** as well as their model — a
second intervention wearing the first one's name. It stays **ON** for every
Gemma *reader* call, as in the published reader arm.

### 🔴 `gpt-oss-120b` is deterministic WITHIN a session, NOT ACROSS sessions

Measured 2026-10-01 by re-issuing the factorial's **WITHOUT** arm — which
contains no memory and whose request bytes were verified byte-identical
(500/500 stored `context_sha256`) — against the published 2026-09-30 run:

| reader | WITHOUT-arm requests | output text DIFFERS | reward differs | mean reward change |
|---|---:|---:|---:|---:|
| `gpt-oss-120b` | 1,124 | **554** | 84 | **−0.0320** |
| `gemma-4-31B-it` | 1,124 | **0** | 0 | 0.0000 |

**This does not contradict the 248/248 A/A result** — that measurement is
within one session and remains correct. Re-derived from the caches'
`written_at_utc`, the two calls in each A/A pair sit **54–178 s** apart
(gpt-oss) and **608–1,699 s** apart (Gemma), all inside one run. It is a
*different quantity*, and the distinction has to be stated every time either
number is quoted. Full sweep: `docs/SESSION_DETERMINISM_AUDIT.md`.

⚠️ **The two figures quoted for this drift are both correct and describe
different row files**, not a discrepancy: the WITHOUT rows of the writer-Gemma
arm (`factorial_cells_gemma.jsonl`, n=1,124) give **84** reward differences and
**−0.0320**; those of the writer-gpt-oss arm (`factorial_cells_gptoss.jsonl`,
1,122 non-null) give **82** and **−0.0303**. Text differs on **554** in both.
The table below is the writer-Gemma file.

Two consequences, both binding:

1. **Arms that will be compared must be executed in the same session.** The
   writer factorial re-ran its gpt-oss comparator arms for exactly this reason
   (`docs/WRITER_FACTORIAL_PRECOMMITMENT.md`, Amendment 1); a cross-session
   comparator would confound the contrast with the day it ran, by about the
   size of the effect.
2. **Cross-session stability is a property of the MODEL, not the cluster.**
   Gemma drifted 0/1,124 on the identical comparison. This is the same shape as
   `reports_reasoning_tokens` (defect #18): a per-model fact that a
   cluster-keyed assumption cannot express.

🔴 **A writer-arm cache key must name the WRITER.** `memory_content_id` is a
hash of `(episode_id, segment text)` and is therefore **identical across
writers** for the same unit. A key built on it would differ from the published
writer-gpt-oss key only in `context_sha256`. `w2_run_factorial.py` uses a hash
of `(writer_model, memory_text)` instead, and the control artifact verifies the
factorial's memory ids are **disjoint** from the published caches'.

This separates four questions that a single combined change would confound:
**reader effect** (same memory, different reader) · **writer effect** (same
experience compressed by different models) · **same-family effect** (writer and
reader from one family) · **interaction** (does writer choice matter differently
per reader).

🔴 **Cost must not be pooled across models.** Gemma formation and generation
tokens are a different currency from gpt-oss's; the frontier figure keeps model
identity explicit.

## How the reader-only replication stays reader-only

R1–R3 reuse the **exact** memory artifacts gpt-oss read. That is asserted by
`scripts/gemma_reader_smoke.py` at run time, not claimed in prose — the run
ABORTS on any disagreement:

| Gate | What it compares | Result on 2026-09-30 |
|---|---|---|
| 1 | `memories.jsonl` sha256 vs the fingerprint the gpt-oss run recorded | `b342151c7f3cac5a` **MATCH** |
| 2 | system prompt sha256 vs the same fingerprint | `cdc9c36ad4266f53` **MATCH** |
| 3 | rebuilt filler pool sha256 vs the screened run's recorded value | `f6d88934516499fa` **MATCH** |
| 4 | **every rendered request's `context_sha256` vs the hash the gpt-oss cache stored for the same cell** | **16 matched, 0 mismatched**, 8 unverifiable |

Gate 4 is the decisive one: it compares the bytes actually sent, which no
amount of "we used the same script" establishes. Run over the whole corpus it
matches **2,248 / 2,248** gpt-oss cache keys with **zero** mismatches.

**Gate 4 is proven able to fail.** Planting a one-character change in
`cells.py::render_memory` (`--- Note 1 ---` → `--- Note 1 ----`) turned
16 matches into 16 mismatches and aborted the run. A gate that has only ever
passed is not known to discriminate.

**The 8 "unverifiable" are a real limitation, stated rather than glossed.** The
raw/screened cache was written under the **v1** cache key shape, which had no
`context_sha256` field at all. For `raw`, byte-identity therefore rests on
gates 1–3 (memory text, prompt, filler pool) and not on a stored request hash.
This is reported in the artifact as `unverifiable_v1_key`, never counted as
agreement — an absent check must not read as a passing one.

### What the smoke test is, and what may not be said about it

`results/gemma_reader/smoke_cells.jsonl` — **12 rows**, 2 cells ×
3 representations × 2 replicates, 24 real calls. Every row carries
`provenance.SMOKE_TEST_NOT_A_RESULT = true`.

🔴 **No ΔU, no `utility_label`, and no reader comparison may be quoted from
it.** `n` is far below the pre-registration's requirements, there is no
measured noise floor for this arm, and all 12 rows are correctly labelled
`undetermined`. It proves the plumbing, nothing else.

Eligibility was fixed **before any Gemma output existed** and is
**non-outcome-based**: stratum ∈ {BEARING, MATCHED_CONTROL}; the write
succeeded; a gpt-oss cached request exists for the cell (its **existence**
only, never its content); then sorted by `(memory_unit_locator, task_id)` and
the first *n* taken. Selecting cells where gpt-oss did well — or badly — would
be exactly the outcome filtering the house rules forbid.

### Cache separation across readers — proven behaviourally

`scripts/gemma_cache_separation_proof.py` →
`results/gemma_reader/cache_separation_proof.json`, **11/11 checks pass**
against the live endpoints:

```text
1. gpt-oss, cold                      MISS
2. gpt-oss again  [POSITIVE CONTROL]  HIT    <-- without this, step 3 is vacuous
3. gemma, SAME key fields             MISS   <-- the separation
4. gemma again                        HIT    (serves GEMMA's text)

2 rows, 2 distinct key_hash, 2 distinct model_id, DIFFERENT response text
```

The positive control is the point: a cache that never hit at all would also
show a "miss" at step 3 and look correct. And the proof is **not vacuous** —
removing `model_id` from `KEY_FIELDS` reproduces the crossing (a Gemma lookup
then HITs and is served `GPT-OSS ANSWER`), and restoring it restores the miss.

> Reading the artifact: `row["key"]` is the key **dict**, `row["key_hash"]` is
> the digest. Three agents have now mis-read this same four-field record.

## Reproduce

```bash
cd /Users/bellayang/Documents/2026/p1_memory_utility/repo
PY=/Users/bellayang/miniconda3/bin/python3   # system python3 is 3.9 and breaks pytest

$PY scripts/gemma_cache_separation_proof.py          # 11/11, live endpoints
$PY scripts/gemma_reader_smoke.py --dry-run          # gates only, no calls
$PY scripts/gemma_reader_smoke.py                    # 24 calls, 12 rows
$PY -m pytest tests/test_reader_arms.py -q           # 19 passed
$PY -c "import sys;sys.path.insert(0,'src');from p1mem import validate as V;\
r=V.validate_file('results/gemma_reader/smoke_cells.jsonl');\
print(sum(i.severity=='error' for i in r.issues),'errors')"   # 0 errors
```
