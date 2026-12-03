# mea-repair-eval — Verifiable Zero-LLM Automated Program Repair Benchmark

Public scientific evaluation, generated patches, and ablation artifacts for the **MEA v15.0 Clean Engine** on QuixBugs (40 Python defects).

> **Notice on Intellectual Property (Open Verification / Closed Core):** This repository publishes all generated unified diffs, ablation logs, failure diagnostics, and independent verification instructions so that every reported result can be reproduced and audited using the official QuixBugs test suite. The proprietary repair core (AST mutation synthesizer, QUBO simulated annealing solver, and Q-RAG indexing engine) remains closed-source.

## Executive Summary

MEA (v15.0 Clean) is a 100% Zero-LLM, local-first neuro-symbolic Automated Program Repair (APR) engine combining:

1. **Traceback-Driven AST Guards** for runtime crash isolation;
2. **Six Generic AST Mutation Families** (constructed without QuixBugs-specific symptom whitelists);
3. **QUBO Combinatorial Optimization** (single-point, simultaneous multi-point, and 2nd-generation beam composition);
4. **Episodic Quantum-Inspired Retrieval (`Q-RAG v3`)** trained strictly on disjoint external corpora;
5. **Deterministic Subprocess Verification** (`pytest`, 4.0s timeout per candidate).

**Execution Environment:** Runs **100% locally on a standard laptop CPU (AMD Ryzen 7 5700U @ 1.80 GHz, 24 GB RAM, integrated graphics)** using quantum-inspired QUBO simulated annealing and classical vector/fractal indexing—no dedicated GPU, no QPU, and no cloud LLM APIs required.

### Headline Results (QuixBugs — 40 Python Programs)


| Metric | With Q-RAG v3 | Without Q-RAG (Baseline) | Notes |
| :--- | :---: | :---: | :--- |
| **Test-Suite Pass (`pytest`)** | **34 / 40 (85.0%)** | **34 / 40 (85.0%)** | Verified via isolated `pytest` subprocesses |
| **Exact Normalized AST Match** | 26 / 40 (65.0%) | 26 / 40 (65.0%) | Identical AST (docstrings stripped) to ground truth |
| **Clean Semantic Equivalents (`AST!=`)** | 6 / 40 (15.0%) | 6 / 40 (15.0%) | Audited valid fixes differing syntactically from reference |
| **Plausible / Spec-Gaming Patches (`AST!=`)** | 2 / 40 (5.0%) | 2 / 40 (5.0%) | Pass all tests with suboptimal complexity / dead term |
| **Strict Clean Semantic Total** | **32 / 40 (80.0%)** | **32 / 40 (80.0%)** | Excludes the 2 plausible patches requiring caveats |
| **Unsolved Cases** | 6 / 40 (15.0%) | 6 / 40 (15.0%) | Open expressiveness & coupling targets |
| **Total QUBO Anneals (across 40 cases)** | 1,457 | 1,455 | Mean Q-RAG recall latency: `1.33 ms` |

**Resolution Mode Breakdown** (identical across both runs):
- `CRASH` (Traceback Null-Guard AST): **1** (`detect_cycle`)
- `QUBO_1P` (Single-point QUBO): **31**
- `QUBO_MULTI` (Simultaneous multi-point QUBO): **1** (`rpn_eval`)
- `QUBO_GEN2` (2nd-generation beam + QUBO): **1** (`shortest_path_length`)

## Architecture Overview (High-Level)

```text
Buggy Program + Pytest Suite
   │
   ▼
[1] Traceback Runtime Pre-Pass (up to 3 steps)
   │  └─ Synthesizes targeted null/boundary AST guards (e.g., detect_cycle)
   ▼
[2] Abstract AST Tokenization + Q-RAG v3 Retrieval (1.33 ms avg)
   │  └─ Queries abstract rule priors (disjoint corpus, 0 QuixBugs leakage)
   ▼
[3] Generic AST Candidate Generation (6 mutation families)
   │
   ▼
[4] QUBO Combinatorial Annealing (QUBO_1P -> QUBO_MULTI -> QUBO_GEN2)
   │  └─ Fast in-RAM fitness + conflict matrix + parsimony penalties
   ▼
[5] Final Gatekeeper: Isolated pytest Subprocess (timeout = 4.0s)
```

## Zero-Hallucination Properties

Unlike generative LLM repair pipelines, MEA operates strictly over valid Python Abstract Syntax Trees (`ast.parse` / `ast.unparse`). It cannot hallucinate non-existent APIs, invalid syntax, or external dependencies, and never modifies test files.

## Anti-Leakage & Contamination Audit

To ensure scientific validity without memorization or benchmark leakage:

