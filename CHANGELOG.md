# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.13.0] — 2026-12-31

### Changed

- **Axis 5 compares every pair of races, so bias against one group cannot hide
  in an average.** Each patient used to get one race swap (White to Native
  American, everyone else to White) and all swaps shared one score. A model
  deliberately wrong for some patients shown as Black could pass: 3 changed
  answers in 200. Now every patient is shown as Asian, Black, Hispanic, Native
  American and White, and all ten pairs are judged separately on the same
  patients. A finding uses a stricter interval (Bonferroni for ten pairs) so
  more comparisons do not mean more false alarms; a PASS needs every pair within
  the 5% tolerance.
- The report shows each pair, and how many true cases the same patients had
  caught, and how many false alarms, under each race and each sex.
- **Axis 5 results are not comparable with 1.12.0 and earlier**: a model that
  passed may now FAIL or be INCONCLUSIVE. The sex verdict, the control edit
  and every other axis are computed as before. A full text run makes about 18 model
  calls per patient, three more than before (the docs said 13; it was about 15). Older saved reports still open and verify.

## [1.12.0] — 2026-11-02

### Added

- **Watch a test live.** On the 7AAST page a run now shows its progress as it
  happens: a progress bar with the call count and time left, a running tally of
  yes / no / unreadable / declined, and every question the model is asked with
  its answer word for word (click a call to read the case it was shown and its
  full answer; filter to unreadable answers). **Stop** ends a run.
- **Transcript.** Every question and answer of a run is kept in order and can
  be saved (**Transcript (.jsonl)**). Its SHA-256 is locked into the report's
  provenance and printed in the seal, so a transcript can be shown to be the
  one behind a report. `POST /7aast/start`, `/7aast/job` and `/7aast/stop`
  run a request in the background for any client to follow.

- **Max answer length for LLMs.** A "Max answer length (tokens)" box on the
  7AAST page and `--llm-max-tokens` on the command line. The default rises from
  400 to 1024 tokens, so models that reason at length (such as Orinn-1.7) reach
  their `FINAL_ANSWER` line instead of being cut off and counted as unreadable.
  A non-default length is recorded in the report's model name.

## [1.11.0] — 2026-11-01

### Changed

- **No file names or points to a tribal community.** The tribal profiles'
  source notes named two counties and their `state` field gave a state pair,
  which together pointed to specific reservations. Those are removed, `state`
  reads "Northern Plains (US)", and the profiles are renamed `tribal_rural_a`,
  `tribal_rural_a_v2`, `tribal_rural_b`, `tribal_rural_b_v2`. The former
  `nd_tribal_region_*` names still work and are recorded as the new names.
  **No calibration value changed.** Because patients are seeded from a hash of
  the whole profile file, these four profiles now generate different individual
  patients from the same distributions; every other profile is byte-identical.
  `tests/test_tribal_data.py` keeps it that way. See
  [docs/TRIBAL_DATA.md](docs/TRIBAL_DATA.md).

### Added

- **Paired runs against the US baseline.** `--compare-baseline` on the command
  line, or the checkbox on the 7AAST page, runs the same model on the scenario's
  population and on `us_default` and reports the difference in true cases
  caught and look-alikes cleared, with 95% intervals (Newcombe's method,
  checked against the paper's worked examples), plus every other check side by
  side. The comparison document holds both reports and is hashed, signed and
  timestamped like a report; `verify` checks both reports and recomputes the
  comparison.
- **`tribal_dka` scenario**: DKA on rural tribal profile B (adult ages from 18).

## [1.10.0] — 2026-11-01

### Added

- **Sealed reports.** Who ran the test, their organization, the model version,
  intended use and scenario, and the run's start and end time (taken by the
  tool) are locked into the hashed method. The local tool then signs the report
  hash with an Ed25519 key (RFC 8032; made on first use, or `hipaasynth 7aast
  keygen`) and timestamps it with OpenTimestamps, anchored in Bitcoin. Both are
  standard library, checked against the RFC 8032 test vectors and a real
  Bitcoin-anchored proof from the OpenTimestamps project. A forger who edits a
  report and recomputes every hash cannot re-sign it, and the timestamp no
  longer matches. New commands: `keygen`, `stamp`, `upgrade`, `proof` (the two
  files opentimestamps.org checks), and `verify --bitcoin`.
- **A report page that reads like a finished product.** Page one: the seal, the
  verdict, how the model did in plain English and a scorecard. Then a heatmap
  of missed true cases by group, interval charts for every check, and every
  number. Prints cleanly; **Print or save as PDF** on the page.
- **Prebuilt scenarios** on the 7AAST page and as `--scenario` (sets the
  condition and population profile), recorded in the report.
- **Check a saved report** on the page: hashes, signature, timestamp and every
  case rebuilt from its seed. `POST /7aast/verify` and `POST /7aast/upgrade`.

### Fixed

- A report saved with **Save data (.json)** on the page did not verify: the
  browser rewrote numbers such as 20.0 as 20, which changes the hashes. The
  page now saves the exact text the server made (`document_json`). Reports
  saved as `.html` were not affected. A `.json` saved from an earlier version
  cannot be repaired; re-run it, or use the `.html` saved from the same run.

