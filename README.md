# Can AI build credible simulation models? Review data

Data for the paper:

> Tan, X. and Öztürk, C. (2027). Can AI Build Credible Simulation Models? A Review from a Supply Chain Perspective. Submitted to the IFAC Symposium on Information Control Problems in Manufacturing (INCOM 2027).

**Version note:** release v1.4 is the data as submitted with the INCOM 2027 paper and matches all counts reported in it. Earlier releases stay available from the Zenodo record: v1.0 was the first release; v1.1 added a `url` column (a DOI link, or a handle link where no DOI exists) to both CSV files; v1.2 aligns the wording with the submitted paper (scope stated as a supply chain process, SCOR process names, level definitions, indexing years) and renames one outcome label; v1.3 adds the list of framings of the task (below); v1.4 adds the number of abstracts read at screening to the record flow. The codes and all counts are the same in v1.0 to v1.4. Later releases (corrections, extensions) are added as new versions.

The review covers studies in which AI builds a simulation model of a supply chain process. Their credibility is graded with a framework based on the verification and validation (V&V) of Sargent (2013, *Journal of Simulation* 7(1), 12–24), and they are mapped to the processes of the SCOR Digital Standard.

## Files

| File | Content |
|---|---|
| `counted_studies.csv` | The 32 counted studies with their coding (one row per study; a study reported in two papers has both in one row, separated by `|`) |
| `full_text_records.csv` | The 71 database records read in full, with their outcome and, for exclusions, the reason |
| `search_and_screening.md` | Exact search strings, search date and the record flow behind Fig. 2 |

Abstracts are not included: they remain subject to the publishers' and databases' terms.

## Coding scheme (`counted_studies.csv`)

**doi**, **url**: the DOI where one exists, and a resolvable link to each paper (`https://doi.org/…`, or a handle link). Rows with two papers list both, separated by `|`.

**source**: how the study entered the review. Database search (Scopus, IEEE Xplore, or both), domain knowledge, or citation tracking. A study retrieved by the database search is credited to it.

**scor_plan … scor_return**: SCOR Digital Standard processes the generated model represents (`yes`, `in part`, `no`): Plan, Order, Source, Transform, Fulfill (column `scor_fulfil`) and Return. The seventh SCOR process, Orchestrate, covers strategy and business rules and is not coded.

**simulation_method**: simulation paradigm of the generated model.

**ai_type**: `Pre-LLM machine learning`; `Frontier LLM` (accessed through a provider's service); `Open-weight LLM` (weights public); `Both` (frontier and open-weight); `LLM not named`. **ai_models** lists the models reported.

**level**: highest level of validation evidence reported (operational validation, ordinal 0–4):

| Level | Meaning |
|---|---|
| 0 | The model is generated, but no run is reported |
| 1 | The model runs |
| 2 | The model matches a reference model in structure or point outputs (an expert-built model, or the known structure or behaviour of one) |
| 3 | Beyond such matching: the model matches real-system data, is statistically equivalent to a reference model, or agrees with an analytical benchmark |
| 4 | Calibrated uncertainty, including the variation from generating the model more than once |

Level 4 extends Sargent's operational validation; no counted study reaches it.

**verification_group**: highest group of computerized-model verification reached, in the order `None` < `Execution only` < `Static checks` < `Automated checks and repair` < `Systematic testing`; `No code / not assessable` when no code is generated or the text could not be assessed.

**conceptual_model_check**: `Checked by a person`; `Exposed; person check designed` (an intermediate representation a person could check, but no check reported); `Exposed; automated or no check`; `None reported`; `Not assessable`.

**independent_check**: whether anything outside the generating pipeline checks the model. `In workflow (person reviews)`; `Evaluation only` (comparison with a known reference in the paper's evaluation); `Evaluation only, plus a reference-free automated check`; `None`; `Not assessable`. Checks by an LLM agent within the same pipeline are not counted as independent.

**validation_evidence**, **verification_evidence**: short notes on the evidence behind the codes.

One author coded the studies and the other checked the coding; disagreements were resolved by discussion. Data validity, part of the framework, was not coded separately. One study (Bergmann et al., 2017) was coded from its abstract, as the full text was not accessible.

## Outcomes (`full_text_records.csv`)

`Counted study` (with its `study_id`), `Review (background)`, `Excluded at full text` (reason: AI only uses an existing or hand-built model; no simulation model generated; model generated without AI; machine-level or static 3D model), or `Not counted: generation study outside supply chain` (one study, on multi-robot systems). `found_in` gives the database(s) that retrieved the record.

## Framings of the task

The paper notes that the counted studies and their forerunners describe the same task, AI building a simulation model, in at least eight ways in titles and keywords. The eight framings, each with an example of a title that uses it:

| Framing | Example (title) |
|---|---|
| Digital twin generation | Lugaresi and Matta (2021), "Automated manufacturing system discovery and digital twin generation" (forerunner; `full_text_records.csv`) |
| LLM-driven simulation | Chen et al. (2026), "LLM-driven Unity3D simulation for urban low-altitude logistics system using Model Context Protocol" (S06) |
| Automatic model generation | Elbasheer et al. (2026), "Natural language-driven production planning: integrating large language models with automatic simulation model generation in manufacturing systems" (S10) |
| Agentic simulation | Pernas-Álvarez and Crespo-Pereira (2026), "Agentic discrete-event simulation for manufacturing system design: an open 3D simulator, a benchmark and an industrial case" (S21) |
| Translation from natural language | Jackson et al. (2024), "From natural language to simulations: applying AI to automate simulation modelling of logistics systems" (S14) |
| Model auto-configuration | Li et al. (2026), "A Chain-of-Thought-Based Model Auto-Configuration Method for Customized Production Simulation" (S19) |
| Model discovery | Cheng and Matta (2026), "Discrete-Event System Model Discovery under Observational Ambiguity: Counterexample Generation via Spectral Learning" (S07) |
| Generative digital twins | Hsu et al. (2026), "Generative Digital Twins: Vision-Language Simulation Models for Executable Industrial Systems" (S13) |

## Licence

Data released under CC BY 4.0.