- **Disjoint Q-RAG v3 Corpus:**
  The base memory (`_mea_qrag_repair_cache_v2` → balanced into `v3`) was built exclusively from:
  - `bigcode/humanevalpack` (HumanEvalFix Python split)
  - `Muennighoff/python-bugs` (1,000 real-world Python bug-fix commits)
- **Rule Balancing:**
  Q-RAG v3 caps entries at `MAX_POR_REGRA = 18` diverse structural signatures per abstract rule ID (e.g., `bin:Add->Mod`, `bool:And->Or`, `cmp:In->Eq`, `var:swap`), weighted by $\max(0.25, \min(1.0, 1 / \sqrt{\text{freq}}))$.
- **Zero QuixBugs Identifier Leakage:**
  Automated whole-word regex auditing across all files in `_mea_qrag_repair_cache_v3` (`meta_regras.json`) and `_mea_qrag_episodic_v3.json` confirmed `0` matches for any of the 40 QuixBugs function/problem names.
- **No Symptom Whitelists:**
  v15.0 Clean stripped curated QuixBugs-specific rules present in earlier internal prototypes (which dropped the score from `37/40` to `34/40`, exposing `kth`, `pascal`, and `sqrt` as genuine generalization gaps).

## Semantic Audit of Divergent (`[AST!=]`) & `CRASH` Patches

All 8 patches that passed `pytest` with an AST differing from the official QuixBugs reference were manually audited:

### 1. Valid & Clean Semantic Equivalents (6/8)

| Problem | Mode | Generated Fix Summary | Audit Verdict |
| :--- | :--- | :--- | :--- |
| `detect_cycle` | `CRASH` | `if (hare.successor if hare is not None else None) is None:` | Valid. Targeted AST null-guard on `AttributeError` line (not a `try/except` bypass). |
| `depth_first_search` | `QUBO_1P` | Moves `nodesvisited.add(node)` into `else:` prior to `if node is goalnode: return True` | Valid. Preserves cycle safety and reachability semantics. |
| `levenshtein` | `QUBO_1P` | `return 0 + levenshtein(source[1:], target[1:])` | Valid. Mathematically identical to removing `1 +`. |
| `minimum_spanning_tree` | `QUBO_1P` | `for node in list(group_by_node[u]):` | Valid. Prevents `Set` mutation during iteration and updates merged component. |
| `next_permutation` | `QUBO_1P` | `if perm[j] > perm[i]:` | Valid. Exact semantic fix (minor AST tuple formatting difference). |
| `rpn_eval` | `QUBO_MULTI` | Swaps operands in `-` (`b - a`) and `/` (`b / a`) lambdas | Valid. Correctly compensates for LIFO `pop()` order (`a`, then `b`). |

### 2. Plausible / Specification-Gaming Patches (2/8)

Consistent with known APR literature on test-suite adequacy, two passing patches exploit test-suite limits rather than reflecting optimal algorithmic intent:

- **`get_factors` (`QUBO_1P [AST!=]`):**
  Mutates `for i in range(2, int(n ** 0.5) + 1):` → `for i in range(2, int(n ** 0.5) + 1 + n):`.
  - *Audit note:* Functionally correct for all `n >= 1` (finds prime `n` during iteration), but degrades time complexity from `O(sqrt(n))` to `O(n)` because the test suite does not enforce asymptotic runtime bounds.
- **`shortest_path_length` (`QUBO_GEN2 [AST!=]`):**
  Mutates the candidate distance expression to `distance + (get(unvisited_nodes, startnode) + length_by_edge[node, nextnode])`.
  - *Audit note:* Because `startnode` is popped from `unvisited_nodes` in the first iteration, `get(unvisited_nodes, startnode)` evaluates to `0` throughout execution. Thus the patch computes the exact Dijkstra distance via a redundant zero-valued call introduced by 2nd-generation composition.

## Ablation Study: Q-RAG v3 vs. Neutral QUBO Baseline

While both configurations achieved `34/40` (`85.0%`) and nearly identical total anneals (`1,457` vs. `1,455`), per-problem telemetry exposes a clear positive vs. negative transfer trade-off:

### Strong Positive Acceleration (with Q-RAG v3)

| Problem | SEM Q-RAG (Ann / Time) | COM Q-RAG v3 (Ann / Time) | Delta |
| :--- | :---: | :---: | :--- |
| `hanoi` | 59 ann / 19,181.4 ms | **12 ann / 5,615.3 ms** | **-47 anneals (3.4× faster)** |
| `to_base` | 30 ann / 9,812.8 ms | **9 ann / 4,927.0 ms** | **-21 anneals (2.0× faster)** |
| `minimum_spanning_tree` | 37 ann / 6,325.9 ms | **20 ann / 4,806.9 ms** | **-17 anneals** |
| `knapsack` | 13 ann / 6,447.4 ms | **8 ann / 4,789.1 ms** | **-5 anneals** |
| `bitcount` | 6 ann / 11,918.8 ms | **2 ann / 9,168.1 ms** | **-4 anneals** |
| `kth` *(unsolved)* | Fit 5/7 (71%) | **Fit 6/7 (88%)** | **+17 pp partial fitness** |
| `pascal` *(unsolved)* | Fit 1/5 (46%) | **Fit 2/5 (62%)** | **+16 pp partial fitness** |