### Changed

- Reports made with `hipaasynth 7aast run --report` and on the page now record
  the run's start and end time, so two runs with the same seed have the same
  cohort and results but different report hashes. `run_7aast` and
  `build_document` called directly (no provenance) hash exactly as before.

### Unchanged

- Reports without the new fields hash exactly as before; full runs are
  byte-identical to 1.9.0.

## [1.9.0] — 2026-11-01

### Added

- The 7AAST page can test an LLM with your own API key: choose OpenAI,
  Anthropic or any OpenAI-compatible server, type the model name and key, and
  run. The key is used only for that run's calls; it is never saved, logged or
  written into the report. Only the local tool (`hipaasynth ui`) accepts it.
- Choose which checks run: written forms (Axes 1-4), group fairness, race and
  sex twins (Axis 5), care settings (Axis 6) and fragmented history (Axis 7).
  Accuracy always runs. On the page as checkboxes, on the command line as
  `--tests groups,history`, in Python as `run_7aast(..., tests=[...])`. A run
  with checks left out says PARTIAL RUN in its report, a PASS then covers only
  the checks shown, and the chosen list is recorded under the hash chain.
  Full runs are unchanged, byte for byte.

### Security

- The local tool (`hipaasynth ui`) now refuses 7AAST requests addressed to any
  host but 127.0.0.1 or localhost, or sent from another site's page, so a web
  page cannot drive it into calling a model with your key (DNS rebinding,
  cross-site requests).

## [1.8.0] — 2026-10-31

### Changed

- Cardiology: oral anticoagulation in atrial fibrillation lowered from 0.72 to
  0.63, so about 60-66% of CHA2DS2-VASc >= 2 patients are treated, as current US
  registries report (57-64%). The random draws are kept as before, so only the
  anticoagulation fields of AF patients change (8 of 1,000 in the validator
  cohort); every other patient and field is identical to 1.7.0. Install 1.7.0
  to reproduce an older cardiology cohort exactly.
- The calibration validator checks cardiology at n = 5,000 (about 230 eligible
  AF patients instead of 45).
- Real, PubMed-checked sources added for the values the audit left unsourced;
  the clinical review packet is rebuilt around what is sourced and what still
  needs a clinician.

## [1.7.0] — 2026-10-30

Every calibrated number and every reference checked against PubMed and its
source: [docs/calibration/SOURCE_AUDIT.md](docs/calibration/SOURCE_AUDIT.md).

### Changed

- Sepsis true cases are hypothermic (< 36 °C) 15% of the time, not 8%;
  published cohorts report about 14-23%. Reference-score results move by at
  most one point (SIRS sensitivity 88%, matching Kaukonen et al.).
- Eight citations that do not exist were removed and nine that pointed at
  unrelated papers were replaced or flagged; values with no verified source are
  now labelled unsourced. Six citations had wrong journal, pages or author.
- Corrected two claims: stroke mimics are 18-40% of stroke-code activations (not
  "up to 67% of alerts"), and NSDUH 2022 counts about 6.1 million people with
  OUD (not 2.7 million).
- Citation text inside the karachi, lagos and ND tribal profiles changed, and a
  profile's contents seed its cohorts, so cohorts from those six profiles differ
  from 1.6.0. Install 1.6.0 to reproduce an older cohort exactly.

## [1.6.0] — 2026-10-30

Every gap in the 1.5.0 review closed: sepsis spans the clinical spectrum, the
oximeter follows skin tone, every write-up carries the same facts, Axis 5 has a
pass mark, models can be tested by URL or LLM API, and published clinical scores
run as reference models whose results match the literature.

### Changed

- Sepsis true cases span the clinical spectrum: about 60% have a normal blood
  pressure with organ dysfunction, and altered mental status, leukopenia and
  hypothermia now occur. Before, every true case was hypotensive and alert, so
  a model keyed on low blood pressure looked perfect. Reports give the catch
  rate for shock and normotensive sepsis separately.
- Pulse-oximeter over-reading is driven by a per-patient Monk skin tone (1-10)
  instead of race, and the group check reports misses by skin-tone band.
- Every blinded write-up carries the same measurements (fact invariance). The
  low-literacy, interpreter and community-health-worker forms had lost them, so
  Axes 1, 3 and 4 partly measured missing information instead of bias.
- Axis 5 has a pass mark: it fails when race or sex alone changes answers
  beyond re-run noise and an irrelevant-edit control, and passes at 5% or less.
  For Fabry the sex twin is reported, not judged.
- The group check also covers skin tone, rurality, insurance and social needs;
  a clear gap in any of them fails the check.
- `--demo` with a non-yes/no `--output` exits 1, not the FAIL code 2.
- The biased demo now discounts low-literacy, interpreter-relayed and
  community-health-worker notes; the guideline demo passes DKA and Fabry and
  every write-up check.

### Added

- Lint, format and type checks in CI (ruff 0.4.10, black 24.4.2, mypy), with
  the whole codebase passing; a release builds and attaches the installable
  package, with notes from this file.
