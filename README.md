# Eligibility-Aware, Explainable Multi-Bank Credit Card Recommendation Using RAG

Code, data and results for the MSc thesis of Reetesh Nigam (Liverpool John Moores University, December 2026).

The system tells an applicant which SBI and HDFC credit cards they are eligible for, and for every other card which rule they fail and what would have to change. Bank rule documents are chunked, embedded with Sentence-BERT and indexed with FAISS. Qwen2.5-7B-Instruct reads each card's rules and extracts its thresholds with citations; deterministic code compares the applicant's profile with those thresholds. The thesis compares this design (`extract_compare`) with the original design in which the LLM decides (`llm`).

On top of the frozen decision engine the repository adds a plain-language interface, a bank portal with rule review and a hash-chained audit log, a third bank (Axis, from public pages), counterfactual explanations, and federated fine-tuning of the rule extractor across simulated banks (RQ5).

All applicant profiles are synthetic. The SBI and HDFC rule documents were written for the study; their thresholds are illustrative and are not current bank criteria.

## Repository layout

```text
src/                 decision engine: domain (oracle, eligibility, counterfactuals, query parsing),
                     application, infrastructure (embedder, FAISS store, LLM client), api.py, prompts.py
src/portal/          bank portal: auth and user management, rule ingest and approval, audit chain
data/                eligibility_table.csv (oracle), gold_test_set.jsonl (120 profiles),
                     rule_docs/ (original), rule_docs_hard/ (A8 set), axis/, portal_samples/
evaluation/          ablations, NL evaluation, counterfactual evaluation, setup checks, reports
fl/                  federated rule extractor (data generation, training, evaluation)
fl/distributed/      Flower server and client apps for the distributed run (D1)
dashboard/           customer dashboard and bank portal pages
deploy/, scripts/    Docker and local scripts for the distributed run
notebooks/           Colab notebooks used for the GPU runs
tests/               automated tests
results/             result files behind the thesis tables (see below)
results_fl/          distributed run D1 and its simulated comparison
results_counterfactual/
```

## Where each thesis result comes from

| Thesis section | Result files |
|---|---|
| 4.3 retrieval, 4.4 ablations A2 to A6, 4.5 error analysis, dev40 check (14 Oct) | `results/results_final_14oct/` |
| 4.6 regeneration on 6 Nov | `results/results_round5_6nov/` |
| 5.2 to 5.4 profile accuracy, McNemar tests, extraction, explanations (canonical) | `results/results_round5_2_canonical/` |
| 5.4 counterfactual explanations | `results_counterfactual/` |
| 5.6 natural-language interface | `results/nl_holdout/` |
| 5.7 and 5.8 prompt-injection test with the 7B extractor | `results/injection/` |
| 5.8 federated fine-tuning, run 1 (Tables 5.8 and 5.9) | `results/fl_run1/` |
| 5.8 distributed run D1 (Table 5.10) | `results_fl/distributed_quick/`, `results_fl/sim_quick/`, `results_fl/logs_*` |
| 4.6 generation cache (reproducibility record) | `results/llm_cache.jsonl`, `results/llm_cache_nl.jsonl` |

`CHANGES.md` records every change to the code and prompts between evaluation rounds, including bugs found and fixed. `EVALUATION_NOTES.md` lists design decisions and known limitations of the evaluation.

## Running it

Python 3.11 or newer.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m src.pipeline            # builds the FAISS index in artifacts/
python -m evaluation.verify_setup # checks documents, oracle, gold labels and index agree
uvicorn src.api:app --reload
```

Without a GPU, set `USE_STUB_LLM=true`; the stub applies the eligibility table so the dashboard and portal can be demonstrated. Set `RAG_DECISION_MODE=extract_compare` for the final design (the API uses it by default). `run_thesis.bat` does all of this on Windows.

- Customer dashboard: `http://127.0.0.1:8000/`
- Bank portal: `http://127.0.0.1:8000/portal` (seed demo accounts with `python -m src.portal.samples`; see `PORTAL_AND_FL.md`)

### API

- `POST /recommend`: structured profile (`annual_income`, `age`, `cibil`, `employment`, `existing_relationship`, `banks`) to per-card decisions with reason and cited chunk.
- `POST /ask`: plain-language message; returns the parsed profile, any follow-up questions, and the decisions with a written answer.
- `GET /status`, `GET /telemetry`, `GET /history?limit=`.

## Reproducing the evaluations

The GPU runs were done on a Colab T4 with the notebooks in `notebooks/`. The main commands:

```bash
# frozen design and baselines (Chapter 4 and Sections 5.2 to 5.5)
python -m evaluation.run_ablation --gold-set data/gold_test_set.jsonl --split test --decision-mode extract_compare --out-dir results/run

# natural-language interface (Section 5.6)
python -m evaluation.run_nl_eval --split holdout --out-dir results/nl_holdout

# counterfactual explanations (Section 5.4), CPU only
python -m evaluation.run_counterfactual_eval

# federated extractor, run 1 (Section 5.8)
python -m fl.run_fl train --out-dir results_fl/run1
python -m fl.run_fl report --out-dir results_fl/run1
```

`run_ablation` and `run_nl_eval` accept `--use-stub-llm` for a GPU-free smoke test, and `fl.run_fl train --preset quick` runs a short federated check. The distributed Flower run is described in `DISTRIBUTED_FL.md`.

```bash
pytest -q
```

## Limitations

The evaluation uses synthetic profiles and self-authored rule documents for eight cards, so the results are a controlled upper bound rather than an estimate of live performance. The bank portal and the bank partnerships are simulated, federated training ran on one GPU and one machine without secure aggregation or differential privacy, and the Axis answer key was compiled from public pages and is provisional. Chapter 6 of the thesis lists all limitations.