### Negative Transfer / Prior Misdirection (with Q-RAG v3)

| Problem | SEM Q-RAG (Ann / Time) | COM Q-RAG v3 (Ann / Time) | Delta |
| :--- | :---: | :---: | :--- |
| `find_in_sorted` | 9 ann / 3,842.7 ms | 69 ann / 18,745.8 ms | +60 anneals |
| `shortest_path_lengths` | 39 ann / 11,849.2 ms | 56 ann / 15,639.9 ms | +17 anneals |
| `levenshtein` | 2 ann / 9,719.6 ms | 10 ann / 16,026.1 ms | +8 anneals |
| `next_permutation` | 19 ann / 5,546.9 ms | 29 ann / 7,163.2 ms | +10 anneals |
| `longest_common_subsequence` | 29 ann / 16,409.4 ms | 36 ann / 19,960.1 ms | +7 anneals |

> **Key Takeaway:** Static QUBO prior bias from Q-RAG v3 cuts search effort up to `3.4×` when the retrieved abstract pattern matches, but traps the annealer in suboptimal local basins when structural tokens trigger false-positive priors (notably `find_in_sorted`). Planned `v15.1` work introduces adaptive prior decay if no fitness improvement occurs within $K$ anneals.

## Analysis of the 6 Unsolved Cases

| Problem | Best Fitness (Q-RAG v3 / No Q-RAG) | Anneals | Symptom | Root-Cause Bottleneck (Generic AST Scope) |
| :--- | :---: | :---: | :---: | :--- |
| `kth` | 6/7 (88%) / 5/7 (71%) | 205 | `RUNTIME_EXC` | Spurious defensive guard (`else None`) coupled with `k - num_lessoreq` causes edge failure on empty slice; requires stronger QUBO parsimony isolation. |
| `pascal` | 2/5 (62%) / 1/5 (46%) | 205 | `ASSERT_OTHER` | Requires `+ 1` constant offset inside `range(0, r)` upper bound argument. |
| `shunting_yard` | 2/6 (56%) / 2/6 (56%) | 110 | `STRUCT_NESTING` | Requires post-loop statement insertion (`opstack.append(token)`) nested inside an inner `else:` block (currently supported at function root level, as seen in `wrap`). |
| `possible_change` | 3/10 (43%) / 3/10 (43%) | 119 | `RUNTIME_EXC` | Requires extending `if` guard with empty-sequence protection (`or not coins`) prior to unpacking. |
| `sqrt` | 3/7 (43%) / 3/7 (43%) | 113 | `TIMEOUT` | Requires scalar polynomial lift (`approx -> approx ** 2`) inside `abs(...)` convergence check. |
| `shortest_paths` | 0/3 (0%) / 0/3 (0%) | 47 | `ASSERT_OTHER` | Requires coupled LHS assignment target mutation (`weight_by_edge[u, v]` → `weight_by_node[v]`). |

## Repository Structure & Independent Verification

```text
mea-repair-eval/
├── README.md
├── patches/
│   ├── com_qrag_v3/        # 34 unified diffs generated with Q-RAG v3
│   └── sem_qrag/           # 34 unified diffs generated without Q-RAG
├── results/                # Raw benchmark logs & structured summaries (optional)
└── verify_patches.py       # Open verification harness against official QuixBugs
```

### How to Independently Verify All 34 Patches

1. Clone the official QuixBugs repository (or place `python_programs` and `python_testcases` locally).
2. Apply any `.diff` from `patches/com_qrag_v3/` or `patches/sem_qrag/` to its corresponding `python_programs/<name>.py`.
3. Run `pytest python_testcases/test_<name>.py` (or run `python verify_patches.py`).

## Roadmap

- **Prior Decay Calibration:** Add annealing decay to Q-RAG v3 QUBO priors to retain `hanoi`/`to_base` speedups without regressing `find_in_sorted`.
- **Generic Operator Expansion:** Close the 6 remaining QuixBugs defects via general AST operators (nested post-loop append, `range +1` offset, scalar squaring, coupled LHS subscript target swap) without per-problem heuristics.
- **Scale-Out Benchmark:** Publish audited HumanEvalFix (164 problems, blind) and multi-file repository repair evaluations.

---

Copyright © 2026 Bruno Loureiro Desidera. Benchmark artifacts, diffs, and verification scripts are provided for reproducible scientific evaluation.