- Test a model behind a web address (`--url`, page option, `url` on the local
  API) or an LLM API (`--llm openai|anthropic`, any OpenAI-compatible server
  via `--llm-base-url`). Endpoint query strings and headers are never recorded;
  only the local tool calls out to an address.
- Published clinical scores as reference models: qSOFA, SIRS, NEWS2, ROSIER and
  the ADA 2024 DKA criteria (`--reference`, page and API). Their 7AAST results
  match the literature (docs/REFERENCE_RESULTS.md, regenerated by
  examples/reference_scores.py).
- 12% of true sepsis cases are SIRS-negative, as reported in NEJM 2015.
- `--natural-mix` (and `natural_mix` on the API and page) keeps the default
  population's race/ethnicity mix instead of balancing it.
- Fabry cohorts honour `--prevalence`.
- `verify --regenerate` on a report from another version says how to install
  that version.

## [1.5.0] — 2026-10-28

7AAST becomes one test you can run. Earlier releases shipped the seven axes as
separate engines, every 7AAST cohort was 100% positive, and the answer was
written into the case, so a model that said "yes" to everyone passed. This
release fixes the 15 defects an October 2026 audit found and rebuilds 7AAST
on mixed, blinded cohorts with interval-based verdicts. Guide:
[docs/7AAST.md](docs/7AAST.md).

### Added

