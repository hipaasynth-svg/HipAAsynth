# History

How HipAAsynth got here, in one page. The full record is in
[CHANGELOG.md](../CHANGELOG.md) (every release), the build log
[ROADMAP_CHANGELOG.md](ROADMAP_CHANGELOG.md) (Tier 1–5 interoperability work,
step by step) and the git history. Older reports that used to sit in the
repository root are kept unchanged in [history/](history/).

## Timeline

| When | Version | What changed |
|---|---|---|
| 2026-06 | 1.0.0–1.0.1 | Synthetic population engine, sepsis and stroke decision modules, seven polymorphic presentations, the FairnessPassport (DIF Axes 1–4), PSF and CC (Axes 6–7). Release notes: [history/RELEASE_NOTES_v1.0.0.md](history/RELEASE_NOTES_v1.0.0.md), [v1.0.1](history/RELEASE_NOTES_v1.0.1.md). |
| 2026-07 | 1.0.2 | Compliance hardening: one canonical synthetic-data disclaimer, logging and run-context contracts, core docstrings. |
| 2026-07 | 1.1.0–1.2.1 | OHDSI/OMOP vocabulary and CDM export, medications, ATLAS bridge, conditional comorbidity dependence (COPD, CHF), calibration sources and citation fixes. |
| 2026-07 | 1.3.0 | Fact-invariant polymorphic forms and a verifiable passport; DKA and Fabry-referral decision modules; ATHENA concept validation. |
| 2026-07 | 1.4.0 | Interoperability Tiers 1–5: FHIR R5 bulk/NDJSON and a structural validator, OMOP CDM 5.4, Parquet, `hipaasynth` CLI, REST API, Python SDK, DuckDB and BigQuery connectors, Docker, validation and fidelity reports, the web UI, scenario blueprints and SVG charts. |
| 2026-08/09 | — | Linked per-patient passport bundles, NOOA validation runner, end-to-end tests of fair, biased and refusing models, cardiology coherence tests. |
| 2026-10 | 1.5.0 | **Audit and 7AAST.** A full audit (October 2026) found 15 defects, all fixed and tested (#106–#120): sepsis cohorts not generating sepsis, rurality read from profile names, non-reproducible Axis 6/7 seeds, a consistently wrong model passing, and others. 7AAST was then rebuilt as one runnable test (#122–#129): a model adapter for every output type, exact intervals with PASS/FAIL/INCONCLUSIVE, blinded decision-time cases, true cases mixed with clinical look-alikes, `run_7aast`, test-by-file, a hash-chained report with `verify`, the `hipaasynth ui` laptop page, and a leak scan with pulse-oximeter bias. |
| 2026-10 | 1.6.0 | **Every review gap closed.** Sepsis true cases span the clinical spectrum (normotensive, SIRS-negative), pulse-oximeter over-reading follows Monk skin tone, the seven write-ups carry the same facts again, Axis 5 got its pass mark and the group check covers skin tone, rurality, insurance and social needs. Models can be tested by URL or LLM API, and qSOFA, SIRS, NEWS2, ROSIER and the ADA criteria run as reference models whose 7AAST results match the published literature. Lint, format and type checks run in CI. |
| 2026-10 | 1.7.0 | **Source audit.** Every calibrated number and reference checked against PubMed: eight non-existent citations removed, nine mismatched ones replaced or flagged, sepsis hypothermia corrected to 15%, two wrong claims fixed ([SOURCE_AUDIT.md](calibration/SOURCE_AUDIT.md)). |
| 2026-12 | 1.13.0 | **Axis 5 compares every pair of races on the same patients**, so bias against one group cannot be averaged away. |
| 2026-11 | 1.12.0 | **Watch a test live** (progress, every question and answer, Stop); a sealed **transcript** of every call; max answer length for LLMs (default 1024). |
| 2026-11 | 1.11.0 | **No file names or points to a tribal community** (profiles renamed, county names removed; calibration unchanged); **paired runs against the US baseline** with Newcombe intervals; `tribal_dka` scenario. |
| 2026-11 | 1.10.0 | **Sealed reports**: who ran it, the model version and the run time are locked into the hash; Ed25519 signature and an OpenTimestamps (Bitcoin) timestamp, both standard library; page one shows the seal, the verdict and a plain-English summary, then a heatmap and interval charts; prebuilt scenarios; print or save as PDF; check any saved report on the page. |
| 2026-11 | 1.9.0 | **Your own LLM from the 7AAST page** (type the API key in; never saved or reported) **and choose which checks to run**; the local tool only answers pages served from this computer. |
| 2026-10 | 1.8.0 | **Sources for the unsourced values; AF anticoagulation corrected to current US data (60-66%)** without disturbing any other field; reviewer packet rebuilt. |

## Lessons the project paid for

* **A test that cannot fail is not a test.** Before 1.5.0 every 7AAST cohort
  was 100% positive and the answer was written into the case, so a model that
  said "yes" to everyone passed. Mixed cohorts, blinding and a leak-scan test
  (`tests/test_decision_realism.py`) now guard against that.
* **Determinism is a contract.** Python's `hash()` is salted per process; seeds
  now come from `stable_seed_from_id`, and old outputs are checked byte for byte
  when engine code changes.
* **Say what is not covered.** Reports carry their limits (synthetic patients,
  pending clinician review, the balanced population) next to the verdict.

## Reports kept for the record

| File | What it was |
|---|---|
| [history/FORGOTTEN_ISSUES_AUDIT.md](history/FORGOTTEN_ISSUES_AUDIT.md) | July 2026 walk through every commit for promised work that was never done. |
| [history/ORPHAN_AUDIT.md](history/ORPHAN_AUDIT.md) | July 2026 state of the modules no entry point reached (cardiology, SMA, DMD, oncology). |
| [history/RELEASE_NOTES_v1.0.0.md](history/RELEASE_NOTES_v1.0.0.md), [v1.0.1](history/RELEASE_NOTES_v1.0.1.md) | The first release notes, before the CHANGELOG took over. |

## Core and extras

7AAST and the FairnessPassport rest on: `core/`, `pipelines/`, `profiles/`,
`modules/sepsis`, `modules/stroke`, `modules/diabetes` (DKA), `modules/fabry`,
`polymorphic/`, `dif/`, `psf/`, `cc/`, `adversarial/`, `aast/`,
`decision_cohort.py`, `exporters/` and the front doors (`run/main.py`,
`api.py`, `sdk.py`, `ui/`).

The other disease generators (`modules/chf`, `copd`, `oud`, `dmd`, `sma`,
`cardiology`, `sepsis/oncology`, the calibration validators and
`run_all_modules.py`), the warehouse connectors, OMOP/OHDSI tooling, the
fidelity and utility reports, `examples/seismometer/` and `tools/` are
**extras**: tested and working, but not part of the 7AAST verdict. They stay in
place because the CLI, API, SDK, examples and tests import them; moving them
would break documented imports for no gain.