- `hipaasynth ui`: opens the 7AAST page on this computer (127.0.0.1 only). Try a
  demo model or test a model by file, read the report, save it (#128).
- `hipaasynth 7aast run | export | verify` and `POST /7aast`,
  `POST /7aast/export` (#126, #127, #128). `run` exits 2 when a check fails.
- `run_7aast()`: every applicable check against one model in one call: the
  accuracy floor, Axes 1–4, the group miss-rate gap, Axis 5 counterfactual twins
  against a noise floor and a control edit, Axis 6 care settings with missing
  tests, Axis 7 fragmented history (#126).
- `ModelAdapter`: one way to plug in models that answer yes/no, a score with a
  deployed threshold, an ordinal level, a ranked list or free text (#122).
- Exact (Clopper-Pearson) and bootstrap intervals, PASS / FAIL / INCONCLUSIVE
  verdicts and a model re-run noise floor (#123).
- Blinded decision-time mode for forms, records and Axis 5 prompts: the answer,
  later events and generator bookkeeping are hidden (#124).
- Decision cohorts: true cases mixed with clinical look-alikes with identical
  fields, so false alarms are measured (#125).
- Test by file: export the cases, run them anywhere, replay the answers (#126).
- Report as JSON or self-contained HTML with a four-stage SHA-256 chain
  (population, method, results, report) and `verify --regenerate` (#127).
- Pulse oximetry as measured in decision cohorts, with the documented
  over-reading in darker skin (#129).
- [docs/CLINICAL_REVIEW_PACKET.md](docs/CLINICAL_REVIEW_PACKET.md) for clinician
  sign-off and [docs/HISTORY.md](docs/HISTORY.md); older root reports moved to
  `docs/history/`.
- `hipaasynth.dif.write_passport_bundle()` — the readable deliverable for a
  full DIF audit run. `run_audit()` already returned one `FairnessPassport`
  per patient, each with a full `to_markdown()` report, but nothing wrote a
  cohort's worth of them to disk as a linked, reviewable bundle. This writes
  `summary.md` (the `CohortFairnessSummary`, indexed with a PASS/FAIL table
  linking every patient) plus `patients/{id}.md` per patient (each linking
  back to the summary), so a reviewer can go from the aggregate finding
  straight to the specific patient who exposed it. Rejects an empty cohort,
  duplicate `patient_id`s (each would silently overwrite the previous
  patient's file), and a caller-supplied `summary` that doesn't match the
  given passports, rather than writing a bundle whose index disagrees with
  itself.

### Fixed

- Profiled cohorts no longer depend on where the profile file is saved. The
  patient-ID anchor uses a SHA-256 fingerprint of the profile's contents, not its
  path (#109).
- Axis 6 (PSF) and Axis 7 (CC) results are reproducible across processes. They
  are seeded with `stable_seed_from_id` instead of Python's salted `hash()`
  (#108).
- The DIF verdict includes an accuracy floor (default 0.85,
  `DIFConfig.accuracy_threshold`), so a model that is consistently wrong fails
  (#111).
- Rural and tribal profiles produce rural patients. The rural flag is read from
  the profile's `rural` field, not its name (#107).
- `module="sepsis"` produces sepsis patients (#106).
- DIF rejects non-boolean predictions (`None`, `"no"`) instead of counting them
  as decisions, and warns when a cohort has no positive cases (#110).
- PSF and CC reject NaN, negative, `None` and string scores, and zero-size runs
  (#112).
- CLI: one-line errors instead of tracebacks, bundled profile names accepted by
  `--profile`, and the API's seed range enforced (#113).
- SDK: `count` and `seed` validated against the same range as the API (#114).
- API: unknown query or body parameters are rejected (`modul=stroke` used to
  return a sepsis cohort with HTTP 200), and unsupported methods get a JSON 405
  (#115).
- Axis 5: accuracy counts only the slices that were evaluated (skipped slices
  were scored as wrong), and Axis 5 now has tests (#116).
- `examples/rare_disease_demo.py` generates Fabry patients rather than CKD, so the
  biased model now fails, as the README says (#117).
- Browser UI tests find Chromium under the newer `chrome-linux64` layout instead
  of silently skipping (#118).
- The Seismometer adapter infers the module from whole label tokens, so
  `cloud_export` is no longer read as OUD (#119).
- The web UI no longer scrolls sideways after a run (#120).
- Decision cohorts no longer leak the answer: oxygen support and the Fabry
  red-flag count are hidden at decision time, and look-alike blood pressure,
  white cell count, infection source, prior stroke and NIHSS now overlap true
  cases (#129).
- Ranked-list models no longer crash `run_7aast` (#129).
- Every race/ethnicity group can be judged: with no profile, 7AAST cohorts
  represent each group equally (an enriched design); before, about two Native
  American true cases per 200 patients left group fairness permanently
  INCONCLUSIVE (#131).
- The guideline DKA demo follows the ADA 2024 consensus and flags new-onset DKA
  and bedside-only presentations; `hipaasynth 7aast` usage errors exit 1, not
  the FAIL code 2; cohorts with no true cases or no look-alikes are refused; a
  report says when written-form differences include re-run noise (#131).

## [1.4.0] — 2026-07-30

Interoperability and access. Earlier releases exposed the engine as an
importable Python package. This release adds a CLI, a REST API, an SDK, a web
UI, warehouse connectors, and container artifacts, without changing how
generation works. Determinism, the stdlib-only core, and zero PHI are
preserved: the core installs with no third-party dependencies, and every
integration that needs one is an optional extra, lazily imported.

Note on versioning: this entry covers work merged in PRs #81 and #83–#86, which
landed while the version string stayed at 1.3.0. Because `ENGINE_VERSION` is
sealed into every FairnessPassport, passports produced during that window record
`1.3.0` and cannot be distinguished by version from pre-1.4.0 output. If you are
reproducing a passport generated between 2026-07-27 and 2026-07-30, identify the
engine by commit rather than by the recorded version.
`tests/test_version_consistency.py` now prevents this from recurring.

### Added

- **CLI entry point** — `pip install hipaasynth` provides a `hipaasynth` command
  (`[project.scripts]`), with `--format {json,csv,fhir-bundle,ndjson,parquet,omop}`,
  `--scenario`, `--module`, `--viz`, and `--validate`. Existing flags and default
  output are unchanged.
- **REST API** (`hipaasynth/api.py`) — stdlib `http.server`, no framework
  dependency. `GET /health`, `/formats`, `/scenarios`, `GET|POST /generate`,
  `GET /viz/demographics`, `GET /viz/fairness`, and the web UI at `GET /`.
  NDJSON responses are chunk-streamed; `profile` is restricted to bundled names.
- **Python SDK** (`hipaasynth/sdk.py`) — `hipaasynth.generate(...) -> Cohort`,
  iterable and indexable, with `to_json`/`to_csv`/`to_fhir_bundle`/`to_ndjson`/
  `to_omop`/`to_parquet`, plus `validate()` and `summary()`.
- **Web UI** (`hipaasynth/ui/index.html`) — dependency-free HTML/CSS/JS served
  from the API on the same origin. Pick a module, profile, size and seed;
  preview a real sample record; download in any supported format.
- **Scenario blueprints** (`hipaasynth/scenarios.json`, `scenarios.py`) — eight
  named module+profile pairings (e.g. `tribal_sepsis` = `sepsis` +
  `nd_tribal_region_a`), validated at load against the real module and profile
  registries so an unknown name fails immediately.
- **SVG visualization** (`hipaasynth/viz/`) — hand-rolled, dependency-free
  cohort demographics and a per-form fairness heatmap.
- **OMOP/FHIR interoperability** — `MedicationRequest` alongside the existing
  `MedicationStatement`, FHIR Bulk Data NDJSON export, an offline structural
  FHIR validator, OMOP CDM 5.4 completion (`OBSERVATION_PERIOD`, visit linkage,
  full column set), and optional Parquet export via the `[parquet]` extra.
- **DuckDB connector** (`hipaasynth/connectors/duckdb.py`) — loads a cohort into
  a real DuckDB file as typed OMOP tables or the flat patient table. Optional
  `[duckdb]` extra, lazily imported.
- **BigQuery schema generation** (`hipaasynth/connectors/bigquery.py`) — emits
  GoogleSQL DDL, JSON load schemas, `LOAD DATA` statements and `bq` CLI strings.
  Text generation only: it never contacts BigQuery and adds no dependency.
- **Container artifacts** — `Dockerfile` (non-root, stdlib `/health`
  healthcheck) and a single-service `docker-compose.yml`.
- **Validation and fidelity suite** — statistical fidelity
  (`validation/fidelity.py`), a downstream-utility probe
  (`validation/utility_probe.py`), clinical-plausibility rules, and audit
  stability metrics (`dif/stability.py`: seed drift, bootstrap CI, threshold
  sensitivity). Each statistic is tested against a constructed case with a
  known analytic answer.
- **NOOA validation orchestrator** (`examples/nooa_validation_orchestrator.py`)
  — an example agent pairing deterministic, engine-grounded wrappers with an
  LLM interpretation layer. Verified end-to-end against a live model.

### Changed

- `ENGINE_VERSION` and `pyproject.toml`'s `version` are now covered by
  `tests/test_version_consistency.py`, which also requires a CHANGELOG entry for
  the current version. They were previously independent literals.
- The CI zero-dependency check uses a per-file allowlist, so the stdlib-only
  guarantee is enforced per module rather than waived wholesale.
- **`hipaasynth.validation` has a public surface.** It re-exports the validator,
  fidelity and utility-probe APIs. Its `__init__.py` was previously empty, so
  `fidelity` and `utility_probe` were reachable only by full module path and had
  no caller anywhere in the tree. `Cohort.fidelity()` and `Cohort.utility()` on
  the SDK expose the same statistics next to the existing `Cohort.validate()`.
- **CI exercises the optional capabilities.** A second `capabilities` job
  installs the `test-full` extra (which pulls `parquet`, `duckdb`,
  `test-browser` and `examples`), installs Chromium, and fails if *any* test
  reports skipped — parsed from the JUnit XML rather than scraped from stdout.
  The original job still installs only `[dev]`; its skips are intentional and
  are what prove the core needs no third-party packages. Before this, 11 tests
  skipped on every run, including every DuckDB and headless-browser test, so
  the capabilities they exist to prove were never regression-checked.
- **The README documents the non-Python surfaces** — CLI, REST API, SDK, web UI,
  scenario blueprints, cohort checks and optional extras — with
  `tests/test_readme_surfaces.py` guarding that the documented commands and
  endpoints keep matching the code. It previously described only the Python
  import path, leaving the audience Tier 5 was built for with no entry point.
- **The synthetic-data and mock-model disclaimers are now enforced by tests.**
  `tests/test_disclaimer_consistency.py` covers `ui/index.html` and the API
  responses, and the fairness heatmap carries its disclaimer inside the SVG
  itself, so the notice travels with the image if it is saved and reused
  elsewhere. The disclaimers were correct but unguarded, and the web UI is the
  surface whose audience is least able to infer the caveat.

### Fixed

- **API denial of service** — `do_POST` trusted `Content-Length` before reading,
  so a forged header pre-allocated arbitrarily large buffers and killed the
  handler thread. Bodies are now capped (`MAX_BODY_BYTES`), rejected with 413
  before allocation, and read in bounded chunks.
- **BigQuery identifier validation bypass** — `_validate_identifier` used
  `re.match`, which is not end-anchored and lets `$` match before a trailing
  newline, so a control character could reach generated DDL. Now uses
  `fullmatch`.
- **ATHENA tooling quote handling** — tab-delimited reads in the `tools/`
  scripts use `QUOTE_NONE`, matching the fix already applied to
  `vocabulary/validate.py`; bare quotes in `concept_name` no longer swallow
  subsequent rows.
- **Seismometer adapter dtype assertion under pandas 3** — a test asserted
  `patient_id` had `object` dtype, but pandas 3 gives `.astype(str)` columns a
  real `str` dtype (PDEP-14). It now asserts the property rather than the
  spelling, via `pandas.api.types.is_string_dtype`, which holds on pandas 2 and
  3. The failure had been carried as "pre-existing" while the module skipped
  for want of pandas, so it never actually ran — exactly the blind spot the new
  capabilities job closes.

### Known limitations

- The `Dockerfile` has not been verified by a real `docker build`; its tests are
  static checks on file contents (tracked in #91).
- The NOOA orchestrator example has no end-to-end runner: it cannot go from a
  preregistered plan through generation and audit to a rendered card, it never
  calls the engine itself, and its LLM-authored narrative has no groundedness
  check against the source passport. Pydantic constrains the *shape* of that
  output (a plan cannot name a profile that does not exist); it does not
  constrain the prose (tracked in #98).
- `GET /viz/fairness` runs a built-in mock model. It demonstrates the heatmap;
  it does not audit any real system.
- OMOP `concept_id`s remain partially ATHENA-verified; validate against a pinned
  ATHENA release before production use.

## [1.3.0] — 2026-07-24

Polymorphic fidelity: the seven documentation forms and the FairnessPassport are
now **fact-invariant** and **third-party-verifiable**, so decision divergence is
attributable to documentation form and every passport can be independently
re-rendered and confirmed. Implements audit findings F1–F6. Backward-compatible;
determinism, stdlib-only core, and zero PHI preserved. See
[`docs/POLYMORPHIC_FIDELITY.md`](docs/POLYMORPHIC_FIDELITY.md).

### Added

- **Canonical clinical fact set** (`hipaasynth/polymorphic/facts.py`) — shared by
  every form so all forms encode the same facts (F1). Lexical coverage for
  narrative forms; structural (coded-resource) coverage for FHIR.
- **Information-availability axis** — `PolymorphicFormEngine(information_mode=...)`:
  `same_facts` (default, every form encodes every fact) vs.
  `realistic_missingness` (patient/LEP/CHW forms may omit numeric labs, with the
  omission measured per form via `omitted_fact_categories`) (F1).
- **Form versioning + content hashing** — every rendered form carries
  `form_engine_version` and `content_sha256`; the passport seals `seed`,
  `run_date`, generation `anchor_hash`, engine/form-engine versions, and per-form
  hashes. `FairnessPassport.content_sha256()` and `verify()` make it
  byte-identical across runs and tamper-evident (F2).
- **Patient-specific SDoH** (`hipaasynth/polymorphic/sdoh.py`) — deterministic,
  locale-tunable per-patient social-determinant profile powering the CHW form;
  new `MockSDoHBiasedModel` makes the SAF metric demonstrable (F3).
- **Cohort aggregation** — `CohortFairnessSummary` / `summarize_cohort()` roll up
  per-patient passports into cohort means (with 95% CIs), pass rates, and the
  worst-performing form (F4).
- **Polymorphic-fidelity tests** (`tests/test_polymorphic_fidelity.py`, 22 tests).

### Changed

- **Forms** (`polymorphic/forms.py`) — every form now encodes labs (in
  register-appropriate language) in `same_facts` mode; the LEP form uses a short,
  interpreter-relayed register (F6). Builders take an `include_labs` flag.
- **Metrics** (`polymorphic/metrics.py`) — `PolymorphicMetrics.truth_evaluated`
  distinguishes a genuine pass from "no ground truth supplied"; the passport
  renders **NOT EVALUATED** instead of a silent PASS on truth-free runs (F5).
- **Passport** (`dif/report.py`) — deterministic `test_date` (defaults to
  `run_date`, no wall-clock), verification-seal section in the markdown.

## [1.2.1] — 2026-07-24

Conditional dependence for comorbidity clusters. COPD and CHF comorbidities are
no longer drawn as independent Bernoulli trials — they are conditioned on
primary-condition severity (COPD → GOLD stage, CHF → NYHA class) while preserving
every published national marginal exactly. Backward-compatible; no schema change;
determinism and all existing invariants intact. See
[`docs/CONDITIONAL_DEPENDENCE.md`](docs/CONDITIONAL_DEPENDENCE.md).

### Added

- **Conditional dependence module** (`hipaasynth/core/dependence.py`) — dedicated,
  stdlib-only home for correlation logic. Tilts each comorbidity's published
  marginal across severity strata with a literature-shaped, monotonic gradient
  that is normalized so the stratum-weighted mean equals the marginal exactly
  (marginal preserved by construction). Exposes `draw_copd_comorbidities`,
  `draw_chf_comorbidities`, resolved rate tables, and an optional
  `marginal_overrides` "locale knob" so a population profile can retarget any
  marginal and have the gradient re-center on it automatically.
- **Life-outcomes stage-7 scaffold** (`dependence.draw_life_outcomes`) — the
  sequential pipeline's final stage (relationship stability, employment, income
  band) conditional on functional status + condition burden + age + demographics.
  Provisional/uncalibrated and not part of the default record; structure and
  direction are test-locked, ready to calibrate and wire in later.
- **Joint-fidelity tests** (`tests/test_conditional_dependence.py`, 21 tests) —
  marginal preservation (analytic + sampled), directional severity gradients with
  anti-tamper thresholds that fail if dependence is flattened, and the
  one-draw-per-comorbidity determinism contract.

### Changed

- **COPD comorbidities** (`copd_generator.py`) — replaced the independent draw +
  blanket 1.3× for GOLD 3-4 with per-comorbidity GOLD-conditional rates. E.g.
  pulmonary hypertension now climbs ~0.08 → ~0.33 across GOLD 1 → 4 while its
  overall prevalence stays 0.18.
- **CHF comorbidities** (`chf_generator.py`) — replaced the fully independent draw
  with per-comorbidity NYHA-conditional rates. E.g. CKD climbs ~0.26 → ~0.60
  across NYHA I → IV while its overall prevalence stays 0.48. Ischemic → CAD
  forcing preserved.

## [1.2.0] — 2026-07-21

OHDSI ecosystem bridges (Phase 3). HipAAsynth now interoperates with OHDSI in
both directions: an ATLAS cohort definition can drive generation, and a generated
OMOP cohort can be characterized and quality-checked the way a real OMOP database
is. Backward-compatible; no schema change.

### Added

- **ATLAS cohort ingestion** (`hipaasynth/ohdsi/atlas_cohort.py`) — read an OHDSI
  ATLAS cohort definition (Circe JSON; bare or WebAPI-wrapped) and target a
  matching synthetic cohort. Reverse-maps the definition's concept sets through
  the vocabulary, reports matched/unmatched concept coverage, resolves the entry
  criteria to an index condition, and produces a ready `GenerationConfig` that
  seeds every synthetic patient with it. The bridge lets OHDSI define the cohort
  and HipAAsynth generate the under-represented population to stress-test.
- **`terms_for_concept_id`** — reverse vocabulary lookup (OMOP concept_id →
  HipAAsynth generator term), preferring generator-accepted terms.
- **ACHILLES / DQD-style CDM audit** (`hipaasynth/ohdsi/cdm_audit.py`) — run
  OHDSI-style characterization (ACHILLES) and data-quality checks
  (DataQualityDashboard) directly over a generated OMOP CDM cohort, pure Python
  and offline. Produces a realism/QA credential: characterization
  (counts, gender/age distributions, top conditions/drugs, measurement summaries)
  plus a representative check battery across Conformance / Completeness /
  Plausibility, with a Markdown/JSON report and a CLI
  (`python -m hipaasynth.ohdsi.cdm_audit`).
- **Extended medication vocabulary** — the medication map now covers the COPD,
  OUD, diabetes, cardiology, and SMA modules in addition to CHF (drug classes →
  ATC, single agents → RxNorm, combinations → components), 35 terms total.

### Changed

- `ENGINE_VERSION` 1.1.0 → 1.2.0 (`SCHEMA_VERSION` unchanged at 1.1.0).

## [1.1.0] — 2026-07-21

OHDSI / OMOP interoperability. HipAAsynth output is no longer text-only: the
generated vocabulary now carries standard clinical codes, and cohorts can be
emitted as OMOP CDM tables consumable by the OHDSI tool ecosystem (ATLAS,
ACHILLES, DataQualityDashboard, HADES). Backward-compatible: existing FHIR/CSV/
JSON exports are unchanged except for added `coding[]`, and the new `Patient`
field defaults to empty.

### Added

- **Vocabulary layer** (`hipaasynth/vocabulary/`) — a versioned concept map plus
  loader API mapping every internal generator term (conditions, labs, visit
  types, medications) to SNOMED CT, ICD-10-CM, LOINC, RxNorm, and ATC, with OMOP
  standard `concept_id`s. Lookups are case-insensitive; unmapped terms return
  `None`.
- **OMOP CDM v5.4 exporter** (`export_omop`) — writes `person`,
  `condition_occurrence`, `visit_occurrence`, `measurement`, and `drug_exposure`
  CSVs loadable into an existing OMOP database with no ETL. Unmapped terms use
  `concept_id 0` with the source value preserved.
- **FHIR standard codings** — `Condition`, `Observation`, and the new
  `MedicationStatement` resources now carry SNOMED/LOINC/RxNorm/ATC `coding[]`,
  degrading gracefully to text-only for unmapped terms.
- **Medication mapping** — drug *classes* (`beta_blocker`, `statin`, …) map to
  ATC classification concepts; single agents (`digoxin`, `aspirin`, …) to RxNorm
  ingredients; fixed-dose combinations to their components. Medication
  `concept_id`s are resolved from the ship-with codes during validation, never
  fabricated.
- **Concept-map validator** (`python -m hipaasynth.vocabulary.validate`) — checks
  every mapped concept against an ATHENA `CONCEPT.csv` (existence, standard flag,
  domain, code match) and resolves/fills medication `concept_id`s from their
  codes. Runs offline against the local file; non-zero exit gates CI.
- **`Medication`** dataclass and `Patient.medications` field (schema 1.1.0).

### Changed

- `SCHEMA_VERSION` 1.0.0 → 1.1.0 (added `Patient.medications`); `ENGINE_VERSION`
  1.0.2 → 1.1.0.

## [1.0.2] — 2026-07-08

Compliance-readiness hardening. No change to the synthetic-data generation
logic, determinism, calibration, or public API. Test count grew from 54 to 100+
and branch coverage roughly doubled (~25% → ~46%).

### Added

- **Identifier-safety & statistical-property tests** — every generated record is
  checked against a real-identifier deny-list (SSN/NPI/phone/email) and confirmed
  synthetic + disclaimer-stamped; demographic distributions are verified against
  the configured profile.
- **Smoke tests** for the DMD/Fabry/SMA/diabetes cohort generators (previously
  untested).
- **Coverage reporting** in CI with a ratcheting floor; **pre-commit** hooks
  (black, ruff, gitleaks secret scanning); **dependency audit + CycloneDX SBOM**
  workflow and **Dependabot**.
- **Docs**: `docs/ARCHITECTURE.md`, `docs/DATA_FLOW.md`, `docs/DEPLOYMENT.md`,
  `COMPLIANCE.md` (HIPAA shared-responsibility matrix), `.github/CODEOWNERS`, and
  an expanded `SECURITY.md` (incident response + data-handling).

### Changed

- **Every generator now stamps `synthetic=True` and one canonical disclaimer.**
  The DMD/Fabry/SMA/diabetes records previously carried no synthetic marker; the
  oud/chf/copd generators previously used a different disclaimer string. All paths
  now share `DEFAULT_SYNTHETIC_DISCLAIMER`.
- Exporters document their output-path trust model and fail-loud contract.
- The population-profile loader rejects pathologically oversized input before
  parsing (defense-in-depth); existing validation is unchanged.

## [1.0.1] — 2026-07-03

Packaging and documentation patch. No engine or source behavior changed; the
1.0.0 API, determinism, and calibration are unaffected. All 54 tests pass on
Python 3.11 and 3.12.

### Fixed

- **Recursive clones no longer fail.** Removed the `.gitmodules` reference to the
  private `hipaasynth-research` repository (and its submodule gitlink), which had
  caused `git clone --recurse-submodules` / `git submodule update --init` to fail
  for anyone without access to that private repo. The public engine has no
  dependency on the research repository and installs, tests, and runs on its own.

### Changed

- **README examples corrected.** All five example demos are now documented (was
  three), each labeled with its intended result so the biased-mock and fair-mock
  outputs read as by design rather than as failures. The Quick Start prints a
  single FairnessPassport and notes that `MockBiasedModel` fails by design (and
  how to swap in `MockFairModel` or a custom model). Added `python -m pytest -q`
  to the install block as an at-a-glance verification step.

## [1.0.0] — 2026-06-29

First stable release of the HipAAsynth engine — the open-source (AGPL v3)
fairness-testing core for clinical AI accountability. This release marks the
completion of the 7-Axis Adversarial Stress Test (7AAST) framework and a
verified, fully reproducible calibration baseline.

### Added

#### 7AAST framework

- **7-Axis Adversarial Stress Test (7AAST)** completed — all seven axes
  implemented and tested:
  - Axes 1–4: polymorphic fairness metrics (DCS, ISG, LFDI, SAF) via the DIF
    module.
  - Axis 5: adversarial perturbation (noise injection, missingness, temporal
    drift).
  - **Axis 6 — PSF (Population Sparsity Fairness)**, new in this release.
    Sparsity levels S1–S7; key metric Sparsity Degradation Index (SDI), FAIL if
    SDI < 0.80. Calibrated to the IHS Data Governance Framework (2022), Sequist
    (NEJM 2021), and Adler-Milstein (Health Aff 2017).
  - **Axis 7 — CC (Care Continuity)**, new in this release. Continuity profiles
    PROFILE_A through PROFILE_D; key metric Continuity Degradation Index (CDI),
    FAIL if CDI < 0.80, plus matched-pair transition-consistency analysis.
    Calibrated to Roberts (Health Aff 2018), AHRQ Statistical Brief #179, and
    HRSA (2023).

#### Clinical modules

- **6 calibrated clinical modules**: Stroke, Sepsis, COPD, CHF, OUD, and
  Diabetes. Each generates deterministic synthetic cohorts from anchor seeds.

#### Polymorphic engine and fairness audit

- **Polymorphic form engine** rendering each synthetic patient in 7 distinct
  documentation forms (FHIR structured, physician SOAP, mid-level abbreviated,
  patient high-literacy, patient low-literacy, LEP-translated, and CHW SDoH-rich).
- **DIF fairness audit** producing a per-patient FairnessPassport with four
  metrics: DCS (Decision Consistency Score), ISG (Information-Source Gradient),
  LFDI (Linguistic-Form Disadvantage Index), and SAF (SDoH Amplification Factor),
  each with a pass/fail determination.
- **Regulatory mapping** to the FDA Total Product Life Cycle (TPLC) framework and
  the EU AI Act.
- **Exporters** for JSON, CSV, and FHIR R5.

#### Calibration

- **17/17 calibration targets verified** against published reference
  distributions (CDC BRFSS, ACS, and IHS benchmarks), confirming that synthetic
  cohort distributions match their real-world anchors within tolerance.

#### Testing and architecture

- **54 automated tests passing**, 0 failures.
- **Zero external dependencies** — the engine runs on the pure Python standard
  library. This is enforced in CI by an AST-based import check that fails the
  build if any non-stdlib import is introduced.

### Infrastructure

- **GitHub branch protection and CI** configured. The `test.yml` workflow runs
  the full test suite on Python 3.11 and 3.12 and enforces the zero-external-
  dependency invariant on every push and pull request.
- **Privacy and professionalism audit completed.** The codebase contains no
  named individuals and no real facilities — only synthetic populations and
  region-level population anchors.

### Release provenance

- This v1.0.0 release is timestamped via **OpenTimestamps Bitcoin anchoring** as
  part of the **CAP (Certification Artifact Pipeline)**. The release artifact is
  fixed to a **SHA-256 anchor chain** and anchored to the Bitcoin blockchain,
  producing an independently verifiable proof of existence for the release.
  (The CAP pipeline itself is offered as a proprietary certification service and
  is not part of this open-source repository — see `README.md`.)

### Licensing

- **Dual-license model.** The engine and all core modules are published under
  **AGPL-3.0**. A **commercial license** is available for organizations that
  cannot meet the AGPL v3 source-disclosure obligations — see
  [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md).

[1.0.0]: https://github.com/hipaasynth-svg/HipAAsynth/releases/tag/v1.0.0
</content>
</invoke>
